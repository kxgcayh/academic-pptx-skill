# Slide Patterns for Academic Presentations

What each slide type is for, what goes on it and where. These patterns work with any .pptx tool. For PptxGenJS sample code, see [pptxgenjs_examples.md](pptxgenjs_examples.md).

Positions are in inches for a 16:9 slide of 10 × 5.625. Scale them for other sizes. If a template or existing deck is supplied, use its layouts and placeholders instead of these positions, fonts and colors.

Examples in quotes show the style only. Never copy their claims or numbers into a real deck.

---

## Global Defaults

| Role | Color | Use |
|------|-------|-----|
| Background | `FFFFFF` | Content slides |
| Primary | `1F4E79` dark navy | Titles; background of title and conclusions slides |
| Accent | `2E75B6` mid-blue | Section headers, focal data |
| Body | `2D2D2D` near-black | Body text |
| Muted | `777777` gray | Citations, captions |
| Highlight | `FFF2CC` pale yellow | Callout on a key finding, used sparingly |

| Text | Size |
|------|------|
| Action title | 26 pt bold (24–28) |
| Section header within a slide | 22 pt bold |
| Body | 20 pt minimum |
| Chart labels and annotations | 16 pt |
| Citations and footnotes | 13 pt |

Use one typeface throughout (default Arial) and keep at least 0.5" clear at every slide edge.

**Standard content slide**, used by every type below unless it says otherwise:

- Action title at the top left, full width, one or two lines (y 0.2–1.1)
- Content area below it (y 1.15–5.0)
- Citation line at the bottom left, muted (y 5.1–5.45)
- White space between title and content, with no line under the title

---

## 1. Title Slide

**Purpose:** Establish the presentation; give the audience complete attribution.

**Content:** Full title as a statement or question, authors, affiliations, venue, date.

**Layout:** Dark background with light text, all left-aligned. Title at 32 pt in the upper middle, then venue and date, then authors and affiliations at 15–16 pt.

**Do not include:** Decorative images, animated logos, institution crests (unless requested or required), clip art.

---

## 2. Motivation / Context Slide

**Purpose:** Establish the situation and complication: why this question matters and what's missing.

**Content:** About three bullets, each with a short bold lead-in, moving from what is known to what is missing. Cite the sources at the bottom.

**Layout:** One column for most talks. Two columns (context left, gap right) when the contrast is the point.

**Example title:** "Existing interventions show strong short-run effects but evidence on persistence is sparse"

---

## 3. Research Question Slide

**Purpose:** Give the audience the anchor they need to evaluate everything that follows. This slide must exist on its own.

**Content:** The question, stated precisely, plus an optional one- or two-sentence contribution statement.

**Layout:** The question in a prominent box in the middle of the slide (about 7" wide, pale fill, thin accent border). The contribution goes below it as body text.

**Example title:** "This paper asks: do early childhood effects persist to age 35, and through which channels?"

---

## 4. Methods Slide

**Purpose:** Give the audience what they need to evaluate the findings, not procedural completeness.

**Content:** Design (sample, assignment or approach, follow-up) and key outcomes or variables. For qualitative work: data sources, analytical approach, evidence standards. Use 1–2 slides and move other detail to the appendix.

**Layout:** Two equal columns (about 4.2" each), each with a section header and up to three bullets. Point to the appendix in the bottom line.

**Example title:** "Regression discontinuity exploits a sharp household income threshold for program eligibility"

---

## 5. Results Slide

**Purpose:** Present one finding, make it impossible to miss.

**Content:** One exhibit, a callout on the key data point, up to three interpretive bullets (effect, variation, precision) and the source.

**Layout:** Exhibit on the left (about 5.4" wide), interpretation on the right (about 3.3"). Put the callout on the exhibit, next to the data it describes and not covering it.

**Chart style:** One color for ordinary data, with the accent or highlight on the focal value. Label values directly, keep gridlines faint, name the axes with units, and drop the legend when there is one series.

**Example title:** "Treated children earn 18% more at age 35, with the largest effect in the bottom income quartile"

**Critical checks for results slides:**
- Action title states the finding, not the topic
- Key result is annotated directly on the chart (arrow, box, highlight, or call-out label)
- Source cited at the bottom
- No second chart or second finding on the same slide

---

## 6. Discussion / Implications Slide

**Purpose:** Interpret the findings; connect back to the opening question; address the main limitation.

**Content:** Two short blocks: "Interpretation" and "Main limitation". State the limitation directly, with its likely effect on the result.

**Layout:** Blocks stacked at full width, each with a section header and one or two bullets. Split into two slides if it passes about 40 words.

**Example title:** "Results support a skill-formation pathway: cognitive scores, not schooling, carry the effect"

---

## 7. Conclusions Slide

**Purpose:** Restate the 2–4 key takeaways. **This slide stays on screen for the entire Q&A.**

Do not follow it with "Thank You" or a blank slide. References and appendix slides come after it in the file; open them during Q&A only when a question calls for one.

**Content:** Numbered takeaways, so people can refer to them in questions, each with a bold lead-in. Add contact details and a link or QR code.

**Layout:** Dark background matching the title slide. Small "Conclusions" label at the top, takeaways at 20–21 pt in the middle, contact line at the bottom left, optional QR code (about 0.9") at the bottom right.

---

## 8. Section Divider (for decks > 15 slides)

**Purpose:** Orient the audience at the start of each major section.

**Content:** Section number and name only.

**Layout:** Dark background. Small "Part 2" label above the section name at 36 pt, left-aligned and vertically centered.

---

## 9. Breadcrumb Bar (optional, for long talks)

**Purpose:** Show the current section on every content slide. Useful for talks over 15 minutes.

**Layout:** A pale strip across the top (about 0.28" high) with the section names evenly spaced at 10 pt. The current section is bold, accent-colored and underlined; the others are muted. Move all other content down by the height of the strip.

---

## 10. References Slide

**Purpose:** Complete citations for all sources cited in the deck. Required.

**Content:** Every source cited in the deck and no others, in one consistent style. Verify each entry against the source itself; never invent or guess one.

**Layout:** "References" as the title (the one content slide that does not need an action title). Entries at 13 pt with space between them. Continue on a second slide rather than shrinking the text.

---

## 11. Appendix Slide

**Purpose:** Pre-built answer slides for likely questions.

**Content:** A label such as "Appendix B: Robustness Checks", an action title, then content following the normal patterns above.

**Layout:** Label at 14 pt, italic and muted, above the action title, so the slide is easy to find and clearly separate from the main deck.

---

## Quick Checks Before Delivery

```
□ Title slide: full title as statement/question, author, affiliation, venue, date
□ Every content slide: action title (complete sentence, states takeaway)
□ Ghost deck test: titles alone tell the complete argument
□ Results slides: one exhibit each, key finding annotated on the chart
□ Every borrowed figure/data point: in-slide citation
□ References slide: complete, consistently formatted, checked against the sources
□ Conclusions slide: last slide presented, stays on screen during Q&A
□ Contact info / QR code on the conclusions slide
□ Body text ≥ 20 pt throughout
□ No slide has > ~40 words of body text
□ Appendix slides labeled, with pre-built Q&A answers
□ No sample text or numbers left over from this guide
□ Deck runs 1–2 minutes under the time limit when practiced aloud
```
