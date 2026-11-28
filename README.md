# L2 Backend Support

**An AI support engineer for your backend team.** Ask "why is order 12345 on hold?" in Slack and get an answer backed by evidence: what happened, when it happened, whether it is expected behaviour or a bug, and what to do next.

L2 Backend Support connects to your services through their **GET APIs**, your **code repository** and your **runbooks and docs**. It never touches your databases and cannot change anything. Your services can be written in any language: Java, Go, Node, Python or anything else that exposes an API.

> **Status:** early development (v0.1). APIs and config may change before 1.0.

---

## Why this exists

Backend engineers lose hours every week to support questions that all look alike:

- *"Why is this record stuck?"*
- *"Why was this processed 2 days late?"*
- *"Why was the customer charged more than expected?"*
- *"Is this a bug, or is the system working as designed?"*

Answering them means calling several APIs, reading audit logs in time order, checking the business rules in code, and comparing the result with what *should* have happened. L2 Backend Support does that investigation and shows its working, so engineers verify an answer instead of building one from scratch.

### It is not a data viewer

A dashboard shows that an order's status is `ON_HOLD`. L2 Backend Support explains **why**:

> Order 12345 is on hold because the customer has no contact number. This is expected: `OrderValidator.java` (line 88) holds orders without a contact number, and the customer was notified at 10:42. **No action needed** unless the customer has since updated their details.
>
> *Sources: `GET /orders/12345`, `GET /orders/12345/audit-log`, `runbooks/order-on-hold.md`, `OrderValidator.java`*

---

## Features

- **Answers support questions in Slack** in a thread, with sources for every claim.
- **Works with any backend.** It talks to your services only through their HTTP APIs and generates its tools from your OpenAPI specs.
- **Timeline investigation.** It rebuilds what happened from audit logs, checks each step against your rules (cutoff times, SLAs, business days) and points to the first step that went wrong.
- **Reconciliation.** It compares expected amounts with actual ones and finds duplicates, missing entries and differences. The arithmetic is done in code, never by the LLM.
- **Reads your knowledge.** Short runbooks are read in full; large docs are searched (RAG) and kept up to date incrementally.
- **Checks the code.** It searches your repository to confirm whether the behaviour it sees is what the code intends.
- **Knows when it doesn't know.** When the evidence is incomplete it says what is missing and hands over to a human instead of guessing.
- **Secure by default.** GET-only, allow-listed endpoints, masking of sensitive data, a full audit log, and a choice of LLM provider (including self-hosted).
- **Extensible.** Add a custom tool with one small Python class.

---

## How it works

```
 Slack question
       │
       ▼
 ┌─────────────────────────────────────────────┐
 │              Agent loop                     │◄──► LLM provider
 │  plans · calls tools · reasons · answers    │
 └──────────────────────┬──────────────────────┘
       ▲                │ tool calls
 Runbooks + docs        ▼
 (read / search)  ┌─────────────────────────────┐
                  │        Security gate        │
                  │ GET only · allow-list ·     │
                  │ data masking · audit log    │
                  └──────────────┬──────────────┘
                                 ▼
        Your APIs (any language) · Your code repo
```

1. Someone @mentions the bot in a support channel.
2. The agent reads the relevant runbooks and decides which tools to call.
3. Every tool call passes the security gate: only allow-listed GET endpoints, and sensitive data is masked before it reaches the LLM.
4. Plain-code tools do the exact work: API calls, timeline checks, reconciliation, code and docs search.
5. The agent replies in the thread with the answer, the evidence and its sources.

---

## Quickstart

### Requirements

