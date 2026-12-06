---
layout: posts/post
title: "The curator’s time belongs in the training budget"
date: 2013-11-14 09:00:00 +0000
retrospective_added_at: 2026-12-06 12:49:06 +0300
author: "Guillaume Lauzier"
categories: ["ai", "venture"]
tags: ["partner-notes", "historical-partner-notes", "managing-partner", "general-partner", "training-data"]
permalink: "/cost-of-a-training-label/"
description: "A museum ceramics catalogue shows how to price labels, resolve expert disagreement, and test whether an image classifier saves a curator time."
post_image: "/assets/images/writing/cost-of-a-training-label.webp"
post_image_small: "/assets/images/writing/cost-of-a-training-label-640.webp"
post_image_medium: "/assets/images/writing/cost-of-a-training-label-960.webp"
image_width: 1600
image_height: 900
image_alt: "Two photographic contact sheets of pottery sit in front of a blue lidded ceramic vessel."
image_caption: "AI-generated editorial illustration."
---

Two cataloguers look at the same photograph. One calls the blue ceramic vessel a tea caddy. The other calls it a lidded jar. Either label might lead a visitor to the right object. Only one makes a claim about what the vessel was used for. Before I put a value on a collection of training images, I want to know how the company settled that disagreement.

## What a buyer can ask of a photograph

Imagine a museum buying a search engine for its ceramics collection. A visitor should be able to ask for blue vessels with lids and find relevant objects even when the catalogue uses unfamiliar names. The founder offers to train a classifier on 2,400 photographs. An annotation supplier quotes €0.45 per photograph.

I would have the curator and the founder annotate twenty photographs together before signing the order. A lid visible beside a vessel is observable. Its original function may require a catalogue note. A cropped rim can leave both questions open. These distinctions give the company a practical choice about which searches it can support. They also give a cataloguer permission to mark the photograph as inconclusive.

Some disagreements cost less to resolve in the catalogue. The W3C's SKOS vocabulary distinguishes preferred and alternative names for a concept. If two cataloguers write “grey” and “gray” for the same colour, the museum can map both terms to one concept and teach the search engine to accept either spelling. A difference over an object's original purpose calls for a curator. [W3C SKOS Recommendation, August 2009](https://www.w3.org/TR/2009/REC-skos-reference-20090818/#labels)

The next question is who can use the resulting work. Suppose the museum can license its photographs for this project and permits the annotations to be used only for its collection. The investment case can still count the software, instructions and review process as candidates for reuse. Any plan to train the next customer's model on these images needs permission under the actual agreement.

## The second opinion has a price

Take the supplier's quote literally for a moment. One judgment on each photograph costs €1,080. Suppose the team also commissions a second independent judgment on 600 photographs, for €270. Preparing the images and running the joint instruction session costs a further €360. The curator reviews 120 disputed cases for an allocated €2 each. That puts the illustrative training budget at **€1,950**, or about **€0.81 per photograph processed**. The new average includes judgments marked inconclusive. Model development and the separate acceptance test still need their own budgets.

I would draw part of those 600 photographs at random and reserve the rest for difficult cases. The random draw helps estimate how often routine instructions produce conflicting answers. The difficult set tells the curator which distinctions consume expert time. Mixing both sets into a single disagreement percentage would overstate how common the deliberately selected problems were.

Sheng, Provost and Ipeirotis studied how to spend a labeling budget when people sometimes give different answers. Their experiments found settings where directing additional judgments toward selected examples improved the trained model. The value depended on the task and its costs. The museum could compare that approach with buying more first judgments. [NYU working paper, March 2008](https://archive.nyu.edu/handle/2451/25882)

## Keep an unopened box for acceptance

Before training begins, the museum sets aside a separate batch of objects. Every photograph of a given object goes into the same batch. Otherwise a model might see a pot from the front during training and earn credit for recognizing the same pot from the side during the test. A curator records the reference answers, including cases where a photograph cannot support a firm description.

One acceptance measure I would put in the purchase agreement is the number of wrong labels an editor must correct per hundred automatically tagged objects. I would read it beside the share of objects the engine tags automatically. A supplier that sends nearly everything to a curator could look excellent on the first measure while saving very little work. On the same held-back batch, the buyer can time a manual pass and a model-assisted pass, including the time spent reviewing uncertain cases.

The investment decision turns on what happens when a second museum opens its boxes. Can its curator adapt a few definitions and run the same acceptance test? Or must the vendor recreate every label and provide a specialist for each collection? I would price that second installation before assigning much value to the first 2,400 photographs.
