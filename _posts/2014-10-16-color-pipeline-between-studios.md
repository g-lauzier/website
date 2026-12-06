---
layout: posts/post
title: "When two studios see a different red"
date: 2014-10-16 09:00:00 +0000
retrospective_added_at: 2026-12-06 12:49:06 +0300
author: "Guillaume Lauzier"
categories: ["design", "venture"]
tags: ["partner-notes", "historical-partner-notes", "managing-partner", "general-partner", "creative-tech", "color-management", "openexr"]
permalink: "/color-pipeline-between-studios/"
description: "A disputed red coat shows what two studios need to exchange with an OpenEXR frame and how to price a color pipeline that another team can reproduce."
post_image: "/assets/images/writing/color-pipeline-between-studios.webp"
post_image_small: "/assets/images/writing/color-pipeline-between-studios-640.webp"
post_image_medium: "/assets/images/writing/color-pipeline-between-studios-960.webp"
image_width: 1600
image_height: 900
image_alt: "Two tinted glass sample frames cast different shadows beside a row of gray reference swatches."
image_caption: "AI-generated editorial illustration."
---

Two rooms approve different versions of the same red coat. In the compositing room the fabric has a weave and a deep fold across the shoulder. In the finishing room the fold looks almost black. The director asks the artist to relight the shot. Before paying for another render, I would ask for one pixel value, the file it came from and the sequence of steps that put it on each screen.

## Follow a frame across the handoff

Take a hypothetical night exterior shared between two studios. One delivers an OpenEXR frame. The other adds illuminated lettering to a shop window behind the actor. They need to agree what the incoming numbers mean. In a scene-linear image, doubling a channel value represents twice the light contribution in that channel. A chosen display transform turns those values into a view suitable for review. The two studios can share the underlying image and still see different pictures if their viewing choices differ. [Jeremy Selan, SIGGRAPH 2012 course notes](https://www.imageworks.com/sites/default/files/2023-10/Cinematic-Color-imageworks-library-cinematic_color_0.pdf)

The 2013 technical introduction to OpenEXR describes an optional attribute identifying the RGB primaries and white point. It also explains that the viewing software performs the conversion for a particular display. The file extension alone cannot tell a producer which view the director approved. My delivery note for this shot would name the working color space, the configuration revision, the selected view and the intended review display. I would put the approved reference beside it. [Kainz, Bogart, Stanczyk and Hillman, November 2013](https://avpres.net/pub/Technical_Introduction_to_OpenEXR.pdf)

Suppose the first studio delivers a review movie as well as the working frames. Its grading decision gives the shop window a warm glow. The producer forwards the movie to explain the look. A compositor could easily read that image as a request to bake the same warmth into the working frames. The shot record needs one plain sentence telling the compositor whether the warmth belongs to the shot or to the supervisor's viewing setup.

## A test the director can use

I would ask the studios to agree on three features in a single approved frame. In our invented shot these are the deepest visible fold of the coat, the edge of a bright letter and a patch of pavement that neither team intends to touch. The receiving artist first opens the supplied frame with no creative changes and sends back the pixel readings at agreed coordinates. Both teams then review the picture under the agreed conditions. Matching readings narrow a disagreement to a later stage. They cannot by themselves establish which monitor or viewing choice caused it.

Next the receiving artist adds the lettering and returns an image in the agreed working space. The unaltered pavement is a control. If it changes outside the permitted tolerance, the studios have something specific to investigate before discussing the typography. If it holds and the director still dislikes the coat, the supervisor can direct attention to the look. Either outcome gives the producer an identifiable owner for the next hour of work.

Selan showed a practical mechanism available at the time. Two applications could load an external OpenColorIO configuration for their color conversions and image displays. A studio offering managed color services could deliver the actual configuration, its referenced files and a frame that another facility could reproduce. That is a handoff the buyer can put through acceptance. [Selan, section on OpenColorIO, 2012](https://www.imageworks.com/sites/default/files/2023-10/Cinematic-Color-imageworks-library-cinematic_color_0.pdf)

## Who pays for the next revision?

I would price the first job as a production service and ask the vendor to quote two later changes separately. One replaces the show look for every remaining shot. The other changes only the director's treatment of the coat. The bid should say which past approvals need reopening, who can authorize the revision and how an artist can recover the version used for an earlier delivery.

As an investor, I would look at a second facility's acceptance record before funding a color management business. If its artists can reopen yesterday's approved shot, identify the view and continue work while the original colorist is on another production, the software has moved expertise across a studio boundary. The artist can spend the afternoon making a choice about that red coat, and the producer can tell why the afternoon was worth buying.
