## Chapter 11 Cheat Sheet: Data Storytelling & Dashboard Design (Exam Weight: 6%)

### Chart Selection Rules
| Data Relationship | Correct Chart | Avoid |
|---|---|---|
| Trend over time | Line chart | Pie chart |
| Comparison across categories | Bar chart | 3D bar, pie (>6 slices) |
| Part-to-whole, single snapshot, ≤5-6 categories | Bar or pie chart | Line chart |
| Relationship between 2 numeric variables | Scatter plot | Bar chart |
| Density/intensity across 2 dimensions | Heat map (with legend) | Heat map w/o legend |

**Exam rule of thumb:** If the question mentions "over time" → line chart. If it mentions "compare categories" → bar chart. If it mentions "parts of 100%" → bar/pie. If chart has no legend/labels → it's the wrong answer.

### Narrative Structure (heavily tested)
1. **Context** — why this matters, the situation/setup
2. **Insight** — what the data actually shows
3. **Recommendation** — the specific action to take

Exam traps: options that start with the recommendation, skip context, or end without an action are wrong.

### Avoiding Misleading Visualizations (heavily tested)
- **Truncated axis**: starting a bar chart's y-axis above zero exaggerates differences → misleading. Bar charts should start at 0.
- Line charts can start above zero for trend focus, but must be clearly disclosed/labeled.
- Dual-axis charts with mismatched scales can imply false correlation — label both axes clearly.
- 3D effects distort perceived magnitude — never use for comparison charts.

### Chart Junk / Data-Ink Ratio (Tufte)
Remove: drop shadows, background images, unnecessary gridlines, redundant legends, decorative 3D.
Keep: only elements that encode or clarify data.

### Dashboard Design Principles
- Focus each view on a small set of decision-relevant KPIs (~5-9); push detail to drill-downs.
- Group related metrics; use consistent color/scale across the dashboard.
- Design for the audience's decision, not for showing all available data.

### Accessibility
- ~8% of men have red-green color blindness.
- Never encode meaning with red/green alone — pair with icons/labels or use blue/orange palettes.

### Presenting to Non-Technical Audiences
- Lead with insight + recommendation, not methodology.
- Keep raw data/SQL/statistical detail in an appendix.
- Use plain language; avoid unnecessary jargon.

### Quick Exam Traps
- 'Show everything on one screen' → always wrong.
- 'Start y-axis above zero for a bar chart with no disclosure' → misleading, always wrong.
- 'Lead with recommendation before context' → wrong narrative order.
- Pie chart with >6 slices or used for a time trend → wrong chart choice.
