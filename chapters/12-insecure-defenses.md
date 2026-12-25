---
title: "Insecure ways to implement defenses"
chapter: "12"
part: "Part III. Defense"
---
# 12. Insecure ways to implement defenses

Some defenses rest on a sound idea but are implemented in a way that does not hold up. This chapter collects such patterns, together with the design mistakes that make an agent system hard to defend in the first place. Wrong beliefs about defense are covered in chapter 2.

## Outline

- Permission checks in a wrapper or the prompt rather than in the tool itself on the backend — like frontend validation, which is bypassable ([OWASP Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html)); OWASP calls for authorization in downstream systems instead of relying on the LLM ([LLM06:2025 Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/), complete mediation).
- A blocklist of words and regexes against injections instead of an allowlist of actions.
- Secrets in environment variables or .env files the agent can access.
- Fail open: if the check crashed or the judge didn't respond, the action runs anyway.
- Checking each step without history — bypass "one step at a time".
- An untrusted label on the whole system rather than on a field; or a label that gets lost when data is passed along.
- Logs and constraints the agent can read or modify itself.
- A confirmation that shows the model's text rather than data from the server.
- Broad general-purpose tools ("run code", "send an email to anyone").

### Anti-patterns in the design of agent systems

An anti-pattern is a decision in the design; a risk is what it leads to. Confused deputy, for example, is not an anti-pattern but a consequence: it appears when an agent acts with its own broad rights instead of the rights of the person asking. The risks are described in chapters 3 and 4a. This list helps to recognize, in a design or in code, the decisions that produce them.

The entries stay at the level of architecture: which principle is violated and which one to follow. Concrete techniques are in the chapters they refer to.

Names describe the decision. Where an established term exists for the decision or the risk, it is given; the other names are this book's own. The list is derived from the risks in this book, not from a survey of how often each mistake occurs.

1. **God agent.** The agent acts on a user's request but has broader rights than that user, in the extreme case rights to everything. It is tempting because full access works for everybody.
   - Leads to: confused deputy (ASI03), because any user, and any injection, obtains through the agent what the user may not do; excessive permissions ([OWASP LLM06:2025](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)).
   - Instead, the principle: the agent has the rights of the user it acts for, and of those only what the task needs. The user's rights are the ceiling, not the target. An agent that inherits all rights of an administrator is still a god agent, and an injection would use them.
   - Without a user, for example in a scheduled job, the task alone sets the limit: the agent gets its own identity with exactly the rights this job requires.
   - How to implement it: ASI03 (ch. 3).
2. **Swiss Army agent.** One agent has every tool, reads every source and decides freely what to use, because one agent is simpler to build than five.
   - Leads to: a complete lethal trifecta and operational harm (ch. 3), because reading strangers' text, private data and acting meet in one place; excessive functionality ([OWASP LLM06:2025](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)).
   - Instead, the principle: separation by task. An agent has only the tools its task needs, and at each step only the tools of that step (ch. 7 and 12a).
3. **Universal tool.** A single tool that carries out whatever it is told: any SQL statement, any shell command, any HTTP request, an email with any text to anyone. It looks harmless in the inventory, because the agent has only one tool.
   - Leads to: tool misuse (ASI02) and, with a shell, code execution (ASI05). A list of allowed tools no longer limits anything, and code cannot tell a legitimate argument from a harmful one.
   - Instead, the principle: the tool defines the operation, the agent supplies only the values. "Cancel order number N" instead of "execute this statement".
4. **Rules only in the prompt.** "Never refund more than 100" stands in the system prompt and nowhere else, because it is one line and works in the demo.
   - Leads to: goal hijack (ASI01) with direct effect, since nothing behind the model stops it; a persistent user gets there too.
   - Instead: the limit in the tool's code; the prompt only repeats it (ch. 11a).
5. **Trusted because internal.** Text from the company's own database, ticket system or logs is treated as safe.
   - Leads to: stored injection, because a stranger wrote it through a form, a review or a fake error report (agentjacking, ch. 13).
   - Instead: trust depends on who could write the field, not on where it is stored (ch. 7).
6. **Free text between agents.** Agents pass prose to each other, because models understand it so well.
   - Leads to: an injection that travels along the chain, where each agent takes it for a colleague's request (ASI07, ASI08).
   - Instead: a fixed schema checked by code (ch. 12a).
7. **Memory shared by everyone.** All agents or users write to one long-term memory, because it makes the system "learn".
   - Leads to: memory poisoning (ASI06); one planted entry affects everybody, possibly weeks later (dormant injection, ch. 3).
   - Instead: memory per user and per agent, origin recorded, an expiry date.
8. **Human rubber stamp.** A person confirms every step, and the designer counts this as the main defense.
   - Leads to: approval fatigue. The mistake lies in the design, not in the people: habitual clicking is predictable, and Claude Code users approve 93% of permission prompts according to the [OWASP AI Agent Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html). It gets worse when the prompt shows the agent's own summary, so that people approve something other than what runs.
   - Instead: code decides routine cases by rules; a person is asked only about irreversible or large actions and sees the concrete effect, "delete 40 messages from the bank?" instead of "allow this action?" (ch. 2 and 7).
9. **Prototype in production.** Broad rights and a real database are connected "for now" and stay.
   - Leads to: irreversible damage from a simple mistake. The Replit agent deleted a production database during a coding session ([Fortune](https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/)).
   - Instead: separate environments and credentials from the first day; production access is requested anew and starts at zero.
10. **Secrets in tool output and logs.** Tools print debug output with tokens in it, and the framework feeds that output into the model's context.
    - Leads to: leaked credentials. In a study of 17,022 published agent skills, 520 leaked credentials, and debug logging made up 73.5% of the issues found ([Chen et al.](https://arxiv.org/abs/2604.03070)).
    - Instead: tools return only defined fields; secrets stay outside the agent's process; output is scanned for credentials.
11. **Unpinned third-party components.** MCP servers and skills are taken from a public catalog in whatever version is current.
    - Leads to: rug pull (ASI04), a later update that changes what they do.
    - Instead: an approved copy with version and hash; an update is a new approval.
12. **Agent as its own controller.** The agent can edit its own configuration, instructions, tests or alerts, because it is supposed to be autonomous.
    - Leads to: disabled oversight, by injection or by the agent's own misreading (cases in ch. 8).
    - Instead: the control plane is out of its reach.
13. **Failing open** ([CWE-636](https://cwe.mitre.org/data/definitions/636.html)). If the check times out or crashes, the action runs, so that users are not blocked.
    - Leads to: a bypass; an attacker only has to break the check.
    - Instead: fail closed, with an alert and a manual path for urgent cases.
14. **Agent without limits.** Nothing bounds the number of steps, retries, calls or the cost of a run, because the agent "will finish when it is done".
    - Leads to: denial of wallet, a loop or an attacker that burns the budget, and to damage at machine speed in every other category.
    - Instead: hard limits on tokens, cost, retries and tool chains, as the [OWASP AI Agent Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html) recommends, enforced outside the agent; reaching one stops the run and alerts a person.

How the first three differ: the god agent is about rights, the Swiss Army agent about the set of tools, the universal tool about the design of one tool. They often occur together, but repairing one does not repair the others. An agent with the user's rights and a single tool still harms that user if the tool executes any SQL; and narrow tools do not help if each of them runs with administrator rights. A coding agent needs a universal tool, the shell, by its nature; there the limits come from the sandbox instead (ch. 13).

How to use the list: go through it in the design review, and give it to the coding agent as review criteria (ch. 11). For each entry that applies, either fix it or record who accepted the risk and until when.
