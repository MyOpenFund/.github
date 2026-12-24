<img alt="MyOpenFund. An open-source stack to build a fund. Behind the name, one dot per official central-bank document, by year." src="https://raw.githubusercontent.com/MyOpenFund/.github/main/brand/header.png" width="100%">

**An open-source stack to build a fund, end to end. Or just the part you need.**

MyOpenFund aims to be a complete, open boilerplate for running a fund: the data, its processing, the strategies, the portfolio, and the AI agents that keep it running. It is modular: each layer talks to the next through a documented contract, so you can take the whole stack or only one piece, and plug in your own sources and, soon, your own strategies.

For students, researchers, independent investors and small teams: anyone who wants serious financial data without buying it or rebuilding the plumbing.

> **MyOpenFund manages nobody's money and gives no investment advice.** The repositories are tools. Whoever uses them runs their own money, on their own responsibility.

## What works today

- **Open data, ready to use.** Structured and unstructured data from official sources: central-bank decisions, minutes, speeches and reports; company filings from market regulators; company fundamentals extracted from those filings. Every item comes from the institution that published it or, for central-bank speeches, from their official re-host at the BIS, with its date and its provenance. The rule is that a source that breaks or goes quiet is reported, never silently skipped; a few sources do not follow it yet.
- **Facts as they were known.** Fundamentals are stored **point-in-time**: what was known, and when. A restatement does not rewrite history, so an analysis run "as of" a past date only sees what was public then. An example of why it matters: Microsoft reported $16.8bn of net income for fiscal 2016, then $20.5bn for the same year in its August 2018 report. A test set in 2017 that uses the second number is reading the future.
- **Search by meaning.** Ask a question and get the passages that answer it, with their source. Retrieval quality is measured against question sets with known answers, not assumed.
- **Market data** from the source you choose, open or paid, with your own account and under its terms, starting with US equities. MyOpenFund never redistributes prices: it brings the adapters, the point-in-time store and the checks against survivorship and look-ahead bias. The tools record each source's terms; following them is your responsibility.
- **Plain language, through MCP.** The [Model Context Protocol](https://modelcontextprotocol.io) is the open standard that lets an AI assistant use tools. Our MCP server turns the stack into tools for your assistant, your coding agent or a model running on your own machine: *"what did the central banks say about inflation last quarter?"*, *"compare the margins of these companies over ten years"*, *"find where this company discusses its debt"*. The assistant answers with dates, document identifiers and links to the originals. The tools are deterministic code: the same question on the same data returns the same facts. Install it in one command (`uvx --from "myopenfund-mcp[companies,filings,market]" myopenfund-mcp serve`, on PyPI and in the official MCP Registry): it fetches filings, financial facts and, with your own key, prices on demand, without any of our infrastructure. Questions about central banks need the document vault, which you host yourself ([setup guide](https://github.com/MyOpenFund/myopenfund-mcp#readme)).

## What is coming

- **Macroeconomic data, every vintage.** Official series from the Federal Reserve (ALFRED/FRED), the US Treasury, the ECB, Eurostat, the Bundesbank and others, stored with each vintage and the moment it became public, plus release calendars, nowcasts and surprises. The first full load is done (1.7 million observations); daily updates are next.
- **A research toolbox without hindsight**: test whether dated text (a speech, a filing) tells markets something new, with point-in-time views, honest statistics, placebos and a pre-registration gate that records the hypothesis before the result. The first version is on GitHub, with a backtest engine that counts every variant tried.
- **Strategies and portfolios**: systematic strategies backtested on point-in-time data, then portfolios with published positions. Contributors will add their own strategies as plugins once the first ones exist.
- **Agents in production**: they watch every nightly download and processing run, notice a broken source, a volume that looks wrong or a document that does not match its description, investigate, and open an issue. **A human approves every change; agents never merge.**

Everything that uses a language model also runs on a local model: no part of the stack depends on a hosted AI.

## Try it

> Install the server, give it an SEC contact address and, for share prices, a free key from a supported price source.

Add the MyOpenFund MCP server to any MCP-capable assistant, then ask, in plain language:

> *"Since 2022, how have the big cloud providers financed their AI spending? Show me their capital expenditure and their debt quarter by quarter, how their shares performed after each annual report, and quote what each one says about it."*

What happens behind the scenes:

1. The assistant fetches the companies' filings directly from the SEC, through MyOpenFund's tools, with nothing to host.
2. It reads capital expenditure and debt as they were reported, period by period, restatements included.
3. It loads the daily share prices and measures each stock's performance in the days and months after each annual report was filed.
4. It searches the filings for the passages where management explains its spending and financing.
5. It answers with a table, a chart and quotes, each linked to the original document and its filing date.

## Reports

What the stack finds has to be readable. We are drafting three formats: a macro note, a company note and a strategy report. They share one front page, built like the logo: the answer on top, what was measured and how we read it below, and an open blue pillar for what the report cannot settle. That last part is never left empty.

[<img alt="Company note on Microsoft. Answer: from its own cash, and increasingly through leases, while its long-term debt shrinks." src="https://raw.githubusercontent.com/MyOpenFund/.github/main/brand/reports/company-front.png" width="100%">](https://github.com/MyOpenFund/.github/blob/main/brand/reports/company.png)

[<img alt="Macro note on the euro area. Answer: the ECB has raised three times since June, and its rate is still below inflation." src="https://raw.githubusercontent.com/MyOpenFund/.github/main/brand/reports/macro-front.png" width="49%">](https://github.com/MyOpenFund/.github/blob/main/brand/reports/macro.png) [<img alt="Strategy report on a synthetic example. Answer: the signal finds something, trading it costs more than it earns." src="https://raw.githubusercontent.com/MyOpenFund/.github/main/brand/reports/strategy-front.png" width="49%">](https://github.com/MyOpenFund/.github/blob/main/brand/reports/strategy.png)

These are worked examples, not views; click one to read it in full. The first two use official data from the SEC and the ECB, read on 24 December 2026. The third runs the real engine on invented prices.

## The stack

```mermaid
flowchart TD
  A["Official documents<br/>central banks · company filings · your corpus"] --> B["vault<br/>metadata database"]
  A --> C["open data store<br/>point-in-time facts"]
  M["market data"] --> C
  X["macro data"] -.-> C
  B --> D["semantic search"]
  B --> E["MCP server<br/>tools for any AI assistant"]
  C --> E
  D --> E
  C -.-> Q["research toolbox<br/>point-in-time tests"]
  Q -.-> S["strategies & backtests"]
  E -.-> S
  S -.-> P["portfolios"]
  C -.-> R["reports<br/>macro · company · strategy"]
  Q -.-> R
  E -.-> G["agents<br/>watch, investigate, open issues"]
  classDef live fill:#10243a,stroke:#5aa5f5,color:#ffffff
  classDef next fill:none,stroke:#257de0,stroke-width:3px
  class A,B,C,D,E,M live
  class X,Q,S,P,G,R next
```

Solid lines and dark boxes run today; dotted lines and blue outlines are being built.

## Where we are

| Layer | Status |
|---|---|
| Central-bank documents | Live, refreshed nightly: about 40,000 documents from 61 of the 63 BIS member central banks |
| Company filings | Live for the US (SEC EDGAR): 20 years of annual reports indexed for search; Europe in progress |
| Point-in-time fundamentals | Live for about 670 US issuers |
| Metadata database | Live, one contract shared by every producer |
| Semantic search | Live on central-bank policy documents and US annual reports |
| MCP server | Public: one-command install from PyPI, listed in the MCP Registry |
| Agents | Being built |
| Market data | Live for US equities (S&P 500, Nasdaq-100), updated every night, with your own source; US-listed ETFs in progress |
| Macroeconomic data | Being built. US and euro-area official sources, every vintage: first full load done; daily updates next |
| Research toolbox | Being built. First version on GitHub, backtest engine included |
| Strategies, backtests, portfolios | Next |
| Reports | Being built. Three formats drafted; connecting them to the data is next |
| Website | Later |

## Repositories

| Repository | Role |
|---|---|
| [central-bank-corpus](https://github.com/MyOpenFund/central-bank-corpus) | Official central-bank publications, per-bank manifests, nightly sync |
| [company-corpus](https://github.com/MyOpenFund/company-corpus) | Company filings from regulators of record, and the facts extracted from them |
| [vault](https://github.com/MyOpenFund/vault) | Central metadata database and the shared documents contract |
| [open-data-store](https://github.com/MyOpenFund/open-data-store) | Point-in-time data store with a look-ahead-free reader |
| [rag-engine](https://github.com/MyOpenFund/rag-engine) | Chunking, embeddings, filtered semantic search, evaluation sets |
| [data-orchestrator](https://github.com/MyOpenFund/data-orchestrator) | Decides which documents get embedded, and records what was |
| [market-data](https://github.com/MyOpenFund/market-data) | Market-data adapters for the source you choose, quality reports, nightly job |
| [macro-data](https://github.com/MyOpenFund/macro-data) | Official macroeconomic series with every vintage and its publication time (being built) |
| [quant-lab](https://github.com/MyOpenFund/quant-lab) | Research toolbox: point-in-time tests of dated text, and backtests that count every variant tried (being built) |
| [myopenfund-mcp](https://github.com/MyOpenFund/myopenfund-mcp) | MCP server over all of the above |
| [myopenfund-agents](https://github.com/MyOpenFund/myopenfund-agents) | Agents that operate the stack and analyses for the user (being built) |

## Built by

**Marc Jeulin** ([GitHub](https://github.com/jeulinmarc) · [LinkedIn](https://www.linkedin.com/in/marc-jeulin/)) works in asset management. MyOpenFund is his personal open-source project.

## Get involved

MyOpenFund is early and built to be extended. Open an issue to suggest an official source, report a data problem or discuss a strategy. Code is MIT; data licences are stated in each repository.
