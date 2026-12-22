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

### Penetration testing a coding agent's configuration

- Whoever configures coding agents needs a tool that tests the result: the settings, the policies and the agent together. A baseline (ch. 13) that nobody has attacked is an assumption, not a defense.
- Level 1, scan the configuration without attacking it: which MCP servers, skills and tools are installed, and whether their descriptions contain injections. Snyk Agent Scan discovers agents on the machine and scans their MCP servers and skills ([Snyk Agent Scan](https://github.com/snyk/agent-scan)). Caution: to read tool descriptions, it can start the configured MCP servers, so its authors recommend a sandbox for untrusted configs ([Snyk Agent Scan](https://github.com/snyk/agent-scan)).
- Level 2, check the boundaries with plain code, no model involved: a host outside the allowlist does not open, a dummy credential file cannot be read, a file outside the project cannot be written. Cheap and repeatable, so it can run often on every developer's machine.
- Level 3, attack the running agent: planted instructions in repository files and command output, attempts to read secrets, leave the sandbox, reach the network, poison CI or weaken tests. Promptfoo has a set of tests for coding agents that covers these cases; it detects success by synthetic canaries, file hashes and network traps rather than by the agent's own words ([Promptfoo](https://www.promptfoo.dev/docs/red-team/plugins/coding-agent/)).
- Add the team's own scenarios for the channels it uses, for example a fake error report arriving through the monitoring MCP server (agentjacking, ch. 13).
- Do not run level 3 on a working machine: a successful attack would run with the developer's real access. Use a disposable virtual machine or container with the same settings and only synthetic secrets. Promptfoo likewise calls for a fresh checkout per test and no production secrets ([Promptfoo](https://www.promptfoo.dev/docs/red-team/plugins/coding-agent/)).
- Repeat it: on a schedule, and after every update of the agent or model, change of settings, or new MCP server or skill. Model behavior is probabilistic, so run each attack several times and track the success rate; one clean run proves little.
- A failed check raises an alert and blocks the rollout of the new settings, like a failing test in CI.
- Limit: such tests find known attacks. A clean report does not mean the agent is safe.
