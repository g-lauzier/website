---
layout: posts/post
title: "Software provenance: what a signature can actually prove"
date: 2026-12-06 00:02:00 +0300
categories: ["cybersecurity"]
tags: ["software-supply-chain", "provenance", "sector-primitives"]
description: "Follow a software release from its digest to its build evidence, and separate authentic provenance from permission to deploy it."
permalink: "/software-provenance-verification/"
post_image: "/assets/images/writing/software-provenance-verification.webp"
post_image_small: "/assets/images/writing/software-provenance-verification-640.webp"
post_image_medium: "/assets/images/writing/software-provenance-verification-960.webp"
image_width: 1600
image_height: 900
image_alt: "Metal components and an assembly record lead through an inspection frame to a sealed glass case."
image_caption: "AI-generated editorial illustration."
---

A deployment gate reports that a container is signed. Before approving it, I want to know which bytes were signed, whose identity the verifier accepted, and what that identity is authorized to release. A valid signature can accompany an unexpected build, an obsolete release, or vulnerable code.

Software provenance becomes useful when a consumer turns those questions into an enforceable decision. The investment opportunity is in the repeatable verification process and the evidence it preserves.

## Identify the artifact the decision covers

Consider a hypothetical studio deploying a rendering worker. Its release record names version 4.2, an approved source revision, and a container digest. The deployment system should verify the exact digest it will run. If it checks one artifact and subsequently resolves a mutable tag to another, the approval no longer describes the deployed bytes.

Keep the identity of the artifact separate from the evidence about its origin. A digest identifies content under the hash algorithm’s security assumptions. A signature associates signed material with a key. An identity certificate can connect that key to an identity under a particular trust system. Provenance adds a statement about how the artifact was produced.

[Sigstore’s verification documentation](https://docs.sigstore.dev/cosign/verifying/verify/) shows identity-based verification with an expected certificate identity and OpenID Connect issuer. It also explains the digest check in Cosign’s container signature verification. Those checks need deliberate expectations: accepting any identity that can obtain a valid certificate would not establish that the studio’s release workflow produced this worker.

For this studio, I would store the approved digest with the deployment request and carry it through download, verification, and launch. Logs should make it possible to compare what was approved with what each machine actually ran.

## Translate provenance into release expectations

Build provenance is a structured claim about production. The [SLSA build provenance format](https://slsa.dev/spec/v1.2/build-provenance) describes a build definition, its parameters, the builder, and the resulting artifacts. It can record resolved dependencies, including a source revision. Which information is present and how reliably it was captured depend on the builder and its guarantees.

The rendering team should publish its expectations before examining an unfamiliar release. Here is the policy I would propose for the example:

| Decision | Expected evidence |
| --- | --- |
| Is this the approved artifact? | The artifact digest matches both the release request and the attestation subject. |
| Did an accepted producer attest to it? | The verified signer and builder match the studio’s configured trust policy. |
| Was the intended source used? | The provenance identifies the approved repository and source revision. |
| Was the intended build performed? | The recognized build type and relevant parameters match the release policy. |
| May this release run here now? | Deployment approval covers this digest, environment, and release window. |

SLSA’s [artifact verification guidance](https://slsa.dev/spec/v1.2/verifying-artifacts) separates trust in the provenance from checks against expected build behavior. It recommends checking the builder, canonical source repository, build type, and external parameters. A signature check alone does not perform that comparison.

Suppose the studio’s normal builder signs a worker built from a developer’s experimental fork. The signature may verify correctly. The repository expectation should still reject the release. That is a useful failure: the system has explained which part of the production agreement was not met.

## Keep authenticity, inventory, and risk distinct

Provenance does not establish that the source code is harmless or correct. A trusted build system can faithfully compile a vulnerable dependency. A compromised source approval process can admit malicious changes before the build begins. The strength of the evidence needs to be understood within its trust boundary.

An SBOM answers a related question about components. [CISA’s 2024 SBOM FAQ](https://www.cisa.gov/sites/default/files/2024-07/SBOM%20FAQ%202024.pdf) describes a record of software components and their supply chain relationships. That inventory can support vulnerability and asset management; it is evidence to inspect alongside the artifact’s origin.

For the rendering worker, I would want the component inventory tied to the same release digest and generated at a clearly stated stage. A list inferred from a source lockfile may differ from what a packaged image contains. The consumer should understand that coverage before treating an absent component as proof of absence.

A newly disclosed issue can change the deployment decision without changing any bytes. Yesterday’s signature can remain valid while today’s risk policy blocks the artifact. That is why [dependency remediation](/lockfile-vulns-the-95-percent-you-can-fix-in-one-pr/) and provenance verification belong in the same operating process, with separate reasons for acceptance or rejection.

## Test the gate with believable failures

I would ask the team to show a small collection of deliberately constructed test releases. Begin with an accepted release, then alter one condition at a time: artifact content, signer, source repository, revision, or build parameter. Include a valid signature from an identity the policy does not trust. Each rejection should identify the failed check without requiring someone to reverse-engineer a generic error.

Also replay an older, authentic release. The studio may permit rollback to it during an incident, or it may have withdrawn that version because of a serious defect. The desired outcome comes from the release policy. Age or authenticity alone cannot decide it.

An emergency exception should name the artifact, environment, approver, reason, and expiry. Test what happens when the expiry passes. An exception that silently disables the gate for every future release becomes a different policy from the one the team thinks it operates.

Then rotate an expected workflow identity through an authorized change. Demonstrate how the trust configuration is reviewed, distributed, and recorded, and whether existing deployment evidence remains understandable afterwards. The [authorization protocol](/authorization-as-a-protocol/) matters here too: whoever can change the verifier’s expectations can change what the organization is willing to run.

## Evaluate the reusable security product

A verification product should return evidence and reasons that fit several consumers: a developer investigating a failed build, a deployment controller deciding whether to run it, and an incident responder locating affected machines. Each needs the artifact digest and the policy version that produced the decision.

I would measure how much work a second team needs to adopt the same verification service. Can it describe its permitted builders and repositories without writing a separate verifier? Can it migrate a build workflow without erasing the previous trust record? Can an operator tell the difference between missing evidence, invalid evidence, and a valid artifact rejected by local policy?

A realistic commercial test also counts the friction: release delays, incorrectly blocked artifacts, time to resolve failures, and the effort needed to maintain trust configuration. A service that creates a queue of unexplained rejections can push teams toward permanent exceptions, weakening the agreement it was meant to enforce.

Under the [sector primitives thesis](/sector-primitives/), I would back a protocol and engine that make these decisions portable across build and deployment systems. The concrete result is an organization that can explain why a particular artifact was allowed to run, inspect the evidence behind that decision, and change the rule when its assumptions change.
