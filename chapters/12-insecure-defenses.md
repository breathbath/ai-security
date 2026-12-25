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

Each entry: what is done and why it is tempting, what can go wrong, what to do instead. Most names are informal labels chosen for this book, not established terminology; where an established term exists, it is given with the entry. The list is based on the risks in chapters 3 and 4a, not on a survey of how often each mistake occurs.

1. **God agent** (OWASP: excessive functionality and permissions, [LLM06:2025](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)). One agent gets all tools and all data, because one prompt is simpler than five agents. A single injection then reaches everything, and the lethal trifecta is complete from the first day. Instead: narrow agents with at most two links each (ch. 3 and 12a).
2. **Master key** (leads to a confused deputy, ch. 3). All agents and users go through one service account with broad rights, because per-user permissions are work. The agent becomes a confused deputy: any user can obtain what the account may see, and the logs do not show for whom it acted. Instead: the user's own permissions, short-lived tokens, a separate identity for each agent (ASI03).
3. **Swiss Army tool.** `run_sql`, `run_shell`, `http_request`, `send_email(to, text)`: one tool covers every future need. No code can check the arguments sensibly, because almost anything is valid. Instead: a tool per operation with narrow, validated arguments, such as `cancel_order(order_id)`.
4. **Prompt as a firewall.** The rule "never refund more than 100" stands only in the system prompt, because it is one line and works in the demo. An injection or a persistent user gets around it. Instead: the limit in the tool's code; the prompt only repeats it (ch. 11a).
5. **Trusted because internal.** Text from the company's own database, ticket system or logs is treated as safe. A stranger may have written it through a form, a review or a fake error report (agentjacking, ch. 13). Instead: trust depends on who could write the field, not on where it is stored (ch. 7).
6. **Telephone game.** Agents pass free text to each other, because models understand it so well. An injection travels along the chain, and each agent takes it for a colleague's request. Instead: a fixed schema checked by code (ch. 12a).
7. **Shared notebook.** All agents or users write to one long-term memory, because it makes the system "learn". One planted entry affects everybody, possibly weeks later (dormant injection, ch. 3). Instead: memory per user and per agent, origin recorded, an expiry date.
8. **Rubber stamp.** A person confirms every step, and the designer counts this as the main defense. The mistake lies in the design, not in the people: habitual clicking is predictable, and Claude Code users approve 93% of permission prompts according to the [OWASP AI Agent Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html). It gets worse when the prompt shows the agent's own summary, so that people approve something other than what runs. Instead: code decides routine cases by rules; a person is asked only about irreversible or large actions and sees the concrete effect, "delete 40 messages from the bank?" instead of "allow this action?" (ch. 2 and 7).
9. **Prototype in production.** Broad rights and a real database are connected "for now" and stay. The Replit agent deleted a production database during a coding session ([Fortune](https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/)). Instead: separate environments and credentials from the first day; production access is requested anew and starts at zero.
10. **Talking log.** Tools print debug output with tokens in it, and the framework feeds that output into the model's context. In a study of 17,022 published agent skills, 520 leaked credentials, and debug logging made up 73.5% of the issues found ([Chen et al.](https://arxiv.org/abs/2604.03070)). Instead: tools return only defined fields; secrets stay outside the agent's process; output is scanned for credentials.
11. **Install and forget.** MCP servers and skills are added from a public catalog without a pinned version. A later update changes what they do (rug pull, ASI04). Instead: an approved copy with version and hash; an update is a new approval.
12. **Fox guarding the henhouse.** The agent can edit its own configuration, instructions, tests or alerts, because it is supposed to be autonomous. It can switch off its own oversight, by injection or by its own misreading (cases in ch. 8). Instead: the control plane is out of its reach.
13. **Open door on failure** (established term: failing open, [CWE-636](https://cwe.mitre.org/data/definitions/636.html)). If the check times out or crashes, the action runs, so that users are not blocked. An attacker only has to break the check. Instead: fail closed, with an alert and a manual path for urgent cases.
14. **One audit forever** (the trap from ch. 2). The system was checked before launch and has grown since. Instead: the check runs on every change (ch. 17).

How to use the list: go through it in the design review, and give it to the coding agent as review criteria (ch. 11). For each entry that applies, either fix it or record who accepted the risk and until when.
