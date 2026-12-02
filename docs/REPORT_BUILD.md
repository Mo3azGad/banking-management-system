# Final technical report — approved report synchronized 2 December 2026

The deliverable is [final-report.docx](final-report.docx). The [PDF preview](final-report-preview.pdf)
is its reviewed rendering, not a replacement for the PDF's required DOC/DOCX submission format.
The final technical report is organized by the five required topics rather than the daily history.
The canonical Word file is the student's supplied
Banking_Management_System_Final_Report_MOAZ_GAD_210303842_VERIFIED.docx, copied unchanged to
docs/final-report.docx on 2 December. It includes MOAZ GAD, ID 210303842, the personalized cover,
PUBLIC repository link and corrected sixteen-date statement for the 8–23 November history.
Its SHA-256 is 20c29fba18464949fe90fe650f791005ee34c8b8a5aaf7e6f78e487528dc9e36.
The earlier interim draft is preserved byte-for-byte in history/milestone-report-through-nov20.docx.

## Content and evidence

| Required section | Final report contents | Rendered pages |
|---|---|---|
| Design overview | Product rules versus PDF obligations; class responsibilities; three complementary UML views across sections 1/3; important operation workflows and bounded guarantees | 2–6; hierarchy on 9 |
| Patterns | Template Method and Strategy: actual participants, problem, fit, executable evidence and restrained claims | 7 |
| Exceptions | Abstract unchecked base, eleven concrete subtypes, throwing-test suites, clear-message/guard/cause contracts and hierarchy | 8–9 |
| All five SOLID | Class-level explanations and real substitution/injection evidence, with extension limits | 10 |
| Testing | Fourteen suites/counts, current coverage, representative named successes/failures, coverage gaps/limitations, testability changes and reproduction | 11–13 |

Cover page 1 identifies scope, actual verification and outstanding delivery obligations. The source
PDF, current Java implementation, UML_GUIDE.md, TEST_MATRIX.md, API_EXCEPTION_AUDIT.md,
DESIGN_REVIEW.md and generated Surefire/JaCoCo XML were used to check claims. No new feature,
future test result, push or defense completion is asserted by preparing the report.

## Preserve the approved Word file; render its preview

Do not run tools/build_report.py against the approved final report. It is the legacy technical
draft generator: it writes docs/final-report.docx and does not reproduce the student's polished
cover, identity or all final wording. It remains available for historical/template study; use
a separate scratch copy if experimenting. The earlier report editions remain in Git history.

To refresh the PDF preview, render the approved DOCX without editing it. LibreOffice (`soffice`)
is needed for this optional documentation operation; it is not a Java/Maven dependency.

First run the full build from the repository root:

```sh
mvn clean verify
```

The final Word report's November verification is a dated record, not a claim about a later run.
Fresh test results are checked separately during the 2 December documentation update. Render:

```sh
soffice -env:UserInstallation=file:///tmp/banking-report-lo --headless --convert-to pdf --outdir /tmp docs/final-report.docx
cp /tmp/final-report.pdf docs/final-report-preview.pdf
```

Check the actual rendered pages, figure presence and layout. Rendering does not certify code,
test results or a later review. If source or report content changes, inspect the affected claims
and use a fresh clean verify; old target/ output is not fresh evidence. Preserve the approved
DOCX bytes when only its preview is being refreshed.

## Checks performed for this edition

- Clean Maven verification: 659 JUnit invocations; no failures/errors/skips. JaCoCo 239/239 lines,
  1054/1054 instructions, 70/71 branches, 70/70 methods and 23/23 executable classes. The pure
  interface contributes no executable class body. The enum fallback remains the sole missed branch.
- DOCX ZIP integrity and WordprocessingML: exactly five level-one required headings, three inline
  figures with captions, all eleven concrete exception names, all fourteen suite names/counts,
  current metrics and required limitation/testability explanations. Figure bytes match fresh
  Graphviz renders of the tracked sources; no changed UML model is introduced.
- Named test references in the report and the complete API/exception audit are checked against
  actual source and passing Surefire testcase names, including parameterized invocations.
- LibreOfficeDev 26.8.0.0.alpha0 converts the actual DOCX to the committed preview. All thirteen
  rendered pages are visually reviewed via page images/contact sheets; each UML figure is also
  inspected at full-page size. The test-count header correction from 21 November is retained. Text/table
  layout and image bounds are checked; captions remain with their figures, with no blank/overflow page.
- The original interim DOCX and prior dated verifications are preserved byte-for-byte. Java source,
  JUnit source and the three UML sources/exports are unchanged. Tools/credentials remain untracked.

The renderer reports a nonfatal font-cache warning under the restricted environment; it exits
successfully and its actual output was inspected. Layout may reflow in another Word processor/font
environment; reopen the DOCX before submission. The PDF preview records the inspected layout.
These artifact checks are separate from the 659 JUnit invocations and do not inflate that count.

Defense material and the independent technical review are complete; student rehearsal, exercise,
compulsory attendance and UZEM upload remain personal actions. The preserved reviewed history already
spans more than fourteen days on multiple real dates; see FINAL_REVIEW.md. The technical roadmap ends
on 23 November. No report or saved automation proves future execution or professor acceptance.
