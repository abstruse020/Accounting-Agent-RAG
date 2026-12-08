# Accounting agent

An agent that reads a bank statement, decides what each transaction is, books it in an accounting ledger, and answers questions about the result. The model makes the judgment calls. Ordinary code decides what it is allowed to do.

It runs on `claude -p`, with its tools served over MCP. The ledger is [Akaunting](https://akaunting.com), or a small local stand-in so the project runs anywhere.

![Overview: bank CSV, SQLite state, agent, gate and ledger, with the init, sync, review and chat commands](docs/images/overview.png)

## Running it

You need Python 3.9+ (standard library only, nothing to install), the `claude` CLI on your PATH, and the `CLAUDE_KEY` environment variable.

```bash
python src/main.py init --csv my_statement.csv   # load a statement (default: data/statement.csv)
python src/main.py sync                          # the agent classifies new transactions
python src/main.py review                        # you decide what it was unsure about (--accept-all skips the prompts)
python src/main.py chat "How much did I spend in October 2026?"   # or just `chat` for a conversation
python src/main.py status                        # health check
```

`sync` and `chat` call the model, so they take a while.

**CSV format:** a header row with `date` (YYYY-MM-DD), `description`, `amount` (negative = money out) and `account`. `init` can be run again with a new file; rows already loaded are skipped. Add `--reset` only to throw the local database away first.

**Ledger:** by default it is a local SQLite table (FakeLedger). To post into a real Akaunting, set `AKAUNTING_URL`, `AKAUNTING_USER` and `AKAUNTING_PASSWORD`; [akaunting-dev/README.md](akaunting-dev/README.md) has a Docker setup.

**Tests:** 32 tests, no key and no network needed.

```bash
python -m unittest discover -s src/tests
```

## How it works

```mermaid
flowchart TB
  csv["Bank CSV"]
  db[("SQLite<br/>one row per transaction, with a state")]
  agent(["Agent<br/>claude -p + MCP tools"])
  gate(["Gate<br/>validates, then decides"])
  review(["Review<br/>you decide"])
  ledger[("Ledger<br/>FakeLedger or Akaunting")]
  chat(["Chat<br/>read-only tools"])

  csv -- "init" --> db
  db -- "pending rows, past decisions" --> agent
  agent -- "proposal" --> gate
  gate -- "booked: confidence 0.85+ and under $500" --> ledger
  gate -- "held, with a reason" --> db
  db -- "held rows" --> review
  review -- "your decision" --> ledger
  ledger -- "entries, totals" --> chat

  classDef ext fill:#ffffff,stroke:#1B2A2F,stroke-width:2px,color:#1B2A2F
  classDef proc fill:#ffffff,stroke:#0F766E,stroke-width:3px,color:#1B2A2F
  classDef hot fill:#0F766E,stroke:#0F766E,stroke-width:3px,color:#ffffff
  classDef store fill:#E6F4F1,stroke:#0F766E,stroke-width:3px,color:#1B2A2F
  class csv ext
  class review,chat proc
  class agent,gate hot
  class db,ledger store
```

- **Sync.** The agent looks at pending transactions, the valid categories and past decisions, then proposes income or expense, a category and a confidence. It can also hand a transaction to a human with a question.
- **Gate.** The agent cannot post anything itself. A proposal is booked automatically only if confidence is at least 0.85 and the amount is under $500. Everything else waits in `review`.
- **Chat.** A separate mode with read-only tools. The write tools are not offered to it at all.

![Chat data flow: the chat agent can only read the ledger](docs/images/chat-flow.png)

## Safe to interrupt, safe to rerun

Each transaction is one row with a state (`new` → `needs_review` or `approved` → `posted`), saved as it happens. A killed or failed run carries on next time, and nothing is booked twice.

![States, failure handling and duplicate-safe transaction IDs](docs/images/resume-safety.png)

## Guardrails

- The model never supplies amounts or dates, only a transaction id and a category.
- Bank text is treated as untrusted input, since a merchant name can carry instructions.
- The agent has no shell: built-in tools are off and each model call has a spend cap.
- Secrets stay off the command line, money is stored as integer cents, and tool calls and human decisions are audited.

## Limitations

- It does not connect to a bank; input is a CSV.
- No transfer detection, refunds, multiple currencies or reconciliation.
- It does not learn rules from corrections yet.
- Output varies between runs, since a model makes the calls.
- `CLAUDE_KEY` itself is untested; development runs used an existing `claude` login.

## Documentation

- [Design write-up](docs/README.md): failure handling, design decisions, plugging in other banks and ledgers, Akaunting notes
- Slides with data flow diagrams: [PDF](docs/accounting-agent-slides-with-dfd.pdf), [PPTX](docs/accounting-agent-slides-with-dfd.pptx)
- Short 3-slide deck: [PDF](docs/accounting-agent-slides.pdf), [PPTX](docs/accounting-agent-slides.pptx), [source](docs/slides-source/)
- [Source layout](src/README.md)
- [Future work](FUTURE_WORK.md)
