---
layout: posts/post
title: "Open protocols need a value-capture thesis"
date: 2023-10-12 09:00:00 +0000
retrospective_added_at: 2026-12-06 03:23:23 +0300
author: "Guillaume Lauzier"
categories: ["venture"]
tags: ["partner-notes", "managing-partner", "general-partner", "open-protocols"]
permalink: "/open-protocols-value-capture/"
description: "Underwrite an open protocol by separating adoption, the paid responsibility, and the evidence that one company can retain valuable customer relationships."
post_image: "/assets/images/writing/open-protocols-value-capture.webp"
post_image_small: "/assets/images/writing/open-protocols-value-capture-640.webp"
post_image_medium: "/assets/images/writing/open-protocols-value-capture-960.webp"
image_width: 1600
image_height: 900
image_alt: "An open brass coupling rests beside several graphite connectors and a blue glass adapter."
image_caption: "AI-generated editorial illustration."
---

An open protocol can become essential while the company that introduced it captures only a small share of its economic value. I want an investment case that explains both outcomes separately: why independent users will adopt the rules, and which paid responsibility will remain valuable to a particular company as adoption expands.

## Name what is open and who can change it

The first diligence question is what the founder means by open. A public specification, a downloadable implementation, a permissive software license, and an independently governed project describe different arrangements. Each deserves its own evidence.

[RFC 6852, published in January 2013](https://www.rfc-editor.org/rfc/rfc6852.html), describes open standards through principles including participation, transparency, availability of specifications, and voluntary adoption. Those principles help me examine the environment around a protocol. They do not identify the company that will earn revenue from its use.

Consider a fictional protocol for exchanging reconciled payment records between merchants and accounting providers. The founder publishes the message format and a reference implementation. I would ask whether another team can implement the specification, propose a change, test compatibility, and keep using a stable version if the founder changes direction.

Software licensing is another question. The [Apache License 2.0, dated January 2004](https://www.apache.org/licenses/LICENSE-2.0), sets conditions for using and distributing covered code and includes copyright and patent grants. Reviewing the actual licenses and contribution arrangements matters; calling a project open does not establish those rights for every component.

## Identify the responsibility customers will pay for

For the reconciliation example, a merchant may be comfortable with an open format while wanting someone else to operate the service, resolve failed deliveries, maintain integrations, and provide an accountable response during an incident. The investment case should identify which of those responsibilities the company can perform well enough to retain the contract.

I would map the product before estimating its market:

| Layer | What the user receives | Evidence relevant to the business |
| --- | --- | --- |
| Shared specification | Rules that independent systems can implement | Independent implementations and a workable change process |
| Reference software | A usable implementation of those rules | Adoption, maintenance burden, and the applicable rights |
| Operated service | A reliable delivery and reconciliation workflow | Paid contracts, incident handling, and delivery costs |
| Specialist implementation | Work adapting the system to a customer's environment | Scope, pricing, staff time, and reuse across engagements |

A company can work across several layers. I want revenue and costs attributed to the responsibility that produced them. A large implementation project may finance development while revealing little about recurring demand for the operated service.

[Red Hat's fiscal 2019 filing](https://www.sec.gov/Archives/edgar/data/1087423/000108742319000012/rht-10kq4fy19.htm) describes subscriptions combining open-source technologies with support, updates, and certified compatibility. It is a historical example of charging for a continuing offering around openly licensed software. It does not establish that a new protocol company can reproduce those economics.

## Build the model from paid commitments

Imagine that twenty organizations use the fictional reconciliation protocol. Six purchase the operated service and fourteen run their own implementation. The twenty installations are evidence about adoption; the six service contracts establish the paid base in this example. Treating every installation as a future paying customer would require an additional argument.

Assume each paid customer contracts for twelve months at €24,000. Assume the service is provided throughout that period, the full fee is earned and collected, and refunds and credits are zero. Annual service revenue is therefore €144,000.

Suppose the identifiable delivery cost is €8,000 per customer for that year, including hosting, third-party usage, and directly attributable support. Six customers produce €48,000 of that cost, leaving €96,000 before product development, sales, management, and other excluded costs. This is a deliberately defined contribution calculation, not a claim about accounting gross margin or company profit.

If delivery cost rises to €12,000 per customer, contribution falls to €72,000 on unchanged revenue. More adoption would not resolve that deterioration automatically. I would examine whether the additional support comes from a reusable integration problem, a temporary release issue, or permanently bespoke work.

The [unit-of-work economics](/software-economics-unit-of-work/) should explain those differences. In this business the billable unit might be a service contract, while the costs move with records processed, integration complexity, and incidents. A credible model connects all of them.

## Test the business when another implementation succeeds

I would ask the founder to describe a world in which the protocol succeeds and another supplier offers a competent implementation. Why would a customer continue buying from this company? The answer needs an observable capability: operational reliability, integration coverage, trusted support, a useful distribution relationship, or some combination the customer values.

For the fictional merchant, a demonstration could compare two service providers handling the same month-end reconciliation. Which one identifies missing records, explains an exception, and resolves it within the customer's working timetable? The specification may be identical while the quality and cost of the operated service differ.

This test also reveals assumptions about portability. A customer might value the option to change suppliers even while continuing to pay the current one. I would examine whether that choice improves willingness to adopt, and whether the company can maintain its service economics while honoring it.

Competitive pressure belongs in the model. If a larger provider bundles a basic implementation into an existing contract, the startup needs to explain the responsibility that remains worth buying separately. I would prefer evidence from a purchasing decision to an assertion that being the original author guarantees commercial leadership.

## Treat stewardship as work with a budget

Maintaining a shared protocol consumes time. Someone needs to evaluate proposed changes, maintain tests, document compatibility, handle security reports, and explain releases. I would ask which responsibilities the company has accepted and how they are funded.

The fictional reconciliation service could benefit when an accounting provider contributes an adapter. It could also inherit maintenance work if that provider stops supporting it. The investment model should show who reviews the contribution and what the service promises customers who depend on it.

Governance choices can affect the commercial plan. A customer may require a change that would disadvantage other users, while a strategic investor may want influence over the roadmap. I would separate the customer's contractual request, the company's product decision, and the protocol's change process. The [strategic-investor relationship](/strategic-investor-commercial-dependency/) deserves examination at each boundary.

For a Managing Partner, this creates a capacity question inside the investment firm too. If technical stewardship is central to the thesis, the firm needs a way to assess it through successive releases. Initial enthusiasm about community adoption is insufficient for the continuing work.

## Write two conclusions in the investment memo

My memo would state the adoption thesis and the value-capture thesis separately. For adoption, I would identify the independent participants, their reason to implement, and the cost of coordinating around the rules. For value capture, I would identify the buyer, the paid responsibility, and the evidence supporting durable delivery economics.

I would then record what could separate those conclusions. Independent implementations may grow while service renewals weaken. Conversely, a few customers may buy valuable operational support even while the broader protocol remains immature. The next investment decision should respond to the evidence for each claim.

This is central to my [Sector Primitives thesis](/sector-primitives/). A reusable protocol creates an opportunity to investigate. The General Partner still has to explain why this company, at these terms, can turn a useful shared capability into a business that merits the fund's capital.
