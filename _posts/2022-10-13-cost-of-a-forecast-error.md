---
layout: posts/post
title: "How many spare modules should go on the truck?"
date: 2022-10-13 09:00:00 +0000
retrospective_added_at: 2026-12-06 12:49:06 +0300
author: "Guillaume Lauzier"
categories: ["ai", "venture"]
tags: ["partner-notes", "historical-partner-notes", "managing-partner", "general-partner", "forecasting"]
permalink: "/cost-of-a-forecast-error/"
description: "A touring crew packing spare display modules compares an AI forecast with a dispatcher’s rule and prices the cost of mistakes in both directions."
post_image: "/assets/images/writing/cost-of-a-forecast-error.webp"
post_image_small: "/assets/images/writing/cost-of-a-forecast-error-640.webp"
post_image_medium: "/assets/images/writing/cost-of-a-forecast-error-960.webp"
image_width: 1600
image_height: 900
image_alt: "Two blue display modules and a coiled cable sit in the fitted foam of an open flight case."
image_caption: "AI-generated editorial illustration."
---

A production manager has room for several spare display modules on a truck. A module that comes home unused costs a little extra to carry. A missing module can mean an emergency delivery to a venue hundreds of kilometres away. When a founder offers to predict how many spares to pack, I want the production manager in the room to price both mistakes.

## Four departures and three packing lists

Take a fictional equipment supplier that decides on the load by noon the day before departure. Its current rule packs the number of modules used on the most recent comparable show. An AI vendor proposes a different packing quantity for each trip. For this exercise, suppose every missing unit can be sourced locally for an incremental €240. An unused unit costs €40 in extra handling and transport. Each unit has the same incremental cost, and all proposed loads fit the truck.

| Departure | Spares actually needed | Current rule | Vendor's plan | Current rule plus one |
| --- | ---: | ---: | ---: | ---: |
| A | 3 | 2 | 5 | 3 |
| B | 5 | 4 | 6 | 5 |
| C | 1 | 2 | 3 | 3 |
| D | 3 | 2 | 4 | 3 |

The current rule misses by exactly one unit on every departure, for a mean absolute error of 1. The vendor misses by six units in total, or 1.5 per departure. Yet the current rule leaves the truck short three times and carries one surplus module. That costs €760. The vendor carries six surplus modules at a cost of €240. Measured against the current plan, its larger average error buys a €520 reduction in operating cost across these four trips.

Now give the dispatcher a pencil. Adding one spare to each order from the current rule covers demand on all four trips and leaves a two-module surplus on trip C. The bill is €80. On this example that simple adjustment beats the vendor by €160 before any licence fee. Four fictional trips settle the arithmetic. A prospective test would have to establish whether either advantage holds over a season.

Tilmann Gneiting showed how the choice of scoring rule determines which forecast is appropriate, including cases where the costs of guessing high and low differ. For procurement I would agree on how to count relevant costs before either party chooses its model. That makes the dispatcher's inexpensive alternative visible from the beginning. [Evaluating Point Forecasts, December 2009](https://arxiv.org/abs/0912.0902v1)

## Reconstruct the moment the truck leaves

At noon, dispatch may know the venue, expected load and age of the modules. A request from the lighting crew at soundcheck belongs to a later decision. I would ask for a replay in which each packing list is produced with the records dispatch actually had at its deadline. The same constraints, including weight limits and available stock, must apply to all three plans.

The outcome records also deserve a look. If the truck carried two spares, the inventory log might show two issued even when the crew needed three. I would reconcile warehouse issues with emergency purchases and technician reports, and mark dates where the full requirement is unknown. Treating two issued as two required would quietly reward underpacking.

There are venues where a missing module cannot be replaced in time. A credible pilot needs a way to flag those bookings in advance. Their potential cost includes an interrupted performance, which the €240 assumption does not capture. The supplier could keep a separately agreed minimum reserve for those shows and measure all proposed plans under that constraint.

## Put the purchase price on the dispatch sheet

I would set up a prospective trial spanning different venues and keep each recommendation before the actual demand is known. On every departure, record what the dispatcher chose, any override, why it happened, and what the emergency solution actually cost. A buyer can then compare the engine with the best simple packing rule available under the same conditions. Savings have to cover the subscription, integration and time spent maintaining the input records.

For my investment decision, the most revealing booking would be one on which the engine and the experienced dispatcher disagree by several units. I would ask them both to seal their packing lists before noon. If the company can explain where the disagreement came from and repeatedly improve the buyer's economics on those bookings, it has a concrete reason to earn a renewal.
