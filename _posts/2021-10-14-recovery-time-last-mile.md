---
layout: posts/post
title: "When does the recovery clock stop?"
date: 2021-10-14 09:00:00 +0000
retrospective_added_at: 2026-12-06 12:49:06 +0300
author: "Guillaume Lauzier"
categories: ["cybersecurity", "venture"]
tags: ["partner-notes", "historical-partner-notes", "managing-partner", "general-partner", "service-recovery"]
permalink: "/recovery-time-last-mile/"
description: "A ticket that fails at the door gives a venue a way to measure recovery, reconcile missing sales, and price a rehearsal with its supplier."
post_image: "/assets/images/writing/recovery-time-last-mile.webp"
post_image_small: "/assets/images/writing/recovery-time-last-mile-640.webp"
post_image_medium: "/assets/images/writing/recovery-time-last-mile-960.webp"
image_width: 1600
image_height: 900
image_alt: "An open reel case, a brass stopwatch and a mounted blue reel share a workshop bench."
image_caption: "AI-generated editorial illustration."
---

At 10:00 a ticketing system is back online. The database opens, the homepage loads, and the team that restored it can see yesterday's concert. Outside the venue a steward scans a valid ticket issued just before the outage. It fails. Where should the recovery clock stop?

For a business that sells tickets, I would stop the clock when the agreed customer journey works again and the venue has an acceptable procedure for transactions it still needs to reconcile. A vendor selling recovery software might have agreed to a narrower job. Both parties need to know where its responsibility ends before they attach a price to the promise.

## Choose what needs to survive

The 2010 NIST contingency planning guide asks system owners to identify operational priorities, the length of disruption they can tolerate and how far back they may have to recover data. Its terms for recovery time and recovery point describe different requirements. A company can restore its service quickly using data that are too old for a particular customer operation. [NIST SP 800-34 Rev. 1, sections 3.2 and 3.6](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-34r1.pdf)

A real incident gives that distinction some weight. In its February 2017 postmortem GitLab reported losing recent database changes, including comments and user accounts. The code repositories escaped the data loss, although users could not reach them during the outage. Different kinds of information and different user actions had different outcomes inside the same service. [GitLab's database outage postmortem, February 10, 2017](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/)

## Give the venue a clock of its own

Take a fictional afternoon exercise that begins at 14:00. The ticket database is restored by 14:38. The newest consistent copy contains orders through 13:48. The supplier has taken 38 minutes to bring the data store back, with a twelve-minute gap immediately before the disruption. If 75 paid orders arrived during that gap, the venue has 75 transactions to reconcile. Calculating the count requires an independently retained record of completed orders. The age of the restored copy tells you how far back to look, and by itself says nothing about the number of customers affected.

Suppose the venue retains a separate ticket-issuance record that links each order ID to its ticket and seat. Staff match that record with an authorized payment report by order ID and complete reconciliation at 15:05. The first successful test then takes place at 15:12. A steward accepts a ticket for a reconciled order and the system records that the ticket has been used. The exercise took 72 minutes from interruption to that particular proof. A purchase agreement could promise faster database recovery and still leave the venue with the same 72-minute wait. The missing commercial term is who owns the interval after 14:38.

What would shorten it? If most of the delay occurred while the venue waited for permission to retrieve the payment report, buying faster storage would have little effect on that exercise. If matching the recovered orders required manual judgment, a reusable reconciliation tool might be worth funding. I would compare the time spent in each stage across a second drill before deciding which improvement to buy.

## Price the rehearsal as part of the service

I would ask the founder to quote for a quarterly exercise in which the venue chooses the test order and its operations lead signs off on the result. The quote should say who prepares the data, who can authorize access, what the venue must supply, and how the participants record unresolved transactions. That gives both sides a concrete definition of the work that recurs after the sale.

It also gives a partnership a way to distinguish a software engine from a bespoke exercise. Ask a second venue to run the rehearsal with a different payment provider. Record which parts of the recovery process it can reuse, which permissions must change, and how much staff time is required to demonstrate a valid ticket at the door. If the second customer can run a credible drill with materially less engineering help, the vendor has evidence for an engine that can grow. A backup completed at midnight is a technical milestone. The steward admitting the right customer is the outcome for which this buyer can set a budget.
