---
layout: posts/post
title: "Sector primitives: the rails, protocols, and engines I invest in"
date: 2026-12-05 09:00:00 +0000
last_modified_at: 2026-12-06 01:00:00 +0300
categories: ["venture"]
tags: ["sector-primitives", "investment-thesis"]
permalink: "/sector-primitives/"
description: "My investment thesis across twelve sectors, and four practical ways to tell whether another team can build on what a founder has made."
post_image: "/assets/images/writing/sector-primitives.webp"
post_image_small: "/assets/images/writing/sector-primitives-640.webp"
post_image_medium: "/assets/images/writing/sector-primitives-960.webp"
image_width: 1600
image_height: 900
image_alt: "A pair of steel rails, matching plug connectors and an orange flywheel housing on a drafting table."
image_caption: "AI-generated editorial illustration."
---

Give me a payment confirmation, a model score, an access decision, or a visual cue that lands on the beat, and I have the same first question. What had to work underneath it? My next question is commercial. Who else needs that work done well enough to pay for it?

That is what I mean by a **sector primitive**. It is a capability another team can rely on when building its own product. My investment thesis is simple. **I only invest in rails, protocols, and engines — never in features.** A feature can be the best way for a founder to discover a primitive. Whether there is a company underneath it is a separate question.

## Three kinds of work worth owning

A **rail** carries something between parties. In payments it carries value and a record of obligations. A useful rail tells each side what has happened, when it can rely on the result, and who resolves an exception. The difficult part often happens after the success screen, when two accounts disagree.

A **protocol** gives independent participants rules for working together. An authorization decision, for example, needs an agreed meaning for the subject, resource, requested action, and policy in force. If every integration needs a private conversation to interpret the answer, the rules still live inside one team.

An **engine** repeatedly turns inputs into useful outputs. An inference engine serves predictions within a workload's quality and cost constraints. A rendering engine turns a scene into frames that arrive in time for a performance. The case for either gets stronger when the team can explain how the output behaves on difficult inputs and measure the cost of producing one acceptable result.

A company may do all three. I ask which part a customer would keep paying for if someone else built the interface. That puts a boundary around the opportunity and identifies a buyer.

## Twelve sectors in three families

The families describe where a system does its work. The examples below are candidate primitives I would investigate. A sector label alone tells me little about whether a particular company can earn a return.

| Family | Sector | An example and the question I would ask |
| --- | --- | --- |
| The Backbone | Digital Infrastructure | **Object storage.** Can a customer restore a known dataset after losing its usual provider? |
| The Backbone | Cybersecurity | **Authorization.** Can a second application enforce the same access decision and revoke it on time? |
| The Backbone | Blockchain | **Settlement protocol.** What evidence tells two independent parties that a transfer is final under the network's rules? |
| The Intelligence | Artificial Intelligence | **Inference engine.** At the buyer's required quality and response time, what does a usable result cost? |
| The Intelligence | Data & Analytics | **Metric definitions.** Can finance and operations reproduce the same number after a source record changes? |
| The Intelligence | Fintech | **Reconciliation engine.** Can a merchant trace one bank deposit back through fees, refunds, and individual orders? |
| The Intelligence | eCommerce | **Inventory commitments.** When the last item sells in two channels, which record determines who gets it? |
| The Expression | Design & Architecture | **Scene composition.** Can a lighting designer change one layer while preserving a collaborator's geometry? |
| The Expression | Digital Art | **Work and edition records.** Can a curator recover the intended version and verify who issued its record? |
| The Expression | Entertainment | **Show control.** Can a second venue replay a cue, remap its outputs, and recover during rehearsal? |
| The Expression | Marketing & Content | **Publication and corrections.** Can an editor trace a licensed asset into every published derivative that needs updating? |
| The Expression | EdTech | **Portable credentials.** Can another institution verify who issued a credential and decide whether to accept the underlying assessment? |

I use **Creative Tech** across several of the Expression sectors. A scene can begin in design, become an editioned artwork, and later be performed live. Each handoff tests a different dependency. OpenUSD illustrates one such boundary. Its composition model lets contributors assemble a scene and layer edits without flattening everyone else's work. A verifiable educational credential illustrates another. The issuer supplies a claim and the verifier still has to decide how much to trust it. [OpenUSD introduction](https://openusd.org/release/intro.html) · [W3C Verifiable Credentials Data Model](https://www.w3.org/TR/vc-data-model-2.0/)

## Four field tests

**Fintech.** Put a payout on the table with its underlying orders. Ask someone from operations to explain the difference between gross sales and the amount that reached the bank. The moment they open a spreadsheet is interesting. Which missing identifier or accounting event forced that detour? A service that can answer for a second merchant with a different ledger has a plausible customer beyond the original integration. [When a payment becomes final](/payment-finality-and-reconciliation/)

**AI.** Give the team two workloads with different consequences for delay. A human waiting for an interactive suggestion and a nightly document-processing job can use the same model but have very different economics. I want to see the price per accepted result for each, including rejected outputs and retries, before treating a benchmark as a commercial advantage. [Evaluating an inference engine](/inference-engine-evaluation/)

**Cybersecurity.** Remove a contractor's permission during an active session. Ask two application owners when the change takes effect and what evidence they can show afterward. The business opportunity depends partly on how much decision logic and audit work those teams can share. A buyer also needs to know who can restore legitimate access if that dependency goes down. [Authorization as a protocol](/authorization-as-a-protocol/)

**Creative Tech.** Move one visual cue to a second venue. Keep its artistic intent fixed and change the projector layout. The operator's work reveals what survived the move, what had to be recalibrated, and which adjustments were specific to the building. Those distinctions matter both to the artist signing off the show and the producer paying for rehearsal. [Making live visuals portable](/portable-live-visuals/)

## Follow the dependencies further

The first four tests lead to more specific questions. I use these notes to examine what a customer would need before placing a reusable system inside an important workflow.

| Dependency | What the next article examines |
| --- | --- |
| Financial calculations | [Replayable scenario engines](/financial-scenario-engines/): preserve the model and assumptions behind a liquidity decision. |
| Evidence for AI answers | [Retrieval engines and evidence](/retrieval-engine-evidence/): distinguish finding a relevant passage from supporting the answer a user receives. |
| Software delivery | [Verifying software provenance](/software-provenance-verification/): connect a deployed artifact to the build evidence a buyer accepts. |
| Creative production | [Rights metadata through export](/creative-rights-metadata/): keep permissions and attribution usable as an asset changes form. |
| Shared business data | [Data contracts](/data-contracts/): agree on what a number means and who acts when its definition changes. |

## What makes a primitive a business?

Suppose a founder shows me a tool that saved the first venue a day of programming. That is a good reason to talk to the second venue. If the second integration needs another day of the founder's labor to rebuild the cue definitions, the team may have an excellent services business. If the second crew can import the definitions, change only its venue map, and retain its own tools, the economics are different. Now I can ask who owns the budget, how often the show moves, and how much support each deployment consumes.

Open adoption makes this question harder in a productive way. A protocol can succeed while the company that introduced it earns very little. A company might earn revenue by running a dependable service, certifying implementations, or maintaining equipment in the field. I want a founder to name the specific paid responsibility and the evidence that customers will continue to value it as adoption grows.

For an early investment, my preferred evidence is small enough to inspect: the first team's working artifact, a second team's attempt to use it, the cost of the handoff, and one observation that would change the founder's mind. That is the conversation I want to have across all twelve sectors.
