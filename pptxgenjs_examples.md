# PptxGenJS Examples (optional)

Sample code for the slide types in [slide_patterns.md](slide_patterns.md). Use it only when building a new deck with [PptxGenJS](https://github.com/gitbrent/PptxGenJS) (`npm install pptxgenjs`). With any other tool, follow `slide_patterns.md` and ignore this file.

**Do not use PptxGenJS when a template is supplied.** It only creates new files and cannot open an existing `.pptx`, so the template's masters and layouts would be lost. Use a tool that can edit `.pptx` files.

The text, numbers and references in the samples are made-up placeholders. Never carry them into a real deck.

Coordinates are in inches for `LAYOUT_16x9` (10 × 5.625).

## Setup

```javascript
const pptxgen = require("pptxgenjs");
const pres = new pptxgen();
pres.layout = "LAYOUT_16x9";

// 1. Add the COLORS, FONTS and MARGIN constants from Global Defaults.
// 2. Put each slide's code in its own block: { const slide = pres.addSlide(); ... }
// 3. Save the file last:
pres.writeFile({ fileName: "deck.pptx" }).catch((error) => {
  console.error(error);
  process.exitCode = 1;
});
```

## Global Defaults

```javascript
const COLORS = {
  bg:       "FFFFFF",   // White background
  primary:  "1F4E79",   // Dark navy — titles
  accent:   "2E75B6",   // Mid-blue — headers, highlights
  body:     "2D2D2D",   // Near-black — body text
  muted:    "777777",   // Gray — citations, captions
  highlight:"FFF2CC",   // Yellow — callout boxes (use sparingly)
};

const FONTS = {
  face: "Arial",         // Single typeface throughout
  title: 26,             // Action title: 24–28 pt
  sectionHeader: 22,     // Within-slide section headers
  body: 20,              // Body bullets: 20 pt minimum
  label: 16,             // Chart annotations, inline labels
  cite: 13,              // In-slide citations, footnotes
};

const MARGIN = 0.5;      // Minimum margin from slide edge (inches)
```

## 1. Title Slide

```javascript
// Dark background treatment — one of the few places for it
slide.background = { color: COLORS.primary };

// Main title — framed as a statement or question
slide.addText("Early childhood interventions raise earnings into adulthood", {
  x: 0.7, y: 1.4, w: 8.6, h: 1.8,
  fontSize: 32, fontFace: FONTS.face, color: "FFFFFF",
  bold: true, align: "left", valign: "top"
});

// Subtitle / conference context
slide.addText("Annual Conference of the Society for Labor Economics  ·  May 2025", {
  x: 0.7, y: 3.2, w: 8.6, h: 0.4,
  fontSize: 16, fontFace: FONTS.face, color: "A0BBDD",
  align: "left"
});

// Author and affiliation
slide.addText("Jane Smith¹  ·  John Doe²\n¹ University of X   ² Laboratory for Y", {
  x: 0.7, y: 3.7, w: 8.6, h: 0.6,
  fontSize: 15, fontFace: FONTS.face, color: "CADCFC",
  align: "left"
});
```

## 2. Motivation / Context Slide

```javascript
// Action title
slide.addText("Existing interventions show strong short-run effects but evidence on persistence is sparse", {
  x: MARGIN, y: 0.2, w: 9.0, h: 0.8,
  fontSize: FONTS.title, fontFace: FONTS.face, color: COLORS.primary, bold: true, valign: "top"
});

// Body bullets
slide.addText([
  { text: "Short-run gains well established: ", options: { bold: true, breakLine: false } },
  { text: "meta-analyses confirm positive effects at ages 5–8 (Heckman et al. 2013).", options: { breakLine: true } },
  { text: "Long-run evidence is scarce: ", options: { bold: true, breakLine: false } },
  { text: "only 3 RCTs track outcomes past age 25; none cover lower-income countries.", options: { breakLine: true } },
  { text: "Mechanism is unresolved: ", options: { bold: true, breakLine: false } },
  { text: "cognitive vs. non-cognitive channels remain debated (see Appendix A).", options: { breakLine: true } },
], {
  x: MARGIN, y: 1.3, w: 9.0, h: 3.2,
  fontSize: FONTS.body, fontFace: FONTS.face, color: COLORS.body, valign: "top",
  paraSpaceAfter: 12
});

// In-slide citation
slide.addText("Heckman et al. (2013), Science; Cunha & Heckman (2007), AER", {
  x: MARGIN, y: 5.1, w: 9.0, h: 0.35,
  fontSize: FONTS.cite, fontFace: FONTS.face, color: COLORS.muted, align: "left"
});
```

## 3. Research Question Slide

```javascript
// Action title
slide.addText("This paper asks: do early childhood effects persist to age 35, and through which channels?", {
  x: MARGIN, y: 0.2, w: 9.0, h: 0.9,
  fontSize: FONTS.title, fontFace: FONTS.face, color: COLORS.primary, bold: true, valign: "top"
});

// Research question in a prominent callout box
slide.addShape(pres.ShapeType.roundRect, {
  x: 1.5, y: 1.4, w: 7.0, h: 1.6,
  fill: { color: "EBF3FA" }, line: { color: COLORS.accent, pt: 1.5 }, rectRadius: 0.1
});

slide.addText("Do the X program's effects on skills at age 8 persist to earnings, health and crime at age 35, and do they run through skills or schooling?", {
  x: 1.7, y: 1.55, w: 6.6, h: 1.3,
  fontSize: 20, fontFace: FONTS.face, color: COLORS.primary,
  bold: false, align: "center", valign: "middle"
});

// Optional: brief note on what makes this paper's approach novel
slide.addText([
  { text: "Contribution: ", options: { bold: true, breakLine: false } },
  { text: "First study to follow a randomized cohort from ages 3–5 to 35; administrative earnings and health records linked to original experimental data.", options: {} }
], {
  x: MARGIN, y: 3.2, w: 9.0, h: 1.0,
  fontSize: FONTS.body, fontFace: FONTS.face, color: COLORS.body, valign: "top"
});
```

## 4. Methods Slide

```javascript
// Action title
slide.addText("Regression discontinuity exploits a sharp household income threshold for program eligibility", {
  x: MARGIN, y: 0.2, w: 9.0, h: 0.9,
  fontSize: FONTS.title, fontFace: FONTS.face, color: COLORS.primary, bold: true, valign: "top"
});

// Two-column: design on left, key variables on right
// Left column header
slide.addText("Design", {
  x: MARGIN, y: 1.25, w: 4.2, h: 0.35,
  fontSize: FONTS.sectionHeader, fontFace: FONTS.face, color: COLORS.accent, bold: true, valign: "top"
});

slide.addText([
  { text: "Cohort: ", options: { bold: true, breakLine: false } },
  { text: "2,400 children born 1985–90 in three counties", options: { breakLine: true } },
  { text: "Assignment: ", options: { bold: true, breakLine: false } },
  { text: "income < 185% FPL at age 3 → eligible (N = 1,150)", options: { breakLine: true } },
  { text: "Follow-up: ", options: { bold: true, breakLine: false } },
  { text: "ages 5, 8, 18, 25, 35 — admin records linked", options: { breakLine: true } },
], {
  x: MARGIN, y: 1.65, w: 4.2, h: 2.4,
  fontSize: FONTS.body, fontFace: FONTS.face, color: COLORS.body, valign: "top",
  paraSpaceAfter: 10
});

// Right column header
slide.addText("Key outcomes", {
  x: 5.3, y: 1.25, w: 4.2, h: 0.35,
  fontSize: FONTS.sectionHeader, fontFace: FONTS.face, color: COLORS.accent, bold: true, valign: "top"
});

slide.addText([
  { text: "Primary: ", options: { bold: true, breakLine: false } },
  { text: "age-35 earnings (log), employment", options: { breakLine: true } },
  { text: "Secondary: ", options: { bold: true, breakLine: false } },
  { text: "health index, criminal record indicator", options: { breakLine: true } },
  { text: "Mechanism: ", options: { bold: true, breakLine: false } },
  { text: "cognitive score age 8, years of schooling", options: { breakLine: true } },
], {
  x: 5.3, y: 1.65, w: 4.2, h: 2.4,
  fontSize: FONTS.body, fontFace: FONTS.face, color: COLORS.body, valign: "top",
  paraSpaceAfter: 10
});

// Appendix pointer
slide.addText("Full identification assumptions and robustness checks → Appendix B", {
  x: MARGIN, y: 5.1, w: 9.0, h: 0.35,
  fontSize: FONTS.cite, fontFace: FONTS.face, color: COLORS.muted, align: "left"
});
```

## 5. Results Slide

```javascript
// Action title — MUST state the finding, not just the topic
slide.addText("Treated children earn 18% more at age 35 — effect is largest in the bottom income quartile", {
  x: MARGIN, y: 0.2, w: 9.0, h: 0.85,
  fontSize: FONTS.title, fontFace: FONTS.face, color: COLORS.primary, bold: true, valign: "top"
});

// FIGURE (left side) — rebuild only from the underlying data; otherwise reuse a legible original
// Replace with actual chart or image
slide.addChart(pres.ChartType.bar, [{
  name: "Treatment effect (%)",
  labels: ["Q1 (lowest)", "Q2", "Q3", "Q4 (highest)"],
  values: [28, 22, 15, 8]
}], {
  x: MARGIN, y: 1.15, w: 5.4, h: 3.8,
  barDir: "col",
  chartColors: [COLORS.accent],
  chartArea: { fill: { color: COLORS.bg } },
  catAxisLabelColor: COLORS.muted,
  valGridLine: { style: "none" },
  catGridLine: { style: "none" },
  showValue: true,
  dataLabelColor: "1E293B",
  showLegend: false,
  valAxisHidden: true,
  valAxisMinVal: 0,
  valAxisMaxVal: 30,
  dataLabelFormatCode: '0"%"',
  catAxisLabelFontSize: FONTS.label,
  dataLabelFontSize: FONTS.label,
});

// KEY FINDING ANNOTATION — tell the audience exactly what to see
// (In practice, add a call-out arrow/box over the chart image or use addText overlay)
slide.addShape(pres.ShapeType.roundRect, {
  x: 2.1, y: 1.3, w: 2.1, h: 0.45,
  fill: { color: COLORS.highlight }, line: { color: "E6C800", pt: 1 }, rectRadius: 0.06
});
slide.addText("← Largest: Q1", {
  x: 2.1, y: 1.3, w: 2.1, h: 0.45,
  fontSize: FONTS.label, fontFace: FONTS.face, color: "7A5200", bold: true, align: "center", valign: "middle"
});

// INTERPRETIVE TEXT (right side)
slide.addText("Takeaways", {
  x: 6.2, y: 1.15, w: 3.3, h: 0.35,
  fontSize: FONTS.sectionHeader, fontFace: FONTS.face, color: COLORS.accent, bold: true, valign: "top"
});

slide.addText([
  { text: "Average gain: 18% (p < 0.001)", options: { bullet: true, breakLine: true } },
  { text: "Q1 effect is 3.5× Q4", options: { bullet: true, breakLine: true } },
  { text: "95% CI: 14% to 22%", options: { bullet: true, breakLine: true } },
], {
  x: 6.2, y: 1.55, w: 3.3, h: 2.5,
  fontSize: FONTS.body, fontFace: FONTS.face, color: COLORS.body, valign: "top",
  paraSpaceAfter: 12
});

// In-slide citation
slide.addText("Administrative earnings records, Social Security Administration (accessed 2024)", {
  x: MARGIN, y: 5.15, w: 9.0, h: 0.3,
  fontSize: FONTS.cite, fontFace: FONTS.face, color: COLORS.muted
});
```

## 6. Discussion / Implications Slide

```javascript
// Action title
slide.addText("Results support a skill-formation pathway: cognitive scores, not schooling, carry the effect", {
  x: MARGIN, y: 0.2, w: 9.0, h: 0.9,
  fontSize: FONTS.title, fontFace: FONTS.face, color: COLORS.primary, bold: true, valign: "top"
});

// Interpretation
slide.addText("Interpretation", {
  x: MARGIN, y: 1.2, w: 9.0, h: 0.35,
  fontSize: FONTS.sectionHeader, fontFace: FONTS.face, color: COLORS.accent, bold: true, valign: "top"
});

slide.addText([
  { text: "Fits skill complementarity: early gains compound (Cunha & Heckman 2007)", options: { bullet: true, breakLine: true } },
  { text: "Schooling effect falls to zero given age-8 scores (Appendix C)", options: { bullet: true, breakLine: true } },
], {
  x: MARGIN, y: 1.6, w: 9.0, h: 1.3,
  fontSize: FONTS.body, fontFace: FONTS.face, color: COLORS.body, valign: "top",
  paraSpaceAfter: 10
});

// Main limitation — address it directly
slide.addText("Main limitation", {
  x: MARGIN, y: 3.0, w: 9.0, h: 0.35,
  fontSize: FONTS.sectionHeader, fontFace: FONTS.face, color: COLORS.accent, bold: true, valign: "top"
});

slide.addText([
  { text: "External validity: ", options: { bold: true, breakLine: false } },
  { text: "three U.S. counties only", options: { breakLine: true } },
  { text: "Partial identification: ", options: { bold: true, breakLine: false } },
  { text: "no earnings records for 11% of cohort (Appendix D)", options: { breakLine: true } },
], {
  x: MARGIN, y: 3.4, w: 9.0, h: 1.3,
  fontSize: FONTS.body, fontFace: FONTS.face, color: COLORS.body, valign: "top",
  paraSpaceAfter: 10
});
```

## 7. Conclusions Slide

```javascript
// Dark background treatment — mirrors the title slide (sandwich structure)
slide.background = { color: COLORS.primary };

// "Conclusions" label
slide.addText("Conclusions", {
  x: MARGIN, y: 0.25, w: 9.0, h: 0.45,
  fontSize: 20, fontFace: FONTS.face, color: "A0BBDD", bold: false, align: "left"
});

// Key takeaways — numbered for easy reference during Q&A
slide.addText([
  { text: "1. Early childhood effects are persistent: ", options: { bold: true, breakLine: false } },
  { text: "a significant earnings premium is detectable at age 35, 30 years after treatment.", options: { breakLine: true } },
  { text: "2. Effects are largest for the most disadvantaged: ", options: { bold: true, breakLine: false } },
  { text: "the Q1 earnings premium (28%) is 3.5× the Q4 effect (8%).", options: { breakLine: true } },
  { text: "3. The pathway is cognitive, not schooling-mediated: ", options: { bold: true, breakLine: false } },
  { text: "consistent with skill complementarity models.", options: { breakLine: true } },
], {
  x: MARGIN, y: 0.85, w: 9.0, h: 3.5,
  fontSize: FONTS.body + 1, fontFace: FONTS.face, color: "FFFFFF", valign: "top",
  paraSpaceAfter: 20
});

// Contact + link
slide.addText("jane.smith@university.edu  |  Working paper: bit.ly/smith2025", {
  x: MARGIN, y: 4.8, w: 7.0, h: 0.4,
  fontSize: 14, fontFace: FONTS.face, color: "A0BBDD", align: "left"
});

// Optional QR code (add as image)
// slide.addImage({ path: "qr_preprint.png", x: 8.5, y: 4.5, w: 0.9, h: 0.9 });
```

## 8. Section Divider (for decks > 15 slides)

```javascript
// Use same dark treatment as title/conclusions
slide.background = { color: "1A3A5C" };  // Slightly lighter navy for variety

// Section number / label
slide.addText("Part 2", {
  x: MARGIN, y: 1.8, w: 9.0, h: 0.4,
  fontSize: 16, fontFace: FONTS.face, color: "7BAFD4", bold: false, align: "left"
});

// Section title
slide.addText("Empirical Strategy", {
  x: MARGIN, y: 2.2, w: 9.0, h: 1.0,
  fontSize: 36, fontFace: FONTS.face, color: "FFFFFF", bold: true, align: "left"
});

```

## 9. Breadcrumb Bar (optional, for long talks)

```javascript
// Add to each slide after the title is set
const sections = ["Motivation", "Data", "Strategy", "Results", "Discussion"];
const currentSection = "Results";  // Changes per slide

const barY = 0.0;
const barH = 0.28;

// Background bar
slide.addShape(pres.ShapeType.rect, {
  x: 0, y: barY, w: 10, h: barH,
  fill: { color: "F0F4F8" }, line: { color: "F0F4F8" }
});

// Section labels
const sectionW = 10 / sections.length;
sections.forEach((section, i) => {
  const isActive = section === currentSection;
  slide.addText(section, {
    x: i * sectionW, y: barY, w: sectionW, h: barH,
    fontSize: 10, fontFace: FONTS.face,
    color: isActive ? COLORS.accent : COLORS.muted,
    bold: isActive,
    align: "center", valign: "middle"
  });
  // Active section underline
  if (isActive) {
    slide.addShape(pres.ShapeType.rect, {
      x: i * sectionW + sectionW * 0.1, y: barY + barH - 0.04, w: sectionW * 0.8, h: 0.04,
      fill: { color: COLORS.accent }
    });
  }
});

// Move the title and the top of the content down by barH, and make the content barH shorter.
// Keep the citation line where it is, so it stays inside the slide.
```

## 10. References Slide

```javascript
slide.background = { color: COLORS.bg };

slide.addText("References", {
  x: MARGIN, y: 0.2, w: 9.0, h: 0.5,
  fontSize: 24, fontFace: FONTS.face, color: COLORS.primary, bold: true, valign: "top"
});

const refs = [
  "Cunha, F. & Heckman, J.J. (2007). The Technology of Skill Formation. American Economic Review, 97(2), 31–47.",
  "Heckman, J.J., Moon, S.H., Pinto, R., Savelyev, P.A., & Yavitz, A. (2013). The Rate of Return to the HighScope Perry Preschool Program. Journal of Public Economics, 94(1), 114–128.",
  "Smith, J. & Doe, J. (2025). Long-Run Returns to Early Childhood Intervention: Evidence from a Randomized Trial. Working paper.",
];

const refItems = refs.flatMap((r, i) => [
  { text: r, options: { breakLine: true } },
  ...(i < refs.length - 1 ? [{ text: "", options: { breakLine: true } }] : [])
]);

slide.addText(refItems, {
  x: MARGIN, y: 0.85, w: 9.0, h: 4.5,
  fontSize: 13, fontFace: FONTS.face, color: COLORS.body, valign: "top",
  paraSpaceAfter: 8
});
```

## 11. Appendix Slide

```javascript
// Appendix label — muted to distinguish from main deck
slide.addText("Appendix B — Robustness Checks", {
  x: MARGIN, y: 0.15, w: 9.0, h: 0.4,
  fontSize: 14, fontFace: FONTS.face, color: COLORS.muted, bold: false, italic: true
});

// Action title (still required — appendix slides also use action titles)
slide.addText("Earnings effect is stable across bandwidth choices and polynomial specifications", {
  x: MARGIN, y: 0.6, w: 9.0, h: 0.75,
  fontSize: FONTS.title - 2, fontFace: FONTS.face, color: COLORS.primary, bold: true, valign: "top"
});

// Content follows normal slide patterns
```
