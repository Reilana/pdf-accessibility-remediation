# PDF accessibility remediation case study

I remediated three pages of the Kansas Pregnancy Risk Assessment Monitoring System (PRAMS) 2022 Surveillance Report, a public health document published by a state agency.

[Read the case study](https://allie.me/projects/pdf-remediation/write-up.html)

## Result

- Adobe Acrobat accessibility check: no problems, with reading order and color contrast left as manual checks.
- PAC (PDF/UA): no failures and no warnings in the checkpoints it tests.
- Screen reader check in NVDA.

## What the work covered

- Heading structure and a data table with row and column scope
- Alternative text for two charts, written from the underlying data
- Tag tree repairs that the automated checkers did not report
- Font embedding and bookmarks

## Files

- [Remediated three-page sample](PRAMS_remediation_sample_3pages.pdf)
- [PAC validation report](PRAMS_PAC_UA_Report.pdf)
- [Case study as a Word document](PRAMS_Remediation_Case_Study.docx)
