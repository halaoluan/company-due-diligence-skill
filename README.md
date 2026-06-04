# Company Due Diligence Skill

A Codex skill for compliant company due diligence using public records, licensed commercial APIs, and authorized enterprise credit-report workflows.

## What It Does

- Investigates company registration, shareholders, executives, related companies, and operating status.
- Summarizes public risk signals such as litigation, enforcement, dishonest judgment debtor records, administrative penalties, abnormal operation, chattel mortgage, equity pledge, tax clues, and public financial stress.
- Separates verified facts, public debt clues, and information that requires authorization.
- Provides a report template for enterprise due-diligence outputs.

## Compliance Boundary

This skill does not bypass login, scrape protected credit databases, or claim access to full credit reports, bank debt, loan balances, guarantees, or non-public liabilities without lawful authorization or licensed API access.

For China enterprise credit reports, use the lawful PBOC Credit Reference Center or authorized banking channels and obtain required company authorization materials.

## Install

Copy the skill folder into your Codex skills directory:

```bash
cp -R company-due-diligence ~/.codex/skills/
```

Then invoke it with:

```text
Use $company-due-diligence to investigate a company with compliant public, commercial API, and authorized credit-report sources.
```

## Repository Layout

```text
company-due-diligence/
  SKILL.md
  agents/openai.yaml
  references/
    credit-compliance.md
    data-sources.md
    report-template.md
```
