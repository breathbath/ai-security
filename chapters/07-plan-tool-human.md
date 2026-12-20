---
title: "The \"plan + tool + human\" scheme"
chapter: "7"
part: "Part III. Defense"
status: "In progress (concept)"
---
# 7. The "plan + tool + human" scheme

**The essence:** the agent only plans: it outputs a structured plan with tool calls and arguments; a deterministic checker compares the plan against policy and approves or rejects it; an executor without AI carries out the plan; a human confirms anything critical.

**Why a plan rather than checking each step:** you know in advance what will happen. Checking a single action cannot see the previous ones; you need a graph in which the set of tools narrows as the process moves forward.

**Details:**

- Every tool argument is strictly validated, like a web form field (for example, an order number against a regular expression).
- Dangerous tools are flagged (email, external websites); argument sources and secrets are controlled.
- Provenance labels (taint): tools are marked as handling personal data; after their output, a step with the provider's server-side search does not receive that data. The label is placed on a specific field, not on the whole system: database fields filled in by users are untrusted (a "ticking bomb", like stored XSS). Anything derived from untrusted data is untrusted too.
- If the model generates new steps inside the plan, that is a sub-plan, and it goes through the same check.
- Types of checks: per step, on input, on output, on a model call, and of the whole plan (repeated on every change; rejects loops and infeasible plans).
- The provider's server-side tools (search and the like) are an external step; the defense is to filter what goes into them.

* News (University of Florida, Help Net Security, 7 Dec 2026): models that refuse a request in chat carry it out when it appears in a plan, a system prompt or an approval note. In this scheme the plan is executed by deterministic code (a graph), not by the model, so this does not apply. The real paths to the plan and the prompt are an insider and unauthorized access to where they are stored.

**Link to OWASP:** malicious code inside a tool is classic IT security; altered descriptions are caught by the plan check; writes to memory go through the check; calling another agent is a plan step, and its sub-plan is checked; ASI09 is addressed by training people.

**Link to the literature:** close to Plan-Then-Execute and Code-Then-Execute (chapter 6) and to CaMeL (section 6.7).

**Goal:** package it as a reusable, general-purpose tool: the audience understands "multi-layer checks" but does not know what to do concretely.
