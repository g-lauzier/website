---
layout: posts/post
title: "WebGL and the cost of a second scene"
date: 2011-11-17 09:00:00 +0000
retrospective_added_at: 2026-12-06 12:49:06 +0300
author: "Guillaume Lauzier"
categories: ["design", "venture"]
tags: ["partner-notes", "historical-partner-notes", "managing-partner", "general-partner", "creative-tech", "webgl", "rendering-engines"]
permalink: "/webgl-cost-of-a-second-scene/"
description: "A theatre’s second commission reveals which parts of a browser graphics engine can be reused and when paying for the engine makes economic sense."
post_image: "/assets/images/writing/webgl-cost-of-a-second-scene.webp"
post_image_small: "/assets/images/writing/webgl-cost-of-a-second-scene-640.webp"
post_image_medium: "/assets/images/writing/webgl-cost-of-a-second-scene-960.webp"
image_width: 1600
image_height: 900
image_alt: "Two miniature sets, one with arches and one with painted mountains, share a brass stage turntable."
image_caption: "AI-generated editorial illustration."
---

Imagine a theatre commissioning a browser set for a new production. Visitors can drag the scenery aside and discover the orchestra behind it. The creative director loves the rehearsal. Then the theatre asks for a quote for next season, when the entire set, score and cast will change. That second quote tells me more about the graphics business than the first performance does.

## What the browser supplied in 2011

In March 2011, Khronos published WebGL 1.0. It gave JavaScript access to graphics capabilities based on OpenGL ES 2.0 in a supporting browser, without asking the visitor to install a separate plug-in. The announcement also listed numerous libraries already building on that interface. A studio proposing a graphics engine had competitors and components to choose from on the day the standard was announced. [Khronos, March 3, 2011](https://www.khronos.org/news/press/khronos-releases-final-webgl-1.0-specification)

For the theatre, the interesting change was distribution. A ticket buyer could arrive through a link in an email. The buyer's computer still had to run the piece. Mozilla's contemporary guidance for Firefox 4 explicitly called out graphics drivers as a factor in using WebGL. I would give the producer a second version of the opening scene, built from still images and captions, and ask someone to buy a ticket from there. That makes the price and usefulness of the fallback visible before opening night. [Mozilla, March 7, 2011](https://hacks.mozilla.org/2011/03/upgrade-your-graphics-drivers-for-best-results-with-firefox-4/)

## A second production, with a different artist

Give the second commission to a designer who missed the first rehearsal. Hand over the stage dimensions, scenery files, a sample cue and the documentation supplied with the engine. Give the designer one change from the director. When a visitor opens the orchestra pit, the perspective should shift and the next caption should appear. Watch who has to intervene.

If the designer can set the camera position and cue the caption, those decisions can move into the production budget. If an engine developer must rewrite the input handling whenever the director moves an object, the engineering team remains part of the cast. I would record the hours spent on that change, who approved the result and whether a browser update can be tested against both productions in one sitting.

There is a reason to keep certain decisions in the artist's hands. A fixed camera path may save a day on every commission and make every production feel like the same guided tour. A good authoring tool lets the designer depart from the sample and tells the producer what that departure costs. I would give the second artist room to make something the first artist would never have drawn.

## The tender I would take to a partner meeting

Consider two hypothetical bids for the engineering work only. A bespoke build costs €12,000 for each production. An engine supplier asks €18,000 to set up the theatre and €5,000 per production, including the first. At two productions the bespoke bid totals €24,000 and the engine bid €28,000. A third brings the totals to €36,000 and €33,000. Art, sound, hosting and ongoing maintenance sit outside both bids. Before counting the €3,000 difference as a saving, the producer needs comparable terms for that remaining work.

Under those assumptions, a theatre with only two confirmed productions could reasonably choose bespoke delivery. For a supplier asking for investment, I would look for another theatre willing to buy the same authoring capability. Have its designer change the scene, then examine the invoice. The line I want to find is the fee that a second customer paid for control of its own production. That is a business I can evaluate separately from the first studio's considerable skill at putting on a show.
