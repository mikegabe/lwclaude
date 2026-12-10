# Smart Learning Assistant — K–11 (version 1, first rework)

A single-page planning tool for Quebec teachers. A teacher records **non-identifying** information about a student who needs modified or adapted math work, and the tool shows the matching supports and suggests a math working level.

**Teacher use only. No student names or identifying details are collected, and nothing is saved or sent anywhere.** Everything runs in the browser tab and clears when the page is closed or reset.

## What is in this version

1. **Learner Profile and QEP Context:** grade or cycle (Kindergarten to Secondary V), CASP program toggle (CASP 1 / CASP 2), subject area (Mathematics only for now), mathematics option for Secondary IV and V (CST, TS, Science), target topic, and a free-text notes box.
2. **Identified Needs:** 16 checkboxes. Each selection shows the matching Centre of Excellence (autism, behaviour, speech and language, physically/intellectually/multi-challenged, inclusion through ALDI) with links, plus the Inclusive Education Services site as the general fallback.
3. **Screener Results and Working Levels (Box 1, EMA):** pick the screener grade (K to 6, usable for any student), tick the subtests where the student showed difficulty, and get a suggested working level with a manual override.
4. **Right column:** placeholders for the Modified Program Outline and LBPSB IEP Objectives, and the Differentiated Practice Sheet Generator.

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

You can also open `index.html` directly in a browser. Note that a GitHub Pages site is public by default. The page contains no student data, but decide whether a public address is acceptable for your board.

## Where to edit the data

All content lives in the `<script>` block at the bottom of `index.html`:

- `SEC`, `ELEM`, `KINDER`: math topics and Progression of Learning items. A topic can carry an `only` rule (see Financial Mathematics) for grade or option filtering.
- `NEEDS` and `CENTRES`: identified needs, which Centre of Excellence each maps to, and the links shown.
- `EMA_BY_GRADE`, `ST`, `FAMILIES`, `TIPS`: the EMA subtests per grade and the skill families and tips used in the result.
- `computeLevel()`: the working-level rule.

## Status of the content

- **Provisional:** the working-level rule is a placeholder. The grade-by-grade and option-by-option mapping of Progression of Learning items is not loaded yet, so Target Topic shows every topic for a level. Elementary topics have headings only, and Kindergarten topics follow the EMA kindergarten tasks. The EMA subtest lists for Grades 1, 5 and 6 are partly unverified. The page itself says so wherever this applies.
- See `TODO.md` for the full list.

## Sources and attribution

- Quebec Ministry of Education, Progression of Learning in Mathematics (secondary), item labels paraphrased.
- Carleton University, Early Math Assessment@School Interpretation Guide (Douglas and LeFevre). The assessment is licensed to school boards, and the teaching tips in the tool are short paraphrases. Confirm the board's licence covers this use before wider release.
- Ministry CASP-I and CASP-II education programs.
- Centres of Excellence of the Inclusive Education Services network, and ALDI (LEARN).

No licence file is included. Add one that suits your board before sharing the repository.
