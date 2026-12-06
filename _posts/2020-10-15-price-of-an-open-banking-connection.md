---
layout: posts/post
title: "When a bank feed misses month-end close"
date: 2020-10-15 09:00:00 +0000
retrospective_added_at: 2026-12-06 12:49:06 +0300
author: "Guillaume Lauzier"
categories: ["fintech", "venture"]
tags: ["partner-notes", "historical-partner-notes", "managing-partner", "general-partner", "open-banking", "account-data"]
permalink: "/price-of-an-open-banking-connection/"
description: "A Luxembourg bookkeeper’s month-end close tests what an open banking connection is worth after consent, authentication, and a missing transaction."
post_image: "/assets/images/writing/price-of-an-open-banking-connection.webp"
post_image_small: "/assets/images/writing/price-of-an-open-banking-connection-640.webp"
post_image_medium: "/assets/images/writing/price-of-an-open-banking-connection-960.webp"
image_width: 1600
image_height: 900
image_alt: "A blue glass arch connects an open ruled ledger to a closed book on a stone desk."
image_caption: "AI-generated editorial illustration."
---

A bookkeeper opens the bank feed on Thursday morning and finds Tuesday’s balance. The cash figure looks plausible and the bank’s logo is still green. She has a supplier run to approve. How does she know whether the account has been quiet for two days or the feed stopped working?

Imagine a Luxembourg accounting software company choosing a provider for its bank feeds in October 2020. It wants balances and booked transactions from customers’ designated payment accounts. Its customers need to know which accounts are current, which need attention and when they can close their books. I would start the commercial negotiation by asking the bookkeeper to define a usable feed.

## Follow one account through a close

For a pilot, the buyer and supplier might agree that an account qualifies if its authorized feed delivers the relevant booked transactions through the agreed cutoff, the figures reconcile to an independently obtained statement for the same period, and the bookkeeper can check when it was last refreshed. A successful request returning an old balance fails that test. A fresh response with no new transactions can pass it.

Consider a hypothetical intake of 400 businesses, each seeking to connect one account. Of those, 320 complete their first connection. Of the 320, only 300 deliver an agreed, reconciled month-end record. Under an illustrative fee of €8 per account meeting that month’s test, the supplier earns €2,400 for that close. Contracting for €8 per initial connection would instead produce a €2,560 invoice. The €160 difference buys twenty accounts on which the bookkeeper still has work to do.

The distinction influences what the supplier builds. A precise last-refresh time, an explanation of a missing statement entry and a repeatable way to repair gaps all have a commercial purpose under the first contract. A count of completed sign-ins rewards a different part of the journey.

## The screen the customer sees three months later

In June 2020, the European Banking Authority explained how the rules then applied to access under the limited account-information exemption. The customer had to authenticate again at least every 90 days to continue that access. The account-information provider was responsible for obtaining the customer’s explicit consent. In August, Luxembourg’s financial supervisor endorsed the EBA’s interpretation, including its distinction between customer authentication and an account provider imposing additional consent checks. [EBA opinion, paragraphs 29–32 and 42–44](https://eba.europa.eu/publications-and-media/press-releases/eba-publishes-opinion-obstacles-provision-third-party) · [Luxembourg CSSF, August 2020](https://www.cssf.lu/en/2020/08/communication-related-to-the-eba-opinion-on-obstacles/)

Return to the 300 accounts that produced a usable first close. At the first close after their next authentication is due, suppose 40 customers have deliberately stopped sharing, 20 want to continue but cannot finish the bank’s authentication, and 240 complete it. If twelve of those 240 feeds then miss the agreed cutoff, only 228 accounts earn the fee. The invoice for the original group is €1,824 for this close, down €576 from €2,400.

Those 72 missing fees have three different explanations. A customer who has withdrawn access has made a choice the service should honor. Someone who keeps getting returned to the sign-in screen needs a way to complete authentication. Someone who completed it and received late records needs the supplier to investigate delivery. Treating all three as cancellations would send the account team after the wrong people and leave the bookkeeper’s original problem unresolved.

## Test the second buyer’s books

My diligence request would be a small set of customer-authorized comparisons against bank statements at the dates the buyer actually closes its books. I would want results by institution and by month, including the accounts that dropped out of the sample. A sample dominated by one bank leaves open how much work the next integration will require.

Then I would hand the same commercial terms to another accounting platform. Can its bookkeepers see when each feed is current? Can the supplier explain a discrepancy without obtaining information outside the customer’s permission? Will that second platform pay for each completed close at a price that covers investigation and support? A recurring purchase on those terms would give me a reason to invest in maintaining the connection through the months between sign-up and the buyer’s next contract renewal.
