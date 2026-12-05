# Late-Night Phone Movement and Sleep Labels

<nav class="report-index" aria-label="Report sections">
  <strong>On this page</strong>
  <a href="#introduction">Introduction</a>
  <a href="#data-cleaning-and-exploratory-data-analysis">Data Cleaning &amp; EDA</a>
  <a href="#assessment-of-missingness">Assessment of Missingness</a>
  <a href="#hypothesis-testing">Hypothesis Testing</a>
  <a href="#framing-a-prediction-problem">Framing a Prediction Problem</a>
  <a href="#baseline-model">Baseline Model</a>
  <a href="#final-model">Final Model</a>
  <a href="#fairness-analysis">Fairness Analysis</a>
</nav>

**Yuqian Cao**

## Introduction

Can phone movement late at night tell us anything about whether someone labels the next hour as sleep? I used the [UCSD ExtraSensory Dataset](https://extrasensory.ucsd.edu/) to ask whether, for the same participant, nights with more phone movement from 11:00 to 11:30 p.m. tend to have a lower share of records labeled as sleeping from 11:30 p.m. to 12:30 a.m.

The dataset contains 377,346 records from 60 participants. I used `uuid` to identify participants, `timestamp` to assign records to time windows, `raw_acc:magnitude_stats:std` to measure variation in phone movement, and `label:SLEEPING` to identify records labeled as sleeping.

## Data Cleaning and Exploratory Data Analysis

### Data Cleaning

I converted timestamps to San Diego local time and grouped records after midnight with the previous evening. Each row in the cleaned table represents one participant on one night. I calculated the median phone movement variability from 11:00 to 11:30 p.m. and the share of known labels marked as sleeping over the next hour.

I required at least 15 usable movement records and 30 known sleep labels so that each summary used at least half the expected records in its time window. This left 188 eligible nights. For comparisons within the same participant, I used the 182 nights from participants with at least two eligible nights.

**Cleaned data preview**

| Night date | Median phone motion variability | Motion records | Sleep label share | Known sleep labels |
|---|---:|---:|---:|---:|
| 2015-10-08 | 0.0013 | 30 | 50% | 60 |
| 2015-08-04 | 0.0026 | 30 | 100% | 60 |
| 2015-08-05 | 0.0024 | 30 | 100% | 59 |
| 2015-08-06 | 0.0024 | 30 | 100% | 30 |
| 2015-08-27 | 0.0024 | 30 | 0% | 60 |

### Univariate Analysis

<iframe src="assets/sleep-share.html" width="100%" height="480" frameborder="0" title="Distribution of nightly sleep label shares"></iframe>

The sleep label share was often close to 0% or 100%. Fewer nights had shares in the middle.

### Bivariate Analysis

<iframe src="assets/motion-and-sleep.html" width="100%" height="480" frameborder="0" title="Phone movement and later sleep labels within participants"></iframe>

Each point compares one night with that participant’s own averages. The later sleep label share varied widely even when phone movement was close to a participant’s usual level. There was no clear downward trend.

### Interesting Aggregates

| Night type | Nights | Median phone movement variability | Median sleep label share |
|---|---:|---:|---:|
| Friday or Saturday | 38 | 0.0033 | 52.8% |
| Other nights | 150 | 0.0023 | 56.5% |

The median sleep label share was 3.7 percentage points lower on Friday and Saturday nights. That gap was small compared with the variation within both groups.

## Assessment of Missingness

Sleep labels could be not missing at random (NMAR). Whether participants report their sleep status may depend on whether they were actually asleep. An independent sleep measurement could help check whether missing labels were more common during sleep.

<iframe src="assets/sleep-label-missingness.html" width="100%" height="480" frameborder="0" title="Sleep label missingness before and after midnight"></iframe>

During the sleep window, 26.5% of recorded observations were missing a sleep label. Missingness was higher before midnight than after midnight, at 32.3% versus 20.7%. The permutation test found evidence of an association with time of night (p = 0.0005). The phone movement test also met the 0.05 cutoff (p = 0.0410), although the median difference was small. I did not find clear evidence that missingness differed between Friday or Saturday nights and other nights (p = 0.2889).

## Hypothesis Testing

**Null hypothesis.** For the same participant, phone movement from 11:00 to 11:30 p.m. is unrelated to the share of records labeled as sleeping over the next hour.

**Alternative hypothesis.** For the same participant, more phone movement from 11:00 to 11:30 p.m. is associated with a lower share of records labeled as sleeping over the next hour.

I calculated the covariance across nights for each participant and averaged those covariances. This gave each participant equal weight. I shuffled the sleep shares across eligible nights within each participant and used a one-sided test at the 0.05 significance level.

The observed mean covariance was 0.0002664, and the p-value was 0.7277. I failed to reject the null hypothesis. The data did not provide enough evidence for the proposed negative association.

## Framing a Prediction Problem

I used regression to predict `sleep_fraction`, the share of known labels marked as sleeping from 11:30 p.m. to 12:30 a.m. At prediction time, I had the date and the phone movement records from before 11:30 p.m. I used RMSE because it is on the same scale as the target and gives more weight to larger errors.

## Baseline Model

I used linear regression with one quantitative feature and one nominal feature. The quantitative feature was the median phone movement variability from 11:00 to 11:30 p.m. I encoded the nominal feature as 1 for Friday or Saturday nights and 0 otherwise. There were no ordinal features.

I split the data by participant. On held-out participants, the baseline RMSE was 0.4715, only slightly below the 0.4750 RMSE from predicting the training-set mean for every night.

## Final Model

I added the 90th percentile of movement variability from 11:00 to 11:30 p.m. to capture higher movement values. I also added the median from 11:20 to 11:30 p.m. to capture movement closer to prediction time.

I tuned a decision tree regressor using five-fold cross-validation grouped by participant. The selected tree had a maximum depth of 1 and a minimum of 10 training nights per leaf. On the same held-out participants, test RMSE fell from 0.4715 to 0.4180, a reduction of about 5.35 percentage points on the sleep share scale. This comparison reflects the combined change in features and model.

## Fairness Analysis

I split the test participants into lower- and higher-movement groups using the median of their typical nightly movement values. I used the difference in group RMSE (higher minus lower) as the test statistic.

**Null hypothesis.** The final model has the same RMSE in both groups.

**Alternative hypothesis.** The final model’s RMSE differs between the groups.

I used a two-sided permutation test at the 0.05 significance level. I shuffled group labels across participants and kept each participant’s nights together. The higher-movement group had an RMSE of 0.3905 compared with 0.4437 for the lower-movement group, a gap of about 5.3 percentage points on the sleep share scale.

With p = 0.3307, I failed to reject the null hypothesis. The test did not provide clear evidence that prediction error differed between the two groups.