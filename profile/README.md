# MyOpenFund

**An open-source stack to build a fund, end to end. Or just the part you need.**

MyOpenFund aims to be a complete, open boilerplate for running a fund: the data, its processing, the strategies, the portfolio, and the AI agents that keep it running. It is modular: each layer talks to the next through a documented contract, so you can take the whole stack or only one piece, and plug in your own sources and, soon, your own strategies.

For students, researchers, independent investors and small teams: anyone who wants serious financial data without buying it or rebuilding the plumbing.

> **MyOpenFund manages nobody's money and gives no investment advice.** The repositories are tools. Whoever uses them runs their own money, on their own responsibility.

## What works today

- **Open data, ready to use.** Structured and unstructured data from official sources: central-bank decisions, minutes, speeches and reports; company filings from market regulators; company fundamentals extracted from those filings. Every item comes from the institution that published it, with its true date and its provenance, and a source that breaks or goes quiet is reported, never silently skipped.
- **Facts as they were known.** Fundamentals are stored **point-in-time**: what was known, and when. A restatement does not rewrite history, so an analysis run "as of" a past date only sees what was public then.
- **Search by meaning.** Ask a question and get the passages that answer it, with their source. Retrieval quality is measured against question sets with known answers, not assumed.
- **Plain language, through MCP.** The [Model Context Protocol](https://modelcontextprotocol.io) is the open standard that lets an AI assistant use tools. Our MCP server turns the stack into tools for your assistant, your coding agent or a model running on your own machine: *"what did the central banks say about inflation last quarter?"*, *"compare the margins of these companies over ten years"*, *"find where this company discusses its debt"*. The assistant answers with dates, document identifiers and links to the originals. The tools are deterministic code: the same question on the same data returns the same facts.

## What is coming

- **Market data** from open, clearly licensed sources, starting with US equities.
- **Strategies and portfolios**: systematic strategies backtested on point-in-time data, then portfolios with published positions. Contributors will add their own strategies as plugins once the first ones exist.
- **Agents in production**: they watch every nightly download and processing run, notice a broken source, a volume that looks wrong or a document that does not match its description, investigate, and open an issue. **A human approves every change; agents never merge.**
- **A public MCP** you install in one command, which fetches official data on demand without any of our infrastructure.

Everything that uses a language model also runs on a local model: no part of the stack depends on a hosted AI.

## Try it (coming with the V0, end of 2026)

> This shows what the first public release is designed to do. It is not published yet.

Add the MyOpenFund MCP server to any MCP-capable assistant, then ask, in plain language:

> *"Since 2022, how have the big cloud providers financed their AI spending? Show me their capital expenditure and their debt quarter by quarter, how their shares performed after each annual report, and quote what each one says about it."*

What happens behind the scenes:

1. The assistant fetches the companies' filings directly from the SEC, through MyOpenFund's tools, with nothing to host.
2. It reads capital expenditure and debt as they were reported, period by period, restatements included.
3. It loads the daily share prices and measures each stock's performance in the days and months after each annual report was filed.
4. It searches the filings for the passages where management explains its spending and financing.
5. It answers with a table, a chart and quotes, each linked to the original document and its filing date.

## The stack

```mermaid
flowchart TD
  A["Official documents<br/>central banks · company filings · your corpus"] --> B["vault<br/>metadata database"]
  A --> C["open data store<br/>point-in-time facts"]
  M["market data"] -.-> C
  B --> D["semantic search"]
  B --> E["MCP server<br/>tools for any AI assistant"]
  C --> E
  D --> E
  C -.-> S["strategies & backtests"]
  E -.-> S
  S -.-> P["portfolios"]
  E -.-> G["agents<br/>watch, investigate, open issues"]
```

Solid lines run today; dotted lines are being built.

## Where we are

| Layer | Status |
|---|---|
| Central-bank documents | ✅ Live, refreshed nightly: about 40,000 documents from 61 of the 63 BIS member central banks |
| Company filings | ✅ Live for the US (SEC EDGAR) · 🔨 Europe in progress |
| Point-in-time fundamentals | ✅ Live for about 670 US issuers |
| Metadata database | ✅ Live, one contract shared by every producer |
| Semantic search | ✅ Live on central-bank policy documents · 🔨 company filings next |
| MCP server | ✅ Running privately · 🔨 public install next |
| Agents | 🔨 Being built |
| Market data | 🧭 Next |
| Strategies, backtests, portfolios | 🧭 Next |
| Website | 💭 Later |

## Repositories

| Repository | Role |
|---|---|
| [central-bank-corpus](https://github.com/MyOpenFund/central-bank-corpus) | Official central-bank publications, per-bank manifests, nightly sync |
| [company-corpus](https://github.com/MyOpenFund/company-corpus) | Company filings from regulators of record, and the facts extracted from them |
| [vault](https://github.com/MyOpenFund/vault) | Central metadata database and the shared documents contract |
| [open-data-store](https://github.com/MyOpenFund/open-data-store) | Point-in-time data store with a look-ahead-free reader |
| [rag-engine](https://github.com/MyOpenFund/rag-engine) | Chunking, embeddings, filtered semantic search, evaluation sets |
| [data-orchestrator](https://github.com/MyOpenFund/data-orchestrator) | Decides which documents get embedded, and records what was |
| [myopenfund-mcp](https://github.com/MyOpenFund/myopenfund-mcp) | MCP server over all of the above |
| [myopenfund-agents](https://github.com/MyOpenFund/myopenfund-agents) | Agents that operate the stack and analyses for the user (being built) |

## Built by

**Marc Jeulin** ([GitHub](https://github.com/jeulinmarc) · [LinkedIn](https://www.linkedin.com/in/marc-jeulin/)) works in asset management. MyOpenFund is his personal open-source project.

## Get involved

MyOpenFund is early and built to be extended. Open an issue to suggest an official source, report a data problem or discuss a strategy. Code is MIT; data licences are stated in each repository.
