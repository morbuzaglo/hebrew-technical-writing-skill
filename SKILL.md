---
name: hebrew-technical-writing
description: Rules for writing and typesetting Hebrew (RTL) engineering text that mixes English terms, numbers, units, formulas, citations and parentheses - for Word (docx), matplotlib figures and MATLAB output. Use before writing or reviewing any Hebrew technical text, especially acoustics/engineering reports.
---

# Hebrew technical writing (engineer to engineer)

## Voice
- Write like an engineer writing to other engineers: first person plural ("בדקנו", "מצאנו"), short declarative sentences, state assumptions, limits and what was NOT verified. No marketing tone, no textbook-manual tone.
- One idea per sentence. Avoid long sentences with three or more parenthetical remarks.

## Terminology (do not over-translate)
- Use the term an Israeli engineer actually says. If the English term is the everyday one, write it in Latin letters (preferred) or in Hebrew letters; do not invent a Hebrew word that nobody uses.
- Keep in English (Latin): rubber band, line of sight (LOS), insertion loss (IL), transmission loss (TL), sound power level (L_W), SPL, audibility, masking, A-weighting, octave band is "פס אוקטבה", third-octave "שליש אוקטבה", Leq, L90, DEM, FFT, windowing, enclosure (when the English helps), leakage, flanking.
- Fine in Hebrew: הנחתה, מחסום, מקור, מקלט, רעש רקע, קרקע, עקיפה (diffraction), החזרה, בליעה (absorption), מעטפת/מארז, מדידה, תיקון, סטייה, אי-ודאות.
- First use of a term that has both forms: Hebrew word followed by the English in parentheses only if the reader may not know it; afterwards use one form consistently.
- Never use rare academic words ("שמיעוּת", "חבל גומי" for rubber band, "מיסוך" is ok only next to the word masking).

## Typesetting rules (Word)
1. Everything inside one sentence that is Latin/number/formula stays one left-to-right unit: write "94 dB (1 Pa)", "ISO 9613-2:2024", "L_W = 93 dB", "20°C", "1 kHz" with ordinary spaces, never split a number from its unit.
2. Put the unit in the same math island or in plain text with the number: `$+6.02\,\mathrm{dB}$` or "+6.02 dB". Never `$+6.02$ dB`.
3. Brackets: a bracket that encloses only Latin/number stays with that content ("[V/Pa]", "(1 Pa)"). A bracket that encloses Hebrew is an RTL bracket; avoid nesting Hebrew inside Latin brackets inside Hebrew.
4. Avoid bracketed Hebrew+Latin+number mixtures like "(הסבילות: ±0.05 dB)" at the end of a heading or caption; rewrite as a clause.
5. Do not put a comma, period or colon directly after an inline formula at the line start of a sentence; prefer a Hebrew word before the punctuation.
6. Prefix letters (ב, ל, ו, ש, כ, מ) attach to Latin terms with a hyphen: "ב-ISO", "ל-FFT", "ו-IEC 61672-1". Hyphen prefix only before a Latin term or a number.
7. Citations are numeric only: "[3]" or "[3, 5]" (each number is a hyperlink to the bibliography). Do not repeat the source name in front of the number.
8. Cross references are fields: write "בטבלה {ref:x}" only if the field text is a bare number; if the field produces "טבלה 4.2" write "ב{ref:x}" patterns carefully (never "בטבלה טבלה 4.2").
9. Numbers: decimal point, thousands without separator in tables, units after a space. Ranges "250–1000 Hz" with an en dash inside one LTR unit.
10. Inline code or file names: monospace, own sentence part, no Hebrew punctuation attached.

## Typesetting rules (matplotlib figures)
- Pass every label through `H()` of `figstyle.py`: it wraps the string in RLM and isolates Latin/number runs with LRI..PDI. Do not pre-reverse Hebrew. Avoid `$...$` mathtext inside Hebrew strings (use plain "L_A" instead) because mathtext breaks the bidi layout.
- Hebrew fonts: David (no Greek, no U+2212 minus); use `axes.unicode_minus=False` and the fallback list ['David','Arial','DejaVu Sans'] for Greek.
- After saving every figure run the audit in `figstyle.save()`: no text over text, no legend or annotation over data (legends move outside the axes when no free corner exists).

