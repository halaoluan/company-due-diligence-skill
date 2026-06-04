# Data Sources And Integration Notes

Use this reference when choosing enterprise information sources or designing an MCP/API integration.

## Recommended MCP/API Shape

Expose tools with narrow, auditable methods:

- `search_company(name, province?, legal_representative?)`
- `get_basic_profile(credit_code_or_id)`
- `get_shareholders(credit_code_or_id)`
- `get_executives(credit_code_or_id)`
- `get_legal_risks(credit_code_or_id)`
- `get_enforcement_records(credit_code_or_id)`
- `get_public_credit_risks(credit_code_or_id)`
- `get_mortgage_pledge_records(credit_code_or_id)`
- `get_financial_public_records(credit_code_or_id)`
- `get_related_companies(credit_code_or_id, depth=1)`

Every method should return `source`, `query_time`, `company_id`, `raw_reference`, and `fields`.

## China-Focused Sources

### Qixinbao MCP / API

Good fit for a Codex skill because MCP examples already exist publicly. Use it for company search, basic registration, shareholders, executives, operating status, legal risk, and commercial risk summaries when the user has API credentials.

GitHub reference: `https://github.com/enzetan/qixin-apiservice-mcp`

### Tianyancha / Qichacha / Aiqicha

Use licensed APIs where the user has credentials. Typical coverage may include industrial and commercial registration, historical changes, shareholders, executives, branches, investments, equity pledge, chattel mortgage, court announcements, judgments, enforcement,失信, administrative penalties, abnormal operation, tax risk, bidding, patents, trademarks, and public financial hints.

Treat unofficial scraped wrappers as unstable and potentially non-compliant. Do not rely on them for regulated credit decisions.

GitHub reference for Tianyancha API notes: `https://github.com/iamsk/tianyancha`

### Official Public Systems

Use these for authoritative verification where accessible:

- National Enterprise Credit Information Publicity System for registration, filings, abnormal operation, severe illegal records, administrative penalties, equity pledge, chattel mortgage, and annual-report disclosures.
- China court judgment and enforcement disclosure systems for judgments, enforcement, and dishonest judgment debtor records.
- Tax, customs, market supervision, securities exchange, NEEQ, bond, procurement, and bidding disclosures when relevant.

## International Sources

### Coface Business Information API

Use for international business reports, credit opinion, score, and company financial data when the user has Coface access.

GitHub reference: `https://github.com/coface/business-information-api`

### Experian Business APIs

Use for US business credit, public records, liens, judgments, bankruptcy, and commercial credit data when the user has Experian access.

GitHub reference: `https://github.com/thelogicstudio/ExperianBusinessesPHP`

## Normalization

Normalize core fields before analysis:

- legal name
- unified social credit code / registration number
- legal representative
- registered capital and paid-in capital
- establishment date
- registration authority
- company status
- shareholders and beneficial ownership clues
- executives
- branches and investments
- public risk records
- mortgage, pledge, freeze, and enforcement records
- latest source timestamp

## Confidence Rules

Use high confidence when identifier match is exact and the source is official or licensed. Use medium confidence for commercial aggregation without raw public-record links. Use low confidence for name-only matching, web snippets, news, or unresolved source conflicts.
