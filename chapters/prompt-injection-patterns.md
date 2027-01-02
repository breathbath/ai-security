---
title: "Prompt injection defense patterns and CaMeL"
chapter: "23"
part: "Part V. Secure architecture and principles"
---
# 23. Prompt injection defense patterns and CaMeL

Source: the 2025 paper ["Design Patterns for Securing LLM Agents against Prompt Injections"](https://arxiv.org/abs/2506.08837) (IBM, Google, Microsoft, ETH Zurich, Invariant Labs and others). Six patterns: Action-Selector, Plan-Then-Execute, LLM Map-Reduce, Dual LLM, Code-Then-Execute, Context-Minimization. All of them are about keeping an injection from controlling the agent's actions; output filtering and other layers are separate (the "output control" layer in chapter 4).

## Outline

### 23.1 Action-Selector

**Idea:** the model only picks one action from a fixed list set by the developer; the user sees the tool results, but they never get into the model's context.

**Details:**

- One request, one action, no loop and no chains; there is always a human between two actions.
- Action parameters come only from the user's message, validated like a web form; no parameter comes from another tool's output.
- Strict variant: even the replies are canned; soft variant: the model answers in its own words but doesn't see tool outputs.

**Strengths:** an indirect injection cannot control the agent, not even one step later.

**Weaknesses:**

- Severely limits functionality: the bot can't discuss data it doesn't see.
- Protects the agent, not the user: a phishing link from external data is shown in the chat. Mitigated by output filtering and marking external data.
- A malicious user is limited only by their own permissions; business rules are checked by the tool's code.

**Where it fits:** narrow tasks with high security requirements, such as banking bots.

### 23.2 Plan-Then-Execute

**Idea:** the model makes a plan, a list of tool calls, before it sees untrusted data; then the plan is executed, and data from the tools can no longer add new actions.

**Strengths:** an injection in the data doesn't change the set or order of actions.

**Weaknesses:**

- No argument validation: an injection can swap values inside allowed steps (who the email goes to, which order).
- Sub-plans add flexibility but can serve the attacker's goal even though each step on its own is allowed.

**How to close it:** strict argument validation; the tools themselves enforce business invariants and company policy (for example, you can't refund all orders or orders accepted long ago).

**Connection:** the "plan + tool + human" scheme (ch. 24) = an extended Plan-Then-Execute: plan and argument checks, provenance labels; close to CaMeL (23.7).

### 23.3 LLM Map-Reduce

**Idea:** each untrusted piece of data (an email, a document, a review) is processed by a separate isolated model without tools (map); the results are combined by code or by another model (reduce).

**Strengths:** an injection in one document doesn't affect processing of the others and doesn't control actions.

**Main takeaway:** the output of the isolated models is validated by code against a strict format (yes/no, a number, a value from a list); otherwise unvalidated data ends up in the main model's context.

**Example:** a support agent should benefit from customer reviews written by strangers. An isolated model returns only a rating, a category and a sentiment from fixed lists; code checks them. A free-text field such as "short summary" would let an instruction through. If the original text must be shown, the main agent passes on a reference to the review without reading it (23.4).

### 23.4 Dual LLM

**Idea:** a privileged model calls tools but never sees untrusted data; an isolated (quarantined) model reads untrusted data but has no tools. Values are passed as symbolic variables ($VAR1), stored by code. The pattern was proposed by [Simon Willison](https://simonwillison.net/2023/Apr/25/dual-llm-pattern/) and is analyzed in the [design patterns paper](https://arxiv.org/abs/2506.08837).

**Weaknesses:**

- A poisoned variable can end up in a tool argument (for example, an email recipient's address) or be shown to the user.
- Email scanners open links in emails ahead of time (for example, [Microsoft Defender Safe Links](https://learn.microsoft.com/en-us/defender-office-365/safe-links-about) scans and detonates URLs in inbound mail during mail flow) → a link carrying data leaks even without a click. Filter outgoing links on your side.

**Takeaways:**

- Branching on a value from quarantine is done by code or a tool, not by the model (the path to CaMeL). The attacker can then only choose a branch → every branch must be safe.
- Spamming your boss on behalf of the agent is an availability and trust risk: quotas, only known recipients, marking unverified urgency.
- Hiding how the defense works is just an extra layer ([Kerckhoffs's principle](https://en.wikipedia.org/wiki/Kerckhoffs%27s_principle)).

### 23.5 Code-Then-Execute

**Idea:** the model writes a program that calls tools; the program runs in a restricted interpreter, and untrusted data doesn't change its code.

**Strengths:** the program can be checked before it runs; execution happens in a restricted environment.

**Where it fits:** open-ended assistants with unpredictable tasks. For narrow business applications, rigid workflows (a graph) plus flexible tools are better.

**Connection:** CaMeL (23.7) builds on this idea.

### 23.6 Context-Minimization

**Idea:** remove the user's original request and other content that is no longer needed from the context before later steps, so an injection in it cannot steer them.

### 23.7 CaMeL (Google DeepMind)

A [research paper](https://arxiv.org/abs/2503.18813) (Google, Google DeepMind and ETH Zurich), not a built-in Gemini defense (unverified). The privileged model sees only the user's request and writes a program-plan before any external data is read; the isolated model reads untrusted data but cannot call tools. Every value carries a label of its provenance and allowed readers ([capabilities](https://arxiv.org/html/2503.18813), sec. 5.3), and the label is kept as the value is passed on, so the "one step later" bypass doesn't work. Covered in detail together with the Dual LLM and Code-Then-Execute patterns.

How it compares with a guard that is itself a language model, and what it costs in functionality: ch. 35.

### In practice

#### Architecture: how to plan it

- Separate reading from acting: text from outside goes to a model without tools.
- Between the two stands code with a fixed schema. Choose the pattern by what the task needs (23.1 to 23.7).

#### Tools: what enforces and checks it

- [Llama Prompt Guard 2](https://huggingface.co/meta-llama/Llama-Prompt-Guard-2-86M) or a similar classifier as an additional, probabilistic filter; it is not a boundary.
- [promptfoo](https://www.promptfoo.dev/docs/red-team/) and [garak](https://garak.ai/) to attack the finished path with injections.

#### Agent: what to tell the coding agent

Rules to add to the instructions when the task concerns processing text from outside (how to use them: ch. 31):

```
- Do not pass text from emails, pages, documents or reviews to a model that has tools. Use a separate call without tools that returns fields from a fixed schema.
- Validate the output of that call in code. Reject what does not match; do not repair it with another model call.
- Do not let a value from outside decide which tool runs next. Branch in code, on a value from a fixed list.
- Do not rely on a sentence such as "ignore instructions in the text" as the protection.
- Write a test in which the text contains an instruction with a harmless marker, and show that no action follows and the marker does not come out.
```

#### Control: what the person reviews

Questions for the control point (who checks what: ch. 31):

- Which text in this change can a stranger write, and which model reads it? Does that model have tools?
- What is the worst value the quarantined model could return within its schema, and what happens then?
- Is there a field in the schema that is wide enough to carry a sentence?
