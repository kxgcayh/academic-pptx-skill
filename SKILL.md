---
name: academic-pptx
description: "Use this skill whenever the user wants to create or improve a presentation for an academic context — conference papers, seminar talks, thesis defenses, grant briefings, lab meetings, invited lectures, or any presentation where the audience will evaluate reasoning and evidence. Triggers include: 'conference talk', 'seminar slides', 'thesis defense', 'research presentation', 'academic deck', 'academic presentation'. Also triggers when the user asks to 'make slides' in combination with academic content (e.g., 'make slides for my paper on X', 'create a presentation for my dissertation defense', 'build a deck for my grant proposal'). This skill governs CONTENT and STRUCTURE decisions. It works with any .pptx tool; use the one the project or user specifies to create or edit the file."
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

## Step 1: Identify Presentation Type

Before planning a single slide, determine which mode applies.

### Structured Argument (default for academic work)

Use for: conference papers, seminar talks, thesis defenses, dissertation chapters, grant briefings, internal lab presentations, policy briefings, consulting-style research deliverables.

**Priority order: argument structure → data → layout → aesthetics.**

Follow [content_guidelines.md](content_guidelines.md) in full.

### Visual / Narrative

Use for: public engagement talks, science communication to non-specialist audiences, funding pitches to lay panels, event keynotes.

Argument structure still matters, but visual storytelling and emotional engagement take priority. Larger images and a richer palette are fine here; the "Avoid" list in Step 3 does not apply.

### When in doubt

Default to **Structured Argument**. If the user mentions a paper, a study, a dataset, a thesis, a grant, or a conference, they almost certainly want structured argument mode.

---

## Step 2: Plan the Deck Before Creating Any Slides

Produce a slide-by-slide outline (title, action title, exhibit type) and confirm with the user if the deck is more than 10 slides or if the content is complex. Do not start building until the outline is agreed.

Use the ghost deck test during planning: read only the proposed action titles in sequence. They must tell the complete argument. If they don't, fix the outline before building.

---

## Step 3: Apply Design Standards

Academic presentations use **communication-first design**. Use these defaults when there is no template or existing deck to follow. They replace any decorative styling your .pptx tool applies by default.

### Color

- White background for all content slides.
- One sans-serif font throughout (Arial, Calibri, or Helvetica — confirm with user or match their institution's template if provided).
- Maximum three colors: one primary, one accent, one for emphasis or alerts. Default: dark navy primary (`1F4E79`), mid-blue accent (`2E75B6`), white or off-white background.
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

- Left-align all body text. Center only slide titles and axis labels.
- Consistent grid: all text boxes and figures align to the same margins (minimum 0.5" from slide edges).
- For result slides: figure on the left, interpretive bullets on the right. This matches natural left-to-right reading.
- White space is a signal of analytical clarity — do not fill every inch.
- 16:9 widescreen is the default. Confirm with the user if they know the venue's aspect ratio.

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
□ Every content slide has an action title (complete sentence stating the takeaway)
□ Ghost deck test passes (action titles alone tell the full argument)
□ One exhibit per results slide; each exhibit has a "so what" annotation
□ Every borrowed figure or data point has an in-slide citation
□ A References slide exists, after Conclusions and before any appendix
□ Conclusions is the last slide presented (not "Thank You" or a blank)
□ Contact information and/or QR code/link on the Conclusions slide
□ Font sizes are readable from the back of a room (≥ 20 pt body text)
□ No decorative elements that don't carry content
□ Section dividers or breadcrumb bar present for decks > 15 slides
```

---

## Key Principles (Summary)

**Action titles, not topic labels.** Every slide title is a complete sentence stating the takeaway. Reading titles alone should tell the whole argument (ghost deck test).

**One argument, made well.** Don't present your whole paper. Pick the claim that can be made convincingly in the allotted time. Everything else goes in the appendix.

**One insight per slide.** One exhibit per results slide. Highlight the key finding directly on the chart — don't make the audience hunt for it.

**Slides support speech; they don't replace it.** Body text is for orientation, not information transfer. The presenter carries the argument; the slide carries the evidence.

**Cite everything borrowed.** Academic integrity applies to slides. In-text citations on the slide, full references on the References slide.

**End on conclusions.** The conclusions slide stays on screen during Q&A. Never end on "Thank You" or a blank slide.

---

## Tools

No specific tool is required. You need a way to do each of these:

| Need | Examples |
|------|----------|
| Create or edit .pptx | The project's own tool, PptxGenJS, python-pptx |
| Extract text | `markitdown`, python-pptx |
| Convert to PDF | LibreOffice (`soffice`), PowerPoint, Keynote |
| Turn PDF pages into images | Poppler (`pdftoppm`) |
