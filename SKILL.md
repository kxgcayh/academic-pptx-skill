---
name: academic-pptx
description: >-
  Plan, create, edit or review academic presentations from papers, research
  reports, assignments or existing decks: seminar slides, conference talks,
  thesis defenses, lectures, lab meetings, research briefings and grant
  presentations. Covers argument structure, evidence, citations, slide
  budget, template use and quality checks. Use it even when the user only
  says "make slides" if the content is academic. Works with any .pptx tool.
license: MIT
---

# Academic Presentations Skill

## How This Skill Works

This skill decides what goes on the slides and how they are structured. It does not depend on a particular agent or .pptx tool.

1. Read this file fully before planning any slides, then the guides below as needed.
2. To create or edit the file, use the .pptx tool the project or user specifies, and follow that tool's own instructions. If none is specified, use one already available. Ask before installing anything.

### Which rules win

When instructions conflict, follow this order:

1. The user's request and the assignment, venue or institution requirements (slide limit, required sections, language, file name)
2. The project's own instructions
3. The supplied template or existing deck: keep its master, layouts, fonts and colors
4. The defaults in this skill

When editing an existing deck, change only what was asked. Suggest other improvements instead of applying them.

---

## Quick Reference

| Task | Guide |
|------|-------|
| Content planning, argument structure, slide-by-slide rules | [content_guidelines.md](content_guidelines.md) |
| Per-slide-type patterns (title, methods, results, etc.) | [slide_patterns.md](slide_patterns.md) |
| Sample code, only if building with PptxGenJS | [pptxgenjs_examples.md](pptxgenjs_examples.md) |

---

## Before Planning: Inspect the Inputs

1. Read the source material and the assignment or venue requirements. Note the slide count, language, audience, duration, required sections and file name.
2. If a template or existing deck is supplied, inspect it before outlining: slide size, masters, layouts, placeholders, fonts, colors and any example slides. Plan each slide around a layout it actually has.
3. Check that your tool can open the template and keep its masters and layouts. Some tools only create new files. If yours cannot, use one that can, or explain the limitation before going further.
4. Work on a copy of the template. Do not recreate its look from scratch unless the user agrees.

---

## Step 1: Identify Presentation Type

Before planning a single slide, determine which mode applies.

### Structured Argument (default for academic work)

Use for: conference papers, seminar talks, thesis defenses, dissertation chapters, grant briefings, internal lab presentations, policy briefings, consulting-style research deliverables.

**Priority order: argument structure → data → layout → aesthetics.**

Read [content_guidelines.md](content_guidelines.md), then shape the deck to the kind of work it presents:

| Source | Typical sections |
|--------|------------------|
| Empirical study | Question, design, findings, limitations |
| Literature review | Scope, selection of sources, themes, disagreements, gaps, synthesis |
| Theory or concept | Problem, definitions, assumptions, reasoning, objections, implications |
| Humanities or interpretive | Thesis, context, primary evidence, interpretation, competing readings |
| Design or project | Problem, requirements, approach, result, evaluation, limitations |

Do not force methods, hypotheses or numerical results into a deck whose source has none.

### Visual / Narrative

Use for: public engagement talks, science communication to non-specialist audiences, funding pitches to lay panels, event keynotes.

Argument structure still matters, but visual storytelling and emotional engagement take priority. Larger images and a richer palette are fine here; the "Avoid" list in Step 3 does not apply.

### When in doubt

Default to **Structured Argument**. If the user mentions a paper, a study, a dataset, a thesis, a grant, or a conference, they almost certainly want structured argument mode.

---

## Step 2: Plan the Deck Before Creating Any Slides

### Slide budget

Treat a requested slide count as the total number of slides in the file, including title, references, dividers and appendix, unless the user or assignment says otherwise. Allocate slides before drafting. If the budget is tight, combine sections; add appendix slides only when there is room.

Example for a ten-slide empirical seminar: title, motivation, research question, methods, three results slides, discussion and limitations, conclusions, references.

### Ground every slide in the source

- For each content slide, note the passage, table, figure or dataset that supports it.
- Keep numbers, units, uncertainty and limitations as the source states them. Do not turn an association into a cause.
- Never invent results, citations, author details, contact details or links. If something essential is missing, say so and leave the claim out, or ask for the material.

### Outline

Write a slide-by-slide outline first: purpose, title, supporting evidence and layout.

If the request is to create or edit a deck, then build it without waiting for approval, unless the user asked to approve the outline. If the request is only to plan or review, deliver that and leave the files alone. Ask one focused question only when missing or conflicting information would materially change the result.

Use the ghost deck test during planning: read only the proposed action titles in sequence. They must tell the complete argument. If they don't, fix the outline before building.

---

## Step 3: Apply Design Standards

