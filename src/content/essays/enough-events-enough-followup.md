---
title: "We Have Enough Events. Do We Have Enough Follow-up?"
description: "Why the same number of events can support very different conclusions about long-term treatment benefit."
pubDate: 2027-01-01
topics: ["Clinical Trials", "Evidence & Decisions", "Oncology & Rare Diseases"]
lang: en
translationKey: enough-events-enough-followup
draft: false
featured: false
---

> “Doctor, you tell me the trial has observed enough events to show that the new treatment works. But how many children have we actually followed for two years?”

This is an imagined conversation, but it is a perfectly reasonable question for the parent of a child with cancer to ask.

As a biostatistician involved in pediatric oncology trials, I spend a great deal of time discussing how many patients to enroll, how many events to observe, and when to conduct an interim analysis. We have well-established methods for calculating the number of progressions, relapses, or deaths needed to detect a treatment effect with a specified level of statistical power.

The parent is asking something different: if my child receives this treatment, how long might its benefit last?

These are related questions, but answering one does not necessarily answer the other.

## The same 100 events

A recent paper by Marianne A. Jonker in *Pharmaceutical Statistics* illustrates the distinction with a remarkably simple simulation example.[1]

Consider two randomized trials with a time-to-event primary endpoint. Both use 1:1 randomization and are designed to detect a hazard ratio (HR) of 0.63. With a two-sided significance level of 0.05 and 80% power, the usual event-count approximation for a proportional hazards design gives approximately 147 events.[2]

Suppose an interim analysis is planned after 100 events. The two trials differ substantially in their planned enrollment.

| | Trial A | Trial B |
|---|---:|---:|
| Planned enrollment per arm | 200 | 1,000 |
| Total planned enrollment | 400 | 2,000 |
| Target events at final analysis | 147 | 147 |
| Target events at interim analysis | 100 | 100 |
| Fraction of target events | 68.0% | 68.0% |

Both trials have reached approximately 68% of their target event count, a quantity commonly used to approximate the information fraction in event-driven survival trials.

Now suppose they yield similar hazard ratio estimates and standard errors at the interim analysis. Both cross their prespecified efficacy boundaries.

Should we have the same confidence in the durability of the two treatments' benefits?

## A larger trial can have less follow-up

In Jonker's example, survival times are exponentially distributed, with means of 51.9 and 82.4 time units in the control and experimental arms, respectively. Both designs have a planned accrual interval of 0 to 100 time units.

In the simulated trials illustrated in Figure 1 of the paper, Trial A reaches its 100th event at approximately calendar time 70. Trial B reaches the same event count at approximately calendar time 30.[1]

The figure below uses the published model parameters and the approximate analysis times to illustrate the difference.

![Two trials reach the same event count but cover different lengths of individual follow-up](/figures/enough-events-enough-followup/figure-1-en.svg)

*Figure 1. Same event count, different potential follow-up horizons. These are theoretical survival curves calculated from the model in Jonker's paper, not reproductions of its simulated Kaplan–Meier estimates. Solid lines indicate the range in which observations can potentially support estimation at the analysis cutoff; dashed lines and shading indicate follow-up durations that are not yet observable. Near the cutoff, even the solid portions may be supported by very few patients.*

The reason is straightforward. Trial B recruits patients faster and therefore accumulates enough events sooner.

**We can enroll more patients next month. We cannot give a patient enrolled today two years of follow-up by next month.**

For illustration, assume uniform accrual throughout the planned recruitment interval and use the rounded analysis times from the example.

| | Trial A | Trial B |
|---|---:|---:|
| Accrual per time unit, both arms | 4 | 20 |
| Calendar time of interim analysis | Approx. 70 | Approx. 30 |
| Approximate enrollment at cutoff | 280 | 600 |
| Median potential follow-up | Approx. 35 | Approx. 15 |
| Patients with at least 50 units of potential follow-up | Approx. 80 | 0 |

Potential follow-up here means elapsed time from enrollment to the data cutoff, ignoring events and loss to follow-up. These are independent illustrative calculations, not realized patient counts reported by Jonker.

The last row is particularly revealing. At calendar time 70, patients who enrolled by time 20 in Trial A could have reached 50 time units of follow-up. At an accrual rate of four patients per time unit, that is approximately 80 patients.

Of course, not all 80 will remain event-free. With balanced enrollment and no additional censoring, the assumed model gives approximately $40e^{-50/51.9}=15.3$ control patients and $40e^{-50/82.4}=21.8$ experimental patients still at risk at time 50.

