---
layout: posts/post
title: "Exploring the Future of Finance with GenerativeFinance (GEFI.io)"
date: 2023-01-28 00:00:00 +0000
last_modified_at: 2026-12-06 01:00:00 +0300
categories: ["fintech"]
tags: ["ai-algorithms-in-banking", "ai-driven-investment"]
post_image: "/assets/images/writing/future-of-finance-with-generativefinance.webp"
description: "The research questions behind GEFI.io: synthetic data, financial scenarios, strategy testing, and the limits of models trained on markets."
permalink: "/future-of-finance-with-generativefinance/"
post_image_small: "/assets/images/writing/future-of-finance-with-generativefinance-640.webp"
post_image_medium: "/assets/images/writing/future-of-finance-with-generativefinance-960.webp"
image_width: 1600
image_height: 900
image_alt: "Blue paths flow through a modular graphite and glass research instrument."
image_caption: "Editorial illustration."
original_post_image: "https://old.guillaumelauzier.com/wp-content/uploads/2023/11/generatedart_trading_finance_-ar_32_-v_5.2_021eb4a1-079d-44a5-bf96-e7aaec07187d-2.png"
---

I created [GenerativeFinance (GEFI.io)](https://gefi.io) as a place to explore the relationship between machine learning and financial services. The central question is practical: where can these techniques improve how we investigate a financial problem, and where do they simply make an uncertain answer look more convincing?

This article records the project's direction when I introduced it in 2023.

## What is Generative Finance?

I use *generative finance* here as a research theme, rather than a single established method. It brings together work on generating financial scenarios, constructing synthetic datasets, exploring strategies, and evaluating models that support financial decisions.

A generative model learns patterns from data and produces new samples. A forecasting model estimates an outcome of interest. These functions can overlap, but generating plausible market data is not the same as predicting the next market movement. That distinction should remain visible in any experiment.

## The Potential of [Generative Finance](https://gefi.io)

The attraction is a research process another person can challenge. An experiment should name the financial question, preserve the inputs available at the time, and show which result would change the proposed decision. Alternative market paths and synthetic observations are useful when they help investigate that question; their realism alone does not validate the model.

An experiment needs a comparison. Does the model improve on a simple baseline? Does the improvement survive transaction costs and data held out from training? Does it remain useful when the market behaves differently from the period used to build it? These are better questions than whether the output looks sophisticated.

## Key Topics Explored on [GEFI.io](https://gefi.io)

The questions I want this project to address include:

- **Scenario generation:** how to examine a range of outcomes without presenting simulated paths as forecasts.
- **Synthetic data:** what useful structure is preserved, what is distorted, and whether sensitive information could still be exposed.
- **Strategy evaluation:** how to separate a repeatable idea from a result produced by overfitting or favorable assumptions.
- **Risk communication:** how to explain uncertainty, model limitations, and the conditions under which a result should not be used.

My article on [Monte Carlo simulation in traditional and decentralized finance](/monte-carlo-simulation-finance/) develops one part of that agenda: using simulations to examine uncertainty while remaining explicit about the assumptions.

## Join Our Community

GEFI.io began with an invitation to researchers, practitioners and people learning the field. A contribution I'd find valuable is a pair of experiments another person can run. Give a simple model and a proposed generator the same dated inputs, record the cost assumptions, and ask whether either changes a decision on a held-out period. Publish the unsuccessful comparison too. It gives the next researcher a baseline, a reproducible question and a reason to try a different approach.

That is the standard I want to bring to the conversation around [GenerativeFinance](https://gefi.io/).
