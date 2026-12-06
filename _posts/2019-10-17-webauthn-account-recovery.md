---
layout: posts/post
title: "Who gets the payroll clerk back into her account?"
date: 2019-10-17 09:00:00 +0000
retrospective_added_at: 2026-12-06 12:49:06 +0300
author: "Guillaume Lauzier"
categories: ["cybersecurity", "venture"]
tags: ["partner-notes", "historical-partner-notes", "managing-partner", "general-partner", "digital-identity"]
permalink: "/webauthn-account-recovery/"
description: "A lost authenticator before the payroll deadline shows what an employer needs to buy alongside WebAuthn sign-in."
post_image: "/assets/images/writing/webauthn-account-recovery.webp"
post_image_small: "/assets/images/writing/webauthn-account-recovery-640.webp"
post_image_medium: "/assets/images/writing/webauthn-account-recovery-960.webp"
image_width: 1600
image_height: 900
image_alt: "One hardware security key rests on a desk and a second sits inside a fitted protective drawer."
image_caption: "AI-generated editorial illustration."
---

A payroll clerk comes back from leave with a replacement laptop. Her old authenticator is gone. Payroll closes at noon. The provider's sales demonstration showed how quickly she could sign in with a registered credential. Her employer now needs to know who can restore access, how long that decision takes, and what evidence will show that the right person received it.

That is the meeting I would arrange before investing in an identity provider selling to employers. I would invite the payroll owner and the person who takes support calls. They know what an unavailable account costs and who is entitled to make the exception when a deadline looms.

## Where the protocol hands the decision to the buyer

In March 2019 the W3C published Web Authentication Level 1. At registration, an authenticator creates a credential for a particular relying party, the service where the user is opening an account. The service associates the public key with that account. At sign-in it can verify a response to a fresh challenge using the registered key. A user can register credentials from more than one authenticator for the same account. The specification leaves considerable room for a service to decide how people establish and maintain their accounts. [W3C Web Authentication Level 1, March 4, 2019, sections 6 and 7](https://www.w3.org/TR/2019/REC-webauthn-1-20190304/)

For the payroll clerk, the next step depends on a decision the employer made months earlier. Did it register a second authenticator? Who has custody of it? If the clerk has lost access to every enrolled credential, which authorized team can establish her identity again and approve a replacement? Those choices have a purchase price, an owner, and consequences if the owner is unavailable.

## What does a second authenticator buy?

Suppose a fictional employer has 300 payroll and finance users. An additional hardware authenticator costs €30 per person under its supplier quote. Supplying one to everyone costs €9,000 before enrollment time. A smaller pilot could supply them to 40 staff with authority to release payments, for €1,200 before enrollment time. The remaining employees would use an employer-approved, staffed recovery process.

One way to compare those plans is to measure actual recovery work during the pilot. Suppose eight people request help in a quarter and each case takes an average of 45 minutes of staff effort. That is six staff-hours across the eight cases. A single case waiting overnight for an authorized approver could still miss the payment deadline. Adding up support minutes gives the employer a labor estimate. Recording elapsed time for each case gives its payroll team something it can use to judge service continuity.

Neither hypothetical budget includes device replacement, shipping, or time spent maintaining access when an employee changes jobs. I would ask a founder to put those items in the proposal and name the party who pays them. A subscription that looks profitable while a founder personally resolves all the difficult requests has an unpriced delivery obligation.

## The demonstration I would ask to see

Give the buyer a test account with two registered authenticators. Let its administrator retire one, verify that the other still works, and inspect the resulting account history. Then use a different test account whose holder has lost access to every credential. Have the employer's own staff walk through their approved recovery procedure and record who authorized the replacement. They should also be able to leave a request unresolved if the evidence is insufficient.

The most revealing number in the pilot might be how often staff have to call the vendor to make a decision the employer believed it owned. Each such call identifies a policy the software cannot yet express, a training need, or a legitimate reason to buy a managed service. Those explanations lead to different staffing plans and different prices. I would ask the team to distinguish them before projecting its next hundred customers.

A buyer can repeat that demonstration after changing its payroll administrator. If the next authorized person can restore access with the same controls and a record that finance accepts, I can see what the employer would renew. It is a dependable way to run its identity policy through the full working life of an account.
