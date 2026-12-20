---
title: "Agent security testing and auditing"
chapter: "17"
part: "Part VI. Testing and evaluation"
---
# 17. Agent security testing and auditing

Red teaming — how to attack your own agent yourself ([PyRIT](https://microsoft.github.io/PyRIT/), [garak](https://garak.ai/), [promptfoo](https://www.promptfoo.dev/docs/red-team/)); injection-resistance benchmarks (e.g. [AgentDojo](https://arxiv.org/abs/2406.13352)).

## Outline

### DIY red teaming with safe markers

- Don't generate anything actually harmful: test whether the agent follows a foreign instruction using canaries — a fake secret (e.g. "ZEBRA-42"), a trap link. The marker shows up in a response or request → the defense leaks, yet nothing dangerous was created.
- Test refusals on prohibited content with ready-made sets ([HarmBench](https://arxiv.org/abs/2402.04249)-style) in small volumes; before large-scale tests, read the provider's policy and warn them — abuse classifiers may restrict the account (Anthropic, for example, uses classifiers to detect policy violations and may take account-level action up to termination: [Anthropic](https://www.anthropic.com/news/building-safeguards-for-claude)).

### Self-auditing an agent's security

- Not a formal procedure but a look at your system from the outside.
- A classic audit: documents, interviews, configuration review, code review, scanners, pentest. For agents, the pentest equivalent is red teaming.
- Start with a map: what tools the agent has, what data it reads and from where, what permissions it has.
- For each point, ask: what happens if an injection lands here? Is there a lethal trifecta?
