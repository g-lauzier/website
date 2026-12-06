---
layout: posts/post
title: "Data contracts: agree on what the number means"
date: 2026-12-06 00:04:00 +0300
categories: ["data-analytics"]
tags: ["sector-primitives", "data-contracts", "data-quality"]
permalink: "/data-contracts/"
description: "A data contract earns its place when it preserves meaning, catches a broken promise, and gives someone responsibility for the repair."
post_image: "/assets/images/writing/data-contracts.webp"
post_image_small: "/assets/images/writing/data-contracts-640.webp"
post_image_medium: "/assets/images/writing/data-contracts-960.webp"
image_width: 1600
image_height: 900
image_alt: "Two precision modules align blue ribbons at a shared joint on a warm paper surface."
image_caption: "AI-generated editorial illustration."
---

A data contract is an agreement between the team producing data and the teams relying on it: what the records mean, which promises can be checked, and what happens when those promises fail. I become interested when the agreement survives a change of team or tool. That is where a useful document can become a reusable protocol.

## Start with the meaning of a row

Consider a fictional retailer sharing an order dataset with finance and merchandising. Order A totals €120 and contains two items. Order B totals €80 and contains one. The dataset initially has one row per order, so adding its order totals gives €200.

A developer joins the orders to their items so merchandising can examine individual products. The exported rows now look like this:

| Order | Item | Order total repeated on the row |
| --- | --- | ---: |
| A | First item | €120 |
| A | Second item | €120 |
| B | Only item | €80 |

The same sum now gives €320: an overstatement of €120, or 60%. The amount column is still numeric, the identifiers still look valid, and the export finishes successfully. What changed was the *grain*: the thing each row represents.

The contract should say whether a row is an order, an order item, or a payment event. It should also explain how the amount is defined and whether it can be added across those rows. An order total repeated on item rows can be useful, but it needs a name and an aggregation rule that make repetition explicit.

The [Open Data Contract Standard's schema section](https://bitol-io.github.io/open-data-contract-standard/v3.2.0/schema/) supports business descriptions and a description of data granularity alongside the physical schema. Those fields create a place to record meaning. The teams still have to agree on the definition and enforce it in their own pipeline.

## Turn the agreement into observable promises

For this example, I would start with a small contract the producer can maintain and consumers can test. Each promise needs a consequence when it fails.

| Promise for the order dataset | Evidence to collect | Response to a violation |
| --- | --- | --- |
| One row per order ID in a published snapshot | Duplicate count and offending IDs | Hold the new snapshot for investigation |
| Amounts use euros and represent order totals before refunds | Currency checks and reconciled sample orders | Stop publishing a total whose unit or definition is uncertain |
| The snapshot has a declared cutoff and publication time | Source cutoff, run ID, completion time | Mark the output stale when the agreed publication window is missed |
| Corrections can be traced to an earlier record | Revision identifier and reference to the corrected order | Rebuild affected outputs and notify their owners |

The responses above are proposed operating choices for this retailer. A duplicate detector should not silently delete whichever row happens to arrive second. That could hide the very change in grain that caused the problem.

Some checks are mechanical; others need sampled reconciliation with the source process. A numeric value can be in the right currency and still describe the wrong commercial event. This is why I distinguish an order total from the money that eventually reaches the bank in [my note on payment finality and reconciliation](/payment-finality-and-reconciliation/).

## Version meaning as carefully as shape

Compatibility has several layers. A reader may still be able to parse the next export while interpreting it incorrectly. Renaming a field can break software visibly; changing “order total” from before refunds to after refunds can leave the same software running with a different result.

[Confluent's Schema Registry documentation](https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html) explains compatibility rules for schema evolution, including checks against earlier versions. Those rules are useful for the supported formats. My additional requirement is an explicit review of business meaning, including grain, units, time boundaries, and aggregation.

Suppose the retailer needs item-level reporting. Publish a separately identified item dataset and keep the order dataset's promise intact while consumers migrate. Give the new dataset its own contract version and sample records. Have finance run its existing reconciliation and merchandising run its product analysis before changing the production dependency.

Keep three versions distinguishable: the contract describing the promise, the transformation code, and the data snapshot. If the board's report changes next week, the team needs to know which of those changed. A version string attached only to the file layout cannot answer that question.

## Give failures an owner and a recovery path

A contract needs an operating relationship. The producing team must know who can approve a definition change, who investigates a failed check, and which consumers need to hear about a correction. A team address with a maintained escalation path is more useful than the name of someone who left months ago.

For the duplicated-order example, preserve the rejected snapshot and its failed uniqueness check under appropriate access controls. Reproduce the join, fix the transformation, and publish a corrected snapshot with a new identifier. If the faulty snapshot had already reached consumers before the check failed, identify and correct the reports that used it. Correcting the producer's table does not by itself correct a spreadsheet already sent to a manager.

Lineage can help connect those records. OpenLineage's [data quality assertions facet](https://openlineage.io/docs/spec/facets/dataset-facets/data_quality_assertions/) records test outcomes against a dataset or column, and its [dataset version facet](https://openlineage.io/docs/spec/facets/dataset-facets/version_facet/) provides a place for a dataset version. Recording those observations does not execute the repair. Someone still needs authority to decide what to republish and whom to notify.

I would rehearse this with a deliberately broken sample before adopting the service. Can a consumer see that the new snapshot failed, identify the last acceptable one, and understand how stale it is? That question is more informative than whether the catalog displays a green badge during an uneventful week.

## Test whether a second team can use it

A founder can solve the first retailer's reporting problem through careful consulting. To understand the product opportunity, I would bring a second consumer into the exercise: a forecasting team with its own pipeline and release schedule.

Give that team the contract, a valid snapshot, and the duplicate-order sample. Observe what it can verify without the original developer explaining the joins. Then introduce an agreed change in definition. Record the time spent interpreting the change, updating checks, coordinating release, and repairing downstream outputs. Those observations expose which work the proposed engine actually removes.

The commercial question follows. Who pays to maintain these checks and coordinate the exceptions? A protocol may be freely adopted while a company earns revenue from running validation, integrating evidence into existing tools, or reliably routing incidents. I would ask a buyer which of those responsibilities it wants to purchase and measure the support required to deliver it.

Within [my Sector Primitives thesis](/sector-primitives/), this sits in **Data & Analytics, part of The Intelligence**. The primitive is an agreement that independent teams can implement and verify, supported by an engine that tests its promises. It earns trust when a changed number comes with an explanation, a responsible owner, and a recoverable history.
