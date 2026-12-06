---
layout: posts/post
title: "Software economics begin with the unit of work"
date: 2024-02-15 09:00:00 +0000
retrospective_added_at: 2026-12-06 03:23:23 +0300
author: "Guillaume Lauzier"
categories: ["venture"]
tags: ["partner-notes", "managing-partner", "general-partner", "unit-economics"]
permalink: "/software-economics-unit-of-work/"
description: "Underwrite software economics through the work customers pay for, the full delivery effort, and the assumptions connecting growth to profit."
post_image: "/assets/images/writing/software-economics-unit-of-work.webp"
post_image_small: "/assets/images/writing/software-economics-unit-of-work-640.webp"
post_image_medium: "/assets/images/writing/software-economics-unit-of-work-960.webp"
image_width: 1600
image_height: 900
image_alt: "A polished blue glass cube rests on a brass inspection plate beside a press and rough glass fragments."
image_caption: "AI-generated editorial illustration."
---

A software company's unit economics depend on what counts as a unit. An API request, an accepted result, and a customer invoice can describe different amounts of work. Before underwriting an engine, I want to connect the service the customer buys to the resources required to deliver it—and then ask whether that relationship improves as the business grows.

## Start with the promise the customer pays for

Consider a fictional AI company that converts supplier documents into validated procurement records. Its contract charges €2.50 for each record that meets agreed acceptance criteria. An unsuccessful attempt earns no fee, and a retry cannot produce a second charge for the same record.

During an illustrative month, customers submit 10,000 documents. Processing requires 12,500 model attempts, including retries, and produces 8,000 accepted records. Under this simplified contract, those records earn €20,000 in usage fees. Assume all relevant delivery obligations are satisfied in the month, with no refunds or further acceptance conditions.

The 10,000 submissions describe demand. The 12,500 attempts describe one source of resource consumption. The 8,000 accepted records describe billable output. I would retain all three measures, because collapsing them into “transactions processed” would obscure the relationship the investment model needs.

Acceptance must also have a consistent meaning. If the company changes its validation threshold, the resulting improvement in accepted volume needs explanation. A higher billable count produced by relaxing the customer's requirement is a different proposition from delivering the same quality more efficiently.

## Define the cost boundary before presenting a margin

Suppose the following costs are assigned to that month's document cohort. These amounts are hypothetical, and labor is allocated using recorded delivery time and a stated cost rate.

| Delivery input | Illustrative cost | Evidence I would examine |
| --- | ---: | --- |
| Model execution, including retries | €3,750 | Provider invoices matched to processing records |
| Extraction, storage, and data transfer | €1,250 | Usage records and the allocation method |
| Human validation and correction | €2,400 | Time records, acceptance results, and cost rates |
| Customer operations assigned to this work | €600 | Work logs and the scope of assistance |
| Total assigned delivery cost | €8,000 | Reconciliation to the underlying records |

The resulting **illustrative delivery contribution** is €12,000: €20,000 of fees less €8,000 of assigned cost. That is €1.50 per accepted record, or 60% of the fees. This defined management measure is not financial-statement gross margin or operating profit.

The calculation excludes base service capacity, fixed product development, sales, general administration, financing, taxes, and any other unallocated costs. Some assigned labor may remain on payroll even if volume falls. I would show both the allocation used here and the actual cash commitments, rather than treat every assigned cost as immediately avoidable.

[Snowflake's fiscal 2023 accounting policies](https://www.sec.gov/Archives/edgar/data/1640147/000164014723000030/R11.htm) include infrastructure, support and service engineering personnel, amortization, and overhead in cost of revenue, while separately describing research and development. The comparison reinforces why a delivery worksheet needs reconciliation to the company's accounting classifications before anyone compares its percentage with a public company's gross margin.

## Test the assumptions that can consume the contribution

Suppose the same processing effort produces only 6,000 accepted records. Holding the €8,000 assigned cost constant solely for this sensitivity, fees fall to €15,000 and delivery contribution falls to €7,000, or about 46.7%. The cost per accepted record rises from €1 to about €1.33.

Actual delivery costs could change as well. More difficult documents might require additional correction, longer model calls, or another round of customer review. A fixed-cost sensitivity isolates one effect; a realistic operating case must connect those effects before treating the result as a forecast.

Google's original [2016 SRE discussion of overload](https://sre.google/sre-book/handling-overload/) describes retry budgets and the risk of multiplying requests across service layers. My underwriting question is how repeated work reaches the company's bill, and whether the customer can be charged for any of it.

The engineering team should own the explanation of failure behavior. The investment team should understand its consequence for delivery contribution, customer commitments, and required capacity. My [inference-engine evaluation framework](/inference-engine-evaluation/) examines the workload evidence; this financial model asks what that evidence permits the partnership to underwrite.

## Put capacity and cash on the same calendar

A positive contribution per record does not establish that the company can finance its growth. The business still has to maintain the product, acquire customers, pay the team, and bridge the period between paying suppliers and collecting invoices.

In the fictional month, imagine a further €16,000 of fixed operating costs outside the delivery worksheet. The €12,000 contribution then leaves a €4,000 shortfall against those costs, before any other items. That simple comparison is useful precisely because the attractive unit percentage does not make the remaining budget disappear.

Next, inspect when the costs can move. A reserved compute commitment may stay payable through a quiet quarter. A reviewer can handle only a finite amount of work before the company needs another person. Expansion into a new region may require a separate minimum capacity commitment before the first customer reaches expected usage.

Cash timing needs its own schedule. An invoice earned this month and collected next month does not fund a supplier paid today. I would connect the operating case to a dated cash forecast, with explicit collection assumptions and enough detail to locate the next financing need.

## Distinguish a cheaper input from stronger pricing power

Suppose the model provider cuts its execution price by 30%, while the other assumptions remain unchanged. The €3,750 execution cost falls by €1,125, reducing total assigned delivery cost to €6,875. Contribution becomes €13,125, or approximately 65.6% of the original €20,000 fee base.

That is a useful improvement, but its durability deserves examination. Can competing suppliers obtain the same reduction? Does the customer's procurement team expect a lower price at renewal? Which part of the accepted result still depends on the company's own capability?

A separate sensitivity makes the commercial issue visible. If the customer price falls from €2.50 to €2 per accepted record while the original €8,000 delivery cost remains, fees become €16,000 and contribution becomes €8,000, or 50%. Price pressure and input savings can arrive together; neither should be modeled only when it improves the outcome.

For a reusable engine, I look for a defensible relationship between the customer's requirement and the company's delivery capability. Reliable validation, integration, and exception handling might support that relationship. Their value needs evidence from customer choices and renewal discussions, not an assumption that lower model prices will automatically become supplier profit.

## Translate the operating evidence into an investment decision

The investment memo should identify which economic uncertainty the next capital is intended to resolve. In this example, that might be whether a broader document mix can meet the existing acceptance standard without increasing human correction faster than fees.

The founder needs a feasible plan for that work: its cost, customer participation, measurement period, and stopping conditions. The partnership needs to understand the result that would support further investment and the result that would require a different price, scope, or delivery model.

I would bring those observations into the [investment-committee decision](/investment-committee-disagreement/) alongside the market and team assessment. A useful model should let another partner explain what has to remain true for growth to improve the business, and which changes would invalidate the current case.

My interest in [rails, protocols, and engines](/sector-primitives/) rests on their capacity to serve repeated work. The investment case becomes stronger when the company can show how that work creates accepted value, what delivering it consumes, and why enough of the value can remain with the business.
