# Chapter 1 Cheat Sheet: Data Science Foundations

## Exam Format (Memorize These Numbers)
| Item | Value |
|---|---|
| Questions | 50 |
| Time limit | 90 minutes |
| Passing score | 70% (35/50) |
| Prerequisites | Basic Python + high-school stats |
| Domain weight (Ch.1) | 5% |

## CRISP-DM (6 Stages, Iterative)
1. Business Understanding — define goals, success criteria
2. Data Understanding — collect, explore available data
3. Data Preparation — clean, transform, feature engineer
4. Modeling — select/train algorithms
5. Evaluation — validate against business objectives
6. Deployment — ship to production, monitor

**Exam trap:** Stages loop back — it's NOT strictly linear.

## OSEMN (5 Stages, Practitioner-Focused)
1. **O**btain — acquire data
2. **S**crub — clean data
3. **E**xplore — EDA, visualization
4. **M**odel — build/train
5. i**N**terpret — communicate results

**Exam trap:** No formal business sign-off or deployment stage like CRISP-DM.

## CRISP-DM vs OSEMN
| Feature | CRISP-DM | OSEMN |
|---|---|---|
| Business stage | Explicit | Absent |
| Deployment stage | Explicit | Absent |
| Orientation | Process/governance | Technical/practitioner |
| Iteration | Explicitly cyclical | Looser |

## Roles Comparison
| Role | Focus | Key Output |
|---|---|---|
| Data Engineer | ETL, pipelines, infrastructure | Clean, accessible data |
| Data Analyst | Descriptive reporting | Dashboards, trend reports |
| Data Scientist | Predictive modeling, stats | Trained models, insights |
| ML Engineer | Productionization | Deployed APIs, CI/CD, monitoring |

**Exam trap:** Don't confuse Analyst (descriptive, no modeling) with Data Scientist (predictive modeling).

## BI vs AI/ML vs Data Science
| Concept | Question Answered | Example |
|---|---|---|
| BI | What happened? | Sales dashboard |
| AI/ML | What will happen? | Churn prediction model |
| Data Science | Umbrella: wrangling + stats + ML + reporting | Full lifecycle |

**Exam trap:** AI/ML is a SUBSET of Data Science (used in Modeling stage), not a synonym for it.

## Where AI/ML Fits
AI/ML lives inside the **Modeling** stage (CRISP-DM) or **Model** stage (OSEMN) — it is a tool within the lifecycle, not the entire lifecycle itself.