## Checks before delivery
- Render the Word file (COM export to PDF) and look at pages that contain mixed text; check brackets, signs, number-unit order, citation position.
- Search the source for: `\$[^$]+\$ (dB|Hz|kHz)`, `טבלה {ref`, `איור {ref` preceded by "ב", and Hebrew text followed by `)` + Latin.

## Lessons from the LS-DYNA manual (docx pipeline, 2025-11)
Reference implementation: `drill-lsdyna-simulation/src/docx_he.py` (run splitting), `make_manual.py` (figures, code blocks, TOC), `build_manual.py` (pipeline).

### Mixed-direction runs in python-docx (the cause of misplaced brackets, commas, colons and hyphens)
- Split every paragraph into runs yourself: Hebrew stretches are RTL runs (`w:rtl`), each Latin/number/formula island is one LTR run wrapped in U+200E on both sides.
- **Everything that is not part of the island is an RTL run**: spaces, commas, periods, colons, a hyphen attached to a Hebrew prefix ("ב-LS-DYNA"), and unbalanced brackets. If a comma or closing bracket stays inside the LTR island it jumps to the wrong end of the island.
- The island runs from the first to the last Latin letter/digit. Extend it only by (a) a sign or minus directly before a number, (b) unit symbols after it (%, °, ²), (c) the brackets needed to balance it, e.g. "(m,n) = (1,1)". A bracket pair around a whole island is two RTL runs around it.
- A hyphen right after a Hebrew letter is a prefix hyphen (RTL run); a hyphen after a space before a digit is a minus (part of the island).
- Join number and unit with a non-breaking space (U+00A0) so "63 Hz" never breaks across lines.
- Write real subscripts: single letter + `_` + up to 4 characters (`F_a`, `V_s`) becomes a subscript run. Do not do this for file names or code.
- Do not write `e^{iwt}` in text. Use `exp(iωt)`, or an OMML `m:sSup` in equations.
- Never put a straddling bracket group ("(מבנה: SSD)") at the end of a heading or caption; rewrite as a clause. The splitter above handles it in body text but it is still hard to read.
- After every build, render to PDF and zoom (170-220 dpi crop) into lines that mix Hebrew, Latin, brackets and colons. Reading order in an RTL line goes from right to left: a hyphen prefix "ו-8000 Hz" correctly shows as "8000 Hz-ו".

### Proofing language and red squiggles
- Red underlines on correct Hebrew words mean the runs have no proofing language. Add `<w:lang w:val="en-US" w:bidi="he-IL"/>` to every run and to `docDefaults/rPrDefault`, add `<w:noProof/>` to code runs.
- For a generated technical document also add `w:hideSpellingErrors` and `w:hideGrammaticalErrors` to `settings.xml`. Insert them before `w:proofState` / `w:defaultTabStop` (schema order).

### Table of contents
- A Word TOC field copies headings into paragraphs that are not RTL, so numbers and colons are misplaced. Build a static TOC instead: a borderless table with `w:bidiVisual` (text right, page number left), inserted at the anchor paragraph.
- Page numbers: build once, read `Information(3)` of every paragraph with `OutlineLevel` 1 or 2 through Word COM (style names are localized, do not test them), save to `toc_pages.json`, build again. Both passes must have the same TOC length.

### SVG figures in Word
- Save every figure as SVG with text outlined (`svg.fonttype = path`) plus a PNG fallback. Embed the PNG with `add_picture`, then add an `a:extLst/a:ext uri="{96DAC541-7B7A-43D3-8B79-37D633B846F1}"/asvg:svgBlip r:embed=...` to the `a:blip` and relate an `image/svg+xml` part to the document part.

### Other practical rules
- Code blocks: one single-cell table with shading, Consolas, one paragraph with line breaks, `noProof`.
- Do not use heredocs for patch scripts that contain backslashes or `\n` inside strings (bash/Python collapse them into real newlines and break the file). Write the patch with the Write tool, or use `chr(10)`.
- Word COM leaves the document locked if a script crashes. Close only your own document (`GetActiveObject`, then `doc.Close(False)`), never kill all WINWORD processes: the user may have other documents open.
- Writing for learners: start each chapter with a short "בקיצור" box, give worked numeric examples, label every assumption and every number that is only an illustration, and say plainly what was not verified.
