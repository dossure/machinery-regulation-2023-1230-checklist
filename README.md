# Machinery Regulation (EU) 2023/1230 — Annex IV Technical File Checklist

Structured, machine-readable checklists and correspondence tables for the technical documentation required under **Regulation (EU) 2023/1230 on machinery** (applicable from **20 January 2027**, repealing **Directive 2006/42/EC**).

Maintained by [Dossure](https://dossure.com) — browser-based technical file pre-check tools and evidence-backed AI reviews.

> **Disclaimer:** This repository is a structured reference derived from official EU Official Journal texts. It is not legal advice and does not replace a conformity assessment or notified body review.

---

## What is in this repository

| File | Description |
|---|---|
| [`annex-iv-part-a.json`](./annex-iv-part-a.json) | All 15 elements (`(a)`–`(o)`) of Annex IV, Part A (machinery and related products), mapped to Directive 2006/42/EC Annex VII, Part A. |
| [`annex-iv-part-b.json`](./annex-iv-part-b.json) | All 13 elements (`(a)`–`(m)`) of Annex IV, Part B (partly completed machinery), mapped to Directive 2006/42/EC Annex VII, Part B. |
| [`annex-xii-correlation.json`](./annex-xii-correlation.json) | Correlation table (Annex XII) mapping Directive 2006/42/EC annexes and key articles to Regulation (EU) 2023/1230. |
| [`templates/`](./templates) | Risk assessment template for machinery to EN ISO 12100 as an Excel file, in English, German, Dutch and Turkish. |

---

## Risk assessment template (Excel)

One workbook per language, no macros:

- [English](./templates/dossure-risk-assessment-template-en.xlsx)
- [Deutsch](./templates/dossure-risikobeurteilung-vorlage-de.xlsx)
- [Nederlands](./templates/dossure-risicobeoordeling-sjabloon-nl.xlsx)
- [Türkçe](./templates/dossure-risk-degerlendirmesi-sablonu-tr.xlsx)

The first sheet records the limits of the machine. The second sheet has one row per hazard: life phase, task, hazardous situation, initial risk, protective measure and its step, the Annex III requirement, verification and residual risk. The columns cover what Annex IV, Part A, point (b) asks for. The example rows describe a fictional pallet wrapper; replace or delete them.

The method is explained in the [guide to risk assessment under EN ISO 12100](https://dossure.com/en/guides/risk-assessment-iso-12100).

---

## Annex IV, Part A — Complete Machinery (Summary)

Required before placing machinery or related products on the EU market from 20 January 2027 (Article 10(2)). Retained for at least 10 years after placing on the market or putting into service (Article 10(3)).

- **(a)** Complete description of the machinery or related product and its intended use
- **(b)** Risk assessment documentation demonstrating the procedure carried out:
  - **(i)** list of applicable essential health and safety requirements (Annex III)
  - **(ii)** protective measures implemented for each and, where appropriate, residual risks
- **(c)** Design and manufacturing drawings and schemes of the machinery, components, sub-assemblies and circuits
- **(d)** Descriptions and explanations necessary to understand `(c)` and the operation of the machinery
- **(e)** References of harmonised standards (Article 20(1)) or common specifications (Article 20(3)) applied, and parts applied if partial
- **(f)** Other technical specifications applied for each requirement where `(e)` was not applied or only partially applied
- **(g)** Reports and/or results of design calculations, tests, inspections and examinations
- **(h)** Description of the means used during production to ensure conformity with design specifications
- **(i)** Copy of the instructions for use and the information set out in Annex III, section 1.7.4
- **(j)** Where appropriate, EU declaration of incorporation and assembly instructions for incorporated partly completed machinery
- **(k)** Where appropriate, copies of EU declarations of conformity of incorporated machinery or products covered by other Union harmonisation legislation
- **(l)** For series manufacture, internal measures to ensure conformity with the Regulation
- **(m)** Source code or programming logic of safety-related software — made available on a reasoned request from a competent national authority where necessary to check Annex III compliance
- **(n)** For sensor-fed, remotely driven or autonomous machinery (where safety-related operations are controlled by sensor data): description of characteristics, capabilities, limitations, data, development, testing and validation processes
- **(o)** Results of research and tests on components, fittings or the machinery to determine whether it can be assembled and put into service safely

---

## Free Interactive Browser Tools & Templates

All browser tools run locally with no file upload and no account required:

- [Technical File Quick Check](https://dossure.com/en/tools/quick-check) — scan a local folder against Annex IV / Annex VII in the browser
- [Conformity Assessment Procedure Finder](https://dossure.com/en/tools/conformity-assessment-procedure) — check Annex I Parts A & B and applicable modules (A, B+C, G, H)
- [EU Declaration of Conformity & Incorporation Generator](https://dossure.com/en/tools/eu-declaration-of-conformity-template) — Annex V Part A & B, Word/PDF output in 8 languages
- [Required Performance Level (PLr) Calculator](https://dossure.com/en/tools/required-performance-level) — EN ISO 13849-1 risk graph
- [Substantial Modification Check](https://dossure.com/en/tools/substantial-modification) — Article 3(16) and Article 18 screening
- [Annex IV Checklist (Excel & PDF)](https://dossure.com/en/guides/technical-file-annex-iv-checklist) & [EN ISO 12100 Risk Assessment Template (Excel)](https://dossure.com/en/guides/risk-assessment-iso-12100)

---

## Official Legal Sources

- [Regulation (EU) 2023/1230 on machinery (OJ L 165, 29.6.2023)](https://eur-lex.europa.eu/eli/reg/2023/1230/oj)
- [Corrigendum to Regulation (EU) 2023/1230 (OJ L 169, 4.7.2023)](https://eur-lex.europa.eu/eli/reg/2023/1230/corrigendum/2023-07-04/oj)
- [Directive 2006/42/EC on machinery (OJ L 157, 9.6.2006)](https://eur-lex.europa.eu/eli/dir/2006/42/oj)
- [Commission Implementing Decision (EU) 2026/2015 (repealing 2023/1586 from 20.1.2027)](https://eur-lex.europa.eu/eli/dec_impl/2026/2015/oj)

## License

Data, checklist and template files are released under [CC0 1.0 Universal](./LICENSE).
