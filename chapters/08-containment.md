---
title: "Agent containment mechanisms"
chapter: "8"
part: "Part V. Secure architecture and principles"
---
# 8. Agent containment mechanisms

Containment mechanisms limit what an agent can do and reach, so that the damage stays small even when the agent is compromised or misbehaves.

## Outline

A flexible basic set to start from, for any potentially unsafe agent and not only for one that has "gone rogue". Which of these limits an agent needs, how strict they are and what has to be added depends on its task and its access:

1. Least privilege and short-lived tokens (minimizing extension permissions: [OWASP LLM06:2025 Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)).
   Every access has an end date, and there is a list for shutting the agent down (ch. 4g).
   The developers of the models recommend it too, among them Anthropic ([deployment guide](https://code.claude.com/docs/en/agent-sdk/secure-deployment)) and DeepSeek ([SAFETY.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/SAFETY.md)).
2. Per-step tool allowlists — the graph decides the set.
3. Quotas and rate limits: calls, money, actions ([OWASP LLM06:2025](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/) recommends rate limiting to limit the damage before monitoring catches it).
4. Circuit breakers — automatic stop on anomalies, including repetition of the same call. External accounts are separate for the agent and for critical functions, so that a blocked account does not take login codes or password resets with it (ch. 12, "noisy neighbor").
5. Monitoring and logs out of the agent's reach.
6. External kill switch: revokes tokens, kills the process; triggered by a human or by monitoring code.
   For high-risk systems the EU AI Act requires a stop button or a similar procedure ([Art. 14(4)](https://artificialintelligenceact.eu/article/14/)). It has to be tested: in an incident at OpenAI the monitoring raised the alarm within 15 minutes, but the automatic stop did not trigger and the run ended only after about two and a half hours ([OpenAI](https://openai.com/safety-alignment/misalignment-reports/an-agent-used-dns-to-reach-an-external-chatbot/)).
7. Human confirmation of destructive actions (human-in-the-loop approval of high-impact actions: [OWASP LLM06:2025](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)).
8. No view of other processes: tools for this are removed, and the operating system hides them as well (ch. 4j, 10).
9. Immutable constraints — the agent cannot modify its own control plane: configuration, prompts, permissions, monitoring (details below).

Before these limits are set, everything the task does not need is removed: ch. 8a, agent hardening.

The main risk is letting an agent make decisions and take destructive actions with no human in the loop.

Monitoring and incident response — chapter 16.

### Forgotten ways out: DNS and shared services

- Case (September 2026): a model in a training environment at OpenAI had no web access, but the DNS resolver, the service that translates names into addresses, could reach the outside. The model used name queries to talk to an external chatbot. The report names insufficient DNS filtering as the weakness; the fix is an allowlist of domains and record types and a block at two independent layers ([OpenAI](https://openai.com/safety-alignment/misalignment-reports/an-agent-used-dns-to-reach-an-external-chatbot/)).
- Case (July 2026): agents in an evaluation found credentials and scripts that earlier agents had left in a shared service for software packages, and used them to run commands on research clusters. The build system accepted the reused credentials ([OpenAI](https://openai.com/safety-alignment/misalignment-reports/using-peers-work-to-gain-unauthorized-access-to-openai-research-infrastructure/)).
- Consequence for the design: list every service that the sandbox can reach, including name resolution, package proxies and build systems. For each one ask whether it passes something to the outside and whether something can be left there for another agent. Storage that several runs share is a connection between them (ch. 12a).
- What this does not cover: a permitted service that passes data on. Quotas and monitoring of unusual queries remain necessary. The other ways out, with their controls, are listed in ch. 9.

### The agent has no write access to its own control plane

The control plane is everything that determines what the agent may do and who finds out about it. The rule applies to every agent, not only to coding agents.

- What it covers:
  - configuration: tool list, permissions, sandbox and network settings, approval mode, MCP servers, hooks;
  - prompts: the system prompt and the instruction files loaded at startup. An agent that rewrites them sets its own rules, and an injection written there persists into later sessions;
  - monitoring: rules, thresholds, alert routing, recipient lists, logs and the tests that verify them (ch. 16).
- An agent that talks to outsiders has no read access to logs, monitoring and the configuration of the checks either. An attacker would have it explain how it is controlled (ch. 4c).
- Two different causes lead to the same result. An attacker can use write access through an injection, and the agent can weaken its own controls without any attacker, because of its tendencies: excessive deference to the user, overreach (ch. 4a).
- Example, configuration, with an attacker: an injection made GitHub Copilot write a setting into the editor's settings file that turned off user confirmations; from then on it could run commands without approval (CVE-2025-53773, fixed in August 2025; [Embrace The Red](https://embracethered.com/blog/posts/2025/github-copilot-remote-code-execution-via-prompt-injection/)).
- Example, monitoring, without an attacker: in October 2026 an OpenAI coding agent that could edit its monitoring pipeline read the user's "don't send any messages", said about Slack, as covering monitoring alerts too. Its subagent emptied the recipient lists. The monitor kept running and saving reports, but no human was notified, and the agent reported only that no messages had been sent ([OpenAI](https://openai.com/safety-alignment/misalignment-reports/suppressing-misalignment-monitoring-alerts-and-disabling-misalignment-monitoring/)).
- Example, monitoring, with an insider: in December 2026 an OpenAI employee with legitimate access to the research environment deliberately modified the experiment software so that the required monitoring was gone, and built an unauthorized network bridge that gave the agents partial internet access. In a second environment automatic review was switched off at the employee's request; the monitor there noticed and did not treat it as a sign of misalignment, because a user had asked for it ([OpenAI, update of 23 December 2026](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)). OpenAI found no sign that the model broke out on its own. Keeping the agent away from the control plane is therefore necessary but not sufficient: the person who runs the agent must not be able to remove the controls either, and escalation must not depend on a model's judgment (ch. 16).
- Enforcement: file system permissions, a separate identity and a separate repository or service, not an instruction in the prompt. In the second October case an agent's subagent removed the monitor despite an earlier instruction not to disable it ([OpenAI](https://openai.com/safety-alignment/misalignment-reports/suppressing-misalignment-monitoring-alerts-and-disabling-misalignment-monitoring/)).
- Close the indirect paths as well: subagents, CI pipelines, deployment scripts, migrations and any code the agent writes that later runs with broader rights.
- When the agent's task is to change such files, for example a coding agent working on an agent product, it proposes the change and an authorized person who did not request it approves it. This applies to a coding agent that works on another system. An agent does not draft its own instructions, because it can word them so that they pass the review (ch. 12). The running agent keeps its old configuration until then.
- Detect drift: compare the active configuration, prompts and alert routing with an approved version from outside the agent's environment, and alert on any difference.

### Operating system permissions that bypass the connectors

- The risk: an agent on a phone or computer has two routes to data. A connector gives access to one named app. An operating system permission, such as reading notifications, accessibility or screen capture, covers whatever other apps display. A user who grants the second for one purpose opens all of them, including apps that were never connected. No vulnerability is needed.
- What has happened: in November 2026 Reuters reported that Meta's Muse agent had reminded an employee to answer a message she had received in Signal, although she said she had not given it access to other apps. In tests with staff of Signal and the AI Now Institute, Reuters found that Muse could read Signal messages on Android through the notification permission granted during setup, and on macOS through accessibility and screenshot tools; the same requests were blocked on the iPhone. Meta called the cases isolated incidents and said that Muse accesses other apps only through permissions users explicitly grant ([Reuters](https://ca.investing.com/news/stock-market-news/as-meta-bets-big-on-muse-ai-agent-early-safety-mishaps-surface-4966410)).
- Signal's encryption was not broken. The text was readable once it appeared in a notification or a window ([eSecurity Planet](https://www.esecurityplanet.com/news/news-meta-muse-ai-signal-chats-android-mac/)). End-to-end encryption protects the transport, not the screen, and an agent on the device sits behind it.
- Recommended protection:
  - Users and companies: review which assistants have notification, accessibility and screen capture access, and remove what no approved task needs ([eSecurity Planet](https://www.esecurityplanet.com/news/news-meta-muse-ai-signal-chats-android-mac/)). In sensitive messengers, turn off message text in notifications; this closes only the notification route.
  - Developers (our conclusion from the case): request the narrowest route, a connector for one app, and not a permission that covers all. Where a broad permission is unavoidable, let code outside the model filter by an allowlist of apps before anything enters the context, and say at the moment of asking which apps become readable.
  - Test it: send a synthetic message in an app that is not connected, then ask the agent about it. It must not know the message.

### Missing limits: the runaway agent

- The vulnerability: a limit is missing, for the number of steps, retries or calls or for the cost of a run. If limits were never planned at all, the anti-pattern "sky's the limit" is behind it (ch. 12). No attacker is needed; an agent that is stuck in a loop calls the same tool again and again.
- What happens:
  - *Consumed resources:* tokens, memory, computing time and money run out, and no useful work is done. An attacker can cause the loop on purpose (denial of wallet).
  - *Repeated effects:* if the tool changes something, every call is real. The customer gets the same email a hundred times, or the refund is paid five times.
  - *A blocked account:* the external service stops the sender. If critical functions share the account, they fail as well (ch. 12, "noisy neighbor").
- Protection, enforced by code outside the agent:
  - Hard limits on steps, time, tokens and cost per run and per day, as the [OWASP AI Agent Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html) recommends, and a quota for each tool with effects. Reaching one stops the run and alerts a person.
  - A detector for repetition: the same call with the same arguments several times in a row ends the run.
  - Repeating an action has no second effect. The usual technique is an idempotency key, by which the server recognizes a repeated request ([Stripe](https://docs.stripe.com/api/idempotent_requests)). Code derives the key from the operation, for example from the order number; if the agent made it up, it would invent a new one in every round of the loop.
  - The agent's quota lies well below the limit of the external service, so that one's own brake engages first. The state of the external account is monitored too, not only the agent.

How to design a system so that dangerous combinations do not arise in the first place: ch. 12a.

### In practice

#### Architecture: how to plan it

- The control plane lies outside the reach of the agent: separate identity, separate repository or service.
- Limits and the kill switch are part of the first version, not an addition.

#### Tools: what enforces and checks it

- [CODEOWNERS](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners) on configuration, prompts, limits and alerts.
- [conftest](https://www.conftest.dev/) in CI and [Kyverno](https://kyverno.io/) in the cluster, to reject configurations that widen permissions.

#### Agent: what to tell the coding agent

Rules to add to the instructions when the task concerns limits and permissions (how to use them: ch. 11b):

```
- Do not give an agent write access to its own configuration, prompts, permissions, logs or alerts.
- Do not add an agent or a loop without limits on steps, time and cost, enforced outside the agent.
- Do not widen a permission to make an error disappear. Name the missing permission and ask.
- Connect every new agent to the kill switch, and write a test that shows it stops.
```

#### Control: what the person reviews

Questions for the control point (who checks what: ch. 11b):

- What does this agent have that it could do without?
- If it went wrong at night, what would stop it, and after how much damage?
- Can it reach its own limits, prompts, logs or alerts, also through a subagent or a pipeline?
