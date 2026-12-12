# microcap-universe

**A research database for every US-listed company under $500M: who will need capital soon, what they've promised, and whether they deliver. Every figure links to the filing it came from.**

![Pilot list](docs/pilot-list.png)

> This repo is a showcase: architecture, screenshots and design notes. The source is private.
> Every company, ticker and number in the screenshots is synthetic. The project is in active build: the
> screenshots show the layers that exist today, and "Not built yet" marks the ones that don't.

## The problem

There are a few thousand US-listed companies under $500M. Most will raise money in the next two years, and a
handful will lead their field. Telling them apart means reading 10-Qs for cash and burn, footnotes for every warrant
and option, 8-Ks for each financing, press releases for what management promised and when, and then checking later
whether it happened. Nobody does that across the whole universe, so screening ends up running on market cap and gut feel.

## What it does

- **Universe.** Every Nasdaq, NYSE and NYSE American operating company under $500M, rebuilt daily from exchange
  symbol files and SEC data, with entry and exit dates.
- **Capital need.** Cash runway and dilution as three cases (base, downside, upside), never a single point estimate.
  The cap table is a ledger of every warrant, option, convertible and preferred series, reconciled against the
  share count the company reports, plus shelf capacity, ATM programs and the full financing history.
- **Milestones.** Forward claims pulled from press releases ("topline data in H1 2027"), tracked until they're met,
  slip or are dropped, with an event study of how the stock reacted to past milestones.
- **Transcripts, IP and landscape.** Earnings-call statements diffed quarter over quarter; patents matched to the
  company with a confidence level; programs mapped to arenas with primers and horizon scans of emerging competitors.
- **A judge (in build).** A separate stage that scores each company from stored facts only, with a citation for
  every claim, and turns the universe into a ranked list.

## How it works

```mermaid
flowchart TD
    subgraph I[Ingest · Python, daily]
      direction LR
      U[Universe<br/>symbol files · SEC tickers] ~~~ E[EDGAR filings<br/>split by section] ~~~ X[XBRL facts] ~~~ P[Prices · market cap]
      C[ClinicalTrials.gov] ~~~ T[Transcripts] ~~~ PT[USPTO bulk data] ~~~ L[Grants · Form D · literature]
    end

    I --> DB[(Postgres<br/>every row carries its source,<br/>section, snippet and offsets)]
    DB --> W[Extraction workers<br/>LLM reads one section,<br/>code verifies every quote]
    W --> DB
    DB --> M[Math in code<br/>runway · dilution · reconciliation · event study]
    M --> DB
    DB --> J[Judge · in build<br/>reads stored facts only]
    DB --> S[Static site<br/>built from the database, served at the edge]
```

**Provenance is a column, not a footnote.** Every stored figure carries the accession number, section, verbatim
snippet and character offsets it came from, plus who extracted it and how confident it is. A value whose snippet
can't be found in the stored section is shown as "unverified" with a link, never as a number.

**The model reads; code decides.** LLM calls go through one wrapper that validates JSON against a schema and checks
each cited snippet against the stored text. All arithmetic (runway, dilution, discounts, reconciliation, abnormal
returns) runs in code. The judge is a separate stage that sees only stored, verified facts.

**Measured, not assumed.** An evaluation harness scores extraction against a hand-built gold set: citation validity,
field accuracy on reconciled rows and recall, each with a gate a phase has to pass before it ships.

**One tool for the web.** Only a single research worker can search and fetch web pages, and it has no database or
file access. Code stores each page with its URL, date and hash before any writer can cite it.

**Cheap to run.** The site is a static export: one build reads the database and writes plain pages, so nothing runs
on a request. A daily job on a self-hosted runner refreshes the data and redeploys.

## Screenshots

| | |
|---|---|
| ![Company overview](docs/company-overview.png) | ![Cap table](docs/cap-table.png) |
| Company overview: the verdict questions, answered by the layers built so far | Capital need: runway and dilution as three cases, each cited and computed in code |
| ![Financing history](docs/financing-history.png) | ![Milestones](docs/milestones.png) |
| Financing history: every deal since 2024, each figure linked to its filing section | Milestones: what management claimed, the window it gave, and whether it slipped |

## Stack

| Layer | Tools |
|---|---|
| Ingest and workers | Python 3.12, uv, ruff, pydantic |
| Data | Postgres (Supabase), Prisma owns the schema and migrations |
| LLM | Claude via headless Claude Code, one validating wrapper, usage logged per call |
| Sources | SEC EDGAR and XBRL, exchange symbol files, ClinicalTrials.gov, USPTO, NIH RePORTER, SBIR, earnings-call transcripts |
| Site | Next.js 16 static export, TypeScript, served as static assets at the edge behind SSO |
| Ops | GitHub Actions, a self-hosted Mac runner on a launchd timer |
| Tests | pytest (parsers tested against stored real filings), vitest, an evaluation harness with gates |

## What I learned

- **Ranges beat precision you don't have.** Showing runway and dilution as base, downside and upside forced every
  assumption into config, where it can be argued with, instead of into a single number nobody can check.
- **Reconcile everything.** Rolling each instrument forward and tying it to the reported share count catches extraction
  errors no prompt tweak would find. The rows that don't tie are flagged, not smoothed over.
- **A static site is a feature.** Moving from a server that queried the database per request to a build-time export
  removed a whole class of auth, cost and latency problems in one step.
