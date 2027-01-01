[🇺🇸 English](README.md) · [🇧🇷 Português](README.pt-BR.md)

# Guilherme Rodrigues

**Financial markets × mathematics × software engineering.** I build reliable, scalable open-source tooling for the problems financial institutions actually have, with a front-to-back view, from trading desks to fund administration.

Built for bank treasuries, brokers, fund administrators and asset managers: pricing, risk, compliance, controllership and regulatory reporting.

<sub>CFA Level I · ANBIMA CGA · São Paulo, BR</sub>

## Where this is going

1. **Foundation** (now): open-source libraries for public data, regulatory file formats, and the math behind pricing, risk and taxes. Everything below.
2. **APIs and data pipelines**: `hub-*` services over those libraries for market data, pricing, positions, statistics, risk, rulebooks and fund documents.
3. **Products**: front-to-back tooling for financial institutions, from pre-trade to accounting. For example:
   - **Limit monitoring, pre- and post-trade:** alerts for regulatory mandate breaches and for liquidity, market, capital, liability-concentration and credit limits.
   - **Tax computation:** taxes due, ready to be paid.
   - **Fees and rebates:** management and performance fees, and rebates owed to partner fund distributors.
   - **Performance attribution:** passive and active, with each result traced to the decision-maker accountable for it.

## How it's organized

<sub>Every repository belongs to one family, and the prefix of its name says which. Each family has one job.</sub>

| Family | What it does |
|---|---|
| **Open data** | `opendata-*`: unofficial SDKs for data that regulators, exchanges and statistics agencies publish. Typed, cached, with provenance. |
| **Layouts** | `layouts-*`: the file formats institutions exchange. Read, build, validate and write the file, with no network or database calls: fetching and sending it belong to `integrations-*`. |
| **Pure** | `pure*`: math, pricing, risk, taxes and performance attribution. Computation only, no I/O. A computed number belongs here even when the rule behind it changes over time. |
| **Rulebooks** | `rulebooks-*`: regulations as data, as in force on a given date. One row per provision (act, article, paragraph), with its verbatim text, source and the original document's hash for audit, for fund compliance. They return the rule, never a computed result: applying the rule is `pure*`. |
| **Integrations** | `integrations-*`: clients for the platforms operations teams already use. |
| **Hubs** | `hub-*`: services that own the data for one theme and expose it through an API. Open-source code; data and configuration stay out of the repo. |
| **Engineering tooling** | Scaffolding, dev environment and release checks behind every repo here. |

## Shipped

<sub>Public and published today.</sub>

