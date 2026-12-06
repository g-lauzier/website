---
layout: posts/post
title: "A retrieval engine should know when the evidence runs out"
date: 2026-12-06 00:01:00 +0300
categories: ["ai"]
tags: ["retrieval", "evaluation", "sector-primitives"]
description: "Evaluate a retrieval engine through evidence, access rules, and useful abstention, with a worked test for answers that deserve to be trusted."
permalink: "/retrieval-engine-evidence/"
post_image: "/assets/images/writing/retrieval-engine-evidence.webp"
post_image_small: "/assets/images/writing/retrieval-engine-evidence-640.webp"
post_image_medium: "/assets/images/writing/retrieval-engine-evidence-960.webp"
image_width: 1600
image_height: 900
image_alt: "A paper beneath a magnifying lens connects by blue threads to three archive folders."
image_caption: "AI-generated editorial illustration."
---

A support engineer asks whether a rendering service supports offline operation on Linux. The archive contains a Windows guide, an old Linux proposal, and a release note that describes a different feature. A fluent answer can assemble those fragments into a promise the product never made.

I would evaluate the retrieval engine by whether it exposes that gap. The valuable output may be a supported answer, a request for clarification, or an explicit statement that the available records do not settle the question.

## Define the evidence an answer needs

Start with the decision the reader is trying to make. In this hypothetical example, the engineer needs the product, operating system, release, and meaning of “offline.” A license server that can be unavailable for an hour is different from a renderer that never needs a network connection. The query should retain those distinctions.

The original [retrieval-augmented generation research](https://arxiv.org/abs/2005.11401) combined a language model with access to retrieved passages from an external index. That architecture makes additional evidence available. Whether the evidence answers a particular operational question still needs evaluation.

For this service, I would ask the product owner to identify which records establish released behavior. A roadmap describes an intention. A proposal records a design under discussion. A test report may cover only one configuration. Those documents can be relevant without authorizing the same answer.

Give each indexed passage enough context to interpret it: source identifier, document version, section, product scope, status, and any applicable date. A chunk that says “supported on all platforms” is unhelpful if the heading defining those platforms was discarded. Inspect the extracted passage alongside its original document before trying another embedding model.

## Make access and freshness part of retrieval

An answer must be supported by evidence the requester is allowed to receive. Enforce that boundary before protected passages enter the model context, and carry it through cached answers, previews, citations, and logs. Removing a confidential citation after generation cannot undo the model’s access to its contents.

Database controls can contribute to that boundary. [PostgreSQL’s row security documentation](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) describes policies that restrict rows available to a role, alongside exceptions for owners and privileged roles. A retrieval service needs to verify which identity actually executes the query. A correctly written policy does little if the application routinely queries through an account that bypasses it.

Try the same support question as an employee and as an external customer. The employee may see a restricted engineering note about an unreleased capability. The customer should receive an answer based on their permitted records, without a title or excerpt that reveals the restricted note. This is a concrete extension of the [authorization problem](/authorization-as-a-protocol/).

Freshness requires a similar contract. Suppose a correction removes a Linux support claim at 14:00. Decide how quickly the index and answer caches must stop serving it, then test that interval. Keep document dates distinct from ingestion times: importing an old proposal today does not make its claim current. Preserve the question’s intended date when someone asks about an earlier release.

## Measure the failures separately

Build a small evaluation set with the people who answer these questions today. Include supported questions, missing evidence, ambiguous wording, obsolete documents, and conflicting records. Label the passages needed for an answer and the circumstances in which clarification or abstention is appropriate. Keep a reserved set outside prompt and retriever tuning.

The following results are **illustrative**, showing how I would read a test of 100 questions. Eighty have an answer in the permitted corpus. Twenty cannot be resolved from that corpus.

| Test result | Count | What it tells the team |
| --- | --- | --- |
| Answerable questions with required evidence in the retrieved context | 70 of 80 | Evidence availability is 87.5%; inspect the ten retrieval misses. |
| Answerable questions given an answer | 64 of 80 | The system attempts an answer on 80% of answerable cases and abstains on sixteen. |
| Those answers fully supported by the evidence | 60 of 64 | Four answers exceed or misread their support; useful supported coverage is 60/80, or 75%. |
| Unanswerable questions correctly left unresolved | 17 of 20 | The system answers without adequate support from the permitted corpus in three cases. |

Across both groups, the system gives 67 answers and fully supports 60: about 89.6%. That number alone hides the sixteen missed opportunities to answer and the three failures to recognize missing evidence. A team could make the ratio look better by answering almost nothing. Report useful coverage and abstention behavior together.

The [ALCE research on citation evaluation](https://arxiv.org/abs/2305.14627) separates answer correctness from citation quality. I would retain that distinction in this product test. A plausible answer can cite the wrong passage; a correctly quoted passage can fail to establish the whole claim. Inspect support at the level of individual claims, including qualifications such as operating system and version.

## Let uncertainty produce useful work

An unresolved question should explain the next step. In the Linux example, the service could state that it found a proposal but no release confirmation, then ask which version the engineer is evaluating. It should link the permitted records that establish that limitation. Saying “I could not find support” describes a search result; declaring “the feature does not exist” makes a stronger claim.

Where documents conflict, show the conflict with their dates and status. Let an authorized owner correct the record. Store the resolution with its source so that the next support request benefits from the work. A model-generated explanation of why one document “probably” wins is a poor replacement for an explicit source policy.

Research such as [*Attribute or Abstain*](https://aclanthology.org/2024.emnlp-main.463/) treats evidence attribution as something to evaluate alongside the response. For a production workflow, I would also retain the retrieved document versions and the configuration used for the answer, subject to the organization’s retention rules. Reviewers need to reproduce the failure without giving every person access to every source.

## Ask whether another application can use the engine

The engine becomes more interesting when a support console, an internal search tool, and a technical review workflow can share its evidence handling. They may display results differently while relying on the same document identities, permission checks, update behavior, and evaluation records.

I would ask the team to onboard a second corpus with different terminology and access rules. Measure the effort required to map its records, maintain its permissions, and explain its failures. If every new customer requires a new answer policy hidden inside an elaborate prompt, the apparent reuse may be smaller than the demo suggests.

Speed and cost still matter; my [inference engine evaluation](/inference-engine-evaluation/) addresses those measurements. Here I would judge whether faster answers remain inspectable and appropriately limited. Under the [sector primitives thesis](/sector-primitives/), an evidence engine earns its place when several products can use it to make a claim, trace that claim to permitted records, and recognize when those records are insufficient.
