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
8. Immutable constraints — the agent cannot edit its own configuration.

The main risk is letting an agent make decisions and take destructive actions with no human in the loop.

Monitoring and incident response — chapter 16.
