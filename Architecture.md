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
| **Masking** | Applied to every response before it reaches the LLM or the logs. Built-in detectors (email, phone, card numbers, ID numbers) plus custom regexes and JSON paths from config. |
| **Response limits** | Timeouts, a maximum response size, and truncation, so one large response cannot flood the context. |
| **Audit log** | An append-only JSON Lines file: who asked, the question, every tool call with its parameters, the response size, and the final answer. |
| **Prompt injection** | Tool results are wrapped and labelled as data. The agent has no write tools, so even a successful injection cannot cause a change. |
| **Plugins** | Must declare `read_only = True` and receive the gate's HTTP client, not a raw one. |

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

### 6.5 `search_code`

Searches a local clone of the repository: keyword and regex search first, then the surrounding code of the best matches. It returns file paths and line numbers so answers can cite them. The clone can be refreshed with `git pull` on a schedule.

### 6.6 `search_docs`

Hybrid search over the docs index (see [section 7](#7-knowledge-runbooks-and-docs)). It returns the top passages with their source file and heading.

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

The index is an embedded store in the data folder (for example LanceDB or SQLite with a vector extension), so no separate service is needed.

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
| **Masking rule** | Regex or JSON path in config, or a custom `Masker` class | An internal customer ID format |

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
│   ├── code_search.py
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
│   └── store.py            # embedded keyword + vector index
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
| Storage | SQLite + embedded index | Postgres, Redis, a hosted vector DB | Zero extra infrastructure; enough for team scale |
| Language | Python | Java (Spring AI) | Fastest to install and run; strongest LLM tooling ecosystem; integration is over HTTP, so the backends' language does not matter |
| Routine tasks | Phase 2 | Include in v0.1 | Keeps v0.1 focused on investigations; scheduled checks run in code and call the agent only for what they flag |
