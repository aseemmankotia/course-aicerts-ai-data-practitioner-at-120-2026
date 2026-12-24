## Chapter 7 Cheat Sheet: GenAI Tools for Deriving Insights (6% of exam)

### Core GenAI Tool Categories
| Tool Type | Example | Use Case | Key Limitation |
|---|---|---|---|
| General chat LLM | ChatGPT, Claude, Gemini | EDA brainstorming, summarization, explaining stats | No access to private data unless given; can hallucinate |
| AI code assistant | GitHub Copilot | Code completion/generation in IDE | Suggests code, doesn't guarantee correctness |
| NL-to-SQL tool | Schema-connected query assistant | Business users querying real DB in plain English | Only as good as schema context given |

### Three Heavily Tested Risk Areas
1. **Trusting AI stats without verification** — LLMs hallucinate confident, specific numbers. Always cross-check against authoritative sources.
2. **Prompting for code generation** — vague prompts → hallucinated column/table names. Always supply exact schema, data types, sample rows.
3. **Proprietary/private data limitations** — public LLM tools may retain/expose data; use enterprise-controlled instances for sensitive data.

### Prompting Checklist for Accurate Code Generation
- Exact table/column names
- Data types
- Sample row(s)
- Desired output format
- Edge cases to handle (nulls, duplicates)

### Verification Workflow (Mandatory Before Using AI Output)
1. Run code against known sample data
2. Compare output to manually expected result
3. Cross-check any cited statistic against an authoritative source
4. Never rely on the LLM to self-validate its own answer

### Hallucination vs. Outdated Data — Key Distinction
- **Hallucination:** model fabricates plausible-but-false info (wrong by design flaw)
- **Outdated data:** model lacks knowledge of events/figures after its training cutoff (wrong by staleness)
- Both require the same fix: **independent verification**

### Responsible Use Rule of Thumb
If data is confidential/proprietary → do NOT paste into a public consumer GenAI chat tool. Use an enterprise/private-deployment GenAI tool with data governance controls, or anonymize data first.

### Exam Trap Patterns
- Question shows LLM giving a *confident, specific* number → correct answer is almost always "verify before using," not "trust it."
- Question shows analyst pasting internal/confidential data into public tool → correct answer flags **privacy risk**, not performance/formatting issues.
- Question about code gen prompt quality → correct answer always favors **specific schema/context**, never vague prompts.
