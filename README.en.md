<div align="center">

![Chuan Check project banner](assets/chuan-check-banner.png)

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/Type-Codex%20Skill-6f42c1.svg" alt="Type: Codex Skill">
  <img src="https://img.shields.io/badge/Method-Evidence--first-159957.svg" alt="Method: Evidence-first">
</p>

# Chuan Check

[简体中文](./README.md) · **English**

**Research integrity checks for manuscripts and published papers.** Ask the agent to compare a figure, calculation or citation with the underlying evidence. Record page numbers, what can be verified and what still needs clarification. A discrepancy alone does not establish misconduct.

[Quick start](#quick-start) · [Checklist](references/investigation-checklist.md) · [Evidence ledger](references/evidence-ledger.md)

</div>

Names, affiliations and collaborations help identify sources and resolve identities. Base findings about a paper on its text, data and verifiable records.

## Quick Start

Ask your agent to install the skill.

```text
Install Chuan Check from https://github.com/Rimagination/chuan-check.
```

Attach a paper you can share or a redacted manuscript. Adapt the table and figure numbers to the paper.

```text
Use Chuan Check to compare sample sizes in Table 1, Figure 2 and the methods.
Cite the page for each count, check whether exclusions or missing values explain
the differences, and list any information still needed.
```

**Expected result** A reader should be able to trace each count to a page and see whether the analyses used different subsets of participants. A difference alone does not establish misconduct.

## Examples

For a published paper, supply a PDF, DOI or journal page. The default is a neutral review of the paper when the purpose is unclear.

```text
Use Chuan Check to review this paper's data, methods, figures and citations.
Include page references and an evidence grade for each finding.
```

For a pre-submission review, provide the manuscript and any available source data or code.

```text
Audit my draft with Chuan Check. Reconcile the data, formulas and code.
List reproducible discrepancies, affected results and revisions I can verify.
```

### What to Check

- Compare populations, places, dates, sample sizes, variable definitions and conclusions across pages.
- Recalculate formulas and check standard errors, p-values, counts, figures and tables against the text.
- Reconcile source data with totals, categories, denominators, units and rounding.
- Distinguish an attribution issue from a calculation error and a possible impact that has yet to be quantified.
- Trace unusual values, captions, coordinates, repeated phrases and citations to candidate sources.
- Link the target paper, candidate sources, official datasets and journal records in one ledger.
- Check DOIs, affiliations, ORCID records, citations and follow-up notices.

## Outputs

Choose a quick review, author revision list, investigation memo, material for an editor or a follow-up review. A full report can cover scope, documented findings, source locations, numerical checks, image and text provenance, authorship and citation leads, publication history, official updates, limitations and requests for more evidence. Author reviews also cover corrections, recalculation scope and checks to repeat after revision.

## Evidence and Limits

Start with the paper and its supplements, corrections or retraction notices, data provider pages and DOI records. Search snippets, social media and AI reports are leads. Record each observation with a page, figure, formula or paragraph, the verification method and calculations, alternative explanations, grade and status.

### Evidence Grades

| Grade | Interpretation |
| --- | --- |
| A | Directly demonstrated by primary material, an official notice or a repeatable calculation. |
| B | Consistent independent evidence with plausible alternative explanations. |
| C | Relationship, pattern or identity lead for further review. |
| D | Rumor, AI speculation or unverifiable identity claim. Exclude from final judgments. |

Possible outcomes include no material issue found, insufficient evidence, clarification required, a case for editorial investigation, or official confirmation of specific issues. An official notice establishes only what it reports. Quantify numerical effects separately.

## Review Workflow

1. Clarify whether the requester is an author or an external reviewer. Begin neutrally if uncertain.
2. Fix the document version, testable question, sources and disclosure status.
3. Inspect the original, supplements, data and code. Reproduce key intermediate calculations where possible.
4. Separate the claim, method provenance, affected outputs and demonstrated numerical impact.
5. Log supporting and contrary evidence, alternative explanations and missing materials together.
6. Recheck significant findings independently. Extend the search to authorship, citations or editorial history when relevant.
7. Grade each finding. For author reviews, specify revisions and validation steps.

### Following Leads

Use name variants, affiliation timelines, email domains and ORCID to distinguish authors. Coauthors, editors, special issues and citation groups can locate related work. Captions, wording and figure patterns can point to sources. Check editorial timelines, author changes and notices against official records. Keep observations, inferences, unverified leads and open questions distinct.

### Templates and References

- [Skill instructions](SKILL.md) cover workflow and scope.
- [Investigation checklist](references/investigation-checklist.md) lists review steps.
- [Evidence ledger](references/evidence-ledger.md) defines record fields.
- [Field protocols](references/field-protocols.md) cover numbers, images, data sources and networks.
- [Report templates](references/report-templates.md) provide output formats.
- [Writing guide](references/writing-guide.md) covers public wording and limits.

## License

Code and skill documentation use the [MIT License](LICENSE). External papers, screenshots and figures are not distributed here. Respect the rights and terms of their original sources.

## About the author

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="Contact card for 川柏同学 with GitHub handle Rimagination and a WeChat QR code. Open the full-size image."></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2Fchuan-check&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2Fchuan-check&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2Fchuan-check&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub star history for Rimagination/chuan-check">
    </picture>
  </a>
</p>

[Open the interactive Star History chart](https://www.star-history.com/?repos=Rimagination%2Fchuan-check&type=date&legend=top-left)
