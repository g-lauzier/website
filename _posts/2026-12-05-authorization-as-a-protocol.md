---
layout: posts/post
title: "Authorization as a protocol: when a collaborator leaves the project"
date: 2026-12-05 08:20:00 +0000
categories: ["cybersecurity"]
tags: ["authorization", "zero-trust", "sector-primitives"]
description: "A collaborator loses access to one film. Follow that decision through the review page, a rendering queue, and delivery of the finished file."
permalink: "/authorization-as-a-protocol/"
post_image: "/assets/images/writing/authorization-as-a-protocol.webp"
post_image_small: "/assets/images/writing/authorization-as-a-protocol-640.webp"
post_image_medium: "/assets/images/writing/authorization-as-a-protocol-960.webp"
image_width: 1600
image_height: 900
image_alt: "A cutaway metal lock shows its brass pins above a matching key."
image_caption: "AI-generated editorial illustration."
last_modified_at: 2026-12-06 01:00:00 +0300
---

At 10:00 a producer removes a freelance editor from a film project. The editor still has a studio account, belongs to another production, and submitted a render at 09:58. Three teams now have to answer a surprisingly precise question. Can the editor view the film, can the render finish, and who can collect the finished file?

The permission change needs a precise meaning across the review application, render worker, and delivery service. Each must know which actions remain allowed, when the new decision takes effect, and how to behave when permission data is unavailable. That shared agreement is what interests me as an investor in [sector primitives](/sector-primitives/): several products can rely on it while handling different parts of the work.

## Give each service a question it can answer

Start with explicit permissions. In this hypothetical studio an editor may view a cut, request a render, or download an approved output. The producer may remove project membership. Each service supplies the identity, project, resource, and action to be evaluated. A resource identifier alone is insufficient if two projects happen to call their latest cut “final.”

The policy service evaluates the request against project relationships and rules. The service holding the film enforces the decision before releasing the requested data. Those responsibilities can belong to different teams. Both need to agree on what a decision covers, how recently membership was checked, and what to do if a current decision is unavailable. NIST describes the roles of a policy engine, policy administrator, and enforcement point in its zero trust architecture. [NIST SP 800-207](https://doi.org/10.6028/NIST.SP.800-207)

A shared policy can still permit different outcomes. Suppose the producer owns the output and the studio wants valid queued work to finish after an editor leaves. The worker can complete the particular job under its own narrowly scoped authority. When someone collects the output, the delivery service evaluates that person’s current permission. The job record should say who commissioned it and for which project. That lets production keep the result while the editor continues working on their other film.

## Decide how quickly a removal takes effect

Pick a requirement the producer can understand. For illustration, suppose the studio promises that within 30 seconds of a confirmed removal, all online delivery services will refuse new project downloads by that editor. A service that reuses an allow decision for five minutes cannot meet that promise on cache expiry alone. The team could shorten the lifetime, invalidate cached decisions on change, or obtain fresh authorization for each download. Each option changes load and behavior during an outage.

Keep account credentials and project membership separate in the design. An editor’s account token may legitimately remain active for the second film. OAuth token introspection can report whether a token is active, and the specification explains the stale-information window introduced by caching that answer. OAuth token revocation defines how a client asks an authorization server to invalidate a token. Neither mechanism supplies the studio’s project-specific download rule. [RFC 7662](https://www.rfc-editor.org/rfc/rfc7662.html) · [RFC 7009](https://www.rfc-editor.org/rfc/rfc7009.html)

Now consider a private cut uploaded seconds after the editor’s removal. A delivery service reading the new file and an older permission record could combine two individually plausible observations into an incorrect decision. The Zanzibar paper describes how Google linked changes in access control to the order of changes in protected content across services. For this studio, a practical requirement is that opening the newly uploaded cut must use permission data at least as recent as the removal that preceded it. [Zanzibar, USENIX ATC 2019](https://www.usenix.org/conference/atc19/presentation/pang)

## What I would ask the team to show

Use two test projects and a synthetic account. Remove membership from one during a queued render. Record the time at which the producer receives confirmation, when each service enforces the change, and whether the editor can still finish their work on the other project. Repeat with the policy service temporarily unavailable. If the studio requires fresh authorization for delivery, that service should explain to the user why the download must wait.

A producer investigating the result needs a project identifier, action, decision, policy version, and time. A decision log can carry those details without storing the film or the editor’s credential. State the limits of the promise as well. Stopping new downloads cannot retrieve a copy already delivered.

My investment question is how much work the *next* integration inherits. If the review application and delivery service share the policy and its tests, a third team can add a client portal and demonstrate the same removal guarantee. That is evidence of a reusable protocol, and it gives the studio something specific to demand from its infrastructure supplier. [More on zero trust in practice](/cybersecurity-and-zero-trust-systems/)