| Repository | What it does |
|---|---|
| **Open data** | |
| [opendata-cvm](https://github.com/guilhermegor/opendata-cvm) | CVM issuer and fund data, FIDC monthly reports included |
| [opendata-b3](https://github.com/guilhermegor/opendata-b3) | B3 public files |
| [opendata-bcb](https://github.com/guilhermegor/opendata-bcb) | Banco Central do Brasil data (SGS, Olinda/PTAX, Focus, quotation bulletins, bank registry), with cache and provenance |
| [opendata-calendars](https://github.com/guilhermegor/opendata-calendars) | Holiday calendars fetched from their publishers (B3, ANBIMA, FEBRABAN, NASDAQ, US federal), with cache and provenance |
| [opendata-rfb](https://github.com/guilhermegor/opendata-rfb) | Receita Federal public data |
| [opendata-debenturescombr](https://github.com/guilhermegor/opendata-debenturescombr) | Debenture register (SND) from debentures.com.br, public or private, with typed columns and provenance |
| **Layouts** | |
| [layouts-anbima](https://github.com/guilhermegor/layouts-anbima) | Read ANBIMA position files (XML 4.01 and 5.0) into a single positions model, with no I/O |
| [layouts-cvm](https://github.com/guilhermegor/layouts-cvm) | Build and validate the fund files sent to the CVM |
| **Pure** | |
| [purecalendars](https://github.com/guilhermegor/purecalendars) | Business-day calendars for Brazil and the US, computed offline. Fetching holidays from the web lives in `opendata-calendars` |
| [purepii-br](https://github.com/guilhermegor/purepii-br) | Validate, mask and unmask Brazilian document numbers (CPF, CNPJ, RG, CNH and more). |
| [pure-schema-regimes](https://github.com/guilhermegor/pure-schema-regimes) | Schema adapters for series whose columns change mid-series |
| [puremaths](https://github.com/guilhermegor/puremaths) | Numerical mathematics in readable Python on NumPy arrays, without SciPy. Available: special functions, numerical derivatives and descriptive statistics. Coming: linear algebra, interpolation and root finding, probability, regression and statistical inference (hypothesis tests) |
| [purecore-b3](https://github.com/guilhermegor/purecore-b3) | CORE, B3's margin method, calculated locally: futures, options, stocks and securities lending (CORE0), trades not allocated yet (CORE1) and the customers that lose most (CORE2). Independent, not official, and compared with B3 only in part |
| **Integrations** | |
| [integrations-b3](https://github.com/guilhermegor/integrations-b3) | B3's margin simulator (CORE), the fund capital risk (RCF) simulator API, the LINE 5.0 pre-trade risk API, and iMercado: download of the fund capital risk report (RCF) and readers for it and for the IMBARQ014 (margin and collateral) |
| **Engineering tooling** | |
| [blueprintx](https://github.com/guilhermegor/blueprintx) | Project scaffolding behind every repo here |
| [timeglass](https://github.com/guilhermegor/timeglass) | AI subscription usage and billing across vendors |
| [dotfiles-linux-dev](https://github.com/guilhermegor/dotfiles-linux-dev) | Reproducible dev machine |

## Roadmap

<sub>Planned, not public yet. Same families as above.</sub>

### Open data

- **Brazilian regulators & market bodies:** opendata-funddocs-cvm · opendata-treasury-br · opendata-anbima-public · opendata-anbima-data
- **Prices, rates, ratings & commodities:** opendata-global-rates · opendata-world-government-bonds · opendata-trading-economics · opendata-spglobal · opendata-yahii · opendata-mais-retorno · opendata-cepea · opendata-coincap · opendata-coinmarket
- **Macro & fiscal:** opendata-ibge · opendata-fred-us · opendata-fiscal-data-treasury-us
- **US regulators:** opendata-finra-us
- **Other:** opendata-who-int

### Layouts

- **Filed with regulators and tax authorities:** layouts-bcb · layouts-nfse
- **Market standards between institutions:** layouts-febraban

### Pure

- **Mathematics & data:** puredsa · puretidy
- **Pricing & risk:** purepricing · purepricing-br · purerisk
- **Performance attribution:** pureattribution
- **Structured credit (FIDCs):** purefidc-br
- **Fees & taxes:** purefees · puretaxes-br

### Rulebooks

- **Funds:** rulebooks-funds-br · rulebooks-funds-us

### Integrations

- **Tax authorities:** integrations-nfse
- **Regulators:** integrations-cvm
- **Workflow tools:** integrations-pipefy · integrations-typeform

### Hubs

- **Collected inputs (stored as received: market data, positions, fund regulations and prospectuses):** hub-marketdata · hub-positions · hub-funddocs
- **Computed (prices and greeks, market parameters, risk measures):** hub-pricing · hub-statistics · hub-risk
- **Rules (every `rulebooks-*` package, versioned and queryable):** hub-rulebooks

### Engineering tooling

- **Release checks:** determinism · publishprobe

## Stack

- **Languages:** Python · TypeScript · JavaScript · SQL · HTML · CSS · VBA
- **Runtimes:** Node.js
- **Frameworks:** FastAPI · NestJS · React

## Connect

[LinkedIn](https://www.linkedin.com/in/guilhermegor/)
