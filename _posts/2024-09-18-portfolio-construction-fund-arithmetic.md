---
layout: posts/post
title: "Portfolio construction starts with fund arithmetic"
date: 2024-09-18 09:00:00 +0000
retrospective_added_at: 2026-12-06 02:30:00 +0300
author: "Guillaume Lauzier"
categories: ["venture"]
tags: ["partner-notes", "managing-partner", "general-partner", "portfolio-construction"]
description: "Connect fund size, check size, reserves, dilution and distributions in a portfolio model whose assumptions another partner can challenge."
permalink: "/portfolio-construction-fund-arithmetic/"
post_image: "/assets/images/writing/portfolio-construction-fund-arithmetic.webp"
post_image_small: "/assets/images/writing/portfolio-construction-fund-arithmetic-640.webp"
post_image_medium: "/assets/images/writing/portfolio-construction-fund-arithmetic-960.webp"
image_width: 1600
image_height: 900
image_alt: "Graphite blocks and blue glass weights are arranged in separate compartments of a brass tray."
image_caption: "AI-generated editorial illustration."
---

A fund can have a persuasive thesis and an incoherent portfolio plan. The promised number of investments, desired ownership and follow-on capacity may each sound reasonable until they compete for the same euro. I want a construction model that exposes those conflicts before a partner makes a promise to a founder or an LP.

## Start with the capital available to invest

Consider a wholly hypothetical fund with €50 million of commitments. For planning purposes, assume €8 million will cover management fees and fund expenses over its life, leaving €42 million for investments. This is an illustrative lifetime budget, not an assumed industry fee rate. Actual charges, timing, offsets and contingencies would come from the partnership's terms and operating plan.

Split that investable budget into €24 million for initial investments and €18 million for follow-ons. At an average €1 million initial check, the first allocation supports 24 companies. It cannot support 30 such checks while retaining the same reserve budget.

| Planned use | Amount | Question the partnership must answer |
| --- | ---: | --- |
| Lifetime fees and fund expenses | €8m | Which assumptions could increase this requirement? |
| Initial investments | €24m | Can the strategy find and underwrite 24 suitable €1m entries? |
| Follow-on investments | €18m | Which later decisions could justify concentrating this capital? |
| Total commitments allocated | €50m | Does the schedule remain fundable when several needs arrive together? |

Commitments also have a calendar. Money expected from future capital calls is different from cash available for a closing tomorrow. I would reconcile the investment schedule with call procedures, existing obligations and the expense forecast. Recycling and borrowing should enter the model only under the applicable terms, with their consequences shown separately.

