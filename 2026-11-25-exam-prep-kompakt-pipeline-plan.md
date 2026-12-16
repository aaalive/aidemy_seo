# 2026-11-25: Plan for a "Prüfungs-Kompakt" exam-prep pack (parallel pipeline)

Status: plan only, nothing implemented. The full Lernpaket pipeline stays untouched; this is an additional product built next to it.

## Product (about 6-9 pages)
1. **Kompakt-Spickzettel (exactly 1 page).** The densest "all you need for the exam" page: definitions, formulas and rules, dates and names, one mini diagram.
2. **"Das kostet Punkte" (exactly 1 page).** 8-12 typical mistakes, each as wrong → right → why, plus an exam-technique strip:
   - what each Operator demands;
   - units;
   - answer sentence;
   - Ausdruck/Rechtschreibung/Form points.
3. **Vertical infographic (1 page, NotebookLM-style iconography).** Icons and very short labels; the whole topic at a glance.
4. **3 Klassenarbeiten in real teacher format.**
   - Exam 1 = short Lernkontrolle (~20 min, ~20 P). Exam 2 = standard Klassenarbeit (45 min). Exam 3 = transfer/harder.
   - Each has a header (Name/Klasse/Datum), time, points per task, total points, and a grade scale.
   - Each has a separate Erwartungshorizont with points per expected element and partial credit.

## Teacher style profiles (from the user's real exam photos, anonymised)
Structure only; no names and no photos are stored. Observed patterns:
- **Geschichte, Kl. 6:** Quellenvergleich with two sources (line-numbered, author/date info). Tasks: Benenne / Stelle Vermutungen an / Fasse zusammen / Widerspruch mit Zeilenangabe / Beurteile, 22 P.
- **Deutsch:** text with line numbers plus grammar (Adverbien table, Konjunktion haupt-/nebengeordnet, Demonstrativpronomen). Literary analysis of a poem or saga (Inhalt, Stimmung, Reimform, Personifikation, Sinnabschnitte with headings). Separate points for Ausdruck, Grammatik/Rechtschreibung and Form; 34-49 P; "60 Minuten mit Wörterbuch".
- **Englisch:** class test on a reading text (dialogue, line numbers):
  - true/false + "correct word";
  - complete the sentences;
  - should/shouldn't from word lists;
  - comparatives/superlatives;
  - points per section, 37 P.
- **Geographie:** Fachbegriffe-Aufgaben. Klimadiagramm auswerten (station, location, annual mean temperature/precipitation, warmest month). Diagram of a landform with labels (Fjord, U-Tal). BE per task.
- **Physik LK (Volumen, Kl. 6):** units, Messzylinder rules, Volumen unregelmäßiger Körper, matching estimated volumes, unit conversion, word problem with the scheme Umrechnen → Formel → Einsetzen → Ausrechnen → Antwortsatz; 20 BE.
- **Biologie LK:** label a drawing (numbered parts), functions, transport, Photosynthese conditions, process description; 30 P.
- **Ethik/Religion:** cloze worksheet (Jewish holidays) with image.

Profiles are stored as `exam_style_profiles/<subject>[_<grade-band>].json`: task types, point ranges, operators, duration, layout elements (line numbers, source header, labelled figure, unit table, answer scheme). They are extracted once per example (vision), then confirmed.

Still needed from the user: Mathe exams (with graphs, geometry), Physik/Chemie upper grades, and ideally the teachers' Erwartungshorizonte.

## Pipeline (additive and parallel)
- **Input:** the already **certified** full-pack bundle.json. Nothing is generated from scratch, so the same facts are used and the full pack's QA carries over.
- **New entry:** `src/generation/pipeline/exam_prep.py` (CLI) plus `exam_prep_flow` (Prefect). It runs after a lesson is certified, or as a backfill over existing certified lessons.
- **Output:** `<lesson>/exam_prep/` containing exam_prep.json, exam_prep.pdf, infographic.png and cover. It never writes the full pack's files.
- **New registry prompts:** p6_exam_cheat (word-budgeted), p7_exam_mistakes, p8_teacher_exam (style profile + subject task catalogue), p9_infographic_brief.
- **Reused:**
  - compiler pieces: render_exam, render_answer_key, cheatsheet styling, render_misconceptions_page;
  - math_notation, diagram_plots (graphs, Klimadiagramm), geometry/maps, title_icon_sourcing icons;
  - content_integrity gates, subject fact rules, log-arithmetic check, verdict-note strip, leakage scan;
  - audit_fix_loop, certification, cover, SEO, Eduki uploader (with the stale-PDF guard), NotebookLM automation.
- **Publishing:** a separate cheaper Eduki product that links to the full pack (and the reverse), plus the YouTube playlist and app footer.

## QA steps ("content must really be good")
1. **Traceability.** Every cheat item, mistake item and exam answer maps to a bundle sentence id. An item without a source is dropped, never shipped.
2. **Deterministic gates.** The existing hard gate on the exams, plus subject fact rules and the misconceptions list, plus a no-verdict-notes check.
3. **Computed answers.** Calculation tasks are generated as parameterised specs, and the key is computed in Python (sympy/units), never written by the model. Graph tasks reuse diagram_plots' claim check.
4. **Exam validity.**
   - Points sum to the total; an estimated time per task fits the stated duration.
   - Anforderungsbereich mix (I about 40 % / II about 40 % / III about 20 %).
   - Every task has an Erwartungshorizont that covers its points, and the operator matches the task.
   - Source texts and figures referenced by tasks are actually included.
   - No answer leaks into the student page.
5. **Independent solver.** A second model solves each exam without the key. Any disagreement leads to repair or drop (answerability and single defensible answer).
6. **Teacher judge.** An LLM review with a rubric adapted from BUNDLE_REVIEW_PROMPT ("would a Gymnasium teacher hand this out?"), with a score threshold.
7. **Layout QA.**
   - Cheat sheet and mistakes pages must each render to exactly 1 page: shrink within limits, else drop the lowest-priority items and regenerate.
   - Rendered-PDF checks: page numbers, overflow, visible LaTeX.
   - The infographic is OCR-checked against its fact list and spell-checked.
8. **Human spot check.** The first N packs per subject go to the dashboard review queue before auto-publish; after that, auto-publish.
9. **Fixtures.** The structures of the user's real teacher exams and every review finding become regression tests.

## Infographic options
- **A. NotebookLM infographic (portrait).** The look the user wants; automation already exists (used for thumbnails). Risks: misspellings, invented content, quota, no control. Mitigation: OCR gate against the fact list.
- **B. Own renderer (HTML/SVG icon grid).** Deterministic and verifiable text, sourced icons, never wrong; less "wow".
- **Recommended:** A with a strict OCR/fact gate, with automatic fallback to B.

## Phases
- **P0:** style profiles from the examples, and collecting more examples (Mathe, Physik, Chemie).
- **P1:** pages 1-2 from the certified bundle, plus the one-page fit check.
- **P2:** the 3 teacher-style exams, computed keys, solver check, Erwartungshorizont, grade scale.
- **P3:** the infographic (A with fallback B).
- **P4:** flow wiring, Eduki product + SEO + cross-links, dashboard state, backfill over certified lessons.
