---
title: "Agent containment mechanisms"
chapter: "8"
part: "Part III. Defense"
status: "In progress: list exists, detailed analysis not started"
---
# 8. Agent containment mechanisms

A universal set for any potentially unsafe agent, not only one that has "gone rogue":

1. Least privilege and short-lived tokens.
2. Per-step tool allowlists — the graph decides the set.
3. Quotas and rate limits: calls, money, actions.
4. Circuit breakers — automatic stop on anomalies.
5. Monitoring and logs out of the agent's reach.
6. External kill switch: revokes tokens, kills the process; triggered by a human or by monitoring code.
7. Human confirmation of destructive actions.
8. Immutable constraints — the agent cannot edit its own configuration.

The main risk is letting an agent make decisions and take destructive actions with no human in the loop. A detailed analysis of each mechanism is to come.

Monitoring and incident response — chapter 16.