Trial B has not even been running for 50 time units. No patient can have reached that event-free follow-up horizon. Even though the trial has accumulated 100 events, it cannot directly estimate the survival probability at time 50 from its current data.

An important distinction is worth making here. A child who has progressed or died before two years already has a known two-year progression-free survival (PFS) status; the child does not need to remain in the PFS risk set until that time. To understand how well two-year PFS is supported, we need to examine potential follow-up, earlier events, censoring, and the number at risk—not just count patients still at risk at two years.

Trial B's limitation is not a shortage of enrolled patients. It is a shortage of observation across the part of the disease course that we want to understand.

## Information about what?

There is a sound statistical reason why events drive the timing of many survival analyses.

In a conventional proportional hazards setting, with approximately balanced risk sets and independent censoring, the information for the log hazard ratio can be approximated by

$$I\approx Dp(1-p),$$

where $D$ is the number of observed events and $p$ is the treatment allocation proportion.

For our 1:1 randomized trials,

$$I_{\mathrm{interim}}\approx100\times0.5\times0.5=25,$$

and

$$I_{\mathrm{final}}\approx147\times0.5\times0.5=36.75.$$

The corresponding approximate information fraction is

$$\frac{25}{36.75}=\frac{100}{147}\approx68.0\%.$$

Under the same approximation, the standard error of the estimated log hazard ratio at the interim analysis is

$$\mathrm{SE}\{\widehat{\log(HR)}\}\approx\frac{1}{\sqrt{25}}=0.20.$$

These are useful approximations, not identities. Actual log-rank information depends on the composition of the risk sets at the event times. The maximum event count and critical values for a group-sequential design must also be determined for its specific monitoring plan.

But this familiar calculation points to a more fundamental issue: **statistical information is always information about a particular statistical question.**

The information fraction describes how far we have progressed toward the planned statistical comparison. It does not mean that we have observed 68% of the disease course, nor that the durability of benefit has been 68% established.

If no individual observation extends to two years and the Kaplan–Meier curve has not fallen to zero, a precise early hazard ratio does not create a directly supported nonparametric estimate of two-year PFS.

## The same early benefit, three different futures

Let us extend Jonker's example with a separate teaching exercise.

Suppose the control hazard is constant at $\lambda_C=1/51.9$. During the first 30 time units after enrollment, the experimental hazard is $\lambda_E=1/82.4$, giving an HR of approximately 0.63.

An analysis at calendar time 30 might already show a statistically significant treatment benefit. What happens after 30 time units of individual follow-up, however, could take very different forms.

- **Persistent benefit:** the experimental hazard remains lower, at $1/82.4$.
- **Equal late hazards:** the experimental hazard increases to match the control hazard, $1/51.9$.
- **Reversal of the hazard advantage:** the experimental hazard increases to 0.03, exceeding the control hazard.

![Identical early survival distributions can lead to three different late survival profiles](/figures/enough-events-enough-followup/figure-2-en.svg)

*Figure 2. Identical early survival distributions, three possible later trajectories. All three experimental scenarios have the same survival function through time 30. The control model is identical in all scenarios. Dashed curves show the unobserved model trajectories after time 30. This is an independent mathematical illustration, not clinical data.*

The calculation is simple. If $h$ denotes the experimental hazard after time 30, its survival probability at time 60 is

$$S_E(60)=\exp(-30/82.4)\,\exp(-30h).$$

The control survival probability is $S_C(60)=\exp(-60/51.9)$.

| Late hazard scenario | Control survival at 60 | Experimental survival at 60 |
|---|---:|---:|
| Lower hazard persists | 31.5% | 48.3% |
| Late hazards equal | 31.5% | 39.0% |
| Hazard advantage reverses | 31.5% | 28.2% |

These three scenarios have identical early survival distributions. We could generate the same early patient data in all three, yielding the same 100 events, the same Kaplan–Meier curves, the same estimated HR, and the same p-value at the interim analysis. Yet the longer-term outcomes would be quite different.

Notice that equal late hazards do not erase the survival advantage accumulated earlier. But a subsequent increase in the experimental hazard can eventually reverse that advantage.

This is more than a problem of statistical precision. It is a problem of *identifiability*. If no patient has been observed beyond 30 time units, we cannot distinguish these three futures using the trial's observed data alone. Enrolling another thousand patients and observing each for a similarly short period will not solve that problem.

To say something about the later trajectory, we must rely on additional assumptions, external evidence, or additional follow-up.

