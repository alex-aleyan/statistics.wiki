Welcome to the statistics wiki!

All Q/A are from [Eric Weber](https://www.linkedin.com/posts/eric-weber-060397b7_data-datascience-statistics-activity-6690747775702888448-9Pnq)'s post.

What does "prepare for statistics" mean for an interview? I asked 6 experienced data scientists and combined my own experience:

1. Know what a p-value is and its limitations in decisions.
2. Linear regression and its assumptions.
3. When to use different statistical distributions.
4. How an effect size impacts results/decisions.
5. Mean, variance for Normal, Uniform, Poisson.
6. Sampling techniques and common designs (e.g. A/B).
7. Bayes' theorem (applied calculations).
8. Common conjugate priors (Bayesian stats).
9. Logistic regression and ROC curves.
10. Resampling (Cross validation + bootstrapping).
11. Dimensionality reduction.
12. Tree-based models (particularly how to prune)
13. Ridge and Lasso for regression.

Must be able to clearly explain when *not* to use statistical inference.

1. How are the: effect, effect size, test statistics, p-value, confidence interval connected together (it's simpler that it seems, BTW)
2. How does the logistic regression match the definition of regression? Why is it wrong to call logistic regression a classification algorithm per se? What is necessary to add?
3. Would you agree, that "testing normality is essentially useless in deciding on choosing parametric methods". Justify your answer.
4. Why can be transforming the dependent variable considered a generally harmful practice when modelling and how the GLM fixes it?
5. How are the linear/logistic/Poisson/gamma regressions related to the GLM (generalized linear model)
6. How is that possible, that ANOVA, as a single method, has so many applications: comparisons of nested models (even with non-normal response), analysis contrasts and equality of group means?
7. Does "post-hoc" means "post-ANOVA"? Please justify.
8. How would you handle missing data when modelling repeated observations without any kind of imputation or deletion of incomplete cases?
9. Why is it generally dangerous to analyse main effects in presence of interaction?
(See the part 2 of the list below)

Calculate metrics from experiments and comment on their validity, confidence intervals other assumptions and/or flaws from experiment design

Central Limit Theorem

Probability Density Functions for both Gaussian and Binomial distributions: Knowing the differences in computing Statistical moments such as Mean, STD and Var for both Gaussian and Binomial distributions is important.

Basics behind hypothesis testing - what kind of tests to use for normal vs non normal distributions.

Difference between sample and population - when to use standard deviation vs standard error.

1) Explain statistical power and sample size, and how they work together (theory, computation and use cases)
2) What is the bias-variance trade-off?
3) What's the difference between a univariate linear regression and a correlation analysis?

1. Multiple Hypothesis Testing and correction techniques.
2. Variance reduction techniques for sample size reduction.
3. Choosing Metrics and designing the metrics for efficient A/B testing.
4. Sample Size calcuation and how all the factors in the formula (CoV, MDE, Alpha, Beta) and its relation to experiment outcome and decision-making.