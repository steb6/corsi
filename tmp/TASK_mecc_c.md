# Task: write weeks 12, 23, 24, 25 (finish the job: another worker already wrote weeks 9-11, 13-22 and the slides of week 23, but ran out of quota) of the new "con meccanica" version of the "Scienze e tecnologie applicate" course

Context: Italian technical high school, 2nd year, graphic design track ("grafica e comunicazione"), 3 hours/week.
The teacher is a mechanical engineer: modules 3-6 were replaced by mechanics topics that stay tied to graphics/printing.
Repo: ~/CorsiSito/.cache/sorgenti/TecnologieApplicateSeconda . Work ONLY in corso-meccanica/ (do NOT touch corso/, the old version).
Read: README.md, the format description at the top of corso-meccanica/genera.py, corso-meccanica/programma.py (the new
weekly plan: titles of explanation and activity per week, module tests in weeks 12, 17, 21; final project 24-25).
Look at weeks 1-8 in corso-meccanica/contenuti and corso-meccanica/schede, and at the OLD weeks 9-25 in corso/contenuti and
corso/schede, to copy tone, length, slide structure, teacher notes (???), "<!-- docente -->" slides, sheet macros, solution
and grading-grid files (docente-*.md / soluzione-*.md) and test format. Match them closely.

For every week in 12, 23, 24, 25 (finish the job: another worker already wrote weeks 9-11, 13-22 and the slides of week 23, but ran out of quota) create:
- corso-meccanica/contenuti/sNN-spiegazione.md and sNN-attivita.md (same number of slides and style as the old weeks;
  explanation ~10 min each part; slides short but with 1-2 explanatory sentences or a concrete example, not only keywords;
  simple inline SVG diagrams where useful: rollers, gears, levers, orthographic views, box net, etc.)
- corso-meccanica/schede/settimana-NN/*.md: the student sheets (linked from the slides with @file) and, for test weeks,
  the test sheet plus docente solution file with answers and grading grid. Also teacher solutions for normal activities
  where the old course had them.
Rules: ONLY pen and paper (no ruler, pencil, compass, colours, scissors, glue, computers, phones, real samples): data,
objects and machines are described in words or drawn as inline SVG in the sheet; sketches are freehand pen with written
annotations; calculations by hand with simple numbers. Exercises multi-step, require justification, one final harder question
per activity, feasible in the time for a 2nd-year class (maths: proportions, percentages, areas, simple formulas
F*b = R*a for levers, gear ratio i = z2/z1, n2 = n1*z1/z2, grammage g/m2, A-series formats, sheets/hour, cost per copy).
Technically correct mechanics (units SI, realistic numbers for paper, presses, cutters). Always connect to the graphic
product (poster, box, booklet, label). Write in Italian.
Do NOT commit, push or run pubblica.py. Another worker writes other weeks in parallel: touch only your weeks' files.
When done, run `python3 corso-meccanica/genera.py /tmp/claude-17384/test-c` from the repo root to verify it builds
(missing other weeks may produce warnings/errors only about weeks not yours; report). Then
`grep -rn -i -E "matit|gomm|righell|squadr|compass|pastell|pennarell|tempera|colla|forbic|rivist|computer|telefon"` on your files.
Reply in Italian, <= 8 lines: files created, an example of a new exercise, grep result, build status.

Specifics of what is missing (other files of weeks 9-25 exist already: read them for consistency and reuse their style):
- Week 12: s12-spiegazione.md, s12-attivita.md and schede/settimana-12 (test of module 3 with docente-soluzioni-verifica.md
  and grading grid, like week 17 and week 21 do).
- Week 23: slides exist; create the two sheets they link: settimana-23/scheda-segnatura-libretto.md and
  settimana-23/docente-soluzioni-libretto.md (consistent with the slides' content).
- Weeks 24 and 25: everything (final project: a printed box/packaging, from dimensioned net to production sheet with
  machine, paper, run length, costs; week 25 presentation/exhibition and evaluation with grid), like old corso/ weeks 24-25.
Finally the whole corso-meccanica must build without errors (python3 corso-meccanica/genera.py /tmp/claude-17384/test-c).
