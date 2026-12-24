## Chapter 1: Data Science Foundations & the AT-120 Exam Blueprint — Practice Questions

**Q1.** A retail company wants to reduce customer churn. The team has already met with stakeholders and defined the business objective as 'reduce churn by 15% in 6 months.' According to CRISP-DM, what is the NEXT stage they should perform?

A) Data Understanding
B) Data Preparation
C) Modeling
D) Deployment

<details>
<summary>Answer</summary>

**Correct: A**

CRISP-DM order is Business Understanding → Data Understanding → Data Preparation → Modeling → Evaluation → Deployment. Business Understanding was just completed, so Data Understanding (collecting and exploring available data) is next.

**Why the others are wrong:**
- Data Preparation (cleaning/transforming) comes AFTER Data Understanding, not before it.
- Modeling requires prepared data and is three stages away.
- Deployment is the final stage, far too early at this point.

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q2.** A startup has very messy, undocumented data sources and wants a lightweight, practitioner-oriented framework focused on the technical steps of acquiring and cleaning data rather than formal business sign-off stages. Which lifecycle model BEST fits this need?

A) CRISP-DM
B) Waterfall SDLC
C) OSEMN
D) ITIL Service Lifecycle

<details>
<summary>Answer</summary>

**Correct: C**

OSEMN (Obtain, Scrub, Explore, Model, iNterpret) is a practitioner-centric, technically-focused lifecycle that skips formal business-understanding governance stages and emphasizes data acquisition and cleaning.

**Why the others are wrong:**
- CRISP-DM includes formal Business Understanding and Deployment stages, which the startup doesn't need here.
- Waterfall SDLC is a software engineering model, not a data science lifecycle.
- ITIL is an IT service management framework, unrelated to data science workflows.

</details>

---

**Q3.** A company has a trained fraud-detection model that performs well in testing. They now need someone to containerize the model, build a CI/CD pipeline, and expose it as a low-latency REST API in production. Which role is PRIMARILY responsible for this work?

A) ML Engineer
B) Data Analyst
C) Data Scientist
D) Business Intelligence Developer

<details>
<summary>Answer</summary>

**Correct: A**

ML Engineers specialize in productionizing models: containerization, CI/CD, API serving, and monitoring — bridging data science and software engineering.

**Why the others are wrong:**
- Data Analysts focus on reporting and descriptive insights, not production deployment.
- Data Scientists typically build and validate the model but hand off production engineering to ML Engineers.
- BI Developers build dashboards and reports, not ML serving infrastructure.

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q4.** Which task is MOST typically owned by a Data Engineer rather than a Data Scientist?

A) Building and maintaining ETL pipelines that feed a data warehouse
B) Selecting the evaluation metric for a classification model
C) Tuning hyperparameters of a gradient boosting model
D) Writing the final business insight summary for executives

<details>
<summary>Answer</summary>

**Correct: A**

Data Engineers build and maintain the data infrastructure (ETL/ELT pipelines, warehouses, pipelines) that data scientists and analysts rely on.

**Why the others are wrong:**
- Metric selection is a modeling decision made by the Data Scientist.
- Hyperparameter tuning is core Data Scientist/ML Engineer work, not data engineering.
- Summarizing business insights is typically a Data Analyst or Data Scientist task.

</details>

---

**Q5.** A company wants a dashboard showing last quarter's sales trends by region, updated weekly, with no predictive component. Which discipline BEST describes this work?

A) Machine Learning
B) Deep Learning
C) Business Intelligence
D) Data Science research

<details>
<summary>Answer</summary>

**Correct: C**

BI focuses on descriptive, historical reporting (what happened) via dashboards and OLAP, not prediction — exactly what's described.

**Why the others are wrong:**
- Machine Learning involves predictive or pattern-learning tasks, not present here.
- Deep Learning is a specialized ML subfield for complex pattern recognition, overkill and irrelevant.
- Data Science research implies exploratory/predictive investigation, not simple reporting.

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q6.** On the AT-120 exam, how many questions must you answer, and what is the minimum passing score?

A) 50 questions in 90 minutes, 70% to pass
B) 40 questions in 60 minutes, 80% to pass
C) 60 questions in 120 minutes, 65% to pass
D) 50 questions in 60 minutes, 75% to pass

<details>
<summary>Answer</summary>

**Correct: A**

AT-120 consists of 50 questions, a 90-minute time limit, and a 70% passing threshold (35/50 correct).

**Why the others are wrong:**
- Wrong question count, time, and threshold — these numbers don't match AT-120's blueprint.
- 60 questions and 120 minutes do not match the published exam format.
- Time limit of 60 minutes and 75% threshold are incorrect for AT-120.

</details>

---

**Q7.** In CRISP-DM, which stage occurs IMMEDIATELY after Modeling and BEFORE Deployment?

A) Data Preparation
B) Evaluation
C) Business Understanding
D) Data Understanding

<details>
<summary>Answer</summary>

**Correct: B**

CRISP-DM's six stages run: Business Understanding → Data Understanding → Data Preparation → Modeling → Evaluation → Deployment. Evaluation checks the model against business objectives before deployment.

**Why the others are wrong:**
- Data Preparation occurs before Modeling, not after.
- Business Understanding is the first stage, not adjacent to Modeling.
- Data Understanding also precedes Data Preparation and Modeling.

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q8.** Which statement BEST distinguishes AI/ML from traditional Data Science within the overall workflow?

A) AI/ML only applies to unstructured data; Data Science only applies to structured data
B) AI/ML is a subset of Data Science focused on building predictive/learning models, while Data Science also includes descriptive analysis, data wrangling, and reporting
C) Data Science is a subset of AI/ML limited to neural networks
D) There is no meaningful distinction — the terms are interchangeable in industry and on the exam

<details>
<summary>Answer</summary>

**Correct: B**

Data Science is the broader discipline encompassing the full lifecycle (business understanding, data wrangling, descriptive stats, reporting), while AI/ML is a specific toolset/subset used in the modeling stage to learn patterns and make predictions.

**Why the others are wrong:**
- Data type (structured/unstructured) does not define the AI/ML vs Data Science boundary.
- This reverses the relationship — Data Science is the broader field, not a subset of AI/ML.
- The exam explicitly tests this distinction, so treating them as interchangeable is a tested wrong assumption.

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

