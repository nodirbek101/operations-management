# Claude's Teachings for OM

A complete self-study workspace for the Frankfurt School **Operations Management** course
(Prof. Strohhecker, 14 lecture topics). Built by Claude, one unit at a time.

**How to use:** open `index.html` in your browser — it links every topic's
📄 Study Guide (PDF, for deep reading) and ⚙ Interactive page (HTML, for playing
with the concepts and self-testing).

Every topic follows the same rhythm: **intuition → formula → worked example
(full steps) → common mistake → self-check (hidden answer)**. All numbers are
verified in Python before they go into the documents.

## Progress

| Unit | Topics | Theme | Status |
|------|--------|-------|--------|
| 1 | T1–T2 | Fundamentals: OM intro, processes, Little's Law | ✅ **done** |
| 2 | T3–T6 | Process analysis, improvement, multiple flow units, setups | 🔒 next |
| 3 | T7–T8 | Lean / Toyota Production System, quality & SPC | 🔒 |
| 4 | T9–T10 | Service systems (queueing, patient & impatient customers) | 🔒 |
| 5 | T11–T14 | Inventory management (EOQ, newsvendor, reorder points) | 🔒 |

## Source material

- Lecture decks: `../OM_T1_ENG.pdf` … `../OM_T14_ENG.pdf` (578 slides)
- Official practice problems: `../OM Practise Question/OM_T1_PP_ENG.pdf` … `T7` —
  solved step-by-step inside each topic's interactive page
- Topics 8–14 have no official practice sheets; Claude writes new ones for those units

## Folder layout

```
TopicNN/
├── TNN_StudyGuide.tex / .pdf   ← the written guide (LaTeX, compiled with tectonic)
├── TNN_interactive.html        ← single-file interactive app (open in browser)
└── figures/                    ← matplotlib figures used by the guide
_template/preamble.tex          ← shared LaTeX preamble (FS colors, pedagogy boxes)
```

## Rebuilding a PDF

```
cd "TopicNN" && /opt/anaconda3/bin/tectonic TNN_StudyGuide.tex
```
