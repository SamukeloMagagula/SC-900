# SC-900 Study Guide

A complete, self-contained study app for **Microsoft SC-900 — Security, Compliance, and Identity Fundamentals**, built to the Microsoft Learn skills measured as of **28 July 2026**.

The whole thing is one HTML file. No build step, no server, no dependencies, no network calls. Open it and it works.

```
SC-900-Study-Guide.html    ~496 KB, open it in any browser
```

## What's in it

| | Count |
|---|---|
| Study sections | 14 (one per official sub-objective) |
| Section-quiz questions | 185 |
| Timed papers | 4 — 3 mock exams + 1 past paper |
| Exam questions | 273 |
| Diagrams | 15 |
| Flashcards | 78 |
| Glossary terms | 141 |

### Study sections

Full written coverage of all four domains, mapped one-to-one onto the official objectives, with `Exam tip`, `Note` and `Watch out` callouts on the points that are actually tested. Each section opens with an **At a glance** block showing that section's diagrams, and ends with its own quiz.

### Quizzes and papers

- **Section quizzes** — feedback on *every* option as you answer, right or wrong, so a lucky guess still teaches you something.
- **Exams 1–3** — 50 questions each, 45 minutes, written to the published domain weightings. These do not overlap the section quizzes.
- **Past paper 1** — 123 scored items, 90 minutes. A real circulated SC-900 question set (CertyIQ, questions 1–77), transcribed as sat, including the older *Azure AD* / *Azure Security Center* / *Microsoft 365 Defender* naming. Multi-statement Yes/No hotspots and drag-and-drop matches are split into their individual items, because that is how the real exam scores them: one point per correct selection.

All papers run with a live timer, question flagging, a jump grid, and no feedback until you submit. Results break down by domain and replay every question you missed.

### Cram sheet

For the last day, not the first:

- **Trigger words → answer** (44 rows) — the giveaway phrase in the left column, the service in the right.
- **Confusion pairs** (22 rows) — Entra ID Protection vs Defender for Identity, retention policy vs label, NSG vs Firewall vs WAF, and the rest. The distinction is what gets tested, not the definition.
- **Lists to recite** (14) — CIA, Zero Trust, the seven layers, the six privacy principles, the four classification methods.
- **Numbers and hard facts**, four key diagrams, and a ten-line list to read in the car park.

### Diagrams

15 inline SVG diagrams covering the things the exam tests as *structures* — the shared responsibility matrix, defense in depth, Conditional Access evaluation, the Defender XDR family, the Purview lifecycle, retention precedence. They are drawn from CSS custom properties, so they work in both themes, and they scale with the container rather than being fixed bitmaps.

### Progress tracking

Readiness is your best section-quiz scores weighted by the official domain percentages. Stored in `localStorage`, so it is per-browser and never leaves the machine.

> **Note:** Chrome and Edge block `localStorage` for pages opened directly from disk (`file://`). The app detects this and warns you — everything still works, but scores reset on reload. Firefox permits it by default. Alternatively, serve the folder over HTTP:
> ```
> python -m http.server 8000
> ```

## Exam facts

| | |
|---|---|
| Time allowed | 45 minutes |
| Passing score | 700 of 1000 — a **scaled** score, not a percentage |
| Level | Fundamentals, no prerequisites |
| Question style | Single choice, multiple response, yes/no statement blocks, hotspot, drag-and-drop |

The papers in this app report a straight percentage and treat **70%** as the practical pass line. Microsoft does not publish its scaling, so the two are not directly comparable.

## Suggested route through it

1. Work a domain's sections in order, taking each section quiz immediately afterwards — recall while it is fresh is what fixes it.
2. Use **Flashcards** for the list-type facts.
3. Once every section quiz is above 80%, sit **Exam 1** under real conditions: 45 minutes, no notes.
4. Review everything you missed, re-read those sections, then move to Exams 2 and 3.
5. Finish with **Past paper 1** — the closest thing here to the phrasing you will actually meet.
6. Check **My progress** for readiness weighted by the real blueprint.
7. On the last day, and only then, work the **Cram sheet**.

## Working on the file

Everything lives in `SC-900-Study-Guide.html`, in clearly marked sections:

| Region | What it holds |
|---|---|
| `<style>` | All CSS. Both themes are defined as custom properties on `:root` and `html[data-theme="dark"]`. |
| `DOMAINS` | The four domains and their 14 sections, each an array of typed content blocks. |
| `QUIZ` | Section-quiz questions, keyed by section id. |
| `EXAMQ` | All exam and past-paper questions, keyed by paper number (`x`). |
| `EXAMMETA` | Per-paper name and time limit. Anything not listed falls back to `Exam N` at 45 minutes. |
| `DIAGRAMS` | Each diagram as a function returning an SVG string. |
| `SECDIAG` | Which diagrams appear in which study section. |
| `CRAM_*` | Cram sheet data — triggers, pairs, lists, numbers. |
| `CARDS`, `GLOSSARY` | Flashcard decks and glossary. |
| View functions | `vHome`, `vSection`, `vQuiz`, `vExams`, `vExam`, `vCram`, `vDiagrams`, `vGlossary`, `vProgress`, plus a hash router. |

### Content block types

Section content is data, not markup. Available block types:

```js
{t:'h',  x:'Heading'}                      // h3
{t:'h4', x:'Sub-heading'}
{t:'p',  x:'Paragraph, HTML allowed'}
{t:'ul', x:['item','item']}
{t:'ol', x:['item','item']}
{t:'kv', x:[['key','value'], ...]}
{t:'table', head:[...], rows:[[...]], cap:'optional caption'}
{t:'tip',    x:'...'}                      // "Exam tip" callout
{t:'note',   x:'...'}                      // "Note" callout
{t:'gotcha', x:'...'}                      // "Watch out" callout
{t:'dg', x:'diagram-id'}                   // embeds a diagram inline
```

### Question format

```js
{
  x: 4,                    // paper number; omit for a section quiz question
  s: 's23',                // section id
  t: 'single',             // 'single' | 'multi' | 'yn'
  sc: 'Optional scenario shown above the question',
  q: 'The question text',
  o: ['option', 'option', 'option', 'option'],
  a: [0],                  // indices of correct options
  e: 'Explanation shown after answering',
  n: ['note', 'note', 'note', 'note']   // per-option feedback, one per option
}
```

Options are shuffled at render time except for `yn`, where `o` must be exactly `['Yes','No']`. The "Select two / three" label is derived from `a.length`, so it stays correct automatically.

### Adding a paper

Append questions with a new `x` value. `EXAMNOS` derives the paper list from the pool, so the index page, coverage table, progress tiles and router all pick it up with no further edits. Add an `EXAMMETA` entry only if it needs a custom name or time limit.

## Status

Content is written to the July 2026 objectives. The past paper deliberately preserves the older product naming of its source. Nothing here is affiliated with or endorsed by Microsoft.
