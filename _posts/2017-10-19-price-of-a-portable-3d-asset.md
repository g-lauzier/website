---
layout: posts/post
title: "The price of a portable 3D asset"
date: 2017-10-19 09:00:00 +0000
retrospective_added_at: 2026-12-06 12:49:06 +0300
author: "Guillaume Lauzier"
categories: ["design", "venture"]
tags: ["partner-notes", "historical-partner-notes", "managing-partner", "general-partner", "creative-tech", "gltf", "3d-assets"]
permalink: "/price-of-a-portable-3d-asset/"
description: "A folding desk lamp reveals the difference between delivering a valid glTF file and pricing a catalog that works in two retailers’ applications."
post_image: "/assets/images/writing/price-of-a-portable-3d-asset.webp"
post_image_small: "/assets/images/writing/price-of-a-portable-3d-asset-640.webp"
post_image_medium: "/assets/images/writing/price-of-a-portable-3d-asset-960.webp"
image_width: 1600
image_height: 900
image_alt: "A jointed blue and brass desk lamp stands between a fitted case and a metal inspection jig."
image_caption: "AI-generated editorial illustration."
---

The hinge is the most expensive part of this desk lamp. Imagine a furniture maker sending a digital model to two retailers. The first buyer wants a handsome image for a product page. The second wants shoppers to fold the arm and see how far the shade reaches. A model that passes the first buyer's inspection can still cost an artist an afternoon at the second retailer. Who pays for that afternoon belongs in the original quote.

## The opening glTF created

In June 2017, Khronos released glTF 2.0 for delivering 3D assets to applications. Its material model could describe a surface through parameters that different rendering systems could interpret. That gave an artist a way to describe the lamp's brushed metal and painted shade without supplying a particular graphics program's shader. In August, Sketchfab began offering glTF alongside the original source files for downloadable scenes. A buyer could already try that route with assets outside its own studio. [Khronos, June 2017](https://www.khronos.org/news/press/khronos-releases-gltf-2.0-specification) · [Sketchfab, August 2017](https://sketchfab.com/blogs/community/sketchfab-now-largest-online-repository-gltf-files/)

A supplier making a business out of conversion had to decide what it would guarantee. I would offer the two retailers different acceptance terms. The still-image buyer gets an approved silhouette, proportions and visible finish under agreed lighting. For the interactive buyer, the base must stay on the desk, the arm has to rotate about its physical joint and the shade has to reach a position the real lamp can hold. A buyer can sign off on each of those conditions by looking at the product.

## When a valid file folds the wrong way

Suppose the source model groups the shade and arm together, and the export places their rotation point in the middle of the desk. On the product page the lamp looks fine. In the showroom application the first drag sends the entire lamp orbiting the desk. Its geometry can be perfectly readable throughout. A validator can tell the supplier whether the package follows the file format. Only an interaction test against the buyer's intended use catches this particular mistake. Khronos announced a validator alongside the 2017 release. [Khronos release and tools](https://www.khronos.org/news/press/khronos-releases-gltf-2.0-specification)

I would include the actual folded and extended positions in the delivery brief, along with a reference photograph taken from the side. The buyer should test the model in both target applications using their agreed versions. If the hinge works in one and fails in the other, the supplier now has a concrete fault to trace through the export, import and interaction code. Adjusting the file until it looks plausible in a third viewer would settle little about the two orders.

The same principle changes how I would handle the finish. Two retailers may deliberately light a product differently. A useful reference view puts the lamp under a known light with a known camera angle, so the artist can see whether the paint and metal remain distinguishable. After that approval, a retailer may choose a warmer shop window. The customer should retain that creative freedom, and the asset supplier should know when the retailer has exercised it.

## Write the repair into the quote

For an illustrative catalog of forty lamps, assume a supplier charges €75 per accepted model and pays a specialist €50 an hour for manual repairs. Gross billings for complete acceptance are €3,000. If eight models each need a two-hour hinge correction, those repairs consume €800. If all forty need it, the repair bill alone reaches €4,000. Both figures exclude preparation, automated processing, review, support and any later revisions. A catalog-wide quote depends heavily on how often the difficult case occurs.

I would ask the supplier to select a sample with the buyer before pricing the batch. Include a fixed lamp, a hinged lamp and a design with two joints, then keep the repair notes from the first pass. What interests me as an investor is whether the next supplier's catalog can benefit from those notes. If the company can turn a recurring joint error into a test, show exactly which models still need an artist and price that work in advance, the buyer gains a reason to return even when the underlying file format is open.
