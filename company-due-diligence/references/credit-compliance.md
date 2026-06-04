# Credit And Liability Compliance

Use this reference whenever the user asks for enterprise credit reports,征信,负债,授信,贷款余额,担保,逾期, or full debt information.

## Hard Boundary

Do not represent public records as a complete credit report or complete debt schedule. Public records can show risk clues such as enforcement, litigation, chattel mortgage, equity pledge, bond defaults, tax arrears, and guarantees disclosed in filings, but they usually do not show all bank loans, undisclosed guarantees, private debt, off-balance-sheet obligations, or current credit balances.

## China Enterprise Credit Report

For China, the PBOC Credit Reference Center enterprise credit report normally requires lawful authorization and approved channels. The user may need to obtain it through authorized bank online banking/app flows, smart teller machines, or in-person channels using legal representative or authorized agent materials.

Official reference: `https://www.pbccrc.org.cn/zxfw/qy/cx/20250319/5a3f8250b140456893c98b4605da04b1.html`

## Chinese Credit Business Compliance

Enterprise credit reporting activities may require enterprise credit reporting institution filing and compliant handling of credit information, information-subject rights, and commercial secrets. Do not design a workflow that bypasses filing, authorization, or contractual API permissions.

Official regulation reference: `http://www.pbc.gov.cn/tiaofasi/144941/144957/4353293/index.html`

## Authorization Checklist

Ask for or list these when the user needs non-public credit/debt information:

- target company legal name and unified social credit code
- purpose of inquiry
- legal representative identity materials or company authorization letter
- authorized agent identity materials when applicable
- permitted query channel or bank/API provider
- consent scope, validity period, and retention requirements
- expected report date and whether historical reports are needed

## Liability Information Taxonomy

Classify liability-related items as:

- **Authorized credit/debt data**: PBOC enterprise credit report, bank credit reports, user-provided loan schedule, guarantee schedule, audit report notes, bond filings.
- **Public debt clues**: enforcement amount, judgment obligations, chattel mortgage, equity pledge, tax arrears, bond default公告, commercial paper overdue disclosure, financing lease registration if public/authorized.
- **Risk indicators**: frequent litigation, asset freeze, abnormal operation, penalties, related-party enforcement, deteriorating public financials.
- **Unavailable without authorization**: bank loan balances, current credit lines, undisclosed guarantees, private borrowing, account flows, overdue loans not publicly disclosed.

## Response Language

Use precise wording:

- Say "未取得授权征信报告，以下为公开/商业数据库风险线索".
- Say "公开记录显示可能存在债务压力线索".
- Do not say "该企业全部负债为..." unless the source is an authorized full debt schedule and the scope is clear.
- Do not say "征信正常/异常" without the actual authorized credit report.
