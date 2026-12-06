---
layout: posts/post
title: "Financial scenario engines: replay the decision"
date: 2026-12-06 00:00:00 +0300
categories: ["fintech"]
tags: ["sector-primitives", "scenario-analysis", "liquidity", "model-risk"]
description: "A worked cash-flow stress test shows why a useful financial scenario engine needs dated inputs, replayable runs and a clear account of what changed."
permalink: "/financial-scenario-engines/"
post_image: "/assets/images/writing/financial-scenario-engines.webp"
post_image_small: "/assets/images/writing/financial-scenario-engines-640.webp"
post_image_medium: "/assets/images/writing/financial-scenario-engines-960.webp"
image_width: 1600
image_height: 900
image_alt: "Parallel metal tracks and calibrated components suggest repeatable paths through a financial model."
image_caption: "AI-generated editorial illustration."
---

A finance team runs a cash forecast on Monday and repeats it on Friday. The projected shortfall has moved by €40,000. Before discussing a financing decision, someone has to explain the difference: a late customer payment, a revised exchange rate, a changed formula or an error. I would evaluate a financial scenario engine by how quickly another person can reconstruct that answer.

## Begin with the decision and its clock

A scenario engine takes a starting state, assumptions about future events and calculation rules, then produces consequences that a decision-maker can inspect. Its purpose should be specific. For the hypothetical manufacturer below, the question is whether cash falls below an internal planning floor of €50,000 during the next four weeks.

That definition supplies a currency, horizon and threshold. It also reveals an omission: weekly closing balances cannot establish whether the firm can meet a payment due before that week's customer receipts arrive. The first version can identify a week needing investigation. A decision about a Tuesday payment requires a dated schedule within that week.

Keep scenarios separate from forecasts and committed actions. The Bank of England makes this distinction explicit in its [2025 bank stress-test design](https://www.bankofengland.co.uk/stress-testing/2025/key-elements-bank-capital): the adverse scenario examines resilience to specified shocks rather than predicting that those events will occur. A company can use the same distinction when testing its own operating plan, with scenarios suited to its actual exposures.

## Follow one delay through four weeks

Assume the manufacturer starts with €90,000 of available cash. It expects €60,000 of customer collections each week. Weekly outflows consist of €30,000 of local obligations and a $22,000 supplier payment. At an illustrative rate of $1.10 per euro, the supplier payment costs €20,000, giving total weekly outflows of €50,000.

Test two changes. First, move the entire week-two receipt into week four. Second, weaken the euro to $1.00 throughout the four weeks, raising the supplier payment to €22,000 and weekly outflows to €52,000. All figures are hypothetical; there are no other flows, conversion fees, interest or funding facilities in this simplified calculation.

| Week | Collections with the delay | Baseline closing cash | Delay only: closing cash | Delay and weaker euro: closing cash |
| --- | ---: | ---: | ---: | ---: |
| 1 | €60,000 | €100,000 | €100,000 | €98,000 |
| 2 | €0 | €110,000 | €50,000 | €46,000 |
| 3 | €60,000 | €120,000 | €60,000 | €54,000 |
| 4 | €120,000 | €130,000 | €130,000 | €122,000 |

Each cell follows the same rule: opening cash plus collections minus payments. The delay-only case finishes with the same €130,000 as the baseline, while touching the €50,000 floor in week two. The combined case reaches €46,000, a €4,000 shortfall against the chosen floor. The exchange-rate change adds €2,000 of cost each week, explaining the €8,000 difference between the final balances.

The result directs the next investigation. Which invoices make up that delayed receipt? On which dates do the supplier and local obligations fall due? Is a proposed response contractually available and timely? A financing facility under discussion should remain a separate scenario until its availability and draw conditions have been established. This is the cash-timing discipline behind my [note on bootstrapping and equity management](/bootstrapping-equity-management/).

## Preserve enough information to replay a run

The engine should retain a run record that another analyst can use without reconstructing the original author's working environment. For this example, that means preserving the invoice and obligation snapshot, the starting cash reconciliation, the exchange-rate convention, the collection-delay rule and the calculation version.

Record two dates where they differ: when a fact became available to the team and when it takes economic effect. A customer's Friday promise to pay next month should not appear in a reconstruction of Monday's forecast. Corrected source data should produce a new input version while leaving the earlier decision record interpretable.

For simulations, a seed is only part of the record. NumPy's [random-stream compatibility policy](https://numpy.org/doc/stable/reference/random/compatibility.html) ties repeatability to the generator, calls and arguments, build, environment and machine. Preserve those dependencies, the input transformations and the output comparison rule. Some calculations require exact agreement; others need a documented numerical tolerance that cannot conceal a material difference at the decision threshold.

An archived spreadsheet or container also needs a restore test. Give the run record to a colleague, let them recreate the output, and have them explain one selected cell from source records. Access permissions and retained data are part of that exercise.

## Explain changes before adding complexity

Run comparisons should isolate why an answer moved. For the example, the receipt delay changes timing while leaving total collections unchanged. The currency shock changes supplier costs. Showing those contributions separately makes the combined trough understandable.

A more complex model may contain interactions: higher costs can change order volumes or customer behavior, for example. In that case, the order in which assumptions are changed can affect the attribution. Document the method and show any interaction term instead of forcing every difference into a misleading single-cause explanation.

Reproducing a result establishes consistency with a saved process. Reviewing the process establishes whether it is suitable for the decision. For complex banking models, the Federal Reserve's [April 2026 model-risk guidance](https://www.federalreserve.gov/frrs/guidance/supervisory-guidance-on-model-risk-management.htm) emphasizes purpose, materiality and independent challenge. The arithmetic schedule above is much simpler than the quantitative models covered by that guidance, but a second person can still challenge its currency convention, missing obligations and collection assumptions.

## Make uncertainty visible at the point of use

A useful report names the input most likely to change the decision. Here, confidence in a large customer's payment date matters more than displaying cash to the nearest cent. Show the receipt's source, the person responsible for following it up and the next date on which the assumption will be reviewed.

Keep the failure state visible too. An unavailable exchange-rate source or an invoice with an unknown currency should leave an exception requiring resolution. Silently treating it as zero can produce an apparently comfortable cash balance while omitting the obligation that creates the problem.

[Monte Carlo simulation](/monte-carlo-simulation-finance/) can extend this analysis when a distribution of outcomes answers the decision question. More paths reduce some sampling uncertainty. They do not establish that a chosen collection-delay distribution or relationship between risk factors describes the business well. Compare the extra modeling effort with the simple stress cases it is meant to improve.

## Test the engine with a second customer

In my [Sector Primitives thesis](/sector-primitives/), Fintech belongs to The Intelligence. A reusable scenario engine fits that family when other businesses can supply their own records and assumptions while relying on a consistent calculation, review and explanation process.

I would ask a founder to onboard a second manufacturer with different invoice identifiers, payment terms and reporting software. Measure the mapping work, the time needed to reproduce an earlier result and the exceptions still requiring the founder. A reusable interface should make the differences explicit while preserving the same accounting relationships.

Then ask the customer to change one assumption and explain the resulting decision. If the team can trace the new cash trough to specific records, preserve the old run and hand the analysis to another operator, the engine has earned trust through observable behavior. That is the capability I want other products to be able to build on.
