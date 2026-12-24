## Chapter 11: Data Storytelling and Dashboard Design — Flashcards

| # | Front (Question) | Back (Answer) |
|---|-----------------|---------------|
| 1 | Best chart type for showing a trend over time (e.g., monthly revenue, 24 months)? | Line chart. Exam tip: continuous time-series data = line chart; discrete categorical comparison = bar chart. |
| 2 | When is a pie chart acceptable vs. a bar chart? | Pie chart: only for part-to-whole, single point in time, ≤5-6 categories. Bar chart: preferred for precise comparison, any number of categories. Exam tip: bar charts are almost always the 'safer' correct answer. |
| 3 | What is 'chart junk'? | Unnecessary decorative elements (3D effects, shadows, background images, excess gridlines) that don't encode data and distract from it. Tufte's data-ink ratio principle says to remove it. |
| 4 | What is the data-ink ratio principle (Tufte)? | Maximize the proportion of ink/pixels used to represent actual data vs. decoration. Exam tip: every non-data visual element is a candidate for removal. |
| 5 | Standard narrative structure for a data story? | Context (setup) → Insight (what the data shows) → Recommendation (action). Exam tip: exam options that lead with the recommendation before context are wrong. |
| 6 | What visual problem does a truncated (non-zero-start) y-axis cause on a magnitude comparison chart? | It exaggerates the apparent difference between values, misleading viewers about the true scale of change. Exam tip: bar charts should generally start the y-axis at zero. |
| 7 | When IS it acceptable to not start a y-axis at zero? | On line charts tracking a trend where the absolute zero point isn't meaningful — but it must be clearly labeled/disclosed to avoid misleading the audience. |
| 8 | Approx. what % of men have red-green color blindness, and why does this matter for dashboards? | ~8% of men. Avoid using red/green alone to encode meaning — pair color with labels/icons or use a colorblind-safe palette like blue/orange. |
| 9 | Dashboard design best practice for number of KPIs on a single executive view? | Keep it focused — a small set of decision-relevant KPIs (commonly cited guidance: roughly 5-9). Push additional detail to drill-down/secondary pages. Exam tip: 'show everything on one screen' is always the wrong answer. |
| 10 | How should a story be structured for a non-technical audience? | Lead with insight + recommendation using simple visuals; keep methodology/raw data in an appendix. Exam tip: raw SQL/full datasets presented first is always a wrong-answer trap. |
| 11 | Scatter plot — when is it the correct choice? | Use to show the relationship/correlation between two numeric variables. Exam tip: don't confuse with part-to-whole or time-series questions — those point to pie/bar or line charts instead. |
| 12 | Heat map — key design requirement to avoid being 'chart junk'? | Must include a clear legend/color scale so the audience can decode meaning. Without a legend, a heat map is decorative, not informative. |
