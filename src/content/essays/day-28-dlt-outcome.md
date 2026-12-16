---
title: "The Day 28 Data Are In. Do We Know the DLT Outcome?"
description: "Three children have completed the first cycle of a phase I trial. A fourth is ready to enroll. What can we tell the family today?"
pubDate: 2026-12-16
topics: ["Clinical Trials", "Evidence & Decisions", "Oncology & Rare Diseases"]
lang: en
translationKey: day-28-dlt-outcome
draft: false
featured: false
---

<style>
.dlt-grid{margin:1.35em 0 1em;overflow:auto;max-width:100%;border-block:1px solid #b4ccca;scrollbar-color:#6f9d99 transparent}
.dlt-grid:focus-visible{outline:2px solid var(--accent);outline-offset:3px}
.dlt-grid table{border-collapse:collapse;width:100%;line-height:1.52;font-family:var(--sans);font-size:0.87em;font-variant-numeric:tabular-nums;color:#1e343e}
.dlt-grid th,.dlt-grid td{padding:.68em .82em;text-align:left;vertical-align:top;border-bottom:1px solid #dce6e5;overflow-wrap:break-word}
.dlt-grid tbody tr:last-child td{border-bottom:none}
.dlt-grid thead th{background:#e3f2ef;color:#154f4a}
.dlt-grid td:first-child{font-weight:600}
.dlt-grid tbody tr:nth-child(even){background:#f6f9f9}
.dlt-grid[data-n="7"] tbody tr:first-child td:last-child,.dlt-grid[data-n="7"] tbody tr:nth-child(3) td:nth-child(3),.dlt-grid[data-n="20"] tbody td:last-child,.dlt-grid[data-n="22"] tbody td:last-child{background:#ddf2ec;color:#075d50;font-weight:700}
.dlt-grid[data-n="1"] tbody tr:last-child td:last-child,.dlt-grid[data-n="9"] tbody tr:nth-child(3) td:nth-child(2),.dlt-grid[data-n="13"] tbody tr:nth-child(3) td:last-child,.dlt-grid[data-n="20"] tbody td:nth-child(3){background:#fff0dd;color:#874118;font-weight:700}
.prose .dlt-fig{display:block;margin:1.3em 0 1.5em}
.prose .dlt-fig img{width:100%;display:block}
.prose .dlt-cite{vertical-align:super;font:bold .72em var(--sans);text-decoration:none;white-space:nowrap}
.dlt-src{scroll-margin-top:5rem}
@media(max-width:680px){.dlt-grid table{font-size:15px;line-height:1.45}.dlt-grid td,.dlt-grid th{padding:.58em}.dlt-grid.c4 table,.dlt-grid.c5 table{min-width:32rem}.dlt-grid.c3 table{min-width:22rem}.dlt-grid.c2 table{min-width:18rem}.dlt-grid[data-n="7"] table{min-width:18rem}}
@media print{.dlt-grid{overflow:visible;break-inside:avoid}.dlt-grid table{min-width:0!important;font-size:10pt}}
</style>

> We have a new patient ready for enrollment. Can we proceed?

Imagine getting that email late in the afternoon. The coordinator would like to call the family back before she goes home. They can bring their child in tomorrow.

I'm the statistician on a pediatric phase I trial. We're using the Bayesian optimal interval (BOIN) design to decide which dose to give the next group of children. Three have received the current dose. For now, let's give them the same start date. All three have just finished the first 28-day cycle.

I open the database. Every lab result due through today is there.

<div class="dlt-grid c3" data-n="1" tabindex="0" role="region" aria-label="Table 1">

| Child | During cycle 1 | What I know on Day 28 |
| --- | --- | --- |
| A | No toxicity requiring further review | No dose-limiting toxicity (DLT) |
| B | Severe cytopenia starting on Day 24 | Counts recovered on Day 27. No DLT |
| C | Severe cytopenia starting on Day 24 | Counts still low this afternoon |

</div>

I start typing “0 DLTs in 3 patients” and stop.

Would “0 in 2” be better? I can almost hear the next question. If we need three evaluable patients and we only have two, can tomorrow's child take the third spot? Could we offer the current dose while we wait? Who gets to say yes?

## What would another blood count tell us today?

In this hypothetical trial, a toxicity has to **begin on Days 1–28** to count toward the cycle 1 DLT endpoint. For the particular cytopenia B and C developed, the other question is whether counts meet the recovery criteria **by the end of Day 42**, inclusive.

Assume the first qualifying documentation of recovery settles that question. All three children have had adequate treatment and monitoring. Attribution and disease status are settled. No other DLT is at issue.

Make a copy of C's chart. Every platelet count, every transfusion, every date through this afternoon is identical. Now write two different endings.

<div class="dlt-grid c5" data-n="2" tabindex="0" role="region" aria-label="Table 2">

| C's chart | Day 24 | Day 28 | Day 35 | End of Day 42 |
| --- | --- | --- | --- | --- |
| First copy | Onset | Still low | Recovered. No DLT | Judgment unchanged |
| Second copy | Onset | Still low | Still low | Never recovered by the deadline. DLT |

</div>

<a class="dlt-fig" href="/figures/day-28-dlt-outcome/course-en.svg"><img src="/figures/day-28-dlt-outcome/course-en.svg" width="808" height="248" alt="Onset on Day 24. Counts are still low on Day 28. Recovery on Day 35 rules out this DLT. Failure to recover by the end of Day 42 establishes it."></a>

**Both charts are complete through Day 28.** Another low count today could help the team caring for C. Even if every laboratory result reached every site instantly, we would still have to wait to see which ending to put in the chart.

The first chart gives us an answer a week early. The second one takes us all the way to the deadline.

## How does a lab result from Day 35 belong to cycle 1?

When I raised this question with an experienced pediatric oncologist, she told me that waiting for blood count recovery was familiar territory in early leukemia trials. She also agreed that in a case like C's, we couldn't tell on Day 28.

After intensive chemotherapy, the depth of marrow suppression tells only part of the story. How long it takes the marrow to recover matters. A 2010 review from an international consensus conference on childhood acute lymphoblastic leukemia (ALL) explicitly discussed the weeks that hematologic DLT assessment could add between dose escalations. <a class="dlt-cite" href="#dlt-ref-1">[1]</a>

I went looking for examples.

<div class="dlt-grid c3" data-n="3" tabindex="0" role="region" aria-label="Table 3">

| Public record | Planned first course | What the investigators reported |
| --- | --- | --- |
| ITCC-059, pediatric relapsed or refractory ALL <a class="dlt-cite" href="#dlt-ref-2">[2]</a> | 22 days | In the second cohort, 1 of 6 children at dose level 2 had a DLT because counts had not recovered |
| NANT 2009-03, alisertib with chemotherapy <a class="dlt-cite" href="#dlt-ref-3">[3]</a> | 21 days | Of 4 evaluable patients at dose level 3B, 2 had first-course DLTs. One had missed the platelet recovery criterion by Day 35 |

</div>

In ITCC-059, the definition specified low counts persisting **beyond Day 42**, attributable to the study drug, in the absence of persistent leukemia. The NANT protocol records the Day 35 case in its amendment history. A later amendment changed the cutoff to Day 36. If the next course was due to start on Day 22, a full two-week delay took you to Day 36.

Those records document actual cases. I couldn't tell from them whether another family had been waiting for a slot.

C's Day 35 blood count answers a question about an event that began on Day 24. What if a different toxicity first appears on Day 35? Under our hypothetical rule, it falls outside the cycle 1 count. It still calls for clinical attention, appropriate reporting and consideration in the safety review.

I spend a fair amount of time designing trials in which each child contributes a zero or a one. It takes one cell to store that number. Sometimes it takes a whole clinical course to fill it in.

## Are we short one answer or one patient?

Here's what I'd put in the dose review packet. **Three treated. Two confirmed without DLT. One awaiting count recovery.**

“0 of 2” accurately describes the two completed assessments. It also leaves out the child whose course I'm most interested in following.

<div class="dlt-grid c2" data-n="4" tabindex="0" role="region" aria-label="Table 4">

| On the review list | What I want it to convey |
| --- | --- |
| DLT | At least one qualifying DLT has been confirmed |
| No DLT | The requirements for a negative assessment are met, and all potential DLTs have been ruled out |
| Pending | We need further observation, a result or a medical determination. Say which |
| Non-evaluable | A protocol criterion for inability to complete a valid assessment has been met |

</div>

For the database I'd keep the binary outcome, the reason a determination is outstanding and protocol-defined evaluability in separate fields. A child might have met the minimum exposure requirement and still be awaiting a determination. Exactly when that child enters the evaluable denominator depends on the protocol.

C's final outcome is unobserved at today's analysis cutoff. Nobody missed the Day 35 visit. It isn't due yet. A missed test would raise a separate question about whether we could still reconstruct the course. A subsequent treatment that made recovery impossible to attribute might, under a particular protocol, preclude an assessment altogether.

Now consider a clause permitting replacement if a patient is non-evaluable **and** that leaves fewer than three evaluable patients. Which part of that sentence tells us we can replace C? We're following C exactly as planned.

## What hangs on that one cell?

Our particular BOIN trial requires three completed assessments before the next cohort decision. The target DLT rate is 30%. With the usual local BOIN settings, the escalation and de-escalation boundaries are approximately 23.65% and 35.85%. Assume a higher dose is available and no other safety rule intervenes. <a class="dlt-cite" href="#dlt-ref-4">[4]</a>

<div class="dlt-grid c3" data-n="5" tabindex="0" role="region" aria-label="Table 5">

| Which chart do we get? | Final proportion | BOIN recommendation |
| --- | --- | --- |
| C recovers in time | 0/3 = 0% | Escalate |
| C misses the deadline | 1/3 ≈ 33.3% | Stay at this dose |

</div>

Entering a provisional zero today picks the first ending for C. We could easily correct a database entry next week. We couldn't take back a higher dose already given to the fourth child.

## How did I manage to overlook this for so long?

I suspect one reason lies in how I simulate trials. If I'm studying how often a design selects the maximum tolerated dose, I might generate three Bernoulli outcomes at a given dose and immediately look up the next assignment.

Here's what two simulated trials might look like if I kept the dates.

<div class="dlt-grid c4" data-n="6" tabindex="0" role="region" aria-label="Table 6">

| The only difference | Final outcomes | Known on Day 28 | Earliest escalation recommendation |
| --- | --- | --- | --- |
| C recovers on Day 27 | 0, 0, 0 | 3 | Day 28 |
| C recovers on Day 35 | 0, 0, 0 | 2 | Day 35 |

</div>

If you hand me just the three zeros, an entire week disappears. Both trials end up recommending the same dose. I would send different replies to the coordinator on Day 28.

Then I thought about the pace of some of the pediatric trials I've worked on. Put the three children on a common calendar, starting treatment one week apart.

<div class="dlt-grid c4" data-n="7" tabindex="0" role="region" aria-label="Table 7">

| Child | First dose | Own Day 28 | Own Day 42 |
| --- | --- | --- | --- |
| A | Day 1 | Day 28 | Day 42 |
| B | Day 8 | Day 35 | Day 49 |
| C | Day 15 | Day 42 | Day 56 |

</div>

<a class="dlt-fig" href="/figures/day-28-dlt-outcome/calendar-en.svg"><img src="/figures/day-28-dlt-outcome/calendar-en.svg" width="808" height="268" alt="A, B and C start on days 1, 8 and 15. A’s Day 42 coincides with C’s Day 28."></a>

Look at A's last column and C's middle date. Both are calendar Day 42.

If A alone needs the extra two weeks, by the time C finishes the routine window we have A's result. The cohort loses no time. If C alone needs those two weeks, the review moves from calendar Day 42 to Day 56.

How long does the fourth family wait? With same-day review and everything else in place, a child ready on Day 49 waits seven extra days. A child ready on Day 60 waits none.

Perhaps in some slower-accruing studies the question had usually resolved itself before anyone needed my answer. That's a conjecture about my own experience. When several sites have children ready at once, a week can become very visible.

## Why not just wait until Day 42?

I think that's a sensible option. If six weeks will give us the necessary clinical information, and we're willing to require that observation for every cohort, we can schedule the routine decision accordingly.

Then I try to write the amendment. Which occurrence of “28” should I change?

<div class="dlt-grid c4" data-n="8" tabindex="0" role="region" aria-label="Table 8">

| What we mean by waiting until Day 42 | Eligible onset | When can the cohort be reviewed for the next dose? | Same endpoint? |
| --- | --- | --- | --- |
| Follow unresolved events as needed | Days 1–28 | As soon as the required outcomes are confirmed | Yes |
| Require six weeks of safety observation for everyone | Days 1–28 | Once the last child has 42 days of safety data and review requirements are met | Yes |
| Include new events through Day 42 | Days 1–42 | After the longer onset window, with further follow-up if needed | Broader endpoint |

</div>

The first two rows can use identical charts, the same endpoint definition and the same BOIN boundaries. The last row changes who can end up in the numerator.

Let's take the first two rows back to the three children, starting together. This time C recovers on Day 35.

<div class="dlt-grid c4" data-n="9" tabindex="0" role="region" aria-label="Table 9">

| Child | Day 28 | Day 35 | Day 42 |
| --- | --- | --- | --- |
| A, no relevant event | No DLT | No DLT | No DLT |
| B, onset Day 24, recovery Day 27 | No DLT | No DLT | No DLT |
| C, onset Day 24, recovery Day 35 | Pending | No DLT | No DLT |
| Cohort | Two negative, one pending | 0/3 | 0/3 |

</div>

Cover the last column. What would I still want to learn in the next seven days?

## A deadline can give us one answer early

If an assignment is due Friday, a teacher can tell on Wednesday that a student who has handed it in met the deadline. Can the teacher mark another student late on Wednesday?

Here is how that asymmetry plays out for the two children with cytopenia.

<div class="dlt-grid c2" data-n="10" tabindex="0" role="region" aria-label="Table 10">

| Question | Earliest sufficient evidence in this example |
| --- | --- |
| Did B's counts recover in time? | Yes on Day 27. B could still develop another qualifying event on Day 28 |
| Did C's counts recover in time? | Yes on Day 35 in the first chart |
| Did C fail to recover by the deadline? | In the second chart, only with adequate observation through the end of Day 42 |

</div>

B is a useful reminder. We can clear one suspected event before we can clear a patient. Conversely, a single confirmed DLT settles a patient's binary outcome even if we're still following other events.

Suppose A and B are both cleared on Day 28. Leave laboratory turnaround and committee scheduling out of the arithmetic.

<div class="dlt-grid c4" data-n="11" tabindex="0" role="region" aria-label="Table 11">

| C's course | All three outcomes known | Fixed review | Extra wait after the outcomes are known |
| --- | --- | --- | --- |
| All questions resolved by Day 28 | Day 28 | Day 42 | 14 days |
| Recovers on Day 30 | Day 30 | Day 42 | 12 days |
| Recovers on Day 35 | Day 35 | Day 42 | 7 days |
| Recovers on Day 40 | Day 40 | Day 42 | 2 days |
| Remains below criteria through Day 42 | Day 42 | Day 42 | 0 days |

</div>

The extra wait is longest for the cohorts with the fewest unresolved questions. In six strictly sequential cohorts with five transitions, each like the first row and with the next group always ready, those five waits would add up to 70 days. The staggered calendar above shows why I wouldn't put 70 days into a forecast without looking at accrual.

## Would I wait the extra week?

Sometimes I would. If we have little experience with this drug in weeks five and six, I'd like to know how the children are doing then before exposing another child to a higher dose. A common review date can also simplify coordination across sites.

I'd put that rationale in the protocol. Then on Day 35 I could explain that all three DLT assessments were complete and we had another week of safety observation ahead of us.

For an example of selective follow-up, I found the following provision in a public 3+3 protocol for onvansertib in adults with acute myeloid leukemia. <a class="dlt-cite" href="#dlt-ref-5">[5]</a>

<div class="dlt-grid c2" data-n="12" tabindex="0" role="region" aria-label="Table 12">

| Situation | Approach in section 8.1.1.2 |
| --- | --- |
| Routine DLT evaluation | First 28 days |
| Pancytopenia on Day 28 without another DLT | Extend evaluation to 42 days |
| Interim resolution, persistent marrow involvement by leukemia or another unrelated cause | Specified exceptions to the extension |
| Qualifying pancytopenia persisting beyond Day 42 | DLT |

</div>

The protocol also addresses early initiation of cycle 2. This excerpt tells us how to follow a particular toxicity. It doesn't tell us when the investigators actually enrolled the next patient.

I'd underline **beyond Day 42**. We need evidence that the abnormality persisted past that point. Our teaching example asks whether recovery was documented by the end of Day 42. A criterion of *42 days from onset* would start the clock on yet another date.

Continuing safety follow-up, holding new enrollment and delaying the next course for a child already on treatment are separate instructions. “Follow through Day 42” leaves two of them open.

## What if we count new events through Day 42 as well?

Take a different set of three children. Keep the treatment history, subsequent exposure and available records fixed. Apply both definitions to the same charts on Day 42.

<div class="dlt-grid c4" data-n="13" tabindex="0" role="region" aria-label="Table 13">

| Child | Clinical course | Onset on Days 1–28 | Onset on Days 1–42 |
| --- | --- | --- | --- |
| A | No relevant event | No DLT | No DLT |
| B | Cytopenia on Day 24, recovered on Day 35 | No DLT | No DLT |
| C | First event on Day 36, a severe liver toxicity meeting all other DLT criteria that day | No DLT | DLT |
| Cohort | Same BOIN boundaries | 0/3, escalate | 1/3, stay |

</div>

Run a finger across B's row. Both definitions use the Day 35 result. What changes the count is the **new onset** in C's row.

I deliberately ran both calculations on Day 42. A committee meeting on Day 35 couldn't have seen tomorrow's liver toxicity. Once that event is known, even a team whose formal count remains 0/3 has a safety decision to revisit.

Would I still aim for 30%? Imagine that, at a fixed dose, 25% of children meet the original DLT definition. Among the remaining 75%, suppose 10% have a newly qualifying event with onset during Days 29–42. All original DLTs still count.

<div class="dlt-grid c3" data-n="14" tabindex="0" role="region" aria-label="Table 14">

| Risk at the same dose | Calculation | Relative to a 30% target |
| --- | --- | --- |
| Onset through Day 28, allowing later recovery data | 25% | Below |
| Onset through Day 42 | 25% + 75% × 10% = 32.5% | Above |

</div>

Why multiply by 75%? A child who already had a DLT can't be counted twice in an endpoint defined as *at least one* DLT.

These are hypothetical population risks. The small-cohort decision table uses observed proportions. Before carrying a target over to a broader definition, I'd ask the clinicians which risk they find acceptable and how exposure during a second cycle should count. <a class="dlt-cite" href="#dlt-ref-6">[6]</a>

## Can the new window close with the answer still pending?

Suppose grade 4 neutropenia beginning on Days 1–42 qualifies only if it lasts **more than seven full days**. Assume we can establish continuous duration. The onset is at 9 a.m. on Day 40.

<div class="dlt-grid c3" data-n="15" tabindex="0" role="region" aria-label="Table 15">

| Time, all at 9 a.m. | Evidence | Does this event qualify? |
| --- | --- | --- |
| Day 40 | Onset | Too early to tell |
| Day 42 | Two days | Still pending when the onset window closes that evening |
| Day 44 | Four days | Either outcome remains possible |
| One ending, Day 45 | Resolution after five days | No |
| Another ending, Day 48 | Eight days of continuous toxicity documented | Yes |

</div>

At 9 a.m. on Day 47, exactly seven days have elapsed. The word “more” matters. Day 48 makes the arithmetic easy to see. The actual time we can document the answer depends on the assessments.

Move the last eligible onset date forward another week and a new event on that last day can put us in the same position again.

<div class="dlt-grid c2" data-n="16" tabindex="0" role="region" aria-label="Table 16">

| Clock used in the definition | What happens with onset on the last eligible day? |
| --- | --- |
| A fixed deadline, such as recovery by Day 42 for events starting by Day 28 | The deadline stays on Day 42 |
| Duration measured from onset, such as more than seven days | Assessment may extend beyond the last eligible onset date |

</div>

We can often plan adequate follow-up by fixing the onset window first and then allowing enough time to evaluate the latest possible event. Each time we extend both together, we need to do the arithmetic again.

## What if the Day 42 counts are still low?

For our original child, we specified enough conditions to answer that question. Another public protocol, for panobinostat plus azacitidine in adults, sent me looking for a marrow report. <a class="dlt-cite" href="#dlt-ref-7">[7]</a>

Consider just the branch for patients with baseline neutrophils above 0.5 × 10⁹/L and platelets above 20 × 10⁹/L. Assume the other evaluation requirements are met and there is no other DLT.

<div class="dlt-grid c3" data-n="17" tabindex="0" role="region" aria-label="Table 17">

| Blood counts | Day 42 marrow finding | Does this criterion establish a DLT? |
| --- | --- | --- |
| Recovered to baseline or better | Not needed to exclude this criterion | No |
| Both counts still below baseline | Persistent marrow hypoplasia as defined | Yes |
| Both counts still below baseline | Hypoplasia criterion not met | No |
| Both counts still below baseline | Specimen collected, report pending | Can't yet tell |

</div>

The middle two rows can have identical peripheral counts. The marrow criterion requires less than 10% cellularity and less than 5% blasts. I added the last row to imagine what might happen on a Friday afternoon.

It's now Day 43. I see a blank in the database. My next call depends on why it's blank.

<div class="dlt-grid c2" data-n="18" tabindex="0" role="region" aria-label="Table 18">

| What's outstanding? | What could resolve it? |
| --- | --- |
| Required duration of observation | Follow the clinical course and check the next assessment date |
| Result from a specimen already collected | Trace the report and record when it became available |
| Attribution or formal medical review | Get the evidence to the designated reviewer |
| A missed assessment in a critical interval | Seek other documentation and apply the protocol's evaluability rules |

</div>

If counts were low on Day 39 and had recovered by Day 43, with no intervening measurements, we might never know whether recovery occurred by the deadline. Drawing blood again today can't recreate the missed observation.

## What does 28 divided by 28 tell a dose-finding design?

TITE-CRM and TITE-BOIN let us use partial follow-up in dose finding. <a class="dlt-cite" href="#dlt-ref-8">[8]</a> When I try to enter C's follow-up fraction, though, I hesitate. What does a value of one tell the program?

<div class="dlt-grid c3" data-n="19" tabindex="0" role="region" aria-label="Table 19">

| Today | Information available | Remaining question |
| --- | --- | --- |
| Day 14, no relevant event yet | 14 days of follow-up | Will a new qualifying event occur? |
| Day 28, A has had no relevant event | 28 days of follow-up | None for this endpoint |
| Day 28, C's counts have been low since Day 24 | 28 days of follow-up | Will this particular event resolve in time? |

</div>

As a fraction of scheduled follow-up, 28/28 is right for both A and C. If that value makes the software treat C as fully assessed without a DLT, we've lost something important. Giving both children 28/42 still leaves them indistinguishable.

There's a wrinkle here. Chen and colleagues showed that at a 30% target, with two completed negative assessments and one pending assessment within the usual window, the original TITE-BOIN rule recommends escalation regardless of that patient's follow-up time. Changing the fraction alone might change nothing in this row. Their example doesn't establish what to do with a known severe toxicity awaiting recovery after the nominal window. <a class="dlt-cite" href="#dlt-ref-8">[8]</a>

Here's the calculation that made me want to explore this further. Retain just one criterion. Only children awaiting recovery on Day 28 can ultimately meet it. All numbers are hypothetical.

<div class="dlt-grid c4" data-n="20" tabindex="0" role="region" aria-label="Table 20">

| At a given dose | Awaiting recovery on Day 28 | DLT among those waiting | Overall DLT risk |
| --- | --- | --- | --- |
| Fewer waiting, most miss the deadline | 20% | 60% | 20% × 60% = 12% |
| More waiting, most recover in time | 60% | 20% | 60% × 20% = 12% |

</div>

Suppose all I know about the dose is the 12% in the last column. Now the physician shows me C's blood counts. What risk can I quote for *this* child?

In one scenario, C belongs to a group with a 60% risk. In the other, it's 20%. We couldn't estimate either number reliably from three children. What I'd like to know is how much of our uncertainty we could resolve using the course we've already observed.

## Could a different design let the fourth child enroll?

Back to the first three children at a new dose. Two have confirmed negative assessments. C is awaiting recovery. Assume there is no separate safety hold. <a class="dlt-cite" href="#dlt-ref-4">[4]</a><a class="dlt-cite" href="#dlt-ref-8">[8]</a><a class="dlt-cite" href="#dlt-ref-9">[9]</a>

<div class="dlt-grid c3" data-n="21" tabindex="0" role="region" aria-label="Table 21">

| Design | What could happen next? | How is C handled? |
| --- | --- | --- |
| Conventional 3+3 with complete cohorts | Wait. Escalate at 0/3 or expand at this dose at 1/3 | Await classification |
| Rolling Six under the protocol below | Another child may enter at this dose if C fits the pending category. No escalation on this row. The committee can hold enrollment | Count patients by assessment status |
| Our cohort-based BOIN | Wait for three outcomes. No early enrollment provision | Use completed binary assessments |
| TITE-BOIN | An ordinary pending assessment may permit a decision or require suspension. Check how this post-window case is specified | Use partial follow-up under the chosen rules and safeguards |
| TITE-CRM | A dose may be assigned with incomplete follow-up. These three records alone don't determine which dose | The model, prior, weights, other dose data and constraints matter |

</div>

The word I want to dwell on is *may*.

In the public NANT 2017-01 protocol, I found the exact row I was looking for. Three enrolled, zero DLTs, two without DLT, one pending. Enroll the next patient at the current dose. There was an asterisk. On the next page, a footnote gave the study committee discretion to wait until everyone had been evaluated. The replacement provision followed separately. <a class="dlt-cite" href="#dlt-ref-9">[9]</a>

I like that asterisk. A coordinator can find the permitted action, and the clinicians can take account of the particular toxicity in front of them. That study had its own window and eligibility rules. The table documents permission. I don't know whether the option was used for any particular child.

The next time I encounter a familiar definition, I'll imagine the same email landing at two different sites. Can both coordinators find the same instructions?

If we want to allow one extra child in our BOIN trial, we also need to say what happens to that child's data. Suppose the protocol requires four completed outcomes once we do this. With the same boundaries, we would escalate at 0/4, stay at 1/4 and de-escalate at 2/4. I'd want to evaluate that policy before opening the trial.

## Can we know the next dose before we know the last outcome?

Move to the highest allowed dose. Five children have completed assessment without a DLT. One is pending. If the BOIN table recommends escalation at the top dose, our hypothetical protocol says to stay. Assume no stopping rule, enrollment cap or safety restriction intervenes.

<div class="dlt-grid c4" data-n="22" tabindex="0" role="region" aria-label="Table 22">

| Sixth child's outcome | Final proportion | BOIN alone | With the dose ceiling |
| --- | --- | --- | --- |
| No DLT | 0/6 = 0% | Escalate | Stay |
| DLT | 1/6 ≈ 16.7% | Escalate | Stay |

</div>

Both proportions fall below 23.65%. If another cohort goes ahead, I know which dose the rule will select. Looking ahead across possible completions has precedents in the dose-finding literature. <a class="dlt-cite" href="#dlt-ref-10">[10]</a>

Before I send “Go ahead,” I have a few more questions. Would a DLT trigger a special safety review? Does the protocol require six confirmed outcomes? Who can release a slot?

<div class="dlt-grid c3" data-n="23" tabindex="0" role="region" aria-label="Table 23">

| What do we know? | Original cohort of three | Six at the highest dose |
| --- | --- | --- |
| Last child's final outcome? | Unknown | Unknown |
| Would that outcome change the next dose? | Yes, escalate or stay | No, stay either way |
| Can we open now? | Our rule says to wait | The calculation alone doesn't tell us |

</div>

I find it easy to skip that bottom right cell. A requirement for six confirmed outcomes would settle it one way. An explicit provision for early review and the requisite approval could settle it the other way.

The Rolling Six example also runs in the opposite direction. We might be allowed to enroll at the current dose while still uncertain about escalation. Whether we know enough depends on the action we have in mind.

## What I'll look for at my next protocol review

I'll write a case like C's in the margin. Then I'll set the clinical, statistical and enrollment sections side by side.

<div class="dlt-grid c2" data-n="24" tabindex="0" role="region" aria-label="Table 24">

| Question | Answer in our example |
| --- | --- |
| Which events count, by onset? | Those starting on Days 1–28. New events later still enter safety review |
| What's the routine observation window? | The first 28 days, with follow-up of specified events |
| When is the evidence sufficient for ascertainment? | For C, documented recovery on Day 35 or adequate evidence of failure to recover through Day 42 |
| Who makes the formal determination, if adjudication is required? | Here the investigator assesses and the designated safety committee confirms |
| When may we act on the dose decision? | After the required outcomes, safety review and written committee authorization |

</div>

These are questions I use to read a protocol. Terminology varies. A clinician may see the result and make the determination in a single sitting.

Run C's Day 35 recovery through the version requiring six weeks of safety observation.

<div class="dlt-grid c3" data-n="25" tabindex="0" role="region" aria-label="Table 25">

| Date | What we can say | What still has to happen |
| --- | --- | --- |
| Day 28 | All scheduled results are available for clinical care | C's course has to unfold |
| Day 35 | Recovery is documented. After confirmation, the cohort is at 0/3 | Seven more days of safety observation |
| End of Day 42 | The minimum observation requirement is met | Review new information and confirm authorization before offering the slot |

</div>

Updating the database every minute wouldn't bring those three dates together. When all we're waiting for is a completed report or a signature, a faster handoff could make a real difference.

I'd also look for instructions on what happens if an outcome changes. Who alerts the sites, holds new enrollment and first doses, reviews assignments already made and authorizes resumption? Friday afternoon is a poor time to start working that out.

## The email I'd send

For the trial in the opening email, we agreed to wait for three confirmed outcomes. There's no provision for rolling enrollment and no separate six-week minimum. The family is waiting for a call.

> Thanks for checking. We have all the results due today. Two children have been cleared, and we're still following the third for blood count recovery. We don't have a replacement slot. Please hold off on enrolling the new patient tomorrow.
>
> I'll check when the next counts are due and get back to you this afternoon. If the counts recover, we can request review then, even before Day 42. Otherwise we'll review the findings at the protocol deadline. Let's give the family a time when they'll hear from us again.

Reading that email back, the part I'd be most reluctant to cut is the second paragraph.

I started out trying to decide whether to enter a zero, a one or leave a cell empty. For a parent deciding whether to put a child in the car tomorrow morning, there's something useful we can say today. We can tell them what we're waiting for and when we'll call again.

## Sources and further reading

1. <span id="dlt-ref-1" class="dlt-src"></span>Horton et al. (2010). [International consensus conference review of toxicity assessment in pediatric ALL](https://pmc.ncbi.nlm.nih.gov/articles/PMC2857540/). See the discussion of hematologic DLT and delays between dose escalations.
2. <span id="dlt-ref-2" class="dlt-src"></span>Brivio et al. (2021). [ITCC-059, phase 1 study of inotuzumab ozogamicin in pediatric ALL](https://doi.org/10.1182/blood.2020007848). See the course 1 definition and second-cohort safety results.
3. <span id="dlt-ref-3" class="dlt-src"></span>[NANT 2009-03 protocol](https://cdn.clinicaltrials.gov/large-docs/35/NCT01601535/Prot_SAP_ICF_000.pdf), amendment 8, January 10, 2018, printed page 17, sections 2.12–2.13 and 4.4. See also the [phase I report describing the 21-day courses](https://pmc.ncbi.nlm.nih.gov/articles/PMC4872349/).
4. <span id="dlt-ref-4" class="dlt-src"></span>[Liu and Yuan on BOIN](https://doi.org/10.1111/rssc.12089) and [Yuan et al. on implementation](https://doi.org/10.1158/1078-0432.CCR-16-0592). I used equal prior probabilities for the three point hypotheses 0.18, 0.30 and 0.42. Rounding the calculated boundaries does not change any of the decisions shown here.
5. <span id="dlt-ref-5" class="dlt-src"></span>[Onvansertib in adult AML](https://cdn.clinicaltrials.gov/large-docs/39/NCT03303339/Prot_000.pdf#page=33), TROV-052, amendment 2, version 6.0, August 7, 2019, section 8.1.1.2.
6. <span id="dlt-ref-6" class="dlt-src"></span>[Ten questions to discuss when designing a phase I dose-finding trial](https://pmc.ncbi.nlm.nih.gov/articles/PMC8205224/). See the discussion of assessment windows and accrual. The numerical risks used here are illustrative.
7. <span id="dlt-ref-7" class="dlt-src"></span>[Panobinostat and azacitidine protocol](https://cdn.clinicaltrials.gov/large-docs/47/NCT00946647/Prot_001.pdf#page=63), amended version 05, pages 63–64, Figure 6-3 and preceding text.
8. <span id="dlt-ref-8" class="dlt-src"></span>[TITE-CRM](https://doi.org/10.1111/j.0006-341X.2000.01177.x), [TITE-BOIN](https://doi.org/10.1158/1078-0432.CCR-18-0246) and [Chen et al. (2025)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12213182/), especially the three-patient example under Rule 2.
9. <span id="dlt-ref-9" class="dlt-src"></span>[The Rolling Six design](https://doi.org/10.1200/JCO.2007.12.7712) and [NANT 2017-01](https://cdn.clinicaltrials.gov/large-docs/67/NCT03332667/Prot_SAP_ICF_000.pdf#page=74), amendment 5, February 21, 2022, section 10.3.1 and the footnote on the following page. For conventional 3+3, see [Table A1](https://pmc.ncbi.nlm.nih.gov/articles/PMC4979131/).
10. <span id="dlt-ref-10" class="dlt-src"></span>[Zhou and Ji's review of dose-finding methods](https://doi.org/10.1214/23-STS895). The [open manuscript](https://arxiv.org/pdf/2006.11676#page=33) discusses look-ahead decisions.
