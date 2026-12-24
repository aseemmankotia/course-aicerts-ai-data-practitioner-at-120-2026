## Chapter 7: Using GenAI Tools to Accelerate Analysis — Practice Questions

**Q1.** An analyst pastes a company's unreleased quarterly revenue table into a public LLM chat tool to generate a trend summary for an internal report. What is the PRIMARY risk of this action?

A) Confidential data may be retained or exposed through the third-party tool, violating data privacy policy
B) The LLM will take too long to respond to large tables
C) The LLM cannot format tables correctly
D) The summary will always be mathematically incorrect

<details>
<summary>Answer</summary>

**Correct: A**

Pasting proprietary/confidential data into a public GenAI tool risks it being logged, used for model training, or exposed outside the organization's controlled environment — a data privacy and governance violation.

**Why the others are wrong:**
- Response time is an operational inconvenience, not the primary risk tested by the exam
- Formatting is a minor usability issue, not the core concern
- Incorrectness is possible but not guaranteed — the privacy exposure risk exists regardless of accuracy

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q2.** A student asks an LLM for the exact unemployment rate reported last month in a specific country. The LLM provides a confident, specific percentage. What should the student do before using this figure in a report?

A) Trust it because the LLM stated it with confidence
B) Use it immediately since LLMs are trained on large datasets
C) Verify the figure against an official, current source before using it
D) Round the number to make it sound more credible

<details>
<summary>Answer</summary>

**Correct: C**

LLMs can hallucinate specific statistics, especially time-sensitive data beyond their training cutoff. Any AI-generated statistic must be verified against an authoritative current source before use.

**Why the others are wrong:**
- Confidence in tone is not correlated with factual accuracy in LLM output
- Large training data does not guarantee the specific recent figure is correct or current
- Rounding does not address the underlying verification problem

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q3.** A data analyst wants an LLM to generate a Python script that calculates monthly churn rate from a dataset with specific column names (customer_id, signup_date, cancel_date). Which prompting approach is MOST likely to produce accurate, usable code?

A) Ask the LLM to 'write code to calculate churn' with no further detail
B) Ask the LLM to guess the column names based on common conventions
C) Request the code in a language the analyst does not use, for faster response
D) Provide the exact column names, data types, desired output format, and a sample row, then ask for the code

<details>
<summary>Answer</summary>

**Correct: D**

Specific context — exact schema, data types, sample data, and desired output — reduces ambiguity and hallucination, producing code that matches the real dataset structure.

**Why the others are wrong:**
- A vague prompt forces the LLM to guess structure, increasing the chance of mismatched column names
- Guessed column names are unlikely to match the real dataset, causing runtime errors
- Using an unfamiliar language prevents the analyst from verifying the code's correctness

</details>

---

**Q4.** Which tool category BEST describes GitHub Copilot's primary function for a data analyst writing exploratory data analysis (EDA) scripts?

A) An AI pair-programming assistant that suggests code completions inside an IDE
B) A natural-language-to-SQL query translator for business users
C) A dashboarding tool for visualizing EDA results
D) A data warehouse used to store query results

<details>
<summary>Answer</summary>

**Correct: A**

GitHub Copilot is an AI-assisted code generation tool embedded in IDEs that suggests and completes code in real time.

**Why the others are wrong:**
- Natural-language-to-SQL describes tools like text-to-SQL assistants, not Copilot's core IDE function
- Copilot does not render dashboards or visualizations
- Copilot is not a data storage system

</details>

---

**Q5.** A business user with no SQL experience wants to ask 'Which product category had the highest sales last quarter?' and get a query run against the company database. Which type of GenAI tool is BEST suited for this task?

A) A general-purpose chat LLM with no database connection
B) A code-completion plugin inside a developer's IDE
C) A natural-language-to-SQL tool connected to the company's database schema
D) An image-generation model

<details>
<summary>Answer</summary>

**Correct: C**

Natural-language-to-SQL tools translate plain English into executable SQL against a connected schema, making them designed exactly for this scenario.

**Why the others are wrong:**
- A disconnected LLM cannot query real company data and would likely hallucinate results
- IDE code-completion tools assist developers writing code, not business users asking questions
- Image generation is unrelated to querying structured data

</details>

---

**Q6.** When using an AI-assisted code generation tool to write a data cleaning script, which practice provides the BEST verification that the generated code is correct?

A) Trusting the code because it runs without syntax errors
B) Asking the same LLM again whether its own code is correct
C) Skipping verification if the code looks well-formatted
D) Running the code on a known sample dataset and manually checking output against expected results

<details>
<summary>Answer</summary>

**Correct: D**

Running the code against a known sample with expected results tests actual logic correctness, not just syntax validity.

**Why the others are wrong:**
- Error-free execution only confirms syntax validity, not logical correctness
- An LLM self-checking its own output is unreliable and can confidently affirm incorrect code
- Formatting has no bearing on logical correctness

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q7.** A prompt asks an LLM: 'Generate a SQL query to find the top 10 customers by total spend, using table orders(customer_id, amount) and customers(customer_id, name).' Why does including the exact table and column names improve the result over a vague prompt?

A) It makes the response generate faster
B) It reduces the likelihood of the LLM inventing column or table names that don't exist (hallucination)
C) It guarantees the query will run with zero errors every time
D) It is required by GenAI tool licensing terms

<details>
<summary>Answer</summary>

**Correct: B**

Providing exact schema details constrains the LLM's output space, reducing hallucinated identifiers that don't match the real database.

**Why the others are wrong:**
- Response speed is unrelated to prompt specificity
- No prompt technique guarantees zero errors; verification is still required
- Licensing terms have nothing to do with prompt content

</details>

---

**Q8.** What is 'hallucination' in the context of large language models?

A) A visual glitch in the LLM's user interface
B) The model refusing to answer a prompt
C) The model generating plausible-sounding but factually incorrect or fabricated information
D) A technique used to train the model faster

<details>
<summary>Answer</summary>

**Correct: C**

Hallucination refers to an LLM producing confident, coherent output that is factually wrong or entirely fabricated — a core limitation tested on the exam.

**Why the others are wrong:**
- This describes a UI bug, unrelated to the term
- Refusal to answer is a safety behavior, not hallucination
- This describes a training technique, not an output limitation

</details>

---

