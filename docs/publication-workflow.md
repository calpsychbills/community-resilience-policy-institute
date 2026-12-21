# Branded policy publishing workflow

## Purpose

Maintain a consistent publication system for policy reviews, model laws, implementation guides, outcomes frameworks and fiscal analyses. Approved HTML is the canonical source. Word and PDF are reviewed derivatives.

## 1. Intake and evidence

Assign a stable document ID and owner. Record the policy question, intended jurisdiction, audience, research sources, permissions and decision date. Link official legislative or local records. Distinguish current law from proposals and document the date checked.

## 2. Choose a series

- Policy review — executive summary, policy question, evidence, options, equity implications, recommendations and references.
- Model law — title, purpose, findings, definitions, operative provisions, administration, funding, reporting, effective date and legal review notes.
- Implementation guide — readiness, responsible departments, staffing, budget, milestones, engagement, risks and monitoring.
- Outcomes framework — theory of change, baseline, measures, data sources, equity analysis, reporting and limitations.
- Fiscal analysis — assumptions, cost categories, funding sources, scenarios and uncertainty.

## 3. Draft structured content

Use an identifier, title, series, jurisdiction, version, status, author, reviewer and dates. Keep citations with claims. Identify evidence strength and distinguish associations from intervention effects. City and county authority varies; seek jurisdiction-specific legal review before proposing operative language.

## 4. Apply the visual system

Use deep navy `#142D42`, dark teal `#07666A`, ivory `#F7F5EF`, eucalyptus `#688675`, gold `#D4A64A` and slate `#526271`. Use readable sans-serif body text and Georgia or a comparable serif for editorial headings. Include the institute mark, publication series, ID, version and status on the cover. Provide descriptive headings, table headers, source notes and page numbers where supported.

### Minimal HTML structure

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Policy review title</title>
  <link rel="stylesheet" href="publication.css">
</head>
<body>
  <header>
    <p>Community Resilience Policy Institute</p>
    <p>Policy Review · Draft · CRPI-PR-MULTI-001</p>
    <h1>Policy review title</h1>
    <p>Version 0.1 | Review date pending</p>
  </header>
  <main>
    <section><h2>Executive summary</h2><p>Summary goes here.</p></section>
    <section><h2>Evidence and limitations</h2><p>Sources go here.</p></section>
    <section><h2>Policy options</h2><p>Options go here.</p></section>
    <section><h2>Implementation and measures</h2><p>Plan goes here.</p></section>
  </main>
  <footer><p>References and disclosures</p></footer>
</body>
</html>
```

### Suggested print stylesheet

```css
:root {
  --navy: #142D42;
  --teal: #07666A;
  --ivory: #F7F5EF;
  --slate: #526271;
}
body { color: var(--navy); font: 11pt/1.5 Arial, sans-serif; }
h1, h2, h3 { font-family: Georgia, serif; }
h2 { color: var(--teal); }
table { border-collapse: collapse; width: 100%; }
th, td { border: 1px solid #d9d9d9; padding: 6pt; text-align: left; }
@page { size: letter; margin: 1in; }
@media print {
  .screen-only { display: none; }
  h2, h3 { break-after: avoid; }
  tr, figure { break-inside: avoid; }
  .new-page { break-before: page; }
}
```

## 5. Review and approve

| Review | Check |
|---|---|
| Scientific | Evidence, citations, uncertainty and limitations |
| Legal | Authority, definitions, operative provisions and conflicts |
| Community | Accessibility, priorities, equity and potential harms |
| Fiscal | Costs, staffing, funding and maintenance assumptions |
| Editorial | Plain language, branding, accessibility and disclosures |

Record reviewers and approval dates. Keep confidential review materials outside the public repository.

## 6. Measure implementation and outcomes

For each measure, specify the definition, numerator and denominator where applicable, baseline, target, data source, reporting frequency, owner and limitations.

| Example measure | Definition | Frequency | Owner |
|---|---|---|---|
| Referral completion | Completed referrals / accepted referrals | Monthly | Care coordination |
| Timely follow-up | Eligible participants followed up on time / eligible participants | Monthly | Program team |
| Access equity | Access measures by relevant population groups | Quarterly | Evaluation lead |
| Program cost | Expenditure / participants served | Quarterly | Finance |

Set targets after baseline review. Protect personal data and suppress small cells where appropriate. Outcome changes alone do not establish causality.

## 7. Export and verify

1. Publish approved HTML with working source links.
2. Print to PDF using the print stylesheet. Inspect page breaks, tables, text selection and accessibility.
3. Convert HTML to DOCX with a reviewed Word reference template, for example using Pandoc.
4. Inspect Word headers, fonts, lists, links and tables. CSS support differs across converters.
5. Archive approved source and exports under the same ID and version.
6. Update the website index and record corrections in the revision history.

Example local conversion after preparing a reference template

```sh
pandoc publication.html --reference-doc=reference.docx -o publication.docx
```

## 8. Release record

Record publication date, source revision, approval, export checks and any superseded version. Retain earlier approved versions in the archive with a clear status label.
