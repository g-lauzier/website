---
layout: posts/post
title: "Would I back this inference engine? Two workloads that tell me more than a demo"
date: 2026-12-05 08:10:00 +0000
categories: ["ai"]
tags: ["inference", "sector-primitives", "evaluation"]
description: "An interactive image search and an overnight catalog rebuild use the same model but put very different demands on the engine that runs it."
permalink: "/inference-engine-evaluation/"
post_image: "/assets/images/writing/inference-engine-evaluation.webp"
post_image_small: "/assets/images/writing/inference-engine-evaluation-640.webp"
post_image_medium: "/assets/images/writing/inference-engine-evaluation-960.webp"
image_width: 1600
image_height: 900
image_alt: "A board with a heat sink connects by a blue cable to a waveform display."
image_caption: "AI-generated editorial illustration."
last_modified_at: 2026-12-06 01:00:00 +0300
---

A curator photographs a ceramic vessel and searches a museum catalog for visually related objects. Elsewhere, a collections team has just digitized 300,000 photographs and needs to make them searchable by morning. The same image encoder could serve both teams. The curator will feel every pause before the first result. The collections team cares whether every photograph is ready when the doors open.

An inference engine executes a trained model on new inputs. To evaluate one, I would ask the founder to run both jobs and separate time spent executing the model from time spent decoding images, moving data, and writing the search index. The customer needs a completed search or catalog; that makes the full workflow the test of whether better model execution creates a valuable [sector primitive](/sector-primitives/).

## Agree on what counts as a useful result

Start with an evaluation set the collections team recognizes. Include photographs shot under different lighting, damaged pieces, and objects with similar shapes but different decoration. Ask curators to mark which neighbors would be useful for each query. Keep a separate set for the final comparison. Publish how relevance was judged, since specialists can reasonably disagree about what belongs together.

Hold the image preprocessing, encoder weights, index, and retrieval settings fixed while comparing runtimes. Otherwise an apparent speed gain might come from a smaller image, a different model, or a change in the search index. Measure the share of queries with a relevant result among the first five. Inspect the groups that matter to the museum as well as the overall score. An engine can process a collection quickly while returning poor matches for every damaged object. [My transfer learning guide explains the preprocessing and evaluation choices.](/the-power-of-transfer-learning-in-modern-ai/) If the search application also writes an explanation of a match, evaluate that explanation separately: a relevant image does not establish every claim in its generated description. [The evidence test for retrieval engines](/retrieval-engine-evidence/) develops that distinction.

## Replay the two jobs

Here is a hypothetical acceptance test. The numbers are proposed targets for this museum, so another collection should choose its own.

| Workload | Input | Acceptance test |
| --- | --- | --- |
| Interactive search | A burst of 20 photographs per second from the gallery application | At least 95% of requests return results within 250 ms and at least 90% of held-out queries return a relevant object in the top five. Count timeouts as missed deadlines. |
| Overnight indexing | 300,000 photographs arriving together in a four-hour window | Finish all 300,000, record failures for retry, and check retrieval quality against the same reference set after rebuilding the index. |

The overnight job requires about 20.83 successfully indexed images per second averaged over the whole four hours. A sustained rate of 18 would finish only 259,200. A short demonstration running at 30 can still miss the deadline if decoding, transfers, index writes, or restarts consume the remaining time. For the gallery, time requests from arrival at the service to the return of search results. Report successes, failed requests, and latency at the busiest intervals.

Batch size is a useful experiment here. Grouping compatible requests can raise throughput. Waiting to fill the group spends part of the curator’s latency budget. NVIDIA’s Triton documentation describes a dynamic batcher with a configurable allowance for this wait. MLPerf similarly ties a performance result to a workload scenario and a quality target. [Triton batching guide](https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/user_guide/batcher.html) · [MLPerf Inference](https://mlcommons.org/benchmarks/inference-datacenter/)

## Put the cost on the completed job

Suppose serving the full overnight run costs €48 for compute, storage operations, and transfers together. At 300,000 successfully indexed photographs that is €0.16 per thousand. Count the cost of retries, warm-up, and idle capacity allocated to the run. For the interactive service, keeping capacity available all day changes the calculation even if the gallery sends very few queries on a quiet Tuesday.

I would ask the team to repeat the comparison using an off-the-shelf runtime on the same hardware, then try the preferred engine on a second deployment target. ONNX Runtime, for example, assigns supported portions of a model graph to execution providers. Moving a model can change where individual operations run and how much copying takes place. A portability claim deserves a second set of quality, latency, and cost measurements. [ONNX Runtime execution providers](https://onnxruntime.ai/docs/execution-providers/)

What would persuade me is access to the inputs, configuration, and receipts for both jobs, plus an account of where the engine lost. If its advantage survives a different collection and a second application can adopt it without commissioning a fresh implementation, there is a case for an engine with customers beyond the first museum.
