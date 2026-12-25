---
title: "The \"plan + tool + human\" scheme"
chapter: "7"
part: "Part III. Defense"
---
# 7. The "plan + tool + human" scheme



## Outline

**The essence:** the agent only plans: it outputs a structured plan with tool calls and arguments; a deterministic checker compares the plan against policy and approves or rejects it; an executor without AI carries out the plan; a human confirms anything critical.

**Why a plan rather than checking each step:** you know in advance what will happen. Checking a single action cannot see the previous ones; you need a graph in which the set of tools narrows as the process moves forward.

**Details:**

- Every tool argument is strictly validated, like a web form field (for example, an order number against a regular expression; allowlist validation as in the [OWASP Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html)).
- Dangerous tools are flagged (email, external websites); argument sources and secrets are controlled.
- Provenance labels (taint): tools are marked as handling personal data; after their output, a step with the provider's server-side search does not receive that data. The label is placed on a specific field, not on the whole system: database fields filled in by users are untrusted (a "ticking bomb", like [stored XSS](https://owasp.org/www-community/attacks/xss/)). A comparable mechanism, capabilities attached to values and checked by policy before a tool call, is used in [CaMeL](https://arxiv.org/abs/2503.18813). Anything derived from untrusted data is untrusted too.
- General rule for labeled data: wherever the agent touches a field an outsider could have written (user input, an email, a web page, a review, a log, a third-party API response), that field is quarantined. A model without tools reads it and returns only a structure that code validates (Dual LLM, ch. 6).
- If the model generates new steps inside the plan, that is a sub-plan, and it goes through the same check.
- Types of checks: per step, on input, on output, on a model call, and of the whole plan (repeated on every change; rejects loops and infeasible plans).
- The provider's server-side tools (search and the like; e.g. the [web search tool that Anthropic runs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool)) are an external step; the defense is to filter what goes into them.

* News (University of Florida, [Help Net Security, 7 Dec 2026](https://www.helpnetsecurity.com/2026/12/07/research-ai-agent-prompt-injection/); paper: [Islam et al.](https://arxiv.org/abs/2612.04309)): models that refuse a request in chat carry it out when it appears in a plan, a system prompt or an approval note. In this scheme the plan is executed by deterministic code (a graph), not by the model, so this does not apply. Paths to the plan and the prompt include an insider and unauthorized access to where they are stored; the article also names a compromised orchestration tool, a poisoned memory store and an upstream agent whose output becomes the plan. Open question: which of these paths does the deterministic plan check actually close?

**Link to OWASP:** malicious code inside a tool is classic IT security; altered descriptions are caught by the plan check; writes to memory go through the check; calling another agent is a plan step, and its sub-plan is checked; ASI09 (Human-Agent Trust Exploitation, [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/)) is addressed by training people.

**Link to the literature:** close to Plan-Then-Execute and Code-Then-Execute ([Beurer-Kellner et al., Design Patterns for Securing LLM Agents against Prompt Injections](https://arxiv.org/abs/2506.08837); chapter 6) and to CaMeL ([Debenedetti et al.](https://arxiv.org/abs/2503.18813); section 6.7).

**Goal:** package it as a reusable, general-purpose tool: the audience understands "multi-layer checks" but does not know what to do concretely.

### For the coding agent

Rules to add to the instructions when the task concerns agent actions and plans (how to use them: ch. 11b):

```
- Do not execute a tool call directly from the model output. It passes the policy check first.
- Do not put a model into the policy check. It is plain code and refuses when it fails.
- Check every argument like a web form field; take the recipient, the amount and the owner from the database, not from the model.
- Send new steps that appear during execution through the same check as the original plan.
- Build confirmation texts from server data, never from the text of the agent.
```

### For the person who reviews

Questions for the control point (who checks what: ch. 11b):

- Is there any path to the tool that does not pass the policy check?
- Where do the recipient, the amount and the owner come from? Follow them back to the database.
- Would you notice from the confirmation page alone that something is wrong?
