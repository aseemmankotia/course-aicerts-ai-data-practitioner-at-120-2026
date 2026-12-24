# Chapter 9 Cheat Sheet — Advanced Machine Learning (10%)

## Ensemble Methods
| Method | Training | Goal | Example |
|---|---|---|---|
| Bagging | Parallel, bootstrap samples | Reduce variance | Random Forest |
| Boosting | Sequential, corrects prior errors | Reduce bias | AdaBoost, Gradient Boosting, XGBoost |
| Random Forest | Bagging + random feature subset per split | Reduce variance further via decorrelation | — |
| Stacking | Combines heterogeneous models via meta-learner | Leverage diverse model strengths | — |

**Exam rule:** Overfitting (high variance) → reach for bagging. Underfitting (high bias) → reach for boosting.

## k-Fold Cross-Validation
- Purpose: get a low-variance estimate of generalization performance using all data for both training and validation across rotating folds.
- Standard choice: **k=5 or k=10**.
- Low k (e.g., 2): more bias in estimate (less training data per fold).
- High k (e.g., LOOCV, k=n): low bias, high variance across folds, expensive.

## Hyperparameter Tuning
| Method | Search Type | Best When |
|---|---|---|
| Grid Search | Exhaustive over fixed grid | Few hyperparameters, small discrete ranges |
| Random Search | Random sampling, fixed trial budget (n_iter) | Many hyperparameters / continuous ranges, limited budget |

**Exam rule:** More hyperparameters + limited trials → Random Search wins (Bergstra & Bengio, 2012).

## Regularization
| Type | Penalty | Effect on Coefficients | Use Case |
|---|---|---|---|
| L1 (Lasso) | Σ\|w\| | Can zero out weak coefficients | Automatic feature selection, sparse models |
| L2 (Ridge) | Σw² | Shrinks toward zero, rarely exactly zero | Handles multicollinearity, keeps all features |
| Elastic Net | Combination | Blend of both | Balance sparsity and stability |

## Neural Network Basics
- Structure: Input layer → Hidden layer(s) → Output layer.
- **ReLU**: f(x)=max(0,x) — default for hidden layers, avoids vanishing gradient.
- **Sigmoid**: outputs (0,1) — binary classification output (single node).
- **Softmax**: multi-class output (multiple nodes, sums to 1).
- **Tanh**: outputs (-1,1) — occasionally used in hidden layers, not standard output choice.

## Bias-Variance Tradeoff
- High bias → underfitting (model too simple).
- High variance → overfitting (model too sensitive to training data).
- Increasing complexity: bias ↓, variance ↑.
- Regularization: intentionally increases bias slightly to reduce variance.

## Top Exam Gotchas
1. Confusing bagging (variance fix) with boosting (bias fix).
2. Assuming L2 can produce sparse (zero) coefficients — only L1 reliably does.
3. Picking Softmax for a single binary output node instead of Sigmoid.
4. Assuming more boosting rounds always helps — watch for early stopping scenarios.
5. Assuming grid search is always best — budget-constrained, high-dimensional problems favor random search.
