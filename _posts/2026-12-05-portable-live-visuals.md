---
layout: posts/post
title: "Can a live visual cue travel to the next venue?"
date: 2026-12-05 08:30:00 +0000
categories: ["entertainment"]
tags: ["sector-primitives", "creative-tech", "projection-mapping", "live-visuals"]
description: "One cue, two venues, and a practical test for the protocols and playback engines that make a live visual production portable."
permalink: "/portable-live-visuals/"
post_image: "/assets/images/writing/portable-live-visuals.webp"
post_image_small: "/assets/images/writing/portable-live-visuals-640.webp"
post_image_medium: "/assets/images/writing/portable-live-visuals-960.webp"
image_width: 1600
image_height: 900
image_alt: "A projection operator faces a white outline that spans two offset stage panels."
image_caption: "AI-generated editorial illustration."
last_modified_at: 2026-12-06 01:00:00 +0300
---

Imagine a cue called *Fold*. At the first downbeat of a chorus, a blue paper bird opens its wings across the back wall. The unfolding takes two seconds. At the next venue, the band will play the same song, the wall will be split into three panels, and a different technician will run the show. What exactly should the artist hand over?

In Creative Tech, that handover is where I look for a reusable engine. A new animation gives the audience another image. An engine that lets another crew reproduce the timing, adapt the layout and recover when something goes wrong can support a whole repertoire. The distinction matters in a participatory installation, too, where the visitor can become the person who calls the next cue. [“Play + Draw” at FIGMENT](/play-draw-an-interactive-installation-and-scenography/)

## Give the cue an identity

The artist and playback technician first agree what *Fold* means. For this hypothetical show, its starting pose is a closed bird centered above the drummer. Its end state is a fully opened bird that holds until the next cue. On a deliberate second performance of the chorus, *Fold* starts again. A duplicate transmission of the original cue should have no visible effect.

Open Sound Control (OSC) gives software a way to address a receiver and pass typed arguments. One possible design sends an address such as `/show/cue/go` with a cue name and occurrence number. Both ends must agree on what those fields mean and what to do on receipt. The occurrence number lets playback distinguish a repeated message for chorus one from a new instruction for chorus two. That convention belongs in the show's cue sheet. [Open Sound Control 1.0 specification](https://opensoundcontrol.stanford.edu/spec-1_0.html)

## Bring the bird as well as the cue

A controller sending *Fold* can work perfectly while the screen stays blank. The playback machine needs the bird model, textures, animation and any renderer-specific settings that affect its appearance. A binary glTF asset can carry geometry and images in one file, although it can also reference textures outside that file. A successful preview on the artist's laptop can conceal a dependency on a nearby folder. [Khronos glTF 2.0 specification, binary container](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html#glb-file-format-specification)

For the handover, include the approved asset version, dependencies, reference clip and end-pose stills. Agree what acceptance means before testing: the blue wings, opening direction, two-second duration and final hold must survive; pixel-level differences between renderers may be acceptable. Load the package on a clean machine with the network disconnected, then have the second technician compare those properties. A failed check now identifies a dependency or behavior to resolve before the venue rehearsal.

## Rehearse the downbeat at the screen

The cue sheet specifies when the first visible movement should reach the audience. The OSC bundle can carry a time tag, while clock synchronization between the sender and receiver needs a separate arrangement. A playback pipeline then has to schedule frames for output. GStreamer, for example, uses a shared pipeline clock, timestamps and configured latency to coordinate presentation. The projector and its processing add a further stretch of the journey that the operator needs to observe. [OSC temporal semantics](https://opensoundcontrol.stanford.edu/spec-1_0.html) · [GStreamer clocks and synchronization](https://gstreamer.freedesktop.org/documentation/application-development/advanced/clocks.html)

For a scheduled rehearsal, place a temporary white marker on the animation's first moving frame and record the projected marker and an audible reference beat together from one fixed position. In a recording at 60 frames per second, a three-frame separation corresponds to about 50 milliseconds. That is an illustration of the calculation. Agree an acceptable offset for the actual show and repeat the measurement from the same position. A live, unscheduled trigger has less room for advance scheduling, so rehearse that performance mode separately.

## Hand the second venue a recovery decision

The three-panel venue needs a local output map. Suppose the middle panel has a seam exactly where the bird's head should appear. Let the technician move the image within the approved composition and check it from the audience position. Save that adjustment with the venue configuration. The next tour stop can start from the artist's original framing.

Then give the operator a rehearsal fault. Disconnect the renderer after the bird has opened and bring it back during the hold. If reconnecting replays every queued command, the audience may see the chorus a second time. A restart that retrieves the current cue, occurrence and intended hold pose allows the operator to restore the scene deliberately. Agree with the artist whether to hold a fallback image, fade in or wait for the next musical entrance.

For an investment review, I'd ask a second crew to take that handover through a fresh room and record every intervention. Which changes needed the engine developer? Which could the technician make with the supplied cue sheet, assets and venue map? An independent crew's ability to run a second artist's show with the same machinery says more about the engine's reach than another rendering of *Fold*. [My sector primitives thesis](/sector-primitives/)
