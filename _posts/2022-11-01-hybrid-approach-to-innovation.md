---
layout: posts/post
title: "Hybrid Approach to Innovation"
date: 2022-11-01 00:00:00 +0000
last_modified_at: 2026-12-06 01:00:00 +0300
categories: ["infrastructure"]
tags: ["collaboration"]
post_image: "/assets/images/hybrid-approach-to-innovation.webp"
description: "Use design thinking to understand the problem, Lean Startup to test the business, and agile delivery to turn evidence into working software."
permalink: "/hybrid-approach-to-innovation/"
image_width: 1408
image_height: 768
---

A team can deliver software quickly and still build something customers do not need. It can also understand a real problem and spend months refining a solution without testing whether anyone will use or pay for it.

Combining design thinking, Lean Startup, and agile delivery is useful because each addresses a different uncertainty. Design thinking investigates the problem. Lean Startup tests the assumptions behind a business. Agile practices help a team deliver and improve working software. The connection between them is evidence that changes the next decision.

The practical test is whether a discovery changes what the team builds next. If interviews reveal that reimbursement delays come from missing approvals, the next experiment should address approvals; a faster receipt-upload screen would leave that finding unused.

![Original design-thinking illustration](https://guillaumelauzier.com/wp-content/uploads/2023/01/IN_DEsignthinking_Design-Thinking-2-1-1024x570.png)

## What is Design Thinking?

Design thinking starts with the people affected by a problem. Observation and interviews help reveal the work they are trying to do, the constraints they face, and the workarounds they already use. A useful problem statement describes that situation before prescribing a feature.

The [Stanford d.school's Design Thinking Bootleg](https://dschool.stanford.edu/tools/design-thinking-bootleg) offers methods for exploring needs, framing problems, generating ideas, prototyping, and testing. These activities can be revisited as understanding improves; they are not a mandatory linear sequence.

For example, a team considering a new expense-management product might first watch how a small company handles a receipt, an approval, and a reimbursement. The expensive problem may be missing information between those steps, rather than the absence of another dashboard. A paper prototype can test that interpretation before anyone builds the dashboard.

![Original Lean Startup illustration](https://guillaumelauzier.com/wp-content/uploads/2023/01/Articles-Lean-Startup_Eng_B-1024x682-1.png)

## What is Lean Startup?

Lean Startup turns assumptions into experiments. Its [build–measure–learn cycle](https://theleanstartup.com/principles) is useful when the customer, offer, or business model is uncertain. A minimum viable product should generate evidence about a specific assumption, not simply contain fewer features than the intended product.

A useful experiment has four parts:

1. **Hypothesis:** state what must be true for the idea to work.
2. **Test:** create the smallest credible way to observe the relevant behavior.
3. **Decision threshold:** decide in advance what result would justify further investment.
4. **Learning:** compare the result with the hypothesis and choose what changes next.

For the expense product, a manually operated pilot could test whether finance teams will entrust the service with real work and continue using it. A sign-up page tests interest; it does not by itself establish retention, willingness to pay, or the cost of serving a customer.

![Original agile-development illustration](https://guillaumelauzier.com/wp-content/uploads/2023/01/img1a.jpg)

## What is Agile?

Agile software development emphasizes frequent delivery, collaboration, responsiveness to change, and technical quality. The [Agile Manifesto's principles](https://agilemanifesto.org/principles.html) connect working software with customer value and sustainable development.

Scrum is one framework for organizing that work; it uses timeboxed Sprints of one month or less. Agile is broader than Scrum, and not every agile team uses Sprints. The [Scrum Guide](https://scrumguides.org/scrum-guide.html) is a useful source for that distinction.

In practice, delivery needs a prioritized backlog, a shared understanding of completion, feedback from use, and time to correct defects. Releasing unfinished work more frequently does not automatically produce learning. The software must work well enough for its use to tell the team something meaningful.

## How is Design thinking and Lean startup used in problem solving?

Use design thinking to improve the quality of the question and Lean Startup to test the assumptions attached to an answer. Customer interviews can reveal why a task is difficult. An experiment can then test whether a proposed service changes the behavior that matters.

Consider the expense example as a hypothetical sequence:

| Uncertainty | Smallest useful investigation | Evidence to carry forward |
| --- | --- | --- |
| Where does the process break? | Observe a complete reimbursement cycle | Specific delays, errors, and workarounds |
| Does the proposed service help? | Run a small manual pilot | Whether users complete the task more reliably |
| Is there a viable business? | Test a clear paid offer | Conversion, continued use, and delivery cost |
| Can software deliver it reliably? | Build one complete workflow | Successful use, failure modes, and support needs |

Suppose the pilot halves the time employees spend submitting expenses, but a bookkeeper still retypes every approved claim. Employees have a reason to use the interface. The company paying for it may care more about that last handoff. Try sending an approved claim into a second accounting system and watch what the bookkeeper still has to fix. That experiment tells the team whether to invest its next sprint in the form or in the integration.

## How is agile used in execution and solution phase?

Once a problem and a promising approach are clear enough, use delivery cycles to make the solution usable. Keep the learning question visible in the backlog: a task should connect to a user outcome, an operational need, or a known risk.

For each release, define the smallest complete behavior, the conditions under which it is safe to use, and how the team will observe success or failure. In the expense example, follow a claim all the way to reimbursement and record where someone still intervenes. A completed form is an intermediate event; a correctly reimbursed employee is the outcome the workflow exists to produce. Review that evidence alongside delivery metrics before choosing the next release.

Discovery continues during execution. If users abandon a workflow, the answer may require a different interaction, a different offer, or a different understanding of the problem. A delivery process should make that revision possible without treating every changed assumption as a failure of planning.

## Conclusion

A hybrid approach works when evidence passes cleanly between exploration, experimentation, and delivery. It becomes cumbersome when each method adds rituals while leaving decisions unchanged.

Give each experiment an owner, a question, a time limit, and a next decision. Keep records short enough to use. Revisit assumptions when the evidence changes, and preserve the engineering discipline that makes those experiments trustworthy. That is how the three approaches can help a team learn and deliver together.
