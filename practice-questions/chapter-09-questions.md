## Chapter 9: Advanced Machine Learning Techniques — Practice Questions

**Q1.** A deep decision tree achieves 99% training accuracy but only 65% validation accuracy. Which technique is MOST effective at reducing this variance problem?

A) Boosting (AdaBoost) — sequentially reweight misclassified samples
B) Increase max_depth further to capture more patterns
C) Remove all regularization to let the tree fit freely
D) Bagging (Random Forest) — average many trees trained on bootstrap samples

<details>
<summary>Answer</summary>

**Correct: D**

Bagging trains multiple decorrelated trees on bootstrap samples and averages their predictions, directly reducing variance — the exact problem shown (overfitting/high variance).

**Why the others are wrong:**
- Boosting primarily reduces bias by sequentially correcting errors; applied to an already overfit model it can increase variance further.
- Increasing depth increases model complexity, which increases variance, worsening the overfit.
- Removing regularization removes the only mechanism limiting overfitting, making variance worse.

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q2.** A data scientist wants a linear regression model where many weak feature coefficients become EXACTLY zero, effectively performing automatic feature selection. Which regularization should be used?

A) L2 (Ridge) regularization
B) L1 (Lasso) regularization
C) Elastic Net with alpha set to pure L2 weighting
D) No regularization, rely on raw coefficients

<details>
<summary>Answer</summary>

**Correct: B**

L1 penalizes the sum of absolute coefficient values, which geometrically drives weak coefficients to exactly zero, producing a sparse model used for feature selection.

**Why the others are wrong:**
- L2 penalizes squared coefficients, shrinking them toward zero but almost never to exactly zero.
- Pure L2 weighting in Elastic Net behaves like Ridge, same shrink-but-not-zero issue.
- No regularization keeps all features and typically overfits on noisy/correlated data.

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q3.** A team trains a model on 1,000 samples and wants a robust estimate of generalization performance without permanently sacrificing a large validation set. Which approach should they use?

A) k-fold cross-validation (k=5 or k=10)
B) A single 80/20 train/test split
C) Train on all 1,000 samples with no validation step
D) Leave-one-out cross-validation (k=1000) as the default choice

<details>
<summary>Answer</summary>

**Correct: A**

k-fold CV (typically k=5 or k=10) rotates the validation fold across the full dataset, giving a lower-variance performance estimate while every sample is used for both training and validation across folds.

**Why the others are wrong:**
- A single split gives a high-variance, one-shot estimate and permanently withholds 20% of data from training.
- No validation step means generalization performance cannot be estimated at all.
- LOOCV (k=n) is computationally expensive and produces a high-variance estimate across folds; it is not the standard default compared to k=5/10.

</details>

---

**Q4.** A gradient boosting model is configured for 1,000 boosting rounds. Training loss approaches zero, but validation loss starts increasing after round 200. Which configuration change directly addresses this?

A) Configure early stopping based on validation loss
B) Increase n_estimators (boosting rounds) beyond 1,000
C) Switch the algorithm to bagging after round 200
D) Increase the learning_rate to speed up convergence

<details>
<summary>Answer</summary>

**Correct: A**

Early stopping monitors validation loss and halts training once it stops improving (around round 200 here), preventing the model from continuing to overfit on later rounds.

**Why the others are wrong:**
- Adding more rounds continues fitting training noise and worsens validation loss further.
- Switching ensemble methods mid-training is not a standard overfitting fix and isn't how boosting implementations work.
- Increasing learning_rate makes each round's updates larger, which typically accelerates overfitting rather than preventing it.

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q5.** A neural network is built for binary classification and the single output neuron must represent a probability between 0 and 1. Which activation function should be configured for the output layer?

A) ReLU
B) Tanh
C) Softmax
D) Sigmoid

<details>
<summary>Answer</summary>

**Correct: D**

Sigmoid maps any real-valued input to the range (0,1), making it the standard choice for a single-node binary classification output interpreted as a probability.

**Why the others are wrong:**
- ReLU outputs values from 0 to infinity (unbounded), not a valid probability.
- Tanh outputs values in (-1, 1), not a valid probability range.
- Softmax is designed for multi-class outputs across multiple nodes summing to 1; it is unnecessary and non-standard for a single binary output node.

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q6.** Which statement correctly describes the bias-variance tradeoff?

A) High-bias models tend to underfit; high-variance models tend to overfit
B) Increasing model complexity always decreases both bias and variance simultaneously
C) Bias and variance are independent of model complexity
D) Regularization increases variance in order to reduce bias

<details>
<summary>Answer</summary>

**Correct: A**

This is the core definition tested on the exam: high bias means the model is too simple and underfits; high variance means the model is too sensitive to training data and overfits.

**Why the others are wrong:**
- Complexity trades off the two — bias decreases but variance increases as complexity rises, not both decreasing.
- Bias and variance are directly driven by model complexity, not independent of it.
- Regularization does the opposite: it increases bias slightly to reduce variance, curbing overfitting.

</details>

---

**Q7.** A company needs an ensemble technique that trains models independently and in parallel on bootstrap samples of the training data, primarily to reduce variance. Which method BEST fits this requirement?

A) Boosting (e.g., AdaBoost)
B) Stacking with a meta-learner
C) Bagging (e.g., Random Forest)
D) Gradient Boosting (e.g., XGBoost)

<details>
<summary>Answer</summary>

**Correct: C**

Bagging trains independent base learners in parallel on bootstrap-resampled subsets of data and averages their predictions, which is the standard variance-reduction ensemble approach (Random Forest is the canonical example).

**Why the others are wrong:**
- Boosting trains models sequentially, with each model focused on correcting prior errors — it targets bias, not variance, and isn't parallel.
- Stacking combines heterogeneous model types using a meta-learner; it isn't specifically a bootstrap/parallel variance-reduction technique.
- Gradient Boosting is sequential and residual-fitting, the same family as AdaBoost, and primarily reduces bias.

</details>

---

**Q8.** A hyperparameter tuning job has 6 continuous-valued hyperparameters and a strict budget of only 50 trials. Which tuning configuration is MOST efficient given this budget?

A) Random search configured to sample 50 random hyperparameter combinations
B) Grid search with 5 discrete values per hyperparameter (5^6 = 15,625 combinations)
C) Manual trial-and-error tuning guided by intuition
D) Exhaustive search over the full continuous parameter space

<details>
<summary>Answer</summary>

**Correct: A**

Random search samples a fixed number of random combinations (matching the 50-trial budget) and has been shown to outperform grid search in high-dimensional spaces because it explores more unique values per hyperparameter under the same budget.

**Why the others are wrong:**
- The grid search configuration requires 15,625 trials, vastly exceeding the 50-trial budget and is computationally infeasible.
- Manual tuning is unsystematic, not reproducible, and unreliable for 6-dimensional spaces.
- Exhaustive search over continuous space is mathematically infinite and impossible to complete.

</details>

---

