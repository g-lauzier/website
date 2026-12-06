---
layout: posts/post
title: "Which payment should the treasurer release first?"
date: 2012-09-20 09:00:00 +0000
retrospective_added_at: 2026-12-06 12:49:06 +0300
author: "Guillaume Lauzier"
categories: ["fintech", "venture"]
tags: ["partner-notes", "historical-partner-notes", "managing-partner", "general-partner", "intraday-liquidity", "payment-systems"]
permalink: "/intraday-liquidity-payment-rail/"
description: "Two payments and one late receipt show when scheduling software can save a bank liquidity and when the treasurer needs additional funds."
post_image: "/assets/images/writing/intraday-liquidity-payment-rail.webp"
post_image_small: "/assets/images/writing/intraday-liquidity-payment-rail-640.webp"
post_image_medium: "/assets/images/writing/intraday-liquidity-payment-rail-960.webp"
image_width: 1600
image_height: 900
image_alt: "Blue glass discs queue behind a brass gate beside an empty stone tray."
image_caption: "AI-generated editorial illustration."
---

At nine in the morning a bank has €4 million available and two payments to make. One customer needs the money at another bank by 09:30. The other has agreed to delivery by 11:00. An expected receipt will bring the day’s funds comfortably above the combined amount due. Which instruction should the bank release first?

For a partnership evaluating software that schedules payments, this small example is a better starting point than a throughput chart. A good scheduler can help a treasurer meet a deadline with funds already available. The investment question is whether it can do that repeatedly under the rules the bank actually uses.

## Two orders of payment, one closing balance

Assume a fictional euro settlement account. Each outgoing payment settles in full when released with sufficient funds. The bank can choose when to submit the flexible instruction. There are no overdrafts, offsetting payments or fees in the example.

| Time | Instruction or receipt | Amount |
| --- | --- | ---: |
| 09:05 | Flexible customer payment arrives, due by 11:00 | €3m out |
| 09:20 | Time-critical payment arrives, due by 09:30 | €2m out |
| 10:15 | Expected receipt settles | €2m in |

If the bank submits the first instruction immediately, its available balance falls to €1 million. The second payment then waits for funding. At 10:15 the receipt takes the balance to €3 million, enough to send the €2 million payment and finish with €1 million. The 09:30 deadline has been missed by 45 minutes.

Now suppose the treasurer knows about the forthcoming urgent obligation and has authority to hold the flexible instruction. Paying the urgent €2 million at 09:20 leaves €2 million. The 10:15 receipt restores the balance to €4 million. The bank sends the flexible €3 million and ends with €1 million again. Both customers receive their payments on time. The bank has used the flexibility one customer granted to keep its promise to the other.

## The treasurer and the system operator buy different things

The Basel Committee’s 2008 liquidity principles asked banks to manage funding within the day so they could meet their obligations on time, including under stress. In April 2012, CPSS and IOSCO published separate principles for financial market infrastructures. Their account of settlement design covers queues, priorities and offsetting arrangements. A vendor pitching a bank can offer to improve the instructions the bank submits. Changing how the central system processes instructions requires authority at a different level. [Basel Committee, September 2008](https://www.bis.org/publications/200809-guidelines-principles-sound-liquidity-risk-management-and-supervision) · [CPSS–IOSCO, April 2012, Annex D](https://www.bis.org/publications/principles-financial-market-infrastructures.pdf)

That distinction changes what I would buy. A treasurer may have enough authority to set aside money for a known deadline, yet have no right to delay a different client’s instruction. Before paying for an optimizer, I would ask to see the permitted release window and who may change it. An attractive replay that assumes unavailable discretion gives the bank little to use on Monday morning.

## Move the receipt to 11:30

With a late receipt, the second schedule pays the urgent instruction but leaves only €2 million to meet the €3 million deadline at 11:00. The remaining €1 million gap has to come from somewhere. In this case the system earns its fee if it identifies the shortfall early enough for the treasurer to arrange funding or reach an agreement with the customer. A green queue indicator at 10:59 offers little help.

I would test a prospective investment on historical instructions with the timestamps, release restrictions and balances that were known at each decision. Let the treasury team choose its existing policy as the comparison. Count missed deadlines under each policy and measure the largest amount of additional funding each needed. Then let the treasurer pick the replay with the worst result and explain which instruction the software could safely have moved.

I would finance a wider rollout once a second bank can supply those inputs, use the same scheduling logic and verify that a better result came from decisions it had authority to make. That is the part of the rail that can travel from one customer to the next.
