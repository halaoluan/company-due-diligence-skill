---
name: company-due-diligence
description: Investigate companies through compliant public records, licensed commercial APIs, and authorized credit-report workflows. Use when Codex needs to query or summarize enterprise information,工商信息,股东高管,司法风险,失信被执行,动产抵押,股权出质,经营风险,财务线索,企业征信报告授权流程,负债线索, or create a company due-diligence/risk report without claiming unauthorized access to full credit or debt data.
---

# Company Due Diligence

## Core Rule

Build a traceable company due-diligence view. Never promise to retrieve "all information", a full enterprise credit report, bank debt, loan balances, guarantees, or non-public liabilities unless the user provides a lawful authorized source or a licensed API that explicitly returns that data.

Use three buckets in every result:

- **Verified from source**: field-level facts with source name, query time, and confidence.
- **Risk signal / public clue**: litigation, enforcement, mortgage, pledge, abnormal operation, tax, administrative penalty, or public finance information that may indicate credit or debt risk but is not a full liability register.
- **Requires authorization**: PBOC Credit Reference Center enterprise credit report, bank credit/loan details, non-public debt schedules, guarantees, account data, and paid commercial credit reports outside the available API permission.

## Workflow

1. **Clarify the target**
   - Prefer the unified social credit code. If absent, use exact company name plus province/city and legal representative when available.
   - Ask for authorization documents only when the user requests credit-report, bank-debt, or non-public liability information.

2. **Select data sources**
   - For API/MCP setup and source options, read `references/data-sources.md`.
   - For credit-report and liability boundaries, read `references/credit-compliance.md`.
   - If the user asks for an output report, read `references/report-template.md`.

3. **Collect data with provenance**
   - Use official registries and licensed commercial APIs first.
   - Preserve source URLs, API names, response timestamps, company identifiers, and query parameters.
   - When sources conflict, keep both values and explain which identifier/source is stronger.

4. **Analyze risk without overclaiming**
   - Convert public records into risk indicators: enforcement cases,失信记录, administrative penalties, equity freeze,股权出质,动产抵押,欠税公告, business abnormality, severe illegal records, litigation concentration, related-party contagion, and public financial stress.
   - Label debt-related public records as "debt clues" unless the source is an authorized credit report or audited debt schedule.

5. **Deliver a bounded answer**
   - Include a source coverage table.
   - Separate facts, risk interpretation, missing data, and authorization steps.
   - State explicitly when complete credit/debt information was not available.

## Source Priority

Prefer these in order when available:

1. Official Chinese public systems: National Enterprise Credit Information Publicity System, court enforcement and judgment systems, tax/customs/market-regulator disclosures.
2. Licensed commercial APIs: Qixinbao, Tianyancha, Qichacha, Aiqicha, Coface, Experian, or equivalent contracted providers.
3. User-provided authorized documents: PBOC enterprise credit report, bank statements, loan schedules, guarantees, audit reports, bond prospectuses, financing contracts.
4. News, websites, procurement/bidding data, and web search as supplementary context only.

## Refusal / Safety Behavior

Refuse or redirect requests to bypass login, scrape protected credit databases, obtain bank debt without authorization, impersonate a company representative, evade commercial API limits, or infer personal credit information about individuals.

Offer a lawful path instead: identify public risk signals, list required authorization materials, draft an information request checklist, or design an API/MCP integration that uses the user's own licensed credentials.

## Output Expectations

For short answers, return:

- target company and identifier used
- source coverage
- key findings
- debt/credit limitations
- next authorization steps

For formal reports, use `references/report-template.md`.