**More patients can reduce sampling uncertainty. They cannot, by themselves, resolve uncertainty about periods of follow-up that have not been observed.**

## Does this mean we should avoid early analyses?

No.

If proportional hazards genuinely hold and a constant HR is an adequate description of the treatment effect, early events can provide informative evidence about that parameter. A reduction in early disease progression can also be clinically important in its own right.

For patients with rapidly progressing disease and few effective alternatives, waiting several additional years for longer-term evidence can carry a real opportunity cost. It would be a mistake to assume that every important decision requires prolonged follow-up.

Nevertheless, these are two different statements:

- Based on the observed data and our model assumptions, we expect the treatment benefit to persist.
- Long-term follow-up has demonstrated that the benefit persists.

As statisticians, we should help our clinical colleagues understand which statement the available evidence supports.

Crossing a prespecified efficacy boundary can justify the corresponding statistical conclusion. Whether to stop enrollment, change clinical practice, or claim durable benefit requires additional consideration of effect size, follow-up, safety, and the consequences of the decision.

And stopping enrollment need not mean stopping follow-up.

## One more question at the design stage

The European Medicines Agency's guideline on anticancer drug evaluation addresses data maturity in terms of whether the distribution of early and late events permits an adequate assessment of the treatment effect, recognizing that efficacy may differ across the disease course.[3]

Jonker takes this concern into trial planning. Given assumptions about survival, accrual, and censoring, her paper develops pointwise prediction intervals for the survival curves that may be estimated at a future analysis.[1] These intervals describe the sampling variability of those future estimates under the design assumptions, rather than guaranteeing the behavior of the true survival curve.

This offers a way to assess, before the first patient enrolls, whether the proposed analysis is likely to yield clinically useful estimates across the follow-up periods that matter.

It also changes how I would review a study protocol.

When a proposed design specifies that an interim efficacy analysis will occur after 100 PFS events, I would like to see answers to several additional questions, alongside the usual calculations of power and type I error.

- How long is the trial expected to have been running when the event target is reached?
- How many patients are expected to have at least 24 months of potential follow-up, if two-year PFS is clinically important?
- How many patients will likely remain at risk in each arm at that horizon, and how precise will the estimated survival probabilities and their difference be?
- If the treatment effect changes over time, what conclusions could the interim analysis reasonably support?
- If the statistical boundary is crossed but longer-term follow-up is still immature, which decisions should the protocol permit, and which should await further evidence?

There is no universal follow-up threshold that answers all of these questions. For some trials, short-term disease control is precisely the outcome of interest. For others, sustained remission or long-term survival is central to whether the treatment should change practice.

When a decision does require longer-term evidence, we can plan for both an event target and an appropriate follow-up requirement. Alternatively, we can distinguish early statistical conclusions from later clinical conclusions that require more observation.

Any such requirements or decision rules should be prespecified and their statistical operating characteristics evaluated—not improvised after seeing an exciting result.

## Back to the parent's question

“But how many children have we actually followed for two years?”

I would hope that we could answer honestly: how many events we have observed, over what periods of follow-up we have evidence of benefit, how much observation supports our estimates of two-year outcomes, and what remains unknown about the longer-term effects of treatment.

The event count tells us how far we have progressed toward our planned statistical analysis.

It does not necessarily tell us how far we have progressed toward answering the clinical question that matters to the patient.

**We have enough events. Do we have enough follow-up? That depends on the decision we are asking the evidence to support.**

---

## References

1. Jonker MA. Data Maturity in Clinical Trials With a Survival Outcome. *Pharmaceutical Statistics*. 2027;26(1):e70172. Published online December 21, 2026. [https://doi.org/10.1002/pst.70172](https://doi.org/10.1002/pst.70172).
2. Schoenfeld DA. Sample-size formula for the proportional-hazards regression model. *Biometrics*. 1983;39(2):499–503. [https://doi.org/10.2307/2531021](https://doi.org/10.2307/2531021).
3. European Medicines Agency. *Guideline on the clinical evaluation of anticancer medicinal products*. Revision 6. EMA/CHMP/205/95 Rev.6. Adopted November 18, 2023; published January 23, 2024. Section 10, p. 42. [Guideline (PDF)](https://www.ema.europa.eu/en/documents/scientific-guideline/guideline-clinical-evaluation-anticancer-medicinal-products-revision-6_en.pdf).

*Note: The opening conversation and the clinical trials are hypothetical teaching examples. Figure 1 is independently drawn using model parameters and approximate analysis times from the published paper. Figure 2 and its numerical comparisons are independent teaching calculations.*
