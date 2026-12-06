---
layout: posts/post
title: "GVA PoGo: a live Pokémon GO map for Geneva"
date: 2017-02-24 00:00:00 +0000
categories: ["entertainment"]
tags: []
post_image: "/assets/images/gva-pogo-pokemon-map.webp"
description: "GVA PoGo was a multilingual Pokémon GO map for Geneva, combining sightings, location filters and community notifications."
permalink: "/gva-pogo-real-time-pokemon-spawns-map-for-geneva/"
image_width: 1408
image_height: 768
last_modified_at: 2026-12-06 01:00:00 +0300
---

I launched GVA PoGo in 2017 as a live map for Pokémon GO players in Geneva. It brought together Pokémon sightings, PokéStops, nests and gyms, with filters for the information players wanted to find. Over the project’s life, the feature set also included raid information, lure details and Twitter and Discord notifications. This account covers that development rather than treating every feature as part of the initial launch.

## Organizing a changing map

The application used Python and JavaScript with a MySQL database. Independent worker threads collected and processed location information across the Geneva area, while the interface made those records available on a multilingual map.

A sighting and a gym have different useful lives on a map. A late notification about a sighting can send someone to the right place after the Pokémon has gone. A gap in coverage can also look like an empty neighborhood. Those ambiguities are why the collection workers behind the map mattered as much as the filters visible to players.

The feature set developed over the life of the project. The archived images below record different views of the application.

![Archived GVA PoGo map image 1](https://guillaumelauzier.com/wp-content/uploads/2023/02/C6d_efYWQAAxaXD-1024x606.jpeg)

![Archived GVA PoGo map image 2](https://guillaumelauzier.com/wp-content/uploads/2023/02/18121618_1800800363516943_8027767435304791274_o-1024x742.jpg)

![Archived GVA PoGo map image 3](https://guillaumelauzier.com/wp-content/uploads/2023/02/16825794_1774348306162149_8079773839635542624_o-1024x590.jpg)
