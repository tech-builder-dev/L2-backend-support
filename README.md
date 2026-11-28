# L2 Backend Support

**An AI support engineer for your backend team.** Ask in Slack *"why is order 12345 on hold?"* and get an evidence-backed answer: what happened, when, whether it is expected or a bug, and what to do next.

It reads your services only through their **GET APIs**, plus your **code** and **runbooks**. It never touches a database and cannot change anything. Your services can be written in any language.

> **Status:** early development (v0.1). Config and commands may change before 1.0.

---

## What an answer looks like

> **Expected behaviour.** Order 12345 is on hold because the customer has no contact number. `OrderValidator.java:88` holds orders without one, and the customer was notified at 10:42.
> **Next step:** none, unless the customer has since added a number.
> *Sources: `GET /orders/12345` · `GET /orders/12345/audit-log` · `runbooks/order-on-hold.md` · `OrderValidator.java:88`*

## Features

- **Investigates, not just looks up.** It combines API data, audit logs, code and runbooks into one verdict: *expected*, *rule broken*, *possible bug* or *unexplained*.
- **Timeline checks:** "Why was it 2 days late?" It finds the first step that broke an SLA, cutoff or business-day rule.
- **Reconciliation:** "Why was the customer charged more?" It finds duplicates, missing refunds and amount differences. All maths is done in code, never by the LLM.
- **Code-aware:** it finds where a status is set in your code (at the deployed version) and checks whether the data meets that condition.
- **Knows when it doesn't know:** with no evidence, it hands over to a human instead of guessing.
- **Learns from your team:** resolved threads become runbook drafts for review.
- **Any LLM:** Anthropic, OpenAI, Azure OpenAI, Bedrock or self-hosted Ollama.

## How it works

```
Slack ──► Agent loop ◄──► LLM (your choice)
              │
              ▼ tool calls
        Security gate  (GET only · allow-list · masking · audit log)
              │
              ▼
  Your GET APIs · code repo · runbooks · docs index
```

Plain-code tools do the exact work; the LLM decides which tools to call and explains the results. Every verdict must cite a runbook, a rule or a code path, never the model's opinion. See [ARCHITECTURE.md](ARCHITECTURE.md) for details.

---

## Quickstart

**Requirements:** Python 3.11+ or Docker · an OpenAPI spec for at least one service · an LLM key (or Ollama) · a Slack app with Socket Mode.

```bash
pip install l2-backend-support
l2support init my-support && cd my-support

export LLM_API_KEY=...          # name it in config with api-key-env
export SLACK_BOT_TOKEN=xoxb-...
export SLACK_APP_TOKEN=xapp-...

l2support verify                                  # check every connection
l2support ask "why is order 12345 on hold?" --explain
l2support run                                     # start the Slack bot
```

You need no runbooks or rules to start. Day one works from API data, code and docs alone.

## Configuration

`l2support.yaml` (minimal):

```yaml
l2support:
  llm:
    provider: anthropic           # anthropic | openai | azure-openai | bedrock | ollama
    model: claude-sonnet-5-5
    api-key-env: LLM_API_KEY      # keys come only from environment variables
    base-url: null                # for Ollama or an internal LLM gateway
  embeddings:
    provider: ollama              # can differ from the chat model
    model: nomic-embed-text

  slack:
    channels: ["#order-support"]
    respond-to: mentions          # mentions | new-questions

  tools:
    openapi:
      - name: orders
        spec-url: http://order-service/v3/api-docs
        auth: {type: bearer, token-env: ORDERS_API_TOKEN}   # use a read-only token
        include: ["/orders/**", "/customers/**"]            # allow-list
    code:
      repo-path: /repos/order-service
      version-from: http://order-service/version            # read code at the deployed version

  knowledge:
    runbooks-dir: ./runbooks
    docs-dirs: [./docs]
```

Optional: `timelines` and `reconciliation` rules, masking patterns and limits. See [docs/configuration.md](docs/configuration.md).

## Security

