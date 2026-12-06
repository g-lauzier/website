---
layout: posts/post
title: "What a buyer can learn from a model card"
date: 2018-11-15 09:00:00 +0000
retrospective_added_at: 2026-12-06 12:49:06 +0300
author: "Guillaume Lauzier"
categories: ["ai", "venture"]
tags: ["partner-notes", "historical-partner-notes", "managing-partner", "general-partner", "model-evaluation"]
permalink: "/model-cards-for-buyers/"
description: "An archivist searching for an artist’s name shows how recording conditions, test coverage, and listening time change the case for a speech engine."
post_image: "/assets/images/writing/model-cards-for-buyers.webp"
post_image_small: "/assets/images/writing/model-cards-for-buyers-640.webp"
post_image_medium: "/assets/images/writing/model-cards-for-buyers-960.webp"
image_width: 1600
image_height: 900
image_alt: "A brass tuning fork and blue microphone stand in front of smooth and ridged acoustic panels."
image_caption: "AI-generated editorial illustration."
---

An archivist wants to find the ten seconds of a recording in which a visiting artist is introduced. She knows the artist's name. An automatically generated transcript could take her straight to that moment, provided the system heard the name over the applause. For a buyer of speech recognition, those ten seconds can matter more than the next ten minutes of fluent transcription.

In October 2018, Margaret Mitchell and colleagues proposed publishing a short card with each trained model describing its intended uses, how it was evaluated and how performance varied under relevant conditions. For an investor looking at a speech engine, I would bring that first version of the proposal to the procurement meeting and ask the archivist to annotate it. [Model Cards for Model Reporting, October 2018 preprint](https://arxiv.org/abs/1810.03993v1)

## Two rooms, one reported number

Consider a fictional vendor selling searchable recordings to cultural institutions. Its test contains 1,000 clips, each with one spoken artist name. The search succeeds when entering the correct name returns that clip. The evaluation uses a fixed spelling policy and the same search settings throughout. Here is what a model card might reveal.

| Recording condition | Successful searches | Clips tested | Success rate |
| --- | ---: | ---: | ---: |
| Interview booth | 912 | 960 | 95% |
| Exhibition floor | 20 | 40 | 50% |
| Combined | 932 | 1,000 | 93.2% |

The vendor's overall percentage is correct. Suppose the buyer expects 40% of its clips to come from a booth and 60% from the floor. Applying the two observed rates to that mix gives an estimated **68 successful searches per 100 clips**. Even that estimate asks a lot of forty floor recordings. If those forty came from one opening night, they tell the buyer little about other rooms, speakers or microphones.

The same issue can concern the people represented in a test. A contemporary study by Joy Buolamwini and Timnit Gebru examined three commercial gender classification systems and found substantial differences in error rates across the groups they evaluated. Their empirical findings belong to those systems. The question I would carry into the archive is which speakers and names have enough coverage for the buyer to draw a conclusion. [Gender Shades, February 2018](https://proceedings.mlr.press/v81/buolamwini18a.html)

## Give the archivist a test she can repeat

For a pilot, I would ask the buyer to select recordings from several events, retain permission to use them for evaluation, and keep clips from the same event together. Before the vendor sees them, an archivist records the target name, a timestamp and acceptable spellings. The pilot should also include names that never occur in a recording. A system can retrieve every true mention by returning an enormous list and leave the archivist with an afternoon of false matches.

The buyer can then answer the purchasing question directly. Give two editors comparable search tasks with an agreed time limit. Alternate which editor uses the new engine and which uses the existing catalogue. Record completed searches, missed mentions and minutes spent listening to wrong passages. If the results support use for booth interviews, the institution can start there while it gathers sufficient evidence for the exhibition floor. The operating decision belongs on the card beside the measured results.

## What gets carried into the next installation

I would ask the founder to bring the card for the previous software release. If a change to the speech model makes introductions easier to find but doubles the number of false matches, can the buyer see that tradeoff before installing it? Somebody must own the reference recordings, the permission to retain them, the repeat evaluation and the release decision. Those responsibilities affect delivery costs at every institution the company serves.

What interests me as an investor is whether the next archive can bring a modest, representative sample and arrive at a credible purchasing decision through the same procedure. If each new customer requires months of bespoke evaluation before anyone can tell where search works, I would include that work in the price of every sale. The first question at renewal should be answerable in the archivist's own terms. How many more of those introductions can she now find in a morning?
