[![Back to Hub](https://img.shields.io/badge/⬅️%20Back%20to%20Hub-2962FF?style=for-the-badge)](https://github.com/younghhk/NCI)

# Quantile Regression for Survival Data: FAQ for Epidemiologists

## Q1. My outcome is rare (e.g., 3% events, 97% censored). Is censored quantile regression (CQR) applicable?

CQR can only estimate a survival quantile if enough events occur before that point. For example, the 10th percentile of survival time is the time by which about 10% of participants have had the event. If fewer than 10% ever have the event, that time point cannot be estimated from the data because the survival curve never drops that far.  

In this setting, CQR at common quantiles (such as the 5th, 10th, 25th, or 50th) will be undefined or numerically unstable because the data never reach those quantile levels. 

***

## Q2. Why does CQR require enough events to estimate a quantile?

A survival quantile (for example, the 10th percentile) is defined as the time by which a given percentage of participants have had the event. The 10th percentile is the time when the cumulative event proportion reaches 10% (equivalently, when the survival probability first drops to 90%).  

If the event proportion in your data never reaches that level (for example, only 3% ever have the event), then that survival quantile is not identifiable. CQR at that quantile has no empirical basis for estimation, so the model at that quantile level becomes unstable or fails.

***

## Q3. My dataset is huge. Shouldn’t that fix the problem?

A large dataset helps only if the number of events is large enough for the quantile you care about. Even with hundreds of thousands of participants, if only 3% experience the event, the data never reach most commonly used quantiles like the 10th, 25th, or 50th percentiles.  

The bottleneck is the proportion of events relative to the target quantile, not the total sample size.

***

## Q4. When is CQR appropriate for survival analysis?

In practice, CQR is most useful when:

- The outcome occurs frequently enough that the survival quantiles of interest are supported by the data.  
- You want to understand how covariates affect different parts of the event-time distribution (for example, earlier vs later events).  
- You are interested in time points where survival quantiles are identifiable.  
- Censoring is not extreme.

CQR is generally not recommended when:

- The event is very rare (for example, 1–5%), so most common quantiles cannot be identified.  
- The survival curve never reaches meaningful quantiles of interest.  
- The model frequently fails to converge or produces very unstable estimates at the desired quantile levels.

***

## Q5. What methods should I use instead when the event is rare?

For rare outcomes, the following methods are typically more reliable:

- Cox proportional hazards models  
- Penalized Cox models for high-dimensional data  
- Logistic regression or rare-event logistic regression if analyzing binary incidence  
- Poisson or negative binomial models for incidence rates  
- Subdistribution hazard models (Fine–Gray) for competing risks  

These methods are generally well behaved as long as the absolute number of events is adequate, even when the event proportion is low.

***

## Q6. Can quantile regression be used with binary outcomes?

Standard linear quantile regression applied directly to 0/1 outcomes is generally not useful. For a binary variable, the conditional quantiles are degenerate (they jump from 0 to 1 at the event probability), so they do not provide meaningful information beyond simple event probabilities.  

Specialized “binary quantile regression” models exist, but they are conceptually different from the usual quantile regression used for continuous outcomes and are not the default choice for routine epidemiologic analyses.

***

## Q7. What about quantile regression for biomarkers and continuous outcomes?

Quantile regression works very well for continuous biomarkers because all quantiles of the distribution are defined. It is especially useful when the biomarker distribution is skewed or has heavy tails, and when you want to study how covariates affect different parts of the biomarker distribution (for example, lower vs upper tail).
