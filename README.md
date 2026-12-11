# Smart Learning Assistant — K–11 (version 1.2)

A single-page planning tool for Quebec teachers. A teacher records **non-identifying** information about a student who needs modified or adapted work in mathematics, English or French. The tool shows Ministry Progression of Learning topics by grade, the matching supports, and suggests working levels from screener results.

**Teacher use only. No student names or identifying details are collected, and nothing is saved or sent anywhere.** Everything runs in the browser tab and clears when the page is closed or reset.

Version 1.0 is tagged `v1.0` in this repository's history. Versions 1.1 and 1.2 are working versions and have not been frozen.

## What changed in 1.2

- **Section 1 (Learner Profile & QEP Context)** now holds only the K–11 grade / QEP cycle, the CASP toggle (and CASP choice) and the context notes.
- **New Section 4, Subject Area** (after the Working Levels Summary): QEP subject area (or CASP domain), "Show content for", the Mathematics option, Target Topic and the Progression of Learning items with Taught / Reinvest tags.
- **Tick boxes on every Progression of Learning item.** Ticked items stay selected when you change topic, level or subject, and appear in a "Selected items" list (grouped by subject, level and topic) that can be unticked item by item or cleared. This list is what the output on the right will use.
- **Secondary mathematics is now the English edition**, with the CST / TS / S option rows separated. In Secondary IV and V the "Mathematics option" filters the topics and items; with no option chosen, all options are shown.
- **Box 2:** the dropdown lists DIBELS Kindergarten and Grades 1–6, then CORE Phonics once at the end. Ticks from DIBELS and CORE are both kept and are **pooled** into one working level. A note above the dropdown says so.
- **Box 3:** same layout, with Acadience Kindergarten and Grades 1–6, then CORE Phonics once at the end.
- If only CORE Phonics has been used, the working level starts from the assigned grade in Section 1.

## What changed in 1.1

- **CASP toggle:** NO on the left, YES on the right, NO by default, green when YES. When YES, the subject list is replaced by the Ministry CASP-I or CASP-II domains (competencies, life areas, and for CASP-II the complementary areas).
- **Subjects:** Mathematics, English Language Arts and French are active (Science and Technology and Geography / History stay greyed out). Target topics and items come from the Ministry Progression of Learning PDFs, with a Taught or Reinvest tag for the chosen level. A "Show content for" selector lets you view a lower level.
- **Identified Needs:** alphabetical, top to bottom then left to right.
- **Working Levels (Section 3):** Box 1 EMA (Grades 5 and 6 greyed out), Box 2 DIBELS and CORE Phonics (English literacy), Box 3 Français CORE Phonics / Acadience (French literacy), Box 4 WRAT, and a summary card with an override per subject.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app (HTML, CSS, JavaScript and data in one file). |
| `README.md` | This file. |
| `TODO.md` | The running list of items to return to. |

## Publish on GitHub Pages

1. Create a repository and upload these three files to the top level.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save.
4. After a minute the site is live at `https://<your-account>.github.io/<repository-name>/`.

You can also open `index.html` directly in a browser. A GitHub Pages site is public by default. The page contains no student data, but decide whether a public address is acceptable for your board.

## Where to edit the data

All content lives in the `<script>` block of `index.html`:

- `POL`: Progression of Learning, extracted from the Ministry PDFs. Each topic has items `[depth, text, taughtMask, reinvestMask, priority, optionMasks?]`; for Secondary IV–V math the optional sixth value holds `[CSTtaught, CSTreinvest, TStaught, TSreinvest, Staught, Sreinvest]`; bit L of a mask is set for level L (0 = Kindergarten, 1–6 = Grades, 7–11 = Secondary I–V).
- `CASP1`, `CASP2`: CASP domain names and sub-components.
- `NEEDS`, `CENTRES`: identified needs (in display order), their Centre of Excellence, and the links shown.
- `BOXES`: the screener boxes 1 to 3. Per box: the main screener by grade (`opts`) and the single CORE option (`core`), the subtests per grade (`EMA_BY_GRADE`, `DIB`, `CORE_IDS`, `ACA`), subtest names and skill families (`ST`, `ST_ENG`, `ST_FR`), and teaching tips.
- `computeBox()`: the working-level rule. `wratLevels()`: the WRAT rule. `renderSummary()`: the summary card.

## Status of the content

- **Provisional:** the working-level rules are placeholders. The grade ranges and subtest lists for DIBELS, CORE Phonics and Acadience Reading Français are best guesses. Teaching tips for DIBELS, CORE and Acadience are written for this tool, not board-approved.
- The secondary mathematics Progression of Learning is now the **English edition**. Option rows were read from the colour bands in the PDF; spot-check Secondary IV and V items per option (Financial Mathematics and Graphs were set as CST only, Matrices as TS only).
- The Grades 1 to 6 French file supplied is *Français, langue d'enseignement*; the secondary one is *Français, langue seconde, programme de base*.
- Kindergarten has no Progression of Learning (math topics follow the EMA kindergarten tasks).
- See `TODO.md` for the full list.

## Sources and attribution

- Quebec Ministry of Education, Progressions of Learning (Mathematics, English Language Arts, French), elementary and secondary. Item text is reproduced in the tool for planning use; check the Ministry's terms before wider release.
- Carleton University, Early Math Assessment@School Interpretation Guide (Douglas and LeFevre). The assessment is licensed to school boards. Confirm the board's licence covers this use before wider release.
- Ministry CASP-I and CASP-II education programs.
- Centres of Excellence of the Inclusive Education Services network, and ALDI (LEARN).

No licence file is included. Add one that suits your board before sharing the repository.
