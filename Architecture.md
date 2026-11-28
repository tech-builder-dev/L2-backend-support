# Architecture

This document describes how **L2 Backend Support** is built: its components, how a question flows through the system, the security boundary, and the decisions behind the design. It covers the tool itself, not any particular backend it connects to.

> Diagrams use [Mermaid](https://mermaid.js.org/) and render directly on GitHub.

---

## Contents

1. [Design principles](#1-design-principles)
2. [System context](#2-system-context)
3. [Components](#3-components)
4. [Answering a question](#4-answering-a-question)
5. [The security gate](#5-the-security-gate)
6. [Tools](#6-tools)
7. [Knowledge: runbooks and docs](#7-knowledge-runbooks-and-docs)
8. [Configuration and startup](#8-configuration-and-startup)
9. [State and storage](#9-state-and-storage)
10. [Limits, errors and failure modes](#10-limits-errors-and-failure-modes)
11. [Observability](#11-observability)
12. [Deployment](#12-deployment)
13. [Extension points](#13-extension-points)
14. [Package layout](#14-package-layout)
15. [Testing strategy](#15-testing-strategy)
16. [Key decisions](#16-key-decisions)

---

## 1. Design principles

| Principle | What it means in practice |
|---|---|
| **Read-only by construction** | Only HTTP GET requests leave the service. There are no database connections and no write tools, so the agent cannot change anything even if it is tricked. |
| **Outside-in integration** | The tool never runs inside the backend services. It reaches them through their APIs, so their language and framework do not matter. |
| **Code computes, the LLM explains** | Dates, durations, money and matching are done in deterministic code. The LLM chooses tools and turns results into an explanation. |
| **Evidence or silence** | Every claim in an answer is tied to a source (an API response, a runbook, a doc, a line of code). With incomplete evidence, the agent says so and hands over to a human. |
| **Configuration over code** | Teams connect through config, runbooks and their existing OpenAPI specs. Code (plugins) is the exception, not the rule. |
| **Small, self-contained service** | One Python process with embedded storage. No external database, queue or vector store is needed to run it. |

---

## 2. System context

What L2 Backend Support talks to, and in which direction.

```mermaid
flowchart LR
    user(["Support or backend engineer"])
    slack["Slack workspace"]
    l2["L2 Backend Support<br/>(Python service)"]
    llm["LLM provider<br/>Anthropic / OpenAI / Ollama"]
    apis["Backend services<br/>GET APIs + OpenAPI specs<br/>(any language)"]
    repo["Code repository<br/>(local clone)"]
    kb["Runbooks and docs<br/>(folders or git repo)"]

    user -- "asks in a support channel" --> slack
    slack <-- "Socket Mode<br/>(outbound WebSocket)" --> l2
    l2 -- "prompts + masked data" --> llm
    l2 -- "GET only, allow-listed" --> apis
    l2 -- "read and search" --> repo
    l2 -- "read and index" --> kb
```

All connections are opened **by** L2 Backend Support. Nothing needs to reach into it: Slack Socket Mode is an outbound WebSocket, so no public URL or inbound firewall rule is required.

---

## 3. Components

```mermaid
flowchart TB
    subgraph channels["Channels"]
        slackch["Slack adapter<br/>events, threads, feedback"]
        clich["CLI adapter<br/>ask, eval"]
    end

    subgraph core["Core"]
        router["Conversation manager<br/>dedupe, thread context, limits"]
        agent["Agent loop<br/>plan, call tools, answer"]
        prompt["Context builder<br/>system prompt + runbooks"]
        composer["Answer composer<br/>format, sources, confidence"]
    end

    subgraph tools["Tools"]
        registry["Tool registry"]
        openapi["OpenAPI tools<br/>(generated)"]
        timeline["build_timeline"]
        reconcile["reconcile"]
        code["search_code"]
        docs["search_docs"]
        plugins["Plugin tools"]
    end

    subgraph security["Security gate"]
        allow["Allow-list check"]
        http["HTTP guard<br/>GET only, timeouts, size limits"]
        mask["Data masking"]
        audit["Audit log"]
    end

    subgraph knowledge["Knowledge"]
        runbooks["Runbook loader"]
        indexer["Docs indexer"]
        store[("Embedded index<br/>keyword + vector")]
    end

    llmp["LLM provider adapter"]
    cfg["Config loader<br/>+ validation"]

    slackch --> router
    clich --> router
    router --> agent
    agent --> prompt
    prompt --> runbooks
    agent <--> llmp
    agent --> registry
    registry --> openapi & timeline & reconcile & code & docs & plugins
    openapi --> allow --> http
    timeline --> allow
    reconcile --> allow
    plugins --> allow
    http --> mask
    code --> mask
    docs --> store
    indexer --> store
    mask --> audit
    agent --> composer
    composer --> router
    cfg -. configures .-> core & tools & security & knowledge & channels
```

| Component | Responsibility |
|---|---|
| **Channel adapters** | Translate a channel's events into a common `Question` and send back an `Answer`. Slack and CLI in v0.1. |
| **Conversation manager** | Deduplicates retried events, keeps per-thread context, applies rate and cost limits, and runs one investigation per thread at a time. |
| **Agent loop** | Runs the reason → call tool → observe cycle until it can answer, or a limit is reached. |
| **Context builder** | Assembles the system prompt: role, rules, the runbooks, the available tools, and the thread history. |
| **Answer composer** | Produces the final message: the answer, the evidence, the sources, and a confidence or hand-off note. |
| **Tool registry** | Holds every tool with its schema and description; exposes them to the LLM and dispatches calls. |
| **Security gate** | The only path from a tool to the outside world. Enforces the allow-list and GET-only, masks data, and writes the audit log. |
| **Knowledge** | Loads runbooks; indexes and searches large docs. |
| **LLM provider adapter** | One interface over Anthropic, OpenAI and Ollama, including tool calling and token accounting. |
| **Config loader** | Reads `l2support.yaml` and the environment, validates them, and fails fast with clear errors. |

---

## 4. Answering a question

### 4.1 Sequence

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant S as Slack
    participant C as Slack adapter
    participant M as Conversation manager
    participant A as Agent loop
    participant L as LLM provider
    participant T as Tool registry
    participant G as Security gate
    participant B as Backend API

    U->>S: @l2support why is order 12345 on hold?
    S->>C: app_mention event (Socket Mode)
    C->>C: acknowledge within 3s
    C->>M: Question(thread, user, text)
    M->>M: dedupe event id, check limits
    M->>S: add "eyes" reaction
    M->>A: investigate(question, thread context)
    A->>A: build context (system prompt + runbooks + tools)
    loop until the answer is ready, or a limit is hit
        A->>L: messages + tool schemas
        L-->>A: tool call, e.g. getOrderById(12345)
        A->>T: dispatch tool call
        T->>G: request
        G->>G: allow-list and method check
        G->>B: GET /orders/12345
        B-->>G: 200 JSON
        G->>G: mask sensitive fields, write audit entry
        G-->>T: masked result
        T-->>A: tool result (data + source)
    end
    L-->>A: final answer
    A->>A: compose answer, attach sources
    A-->>M: Answer
    M->>S: reply in thread, with feedback buttons
```

### 4.2 Agent loop

```mermaid
flowchart TD
    start(["Question received"]) --> ctx["Build context<br/>system prompt + runbooks + thread history"]
    ctx --> callllm["Call the LLM with the tool schemas"]
    callllm --> decide{"LLM response"}
    decide -- "tool call(s)" --> limits{"Within limits?<br/>steps, time, cost"}
    limits -- yes --> run["Run tools through the security gate<br/>(independent calls run in parallel)"]
    run --> observe["Append the results to the conversation"]
    observe --> callllm
    limits -- no --> partial["Compose a partial answer:<br/>what was found, what is missing"]
    decide -- "final answer" --> check{"Every claim backed<br/>by a tool result or source?"}
    check -- yes --> answer["Compose the answer with sources"]
    check -- no --> handoff["Mark as low confidence<br/>and recommend a human"]
    partial --> reply(["Reply in the thread"])
    answer --> reply
    handoff --> reply
```

### 4.3 Answer format

Every answer follows the same structure, so readers know where to look:

1. **Conclusion:** one or two sentences, e.g. "expected behaviour" or "likely a bug".
2. **Evidence:** the facts that support it, including timeline or reconciliation results.
3. **Next step:** what to do, or "no action needed".
4. **Sources:** the API calls, runbooks, docs and code locations used.
5. **Confidence note:** shown only when evidence is missing or contradictory.

---

## 5. The security gate

Every tool that touches the outside world goes through the gate. There is no other path.

```mermaid
flowchart LR
    tool["Tool call"] --> a{"Endpoint in<br/>allow-list?"}
    a -- no --> deny["Reject<br/>(audited)"]
    a -- yes --> b{"Method is GET?"}
    b -- no --> deny
    b -- yes --> c["HTTP request<br/>timeout, size limit, retries"]
    c --> d["Mask sensitive fields<br/>email, phone, card, ID, custom"]
    d --> e["Truncate or summarise<br/>large responses"]
    e --> f["Write audit entry"]
    f --> out["Result to the agent<br/>(as data, never as instructions)"]
```

| Control | Implementation |
|---|---|
| **GET only** | The HTTP client used by tools exposes only `get()`. Spec operations with other methods are dropped when tools are generated. |
| **Allow-list** | `include` patterns per API. Endpoints outside the list are never turned into tools, and requests to them are rejected at the gate as well. |
| **Masking** | Applied to every response, code excerpt and doc chunk before it reaches the LLM, the index or the logs. Fully configurable: see [5.2](#52-configurable-masking). |
| **Response limits** | Timeouts, a maximum response size, and truncation, so one large response cannot flood the context. |
| **Audit log** | An append-only JSON Lines file: who asked, the question, every tool call with its parameters, the response size, and the final answer. |
| **Prompt injection** | Tool results are wrapped and labelled as data. The agent has no write tools, so even a successful injection cannot cause a change. |
| **Plugins** | Must declare `read_only = True` and receive the gate's HTTP client, not a raw one. |

### 5.1 Defense in depth: how "GET only" is guaranteed

No single check is trusted on its own. A write request would have to get past every layer:

```mermaid
flowchart TD
    l1["1. Tool generation<br/>non-GET operations are dropped, so<br/>write endpoints never become tools"]
    l2["2. URL construction<br/>the LLM supplies parameters only; code builds<br/>the URL from the configured base URL + spec path"]
    l3["3. Read-only client<br/>the client given to tools has only get()"]
    l4["4. Gate check<br/>method and path checked against the<br/>allow-list on every request"]
    l5["5. CI security tests<br/>write calls and off-list URLs<br/>must always be rejected"]
    l6["6. Backend credentials (team side)<br/>a read-only token or service account"]
    l1 --> l2 --> l3 --> l4 --> l5 --> l6
```

```python
class ReadOnlyClient:
    """The only HTTP client tools receive. There is deliberately no post/put/patch/delete."""

    async def get(self, api: str, path_template: str, params: dict) -> Response:
        url = self._build_url(api, path_template, params)   # base URL from config, never from the LLM
        gate.check(api=api, method="GET", path=path_template)
        response = await self._http.get(url, timeout=self.timeout)
        return gate.process(response)                       # size limit, masking, audit
```

Layer 6 is outside the tool and is the strongest guarantee: the README asks teams to issue a read-only token, so even a bug in this code cannot write.

**Caveat:** a badly designed GET endpoint can still have side effects (for example `GET /orders/{id}/retry`). The allow-list exists so teams expose only endpoints they have reviewed.

### 5.2 Configurable masking

Every application has its own sensitive data, so masking is not a fixed list. Teams combine five ways of saying what is sensitive, and choose how each value is masked.

**What is sensitive**

| Layer | How it works | Best for |
|---|---|---|
| **1. Built-in detectors** | Pattern detectors that can each be turned on or off: email, phone, card number (Luhn-checked), IBAN, IP address, plus country packs (for example India: PAN, Aadhaar; US: SSN) | Values that look the same everywhere |
| **2. Field rules** | Match JSON field names or paths, globally or per API: `*.dateOfBirth`, `customer.taxId`, `bank*.accountNumber` | Application-specific fields; more reliable than regex |
| **3. Custom patterns** | Named regexes for internal formats: `CUST-\d{8}`, an employee ID | Internal identifiers that appear inside free text |
| **4. OpenAPI annotations** | Mark fields once in the spec, for example `x-pii: true` or `x-l2-mask: partial`; standard `format: email` is also recognised | Teams that own their specs: masking travels with the API |
| **5. Custom masker plugin** | A Python `Masker` class, for example one that calls the company's DLP service | Organisations with an existing data-protection service |

**How a value is masked**

| Strategy | Example output | When to use |
|---|---|---|
| `redact` | `[REDACTED]` | The agent never needs the value |
| `partial` | `****4821` | Humans recognise it; the agent does not need the full value |
| `pseudonymise` | `<customer_email_1>` | The agent must notice that two responses refer to the same value (same customer, same account) without seeing it |
| `drop` | field removed | The field is irrelevant and large |
| `keep` | unchanged | Explicitly allowed, overriding a broader rule |

Pseudonyms are consistent within one investigation and are mapped back only inside the tool, never sent to the LLM.

**Strict mode (default deny).** For highly sensitive applications, `mode: allow-list` masks every field except the ones listed as safe. A new field added to an API is then masked until someone reviews it.

```yaml
security:
  masking:
    mode: deny-list                 # deny-list (default) | allow-list (strict)
    detectors: [email, phone, card, iban, ip]
    country-packs: [IN]             # PAN, Aadhaar
    default-strategy: redact
    fields:
      - {path: "*.dateOfBirth",      strategy: redact}
      - {path: "*.taxId",            strategy: partial}
      - {path: "customer.email",     strategy: pseudonymise}
      - {path: "*.bankAccountNumber", strategy: partial}
    patterns:
      - {name: customer-id, regex: "CUST-\\d{8}", strategy: pseudonymise}
    use-openapi-annotations: true
    plugins: [plugins/company_dlp.py]
  apis:
    payroll:                        # per-API override
      masking: {mode: allow-list, allow: [id, status, dueDate, paidAt, amount]}
```

**Where masking is applied**

```mermaid
flowchart LR
    api["API responses"] --> m["Masking engine"]
    code["Code excerpts<br/>(secret scanner:<br/>keys, tokens, passwords)"] --> m
    docs["Docs chunks<br/>(masked before embedding)"] --> m
    m --> llm["LLM provider"]
    m --> audit["Audit log"]
    m --> idx["Docs index"]
```

- **Docs are masked before embedding**, because a hosted embedding provider also receives the text.
- **Code excerpts pass a secret scanner** (API keys, tokens, passwords, connection strings) in addition to the masking rules.
- **The audit log stores masked data only**, so the log is never a new place where sensitive data collects.
- **Answers in Slack contain masked values** by default. Showing real values to users (`rehydrate-in-answers: true`) is off by default, because Slack itself may not be an approved place for that data.

**Checking that masking works**

- `l2support masking scan --api orders` calls allow-listed endpoints, samples the responses, and lists fields that look sensitive but are not yet masked, for a human to review.
- `l2support masking test --api orders --sample` shows a response before and after masking.
- A CI check runs the eval scenarios and fails if any detector finds an unmasked value in what was sent to the LLM.

---

## 6. Tools

### 6.1 Tool model

Every tool, built-in or plugin, has the same shape:

```python
class AgentTool:
    name: str                  # unique, shown to the LLM
    description: str           # what it does and when to use it
    parameters: type[BaseModel]  # typed input schema
    read_only: bool = True

    async def call(self, args) -> ToolResult: ...

class ToolResult:
    data: Any                  # masked, size-limited
    source: str                # e.g. "GET /orders/12345"
    error: str | None = None
```

### 6.2 Generating tools from OpenAPI specs

```mermaid
flowchart LR
    spec["OpenAPI spec<br/>(URL or file)"] --> parse["Parse and resolve $refs"]
    parse --> filter["Keep GET operations<br/>matching include patterns"]
    filter --> build["Build a tool per operation<br/>name: operationId<br/>description: summary + description<br/>params: from the schema"]
    build --> override["Apply config overrides<br/>when-to-use, rename, hide params"]
    override --> reg["Register in the tool registry"]
```

Specs are loaded at startup and can be refreshed with `l2support verify --refresh`. `l2support tools list` prints every tool exactly as the LLM receives it.

### 6.3 `build_timeline`

Answers "why was it late?" in deterministic code.

```mermaid
flowchart TD
    tin["Input: entity id + timeline name"] --> fetch["Fetch events from the configured<br/>audit-log API (through the gate)"]
    fetch --> norm["Normalise with the field mapping<br/>time, type, id"]
    norm --> sort["Sort by time; detect gaps<br/>and missing expected events"]
    sort --> eval["Evaluate each expectation<br/>with the business-day calendar"]
    eval --> first["Find the first violation"]
    first --> outt["Output: ordered events, each expectation<br/>pass or fail with its delay, first violation, gaps"]
```

Expectations use a small rule format parsed into an internal representation, for example:

| Rule | Meaning |
|---|---|
| `B within 1 business day of A` | Event B must happen no later than 1 business day after event A |
| `A before 14:00` | Event A must happen before 14:00 on its own day |
| `C by <field>` | Event C must happen by the date in a field of the entity |

The calendar defines working days, holidays and the time zone. All date maths is done in code, with explicit time zones.

### 6.4 `reconcile`

Answers "why don't the numbers match?" in deterministic code.

```mermaid
flowchart TD
    inr["Input: key + reconciliation name"] --> getexp["Fetch expected records"]
    inr --> getact["Fetch actual records<br/>(and refunds, if configured)"]
    getexp --> match["Match records on the configured key"]
    getact --> match
    match --> classify["Classify:<br/>matched, duplicate, missing,<br/>unexpected, amount difference"]
    classify --> total["Compute totals with exact decimals"]
    total --> outr["Output: per-record findings + net difference"]
```

Money uses `Decimal`, never floating point. The LLM receives the findings and explains them; it never adds up amounts itself.

### 6.5 Code investigation: `search_code` and `read_code`

The agent does not scan the whole codebase. It looks for the specific place that explains the data, the way an engineer would:

```mermaid
flowchart TD
    data["API data: order 12345 is ON_HOLD"] --> search["search_code('ON_HOLD')<br/>find where the status is set"]
    search --> read["read_code(file, lines)<br/>read the surrounding function"]
    read --> cond["Extract the condition<br/>if customer.contactNumber == null"]
    cond --> cmp{"Does the data meet<br/>the condition?"}
    cmp -- yes --> exp["Expected behaviour<br/>cite file and line"]
    cmp -- "no code path matches" --> bug["Possible bug<br/>cite the code that should have applied"]
```

| Tool | What it does |
|---|---|
| `search_code(query)` | Keyword and regex search (ripgrep) over a local clone; returns file paths, line numbers and short excerpts |
| `read_code(file, start, end)` | Returns a bounded range of lines around a match |
| `find_definition(symbol)` | Optional symbol index (tree-sitter) to jump to where a function, enum or constant is defined |

- **Deployed version, not main.** The clone is checked out at the version running in production (a configured tag, commit, or a version read from a `/version` API), so the code matches the behaviour being investigated.
- **Bounded excerpts.** Only small ranges of code are sent to the LLM, never whole files or the repo.
- **Privacy.** Code excerpts go to the LLM provider. Teams that cannot allow this use a self-hosted model or turn code search off (`code.enabled: false`).
- **Refresh.** The clone is updated with `git fetch` on a schedule, or when the deployed version changes.

### 6.6 `search_docs`

Hybrid search over the docs index (see [section 7](#7-knowledge-runbooks-and-docs)). It returns the top passages with their source file and heading.

### 6.7 Verdicts: how "correct" is decided

The LLM never decides what is correct from its own opinion. Every verdict must point to a source of truth that the team controls:

| Source of truth | Example | Verdict |
|---|---|---|
| Runbook rule | "ON_HOLD with no contact number is expected" | **Expected** |
| Timeline or reconciliation rule | "Packed within 1 business day" failed by 2 days | **Rule broken**: diagnose the first violation |
| Code path | The condition that sets the status does or does not match the data | **Expected**, or **possible bug** |
| Nothing matches | No runbook, rule or code path explains the data | **Unexplained**: hand over to a human |

```mermaid
flowchart TD
    q(["Investigation results"]) --> rb{"A runbook rule<br/>explains it?"}
    rb -- yes --> e1["Expected<br/>cite the runbook"]
    rb -- no --> rules{"A timeline or<br/>reconciliation rule fails?"}
    rules -- yes --> d1["Rule broken<br/>explain the first violation"]
    rules -- no --> code{"A code path<br/>explains it?"}
    code -- matches --> e2["Expected<br/>cite file and line"]
    code -- contradicts --> b1["Possible bug<br/>cite the code"]
    code -- "nothing found" --> h1["Unexplained<br/>hand over; log a runbook gap"]
```

The answer always states which verdict was reached and on what evidence. "Unexplained" is a valid, useful outcome: it feeds the feedback loop in [section 7.4](#74-keeping-runbooks-and-rules-accurate).

---

## 7. Knowledge: runbooks and docs

| | Runbooks | Docs |
|---|---|---|
| **Size** | Dozens of short files | Hundreds of pages |
| **Use** | Read in full into every investigation's context | Searched on demand through `search_docs` |
| **Freshness** | Read from disk at question time | Re-indexed on a schedule or with `l2support index` |

### 7.1 Indexing pipeline

```mermaid
flowchart LR
    src["docs folders<br/>(optionally a git repo)"] --> pull["git pull<br/>(if configured)"]
    pull --> scan["Scan files and compute<br/>content hashes"]
    scan --> diff{"New, changed<br/>or deleted?"}
    diff -- unchanged --> skip["Skip"]
    diff -- "new or changed" --> extract["Extract text<br/>md, txt, html, pdf"]
    extract --> chunk["Chunk by heading<br/>with overlap"]
    chunk --> embed["Embed chunks"]
    embed --> upsert[("Upsert into the index<br/>vectors + keyword index")]
    diff -- deleted --> remove["Remove its chunks"] --> upsert
```

### 7.2 Search

`search_docs` runs keyword (BM25) and vector search, merges the results with reciprocal rank fusion, and returns the top passages. Keyword search matters for support questions because they contain exact identifiers, error codes and status names that vector search alone often misses.

### 7.3 Vector store and embeddings

**There is no vector database to spin up.** The default store is *embedded*: a library inside the Python process (LanceDB, or SQLite with the sqlite-vec extension) that keeps its files in the data folder, the same way SQLite works.

| Question | Answer |
|---|---|
| Where is it hosted? | Inside the tool's own container, on its data volume, on the team's infrastructure. Data never leaves it except to the embedding provider, if a hosted one is chosen. |
| How big can it get? | Tens of thousands of chunks (thousands of documents) fit comfortably on a small machine. |
| Which embedding model? | Configurable: a hosted API, or a local model through Ollama so nothing leaves the network. |
| What if a team outgrows it? | The `VectorStore` interface has adapters for Postgres + pgvector and Qdrant, hosted by the team. Switching is a config change. |
| What if the embedding model changes? | Vectors from different models cannot be mixed, so `l2support index --rebuild` re-embeds everything. The index records which model built it and refuses to mix. |

```mermaid
flowchart LR
    idx["Indexer / search_docs"] --> vs{{"VectorStore interface"}}
    vs --> emb["Embedded (default)<br/>LanceDB or sqlite-vec<br/>files in the data volume"]
    vs --> pg["Postgres + pgvector<br/>(team-hosted)"]
    vs --> qd["Qdrant<br/>(team-hosted)"]
```

### 7.4 Keeping runbooks and rules accurate

Runbooks and rules will not be right the first time. The tool is designed to improve them from real use, with a human approving every change.

```mermaid
flowchart LR
    ask["Question"] --> ans["Answer"]
    ans --> fb{"Outcome"}
    fb -- "helpful" --> ok["Log: runbook confirmed"]
    fb -- "not helpful,<br/>or unexplained" --> gap["Log a runbook gap"]
    gap --> human["Engineer answers<br/>in the thread"]
    human --> draft["'Save as runbook' button:<br/>the agent drafts a runbook<br/>from the thread"]
    draft --> review["Human reviews and edits<br/>(PR to the runbooks repo)"]
    review --> live["Merged runbook<br/>used from the next question"]
    review --> evalcase["Thread saved as an<br/>eval scenario"]
    evalcase --> ci["Regression check<br/>on every change"]
```

| Mechanism | What it does |
|---|---|
| **Gap log** | Every "unexplained" verdict and every not-helpful vote is recorded with the question and the evidence gathered. |
| **Save as runbook** | One click on a resolved thread: the agent drafts a runbook from the engineer's explanation. The draft is posted for review; it is never applied automatically. |
| **Runbooks in git** | Runbooks live in a git repo, so every change is reviewed, versioned and reversible. (v0.2: the tool opens the pull request itself.) |
| **Corrections become tests** | A corrected answer is saved as an eval scenario, so the same mistake cannot silently return. |
| **Rule health** | `l2support rules test --since 7d` replays a timeline or reconciliation rule against recent data and reports how often it fires. A rule that fails for 40% of orders probably has the wrong threshold, not 40% broken orders. |
| **Ownership and staleness** | Each runbook has front matter with an `owner` and `reviewed` date. Runbooks that are cited in wrong answers, or not reviewed for 90 days, are flagged. |
| **Weekly digest** (v0.2) | A Slack summary for runbook owners: top unexplained questions, not-helpful answers, failing or noisy rules, stale runbooks. |

```markdown
---
owner: "@order-team"
reviewed: 2026-11-20
applies-to: [ON_HOLD]
---
# Order is ON_HOLD
...
```

### 7.5 Reducing setup work

Teams do not need to write runbooks or rules before getting value.

| Stage | What the team does | What works |
|---|---|---|
| **Day 1 (about an hour)** | Add API spec URLs, the repo path and Slack tokens. No runbooks, no rules. | The agent answers from API data, code and docs. More answers end as "unexplained", which seeds the gap log. |
| **Week 1** | Run `l2support bootstrap` and review its drafts. | Starter runbooks for the most common states. |
| **Weeks 2 to 4** | Click "Save as runbook" on resolved threads; add rules only for the "why was it late" questions people actually ask. | Coverage grows from real questions, not guesses. |

`l2support bootstrap` (v0.2) drafts starter material from what the team already has:

- **Status runbooks:** reads status enums from the OpenAPI specs, finds where each status is set in code, and drafts one runbook per status ("ON_HOLD is set when...").
- **Existing docs:** extracts troubleshooting steps from the docs folder into runbook drafts.
- **Rule thresholds:** `l2support rules suggest` measures typical durations between audit-log events (for example the 95th percentile from PAYMENT_CONFIRMED to PACKED) and proposes thresholds.

Everything bootstrap produces is a draft for review; nothing becomes active without a human merge. Time estimates above are targets for the design, not measured results.

---

## 8. Configuration and startup

```mermaid
flowchart TD
    s(["l2support run"]) --> load["Load l2support.yaml<br/>+ environment variables"]
    load --> validate{"Valid?<br/>(typed schema)"}
    validate -- no --> fail(["Exit with clear errors"])
    validate -- yes --> specs["Fetch OpenAPI specs<br/>and generate tools"]
    specs --> plug["Load plugins<br/>(must be read-only)"]
    plug --> kb["Load runbooks; open the index;<br/>index new docs in the background"]
    kb --> llmc["Check the LLM provider"]
    llmc --> conn["Connect to Slack<br/>(Socket Mode)"]
    conn --> ready(["Ready"])
```

- Config is validated against a typed schema (Pydantic). Unknown keys and invalid values fail at startup, not at question time.
- Secrets come only from environment variables, referenced by name in config (for example `token-env: ORDERS_API_TOKEN`), and are never written to logs.
- `l2support verify` runs the same steps without starting the bot and reports every problem at once.

### 8.1 LLM and embedding providers

Each team chooses its own provider, model and key. The chat model and the embedding model are configured separately and can come from different providers.

```yaml
llm:
  provider: openai            # anthropic | openai | azure-openai | bedrock | ollama
  model: gpt-4.1
  api-key-env: OPENAI_API_KEY # the key itself is only ever read from the environment
  base-url: null              # Ollama, or an internal LLM gateway
embeddings:
  provider: ollama
  model: nomic-embed-text
  base-url: http://ollama:11434
```

```mermaid
flowchart LR
    agent["Agent loop"] --> iface{{"LLMProvider interface<br/>complete(messages, tools)<br/>count_tokens(messages)"}}
    iface --> lib["Multi-provider library<br/>(LiteLLM or Pydantic AI)"]
    lib --> a["Anthropic"]
    lib --> o["OpenAI / Azure OpenAI"]
    lib --> b["AWS Bedrock"]
    lib --> ol["Ollama<br/>(self-hosted)"]
    lib --> gw["Internal LLM gateway"]
```

- The project does not hand-write an integration per provider: a maintained multi-provider library sits behind a small internal interface, so the library can be swapped without touching the agent.
- Providers differ in tool-calling quality; small local models are noticeably weaker at choosing and chaining tools. `l2support eval` lets a team measure the model it chose before relying on it.
- Token usage and cost are tracked per provider for the daily cost limit.

---

## 9. State and storage

All state lives in one data folder, so the service is easy to back up, move or reset.

| Data | Store | Lifetime |
|---|---|---|
| Thread context (recent messages, tool results summary) | SQLite | Configurable, default 7 days |
| Processed Slack event IDs (deduplication) | SQLite | 24 hours |
| Docs index (chunks, vectors, keyword index, file hashes) | Embedded index | Until rebuilt |
| Audit log | Append-only JSON Lines file | Kept; rotate with your log tooling |
| Feedback (helpful / not helpful) | SQLite | Kept |
| Runbook gap log and runbook drafts | SQLite | Until resolved |
| Usage and cost counters | SQLite | Rolling 30 days |

No customer data is stored beyond what is in the masked audit log and thread context.

---

## 10. Limits, errors and failure modes

### 10.1 Limits

| Limit | Default | Why |
|---|---|---|
| Tool calls per question | 15 | Stops runaway loops |
| Time per question | 120 s | Keeps answers timely |
| API request timeout | 10 s | One slow service cannot block the answer |
| Response size per tool call | 50 KB after masking | Protects the context window |
| Concurrent investigations | 4 | Protects backend APIs and cost |
| Code excerpt per read | 200 lines | Keeps code sent to the LLM small |
| Questions per channel per minute | 10 | Prevents floods |
| Daily LLM spend | Configurable | Hard cost ceiling |

### 10.2 Failure handling

| Failure | Behaviour |
|---|---|
| A backend API is down or times out | The tool returns an error result; the agent continues with other evidence and names the missing source in its answer. |
| The LLM provider fails | Retry with backoff; if it still fails, reply "unable to investigate right now" and log the error. |
| A limit is reached | Reply with what was found so far, what is missing, and a recommendation to hand over. |
| The cost cap is reached | Reply that the daily limit is reached; answers resume the next day. |
| Slack disconnects | The Slack SDK reconnects automatically; retried events are deduplicated. |
| A spec fails to load at startup | Startup fails with a clear error, unless the API is marked `optional: true`. |

---

## 11. Observability

- **Structured logs** (JSON) for every investigation: question ID, steps, tools called, durations, tokens and cost.
- **Tracing** (optional OpenTelemetry): one span per investigation, with child spans for LLM calls and tool calls.
- **Metrics:** questions answered, hand-off rate, average time to answer, tool error rates, daily cost, and the helpful / not-helpful ratio.
- **`--explain`** on the CLI prints the full reasoning trace for one question: tools chosen, why, and what they returned.

---

## 12. Deployment

```mermaid
flowchart LR
    subgraph host["Your infrastructure"]
        subgraph container["Container: l2-backend-support"]
            app["l2support run"]
            data[("Data volume<br/>SQLite, index, audit log")]
            proj["Project volume<br/>l2support.yaml, runbooks,<br/>docs, plugins"]
        end
        repoclone["Code repo clone"]
        svc["Backend services<br/>(internal network)"]
    end
    slackcloud["Slack"]
    llmcloud["LLM provider<br/>(or Ollama on your host)"]

    app --- data
    app --- proj
    app --> repoclone
    app --> svc
    app -- "outbound WebSocket" --> slackcloud
    app -- "outbound HTTPS" --> llmcloud
```

- **Run as one always-on instance** (Docker with a restart policy, or a Kubernetes Deployment with one replica). One instance is enough for a team's support channels.
- **Network:** it needs outbound access to Slack and the LLM provider, and internal access to the backend APIs. No inbound access is needed.
- **Fully private option:** use Ollama with a local model, so no data leaves your network.
- **Upgrades:** stateless apart from the data volume. Replace the container; the index and history are kept.

---

## 13. Extension points

| Extension | How | Example |
|---|---|---|
| **Custom tool** | A Python class in `plugins/` subclassing `AgentTool` | A legacy system without an OpenAPI spec |
| **Chat channel** | Implement the `Channel` interface (receive `Question`, send `Answer`) | Microsoft Teams, a web chat page |
| **LLM provider** | Implement the `LLMProvider` interface | Another hosted or local model |
| **Docs source** | Implement the `DocsSource` interface (list files, read content) | Confluence or Notion export |
| **Vector store** | Implement the `VectorStore` interface | Postgres + pgvector, Qdrant |
| **Masking rule** | Field path, regex or OpenAPI annotation in config, or a custom `Masker` class | An internal customer ID format, a company DLP service |

```mermaid
classDiagram
    class Channel {
        <<interface>>
        +start()
        +on_question(handler)
        +send_answer(answer)
    }
    class LLMProvider {
        <<interface>>
        +complete(messages, tools)
        +count_tokens(messages)
    }
    class AgentTool {
        <<abstract>>
        +name
        +description
        +parameters
        +read_only
        +call(args) ToolResult
    }
    class DocsSource {
        <<interface>>
        +list_files()
        +read(path)
    }
    Channel <|.. SlackChannel
    Channel <|.. CliChannel
    LLMProvider <|.. AnthropicProvider
    LLMProvider <|.. OpenAIProvider
    LLMProvider <|.. OllamaProvider
    AgentTool <|-- OpenAPITool
    AgentTool <|-- TimelineTool
    AgentTool <|-- ReconcileTool
    AgentTool <|-- CodeSearchTool
    AgentTool <|-- DocsSearchTool
    AgentTool <|-- PluginTool
    DocsSource <|.. FolderSource
    DocsSource <|.. GitSource
    class VectorStore {
        <<interface>>
        +upsert(chunks)
        +delete(file_id)
        +search(query_vector, k)
    }
    VectorStore <|.. EmbeddedStore
    VectorStore <|.. PgVectorStore
    VectorStore <|.. QdrantStore
```

---

## 14. Package layout

```
src/l2support/
├── cli.py                  # init, verify, run, ask, tools, index, eval
├── config/
│   ├── schema.py           # typed config model and validation
│   └── loader.py           # YAML + environment variables
├── core/
│   ├── conversation.py     # dedupe, thread context, limits
│   ├── agent.py            # agent loop
│   ├── context.py          # system prompt and runbook assembly
│   └── answer.py           # answer format and sources
├── channels/
│   ├── base.py             # Channel interface, Question, Answer
│   ├── slack.py            # Socket Mode adapter
│   └── cli.py
├── llm/
│   ├── base.py             # LLMProvider interface
│   └── providers/          # anthropic, openai, ollama
├── tools/
│   ├── base.py             # AgentTool, ToolResult
│   ├── registry.py
│   ├── openapi.py          # tool generation from specs
│   ├── timeline/           # rules parser, calendar, evaluator
│   ├── reconcile.py
│   ├── code/               # search_code, read_code, find_definition, version checkout
│   └── docs_search.py
├── security/
│   ├── gate.py             # the single outbound path
│   ├── http.py             # GET-only client
│   ├── allowlist.py
│   ├── masking.py
│   └── audit.py
├── knowledge/
│   ├── runbooks.py
│   ├── indexer.py
│   ├── sources.py          # DocsSource implementations
│   ├── store/              # VectorStore: embedded (default), pgvector, qdrant
│   ├── feedback.py         # gap log, runbook drafts, staleness
│   └── bootstrap.py        # starter runbooks and rule suggestions
├── storage/
│   └── sqlite.py           # threads, events, feedback, usage
├── evals/
│   └── runner.py           # scenario tests
└── plugins/
    └── loader.py           # discovers and validates plugins
```

---

## 15. Testing strategy

| Level | What it covers | How |
|---|---|---|
| **Unit** | Timeline rules and calendar, reconciliation maths, masking, allow-list, OpenAPI tool generation | pytest, no network or LLM |
| **Integration** | Security gate and tools against mock HTTP APIs; Slack adapter against recorded events | pytest with a mock HTTP server |
| **Agent evals** | End-to-end investigations with expected tools and answer content | `l2support eval` with scenario files; run in CI against a fixed model |
| **Security tests** | Attempts to call non-GET or non-allow-listed endpoints; prompt-injection payloads in API responses | Dedicated test suite; must always pass |

Evals check behaviour, not exact wording: which tools must be called, what the answer must and must not mention, and whether a hand-off was expected.

---

## 16. Key decisions

| Decision | Chosen | Alternatives considered | Reason |
|---|---|---|---|
| Data access | GET APIs only | Read-only database access | Smaller attack surface, respects service ownership, works with any storage; easier security approval |
| Calculations | Deterministic tools | Let the LLM reason over raw data | Exact and testable; LLMs are unreliable at date and money arithmetic |
| Agent design | One agent with tools | Multi-agent orchestration | Simpler to debug, test and explain; enough for single-question investigations |
| Slack connection | Socket Mode | HTTP events endpoint | No public URL or inbound firewall change, which suits corporate networks |
| Docs retrieval | Agent-driven hybrid search | Fixed top-k passages in every prompt | Searches only when needed; keyword search catches exact IDs and codes |
| Vector store | Embedded by default, pluggable | Require a hosted vector DB | Nothing to run on day one; teams that outgrow it switch by config |
| What is "correct" | Must cite a runbook, rule or code path | Let the LLM judge | Verdicts are explainable and owned by the team, not the model |
| Runbook updates | Human-reviewed drafts from real threads | Auto-learn from conversations | Wrong knowledge applied silently is worse than no knowledge |
| LLM choice | Team-configured, behind one interface | Fixed provider | Companies have approved-provider lists; some require self-hosting |
| Storage | SQLite + embedded index | Postgres, Redis, a hosted vector DB | Zero extra infrastructure; enough for team scale |
| Language | Python | Java (Spring AI) | Fastest to install and run; strongest LLM tooling ecosystem; integration is over HTTP, so the backends' language does not matter |
| Routine tasks | Phase 2 | Include in v0.1 | Keeps v0.1 focused on investigations; scheduled checks run in code and call the agent only for what they flag |
