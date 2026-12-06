---
layout: posts/post
title: "Who answers a certificate alert on Saturday?"
date: 2015-11-19 09:00:00 +0000
retrospective_added_at: 2026-12-06 12:49:06 +0300
author: "Guillaume Lauzier"
categories: ["cybersecurity", "venture"]
tags: ["partner-notes", "historical-partner-notes", "managing-partner", "general-partner", "certificate-transparency"]
permalink: "/certificate-transparency-monitoring/"
description: "A retailer tests whether a Certificate Transparency service can trace an unfamiliar issuance to someone with the authority to explain it."
post_image: "/assets/images/writing/certificate-transparency-monitoring.webp"
post_image_small: "/assets/images/writing/certificate-transparency-monitoring-640.webp"
post_image_medium: "/assets/images/writing/certificate-transparency-monitoring-960.webp"
image_width: 1600
image_height: 900
image_alt: "A blue glass lens rests on an open ledger beside three dark archive volumes."
image_caption: "AI-generated editorial illustration."
---

A merchant whose checkout runs on three domains has a straightforward question for its security supplier. If a certificate appears for one of those names on Saturday morning, who can tell whether it belongs there? A log can supply the record. The answer usually lives with one of the people who ordered a renewal, changed a hosting provider, or closed an old storefront. The investment opportunity sits in connecting those two pieces of evidence while someone still has time to act.

In September 2015 Google described finding an unauthorized pre-certificate for two of its domains through Certificate Transparency logs. It traced the issuance to testing at the certificate authority. That distinction matters to a buyer. The observed fact was an issuance record. Determining why it existed took further work with the issuer. [Google's incident account, September 18, 2015](https://security.googleblog.com/2015/09/improved-digital-certificate-security.html)

## What a customer can actually buy

The 2013 experimental specification gave monitors a defined job. They could inspect new entries in the logs they followed and look for certificates of interest. An entry provided a common reference that more than one party could inspect. Investigating whether the organization had authorized that issuance remained a separate responsibility. [RFC 6962, June 2013, sections 3 and 5.3](https://www.rfc-editor.org/rfc/rfc6962.html)

Consider a fictional retailer with a central security team and six divisions that buy hosting independently. Headquarters maintains a list of business domains. Each division knows the hosting firms and contractors it has authorized. A monitoring supplier offers to match log entries to the retailer's names and send each relevant observation to an owner. I would ask the supplier to show me what the retailer receives when that owner has left the company.

That one unanswered message changes the product specification. Someone must maintain the ownership list, recognize aliases, preserve the original observation, and bring overdue decisions to a person with authority. Those are recurring obligations. They also expose where the supplier depends on its customer. If the retailer will only provide a domain list once a year and nobody owns acquisitions or divestitures, the service contract should reflect that limitation.

## Put a price on the unanswered cases

For an illustrative month, suppose the service sends 60 observations. Forty-eight match known renewals and twelve need a human decision. At fifteen minutes per exception, initial review consumes three hours. If four of the twelve require another ninety minutes each to find the responsible team and confirm the facts, the month consumes nine hours in all. Follow-up on the four difficult cases accounts for six of those hours.

A vendor proposing a flat fee needs to know whose time those hours represent. If the buyer does all nine hours, it is paying chiefly for discovery and organization. If the supplier contracts to deliver a documented answer, it takes on part of the investigation cost and depends on the buyer's responsiveness. I would ask both parties what happens to invoices and service commitments when the owner takes three days to answer. That answer makes their respective obligations visible.

## An acceptance test for a monitoring contract

I would give a prospective supplier three authorized historical records and the corresponding ownership changes, with identifying details removed. One record belongs to a routine renewal, one to a domain sold midyear, and one to an unfamiliar issuer. The buyer can inspect whether the service reconstructs ownership as it stood on the date of issuance. It can also see whether uncertainty stays visible until a named person resolves it.

For my investment decision, I would want the results from a second customer with a different ownership structure. If the same software can preserve evidence and route decisions in both organizations, and the supplier can account for the labor on unresolved cases, there is a plausible business around this public protocol. The piece I would pay to own is the service that delivers a defensible answer to the merchant on Saturday.
