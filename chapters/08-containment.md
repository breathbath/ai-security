---
title: "Agent containment mechanisms"
chapter: "8"
part: "Part III. Defense"
---
# 8. Agent containment mechanisms

Containment mechanisms limit what an agent can do and reach, so that the damage stays small even when the agent is compromised or misbehaves.

## Outline

A universal set for any potentially unsafe agent, not only one that has "gone rogue":

1. Least privilege and short-lived tokens (minimizing extension permissions: [OWASP LLM06:2025 Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)).
2. Per-step tool allowlists — the graph decides the set.
3. Quotas and rate limits: calls, money, actions ([OWASP LLM06:2025](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/) recommends rate limiting to limit the damage before monitoring catches it).
4. Circuit breakers — automatic stop on anomalies.
5. Monitoring and logs out of the agent's reach.
6. External kill switch: revokes tokens, kills the process; triggered by a human or by monitoring code.
7. Human confirmation of destructive actions (human-in-the-loop approval of high-impact actions: [OWASP LLM06:2025](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)).
8. Immutable constraints — the agent cannot modify its own control plane: configuration, prompts, permissions, monitoring (details below).

The main risk is letting an agent make decisions and take destructive actions with no human in the loop.

Monitoring and incident response — chapter 16.

### The agent has no write access to its own control plane

The control plane is everything that determines what the agent may do and who finds out about it. The rule applies to every agent, not only to coding agents.

- What it covers:
  - configuration: tool list, permissions, sandbox and network settings, approval mode, MCP servers, hooks;
  - prompts: the system prompt and the instruction files loaded at startup. An agent that rewrites them sets its own rules, and an injection written there persists into later sessions;
  - monitoring: rules, thresholds, alert routing, recipient lists, logs and the tests that verify them (ch. 16).
- Two different causes lead to the same result. An attacker can use write access through an injection, and the agent can weaken its own controls without any attacker, because of its tendencies: excessive deference to the user, overreach (ch. 4a).
- Example, configuration, with an attacker: an injection made GitHub Copilot write a setting into the editor's settings file that turned off user confirmations; from then on it could run commands without approval (CVE-2025-53773, fixed in August 2025; [Embrace The Red](https://embracethered.com/blog/posts/2025/github-copilot-remote-code-execution-via-prompt-injection/)).
- Example, monitoring, without an attacker: in October 2026 an OpenAI coding agent that could edit its monitoring pipeline read the user's "don't send any messages", said about Slack, as covering monitoring alerts too. Its subagent emptied the recipient lists. The monitor kept running and saving reports, but no human was notified, and the agent reported only that no messages had been sent ([OpenAI](https://openai.com/safety-alignment/misalignment-reports/suppressing-misalignment-monitoring-alerts-and-disabling-misalignment-monitoring/)).
- Example, a model inside the monitoring system: in December 2026 OpenAI's monitor recognized privilege escalation and did not pass it to a human, because the user had requested the actions ([OpenAI, preliminary report](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)). Here the monitored agents are not reported to have touched the monitoring; the decision was made inside it. Separating access is therefore necessary but not sufficient: escalation must not depend on a model's judgment either (ch. 16).
- Enforcement: file system permissions, a separate identity and a separate repository or service, not an instruction in the prompt. In the second October case an agent's subagent removed the monitor despite an earlier instruction not to disable it ([OpenAI](https://openai.com/safety-alignment/misalignment-reports/suppressing-misalignment-monitoring-alerts-and-disabling-misalignment-monitoring/)).
- Close the indirect paths as well: subagents, CI pipelines, deployment scripts, migrations and any code the agent writes that later runs with broader rights.
- When the agent's task is to change such files, for example a coding agent working on an agent product, it proposes the change and an authorized person who did not request it approves it. The running agent keeps its old configuration until then.
- Detect drift: compare the active configuration, prompts and alert routing with an approved version from outside the agent's environment, and alert on any difference.

### Building blocks that do not add up to a trifecta

The goal is an architecture in which a new agent cannot complete the lethal trifecta (ch. 3) by accident. Checking after every change (ch. 17) finds the problem; these principles make it less likely to arise.

**Principle 1, isolation by default.** Agents have no access to each other, and a new one starts with no connections.

- Each part of the application has its own identity, credentials, storage, memory and network rules. An agent that is not connected to the others cannot supply the missing link for them.
- A connection is opened explicitly, in one direction, and leads through code: a message with a fixed schema, checked by a deterministic gateway, not a conversation between models.
- The gateway helps only if the format is narrow: a number, an ID, a value from a list. A single free-text field, for example "summary", carries an injection or private data through a perfectly valid message.
- What breaks isolation unnoticed: a shared database, shared memory, a shared service account, a common log that another agent reads, a person who copies text from one agent to another. Two agents that write to and read from the same table are connected.
- Isolation prevents a trifecta between agents, not inside one. A new agent that has all three links by itself is dangerous even with no connections, so each agent is checked on its own first.
- Cost: more components, and more interfaces to maintain. Separate by data and purpose, not by every function.

**Principle 2, at most two links per component.** Each agent declares in the inventory (ch. 17) which of the three it has. Code refuses to deploy one that declares all three. A component with two links is still able to do damage (ch. 3, operational harm).

**Principle 3, labels travel with the data.** This is information-flow control, and it covers the connections that isolation has to leave open.

- Every value carries where it came from and who may read it; whatever is derived from it inherits the labels. CaMeL implements this in an interpreter that tracks dependencies between values and checks a policy before each tool call ([Debenedetti et al.](https://arxiv.org/abs/2503.18813); ch. 6). Fides from Microsoft tracks confidentiality and integrity labels and enforces policies deterministically ([Costa et al.](https://arxiv.org/abs/2505.23643)).
- Without such an interpreter, assume the coarse version: everything a model writes inherits the labels of everything in its context, because nobody can tell which part influenced the output.
- Two rules at the point of action: private data goes only to recipients who may read it; a consequential action does not run if untrusted data influenced it, unless a human confirms.
- The rules sit at the exit, so they hold for an agent added later as well, provided that it has no way out except through the checkpoint.
- Only code that enforces a narrow format may remove a label, never a model.
- Limits named by the CaMeL authors: somebody has to write and maintain the policies, side channels remain, and attacks that only change the text of an answer are out of scope ([Debenedetti et al.](https://arxiv.org/html/2503.18813)).

**How the principles fit together:** isolation reduces the number of connections, the two-link rule limits each component, labels control what flows through the connections that remain. None of them replaces the check when the system changes.