Academic presentations use **communication-first design**. Use these defaults when there is no template or existing deck to follow. They replace any decorative styling your .pptx tool applies by default.

### Color

- White background for all content slides.
- One sans-serif font throughout (Arial, Calibri or Helvetica).
- One primary color and one accent, plus neutrals for background, body text and citations. Add one highlight color only to mark a key finding. Default: dark navy primary (`1F4E79`), mid-blue accent (`2E75B6`), white background.
- No decorative color gradients, no themed color palettes unless the user explicitly requests them.
- Use color to **direct attention** — highlight the key finding on a chart, mark a callout box — not for decoration.

### Typography

| Element | Size | Weight |
|---------|------|--------|
| Action title | 24–28 pt | Bold |
| Section header | 20–22 pt | Bold |
| Body bullets | 20 pt | Regular |
| Chart labels / annotations | 16–18 pt | Regular |
| Source citations on slides | 12–14 pt | Regular, muted color |

Single font face. Use size and weight for hierarchy — never multiple typefaces.

### Layout

- Left-align titles and body text. Center only axis labels and short callouts.
- Consistent grid: all text boxes and figures align to the same margins (at least 0.5" from the left and right edges, 0.2" from the top and bottom).
- For result slides: figure on the left, interpretive bullets on the right. This matches natural left-to-right reading.
- White space is a signal of analytical clarity — do not fill every inch.
- Use the venue's aspect ratio if known, otherwise 16:9.

### Avoid (Academic-Specific)

- **No decorative icons** — icons in colored circles, stock images, clip art are inappropriate for analytical academic presentations.
- **No accent lines under titles** — use whitespace instead.
- **No color palettes chosen for aesthetic interest** — use institution colors or the minimal defaults above.
- **No full-bleed background images on content slides** — reserve for title/section dividers only if desired.
- **No text-heavy slides** — if the audience is reading, they are not listening. Maximum ~40 words of body text per content slide.

---

## Step 4: Build and QA

Check the finished file, not just the code or commands that made it:

1. **Text:** extract the text from the saved .pptx. Check for missing content, typos, wrong order, and leftover placeholder or sample text.
2. **Visual:** convert the deck to PDF or images and look at every slide. Check for overflowing or overlapping text, cut-off elements, missing pictures, uneven alignment and low contrast.
3. **Fix and repeat:** fix what you find, render again, and recheck the affected slides until a full pass finds nothing new.

If you cannot render or view the slides, say so and tell the user which checks were not done.

**Then run the academic checks** (skip any that a higher-priority rule overrides, and say which):

```
Academic QA checklist:
□ Slide count, section order, language and file name match the requirements
□ Template masters, layouts, fonts and colors are intact
□ Every number, quote and citation matches the source
□ No sample or placeholder text is left
□ Every argument slide has an action title (complete sentence stating the takeaway)
□ Ghost deck test passes (action titles alone tell the argument)
□ The research question or thesis appears early
□ One finding per results slide, with at most one exhibit and the key finding marked on it
□ Every borrowed figure or data point is cited on its slide
□ References come after Conclusions in the file, complete and in one style
□ Conclusions is the last slide presented (not "Thank You" or a blank)
□ Contact details and links appear only if supplied by the user or source
□ Body text is at least 20 pt and about 40 words or fewer per slide
□ No decorative elements; navigation aids only in decks over 15 slides
□ Planned timing fits the slot (say it is an estimate; only a person can rehearse it)
```

---

## Key Principles (Summary)

**Action titles, not topic labels.** Every argument slide has a title that is a complete sentence stating the takeaway. Title, research question, divider, conclusions and references slides may use a plain heading. Reading titles alone should tell the whole argument (ghost deck test).

**One argument, made well.** Don't present your whole paper. Pick the claim that can be made convincingly in the allotted time. Cut the rest, or move it to an appendix if the slide budget allows.

**One insight per slide.** Use one exhibit per results slide when suitable evidence exists; otherwise state the supported finding in text. Highlight the key finding directly on the chart — don't make the audience hunt for it.

**Slides support speech; they don't replace it.** Body text is for orientation, not information transfer. The presenter carries the argument; the slide carries the evidence.

**Cite everything borrowed.** Academic integrity applies to slides. In-text citations on the slide, full references on the References slide.

**End on conclusions.** The conclusions slide stays on screen during Q&A. Never end on "Thank You" or a blank slide.

---

## Tools

No specific tool is required. You need a way to do each of these:

| Need | Examples |
|------|----------|
| Edit a .pptx or build from a template | The project's own tool, python-pptx |
| Create a new .pptx | Any of the above, PptxGenJS (new files only) |
| Extract text | `markitdown`, python-pptx |
| Convert to PDF | LibreOffice (`soffice`), PowerPoint, Keynote |
| Turn PDF pages into images | Poppler (`pdftoppm`) |