- Python 3.11+ (or Docker)
- An OpenAPI spec for at least one of your services
- An LLM API key (Anthropic, OpenAI) or a local model via Ollama
- A Slack app with Socket Mode turned on (see [Slack setup](#slack-setup))

### Install

```bash
pip install l2-backend-support
```

or with Docker:

```bash
docker pull ghcr.io/<your-org>/l2-backend-support:latest
```

### Create a project

```bash
l2support init my-support
cd my-support
```

This creates:

```
my-support/
├── l2support.yaml     # main configuration
├── runbooks/          # short markdown rules, always read
├── docs/              # large knowledge base, searched
└── plugins/           # optional custom tools (Python)
```

### Configure

Set secrets as environment variables:

```bash
export ANTHROPIC_API_KEY=...
export SLACK_BOT_TOKEN=xoxb-...
export SLACK_APP_TOKEN=xapp-...
```

Then edit `l2support.yaml` (see [Configuration](#configuration)).

### Verify and run

```bash
l2support verify                 # checks every connection and API spec
l2support ask "why is order 12345 on hold?" --explain   # try it from the terminal
l2support run                    # start the Slack bot
```

With Docker:

```bash
docker run -d --restart unless-stopped \
  -v $(pwd):/app/project \
  -e ANTHROPIC_API_KEY -e SLACK_BOT_TOKEN -e SLACK_APP_TOKEN \
  ghcr.io/<your-org>/l2-backend-support:latest
```

---

## Configuration

A complete `l2support.yaml`:

```yaml
l2support:
  llm:
    provider: anthropic              # anthropic | openai | ollama
    model: claude-sonnet-5-5
    daily-cost-limit-usd: 20

  slack:
    channels: ["#order-support"]
    respond-to: mentions             # mentions | new-questions

  tools:
    openapi:
      - name: orders
        spec-url: http://order-service/v3/api-docs
        base-url: http://order-service
        auth: {type: bearer, token-env: ORDERS_API_TOKEN}
        allow-methods: [GET]         # GET is the only method allowed
        include: ["/orders/**", "/customers/**"]
        overrides:
          getOrderById:
            when-to-use: "First call for any question about one order's status or hold reason"
    code:
      repo-path: /repos/order-service

  knowledge:
    runbooks-dir: ./runbooks
    docs-dirs: [./docs]
    reindex: "0 * * * *"             # hourly; only changed files

  timelines:
    order:
      events-api: orders.getAuditLog
      fields: {time: createdAt, type: eventType, id: orderId}
      expectations:
        - "PAYMENT_CONFIRMED before 14:00 to pack the same day"
        - "PACKED within 1 business day of PAYMENT_CONFIRMED"
        - "DELIVERED by promisedDeliveryDate"
      calendar: ./calendars/warehouse-days.yaml

  reconciliation:
    order-charges:
      expected-api: orders.getOrderTotal
      actual-api: payments.listCharges
      refunds-api: payments.listRefunds
      match-on: orderId

  security:
    mask: [email, phone, card-number, national-id]
    audit-log: ./data/audit.log
```

---

## Runbooks and knowledge base

**Runbooks** are short markdown files containing your team's rules. The agent reads them in full for every question, so keep each one focused:

```markdown
# Order is ON_HOLD

Check: does the customer have a contact number?
- Missing -> expected behaviour. The customer is notified automatically.
- Present -> call GET /orders/{id}/audit-log and report the last transition.
```

**Docs** can be large: architecture notes, specs, FAQs, incident write-ups. They are indexed and searched with hybrid keyword and vector search. Supported formats: Markdown, text, HTML and PDF.

```bash
l2support index            # re-index now; only new or changed files are processed
```

Every answer lists the docs it used, so outdated docs are easy to find and fix.

---

## How the agent chooses tools

You don't write tool descriptions from scratch. They are generated from your OpenAPI specs:

| Spec field | Becomes |
|---|---|
| `operationId` | Tool name |
| `summary` + `description` | Tool description |
| Parameter descriptions and schema | Tool parameters (types, enums, formats) |

If the agent picks the wrong tool, add a `when-to-use` hint under `overrides`. Keep the toolset small with `include` patterns; fewer than 30 tools works best.

```bash
l2support tools list                       # see every tool exactly as the model sees it
l2support ask "..." --explain              # see which tools were called, and why
```

Better OpenAPI descriptions improve the agent and your human-facing API docs at the same time.

---

## Investigation tools

Two built-in tools do exact work in code and return results the agent explains.

### `build_timeline`: "Why was it late?"

Fetches events from an audit-log API, sorts them, checks every configured expectation against a business-day calendar, and returns the **first violation**.

> Order 4821 was delivered 2 days late. Payment was confirmed at 15:10 on Saturday, after the 14:00 cutoff, so packing moved to Monday (warehouse closed Sunday). Every later step was on time. **Root cause: payment confirmation missed the cutoff.**

### `reconcile`: "Why don't the numbers match?"

Matches expected and actual records by key and reports duplicates, missing entries and amount differences, with exact totals.

> Customer was charged ₹500 more than the order total. Two charges of ₹500 exist for retry attempts 1 and 2 (11:02 and 11:04); no refund was issued for the duplicate.

Both tools are domain-agnostic. The same engine checks delivery SLAs, payment due dates or EMI schedules: only the config changes.

---

## Custom tools (plugins)

For a system without an OpenAPI spec, add a Python file to `plugins/`:

```python
# plugins/legacy_inventory.py
from l2support import AgentTool, ToolResult

class LegacyInventoryTool(AgentTool):
    name = "inventory_lookup"
    description = "Get the current stock level for a SKU. Use when a question mentions stock or availability."
    read_only = True

    def call(self, sku: str) -> ToolResult:
        data = my_inventory_client.get_stock(sku)   # your code
        return ToolResult(data=data, source=f"inventory:{sku}")
```

Plugins are loaded at startup and pass through the same security gate as built-in tools. A plugin must set `read_only = True` to be loaded.

---

## Slack setup

1. Create a Slack app at https://api.slack.com/apps and turn on **Socket Mode**. The bot connects out to Slack, so no public URL or firewall change is needed.
2. Add bot scopes: `app_mentions:read`, `channels:history`, `chat:write`, `reactions:write`.
3. Install the app to your workspace and invite the bot to your support channels.
4. Copy the bot token (`xoxb-`) and the app-level token (`xapp-`) into your environment.

**Reply modes**

| Mode | Responds to | Best for |
|---|---|---|
| `mentions` (default) | @mentions and follow-ups in its own thread | Busy channels, first rollout |
| `new-questions` | Every new top-level message that looks like a support question | Dedicated support channels |

In both modes the bot replies in a thread, ignores other bots, answers each message only once, and adds helpful / not-helpful buttons. The feedback is logged so you can see which runbooks need work.

---

## Security model

| Concern | Default |
|---|---|
| Changing production data | Impossible: only GET requests are sent, no database access, no write tools |
| Reading sensitive endpoints | Only endpoints in your `include` allow-list are visible to the agent |
| Customer data sent to the LLM | Emails, phone numbers, card and ID numbers are masked first; patterns are configurable |
| Traceability | Every question, tool call, response and answer is written to the audit log, with who asked |
| Prompt injection | Tool outputs are treated as data, never as instructions; there are no write tools to misuse |
| Unapproved model provider | Pluggable providers, including a fully self-hosted model through Ollama |

See [docs/security.md](docs/security.md) for the full model, written to share with your security team.

---

## Testing your setup

Write scenario tests with expected answers so a change to config, prompts or models never silently breaks behaviour:

```yaml
# evals/order-on-hold.yaml
question: "Why is order 12345 on hold?"
must-call: [orders.getOrderById]
must-mention: ["contact number", "expected"]
must-not-mention: ["bug"]
```

```bash
l2support eval                  # runs every scenario and reports pass / fail
```

---

## CLI reference

| Command | What it does |
|---|---|
| `l2support init <dir>` | Create a new project folder |
| `l2support verify` | Check config, API specs, repo access, LLM and Slack connections |
| `l2support run` | Start the Slack bot |
| `l2support ask "<question>" [--explain]` | Ask a question from the terminal |
| `l2support tools list` | Show every tool and its description |
| `l2support index` | Re-index the knowledge base |
| `l2support eval` | Run scenario tests |

---

## Roadmap

- **v0.1:** Slack support agent, OpenAPI tools, code and docs search, timeline and reconciliation tools, security gate, eval runner
- **v0.2:** web chat interface alongside Slack; Microsoft Teams
- **Phase 2:** routine tasks, with scheduled checks that run in code and an agent that investigates only what the checks flag
- **Later:** Confluence and Notion connectors, frequent-question reports to show which answers deserve a dedicated screen

---

## Contributing

Contributions are welcome: new tool types, connectors, chat channels and better docs. Please read [CONTRIBUTING.md](CONTRIBUTING.md) and open an issue before starting large changes.

## License

[Apache 2.0](LICENSE)
