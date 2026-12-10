# CarCare Pty Ltd: Information Security Risk Register

A company-level information security risk register for a **fictional** car servicing business, built as a GRC portfolio project. It shows how risks are identified, scored, treated and tracked, and how each one maps to recognised controls.

> CarCare Pty Ltd is invented for practice. The scales, dollar figures, existing controls and scores are my own assumptions, and this is not a real assessment or professional advice.

## What's in the workbook

`CarCare_Risk_Register_v2.xlsx`

| Tab | Purpose |
|---|---|
| Read Me | Purpose, method, how to use, limitations |
| Risk Register | 18 risks with owners, controls, treatment actions, control mappings, due dates and status |
| Summary | Counts by rating, category and status, top 5 residual risks, and a chart |
| Heat Maps | Inherent, residual and target heat maps, placed automatically from the register |
| Scales | Likelihood and impact criteria, rating bands, control effectiveness |
| Lists | Dropdown values |

## Method

- **Score = likelihood x impact** (1 to 5 each). Ratings: Low 1 to 4, Moderate 5 to 9, High 10 to 16, Extreme 17 to 25.
- Three views per risk: **inherent** (before controls), **residual** (after current controls) and **target** (after planned treatment).
- Every risk has an owner, a treatment decision, actions, a due date and a status.
- Risks are mapped to **ISO/IEC 27001:2022 Annex A**, the **ACSC Essential Eight** and **NIST CSF 2.0**.
- Scores, ratings, heat maps and the summary are formulas, so they update when inputs change. A score check flags residual above inherent or target above residual.

## Examples of risks covered

Unauthorised access to customer data, phishing, weak passwords and no MFA, ex-employee access, excessive auditor access, no backups, ransomware, unpatched systems, legacy software, supplier failure, lost devices, no incident response plan, Privacy Act non-compliance, payment card compromise, insider misuse, business email compromise, physical access and shadow IT.

## What I learned

- How the same risk looks before controls, with current controls and after treatment, and why the gaps between them help set priorities.
- Why each risk needs an owner and a dated action to be useful to management.
- How to connect risks to ISO 27001 Annex A controls, the Essential Eight and NIST CSF.

## Related project

[Multi-agent user access review](../grokbot-access-review) (link this to your repo): a quarterly access review process that supports the access-control risks in this register.

## Skills demonstrated

Risk assessment, risk treatment planning, control mapping (ISO 27001, Essential Eight, NIST CSF), Excel formulas, data validation, conditional formatting, dashboards.
