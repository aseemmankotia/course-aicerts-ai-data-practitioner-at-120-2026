## Chapter 11: Data Storytelling and Dashboard Design — Practice Questions

**Q1.** A dashboard needs to show how monthly revenue has changed over the past 24 months. Which chart type BEST communicates this trend to a business audience?

A) Pie chart with 24 slices
B) Stacked bar chart with no axis labels
C) Line chart with time on the x-axis
D) 3D bar chart rotated for visual interest

<details>
<summary>Answer</summary>

**Correct: C**

Line charts are the standard choice for showing continuous change over time because the eye naturally tracks slope and direction.

**Why the others are wrong:**
- Pie charts are for part-to-whole comparisons at a single point in time, not trends — 24 slices would also be unreadable.
- Stacked bars without labels hide the actual values and make trend direction hard to read.
- 3D effects distort the perceived height/value of bars and are considered chart junk; they add no analytical value.

</details>

---

**Q2.** A stakeholder wants to compare market share across 5 competing products at a single point in time, where the shares sum to 100%. Which chart is MOST appropriate?

A) Line chart
B) Scatter plot
C) Bar chart or pie chart showing part-to-whole proportions
D) Heat map with no legend

<details>
<summary>Answer</summary>

**Correct: C**

When values represent parts of a single whole at one moment, a bar chart (preferred for precision) or pie chart (acceptable for ≤5-6 categories) correctly conveys proportion.

**Why the others are wrong:**
- Line charts imply a continuous sequence or trend, which doesn't apply to a single snapshot of 5 unrelated categories.
- Scatter plots show relationships between two numeric variables, not part-to-whole proportions.
- A heat map without a legend fails the 'avoid chart junk / ensure interpretability' principle — the audience can't decode color meaning.

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q3.** A chart shows company profit growing from $9.8M to $10.2M, but the y-axis is truncated to start at $9.5M, making the increase look like a 300% jump visually. What is this an example of?

A) Correct use of a logarithmic scale
B) Appropriate zooming for better readability
C) A valid data-ink ratio reduction technique
D) A misleading visualization caused by axis truncation

<details>
<summary>Answer</summary>

**Correct: D**

Truncating the y-axis to not start at zero (for bar/area-style magnitude comparisons) exaggerates the visual difference between values, misleading the audience about the true scale of change.

**Why the others are wrong:**
- A logarithmic scale is a legitimate technique for data spanning several orders of magnitude, but that's not what's described here — this is an unexplained linear truncation.
- Zooming in on a line chart trend can be acceptable with clear axis labeling and disclosure, but silently truncating to exaggerate magnitude is misleading, not appropriate.
- Data-ink ratio reduction (Tufte) is about removing non-essential visual elements, not distorting the axis scale.

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q4.** Which sequence correctly follows the recommended narrative structure for a data story presented to executives?

A) Recommendation, then insight, then context
B) Context, then insight, then recommendation
C) Insight, then recommendation, then raw data appendix only
D) All charts first, then a single summary sentence at the end

<details>
<summary>Answer</summary>

**Correct: B**

The standard narrative arc is: Context (why this matters / the setup), Insight (what the data shows), Recommendation (the action to take) — this mirrors how decision-makers process information.

**Why the others are wrong:**
- Leading with the recommendation before establishing context confuses the audience about why the recommendation matters.
- Skipping the context and omitting a clear recommendation leaves the audience without an actionable next step.
- Front-loading charts without framing forces the audience to derive the narrative themselves, which is inefficient for non-technical stakeholders.

</details>

---

**Q5.** A dashboard uses heavy gridlines, drop shadows on every bar, a background image, and multiple font styles. A reviewer flags this as a problem. What principle is being violated?

A) The narrative structure principle, because no recommendation was given
B) The data-ink ratio principle — unnecessary decoration (chart junk) distracts from the data
C) The color accessibility principle
D) The principle of truncated axes

<details>
<summary>Answer</summary>

**Correct: B**

Edward Tufte's data-ink ratio principle states that every visual element should either represent data or support interpretation; decorative elements like shadows, backgrounds, and excessive gridlines are 'chart junk' that reduce clarity.

**Why the others are wrong:**
- Narrative structure concerns the story flow (context/insight/recommendation), not visual clutter.
- Color accessibility is a separate concern about palette choice for colorblind users, not decoration overload.
- Truncated axes relate to misleading scale, not visual clutter.

</details>

---

**Q6.** Approximately 8% of men have some form of red-green color blindness. What design decision should a dashboard creator make to account for this?

A) Use red and green exclusively to indicate good/bad status since it's the most intuitive pairing
B) Avoid relying on red/green alone for meaning — pair color with shape, labels, or use a colorblind-safe palette (e.g., blue/orange)
C) Remove all color from the dashboard entirely
D) Only use red and green but increase the saturation

<details>
<summary>Answer</summary>

**Correct: B**

Accessible design pairs color with a secondary encoding (icons, labels, patterns) or uses a colorblind-safe palette such as blue/orange, which is distinguishable across common forms of color blindness.

**Why the others are wrong:**
- Red/green alone is precisely the problematic combination for the most common form of color blindness (deuteranopia/protanopia).
- Removing all color is unnecessarily restrictive and reduces the dashboard's communicative power.
- Increasing saturation does not fix the underlying hue confusion for red-green color blindness.

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q7.** A junior analyst wants to put 25 KPIs on a single executive dashboard view to 'show everything available.' What is the BEST design feedback to give?

A) Reduce to a focused set of the most decision-relevant KPIs for that view, moving the rest to a drill-down or secondary page
B) Approve it — more data always leads to better decisions
C) Replace all KPIs with a single pie chart
D) Keep all 25 KPIs but remove the axis labels to save space

<details>
<summary>Answer</summary>

**Correct: A**

Dashboard design principles favor focused, audience-relevant views; overloading a single screen increases cognitive load and obscures the key insight. Secondary details belong in drill-downs.

**Why the others are wrong:**
- More data on screen does not equal better decisions — it increases cognitive load and dilutes focus on what matters.
- A single pie chart cannot represent 25 distinct KPIs meaningfully.
- Removing axis labels to save space harms interpretability and is a chart-junk anti-pattern, not a fix for overcrowding.

</details>

---

**Q8.** When presenting a quarterly performance story to a non-technical audience, which approach best supports comprehension?

A) Show the raw SQL query and full dataset first, then explain the conclusion
B) Use as many statistical terms as possible to demonstrate rigor
C) Lead with the key insight and recommendation, using simple visuals, and keep technical/methodology details in an appendix
D) Present every chart generated during analysis, in the order they were created

<details>
<summary>Answer</summary>

**Correct: C**

For non-technical audiences, the story should foreground the business insight and recommended action with simple, clear visuals; supporting technical detail belongs in an appendix for those who want to dig deeper.

**Why the others are wrong:**
- Raw SQL and full datasets overwhelm non-technical stakeholders and bury the actionable insight.
- Heavy statistical jargon obscures meaning rather than building trust with a non-technical audience.
- Presenting charts in analysis order (exploratory order) rather than narrative order forces the audience to piece together the story themselves.

</details>

---