- **GET only, enforced in layers:** write endpoints are never turned into tools; the LLM supplies parameters but never URLs; the HTTP client has no write methods; the gate checks every request; CI tests try to break all of this.
- **Use a read-only API token.** That is the strongest guarantee, because it holds even if our code has a bug.
- **Allow-list:** the agent sees only the endpoints you `include`. Review them for GET endpoints with side effects.
- **Configurable masking** before anything reaches the LLM, the docs index or the logs:
  - **What:** built-in detectors (email, phone, card, country ID packs), plus your own field paths, regex patterns, `x-pii` annotations in your OpenAPI spec, or a plugin for your company's DLP service.
  - **How:** `redact`, `partial` (`****4821`), `pseudonymise` (`<customer_1>`, so the agent can link records without seeing the value), or `drop`.
  - **Strict mode:** `mode: allow-list` masks every field you haven't marked safe.
  - **Check it:** `l2support masking scan` flags fields that look sensitive but aren't masked yet.

  ```yaml
  security:
    masking:
      detectors: [email, phone, card]
      country-packs: [IN]
      fields:
        - {path: "*.dateOfBirth", strategy: redact}
        - {path: "*.taxId",       strategy: partial}
      patterns:
        - {name: customer-id, regex: "CUST-\\d{8}", strategy: pseudonymise}
  ```
- **Audit log:** every question, tool call and answer, with who asked.
- **Private option:** with Ollama, no data or code leaves your network. Code search can also be turned off.

## Knowledge base (RAG)

- **Runbooks** (short markdown rules) are read in full for every question.
- **Docs** (any size: md, txt, html, pdf) are indexed and searched with hybrid keyword and vector search.
- **No vector database to run:** the index is embedded (like SQLite) and stored in the tool's data folder. If you outgrow it, switch to pgvector or Qdrant in config.
- `l2support index` re-indexes changed files only; add `--rebuild` after changing the embedding model.

## Keeping runbooks accurate

Runbooks won't be perfect on day one, so the tool improves them from real use, with a human approving every change:

1. Answers it can't explain, and answers voted **not helpful**, go to a **gap log**.
2. When an engineer resolves the thread, **Save as runbook** drafts a runbook from it for review.
3. Merged runbooks are used from the next question, and the thread becomes a **regression test**.
4. `l2support rules test --since 7d` shows how often each rule fires, which catches thresholds set wrong.

**Less setup work:** `l2support bootstrap` (v0.2) drafts starter runbooks from the status values in your specs and the code that sets them, and `l2support rules suggest` proposes thresholds from real audit-log timings. You review drafts instead of writing from scratch.

## Extending

Add a read-only tool for a system without an OpenAPI spec:

```python
# plugins/inventory.py
from l2support import AgentTool, ToolResult

class InventoryTool(AgentTool):
    name = "inventory_lookup"
    description = "Current stock for a SKU. Use when a question mentions stock or availability."
    read_only = True

    async def call(self, sku: str) -> ToolResult:
        data = await self.http.get("inventory", "/stock/{sku}", {"sku": sku})  # goes through the gate
        return ToolResult(data=data, source=f"inventory:{sku}")
```

Interfaces are also provided for chat channels, LLM providers, docs sources and vector stores.

## Commands

| Command | Purpose |
|---|---|
| `l2support init <dir>` | Create a project |
| `l2support verify` | Check config and connections |
| `l2support run` | Start the Slack bot |
| `l2support ask "<question>" [--explain]` | Ask from the terminal; `--explain` shows tools used and why |
| `l2support tools list` | Show tools exactly as the LLM sees them |
| `l2support index [--rebuild]` | Index docs |
| `l2support eval` | Run regression scenarios |
| `l2support rules test --since 7d` | Check how often each rule fires |
| `l2support masking scan` | Find sensitive-looking fields that aren't masked yet |

## Roadmap

- **v0.1:** Slack agent, OpenAPI and code tools, timeline and reconciliation, security gate, RAG, gap log, "Save as runbook", evals
- **v0.2:** web chat and Microsoft Teams, `bootstrap`, `rules suggest`, automatic runbook pull requests, weekly digest
- **Phase 2:** scheduled routine checks that run in code and use the agent only to investigate what they flag

## Contributing and license

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) and open an issue before large changes. Licensed under [Apache 2.0](LICENSE).