[ILPA's 2019 Principles](https://ilpa.org/wp-content/uploads/2019/06/ILPA-Principles-3.0_2019.pdf) call for clear fee, expense and carried-interest reporting. The model should make those charges traceable to the agreed terms.

## Follow ownership through the financing path

A €1 million investment at a €10 million post-money equity valuation buys 10% in a simplified priced round. That percentage is an entry condition. It is not the percentage the fund can assume it will own at exit.

Suppose two subsequent rounds each sell 20% of the company to new capital, and the fund does not participate. Ignoring other changes to the share count, its holding moves from 10% to 8%, then to 6.4%. An eventual €500 million available to equity holders would produce €32 million for that stake if every share participates equally.

Under those assumptions, generating €50 million of proceeds from that holding alone would require €781.25 million available to equity holders: €50 million divided by 6.4%. This is a reverse calculation that makes an underwriting assumption visible. It is not a forecast or a claim that the company can reach that outcome.

The equality assumption matters. Gornall and Strebulaev's [2017 valuation research](https://gsbpreserve.stanford.edu/view/3849) examines how contractual protections make different share classes economically unequal. A financing headline therefore cannot substitute for a distribution model. I would include the actual capitalization, option pool, convertibles, preferences and debt before using ownership to estimate proceeds.

Founders face the other side of this calculation in [bootstrapping and equity management](/bootstrapping-equity-management/). A useful conversation makes the financing path understandable to both sides, including the capital needed to reach the next meaningful milestone.

## Translate company proceeds into fund distributions

Portfolio proceeds, investment profit and investor distributions are different stages of the same calculation. Returning to the hypothetical fund, assume all €42 million allocated to investments is deployed and eventually produces €126 million in cash proceeds. The gross multiple on investment cost is 3.0 times.

To see the effect of the other costs, treat the entire €50 million capital pool as one illustrative investor account. Assume it is fully contributed, including the €8 million spent on fees and expenses. For this calculation only, carry equals 20% of the profit remaining after returning all €50 million. Assume no preferred return, recycling, borrowing, taxes or other adjustments.

The result is straightforward:

- Cash available before carry: **€126m**.
- Profit above contributed capital: **€126m − €50m = €76m**.
- Carry under the stated assumption: **20% × €76m = €15.2m**.
- Distributions to the illustrative investor account: **€110.8m**, or **2.216 times** its €50m contribution.

The 3.0-times gross investment result and the approximately 2.22-times net result answer different questions. Neither calculation supplies an IRR, because the dates of contributions and distributions have not been specified. A model with actual partners would also allocate their interests and apply the agreed distribution waterfall.

I would show this bridge before discussing a target return. Otherwise, a conversation can move between company multiples, portfolio multiples and investor outcomes while silently changing the denominator.

## Concentration has several dimensions

Suppose six of the initial 24 companies later receive €3 million each from the €18 million reserve pool. Each selected company then has €4 million of total investment cost. Together, those six represent €24 million, or about 57.1% of the €42 million deployment budget.

One of those positions represents approximately 9.5% of invested cost and 8% of fund commitments. Its share of portfolio value can subsequently become much larger or smaller. A concentration limit expressed against commitments therefore describes something different from a concentration report based on current valuations.

I would examine exposure beyond the company count. A payment provider, a security platform and an AI infrastructure business could all depend on the same group of customers continuing to spend. Different sector labels would then conceal a common commercial vulnerability. A shared supplier, financing window or distribution channel can create another connection worth investigating.

This matters to my interest in [rails, protocols and engines](/sector-primitives/). Reusability can create an attractive business, but owning several reusable systems does not automatically diversify their underlying dependencies. I would map those dependencies alongside ownership and capital at risk.

## Make the pace compatible with the team

The [2016 survey of venture-capital decision-making](https://conference.nber.org/confer/2016/SI2016/PRENT/Gompers_Gornall_Kaplan_Strebulaev.pdf) found practices varied by industry, stage and geography. I would choose a pace from the strategy and the team's actual work rather than borrow a single company-count target.

Twenty-four investments also create twenty-four continuing relationships. A payment rail may need careful review of exception handling; an AI engine may need workload evidence; a creative production system may need a second customer's integration to establish reuse. The partner responsible for the initial decision needs time to understand what happens afterward.

I would place those obligations on the same calendar as new investment decisions. If several companies need financing support while the team is closing new deals, identify who can do the work and which activity will move. A hiring plan is useful only if its cost and timing are included in the management company's own budget.

That connects the General Partner's capital decisions with the Managing Partner's responsibility for the firm's capacity. A spreadsheet can allocate 24 checks instantly. The partnership still has to earn the right to make each decision well.

## Use the model to expose what would change the plan

A construction model should retain alternatives: smaller initial ownership, fewer entries, greater follow-on concentration, slower deployment or a longer realization period. Change one assumption at a time, then show a combined difficult case. Record which constraint breaks first.

I would also separate hard obligations from expectations. Signed commitments, internal reserve estimates and hopes for future co-investment are different claims on the plan. My [follow-on reserve framework](/follow-on-reserve-policy/) develops that distinction at the next investment decision.

The model earns its place when another partner can explain why the fund has room for a proposed check, what it displaces, and how its eventual proceeds reach investors. That is the arithmetic behind a coherent investment strategy—and a practical test of whether the partnership can carry out the strategy it describes.
