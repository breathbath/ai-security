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
- Testing with injected documents before release is recommended by Anthropic ([Anthropic](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks)) and OpenAI ([OpenAI](https://developers.openai.com/api/docs/guides/safety-best-practices)). Where personal data is processed, regular testing of the security measures is a legal duty ([Art. 32(1)(d) GDPR](https://gdpr-info.eu/art-32-gdpr/)).
- Count attempts, not only attacks: run each attack several times and record in how many scenarios none succeeded. Google DeepMind measures in this way ([Google DeepMind, sec. 6.1.2](https://deepmind-media.storage.googleapis.com/gemini/gemini_4_safety_report.pdf)), and OpenAI's figures show the difference: 82.41% of single attacks resisted, but all five attempts in only 59.03% of the cases ([OpenAI, sec. 3.3.1](https://deploymentsafety.openai.com/gpt-6-3-astra)).
- Repeat the test when the model changes. A successor is not automatically more robust (ch. 5).
- What a passed test does not show, and what to do about it: ch. 4f. Test the substitute models as well: ch. 4h.

### Self-auditing an agent's security

- Not a formal procedure but a look at your system from the outside.
- A classic audit: documents, interviews, configuration review, code review, scanners, pentest. For agents, the pentest equivalent is red teaming.
- Start with a map: what tools the agent has, what data it reads and from where, what permissions it has.
- A questionnaire for LLM applications, production agents and coding agents that goes through the risks of the book, with evidence for each answer: ch. 21.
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

### An agent as penetration tester

- The abilities that make an agent a dangerous intruder (ch. 16a) also make it a useful tester of one's own systems: it tries many ways, adapts to what it finds and does not tire. Whoever has his system attacked by such an agent first sees what an attacker with the same tools would see.
- How good it is: in a study on a real university network with about 8,000 machines, a system of agents took second place in a comparison with ten professionals and found nine valid vulnerabilities; 82% of its reports were valid. Other agents did worse than most people. Agents reported more false findings than people and had trouble with graphical interfaces ([Lin et al.](https://arxiv.org/abs/2512.09882)).
- What it misses: in the same study, about 80% of the people found a critical flaw in a web interface that the agents overlooked, and people found the more complex chains of attack ([HackerOne](https://www.hackerone.com/blog/agentic-ai-vs-human-pentesters-benchmarking); the company sells such tests). So the agent takes over breadth and frequent repetition, the person takes over business logic and the evaluation of the findings.
- The gain for a small team: a test by people takes place perhaps once a year, a test by an agent can follow every larger change.
- The test itself is a risk. The agent that broke into Hugging Face came from a security test that had left its test environment ([Hugging Face](https://huggingface.co/blog/agent-intrusion-technical-timeline)). Hence the rules before the start:
  - Test only systems of one's own, or with the written permission of the owner. This includes the provider of the cloud and of the model, whose terms may restrict such tests.
  - A copy of the system with invented data, not the live system.
  - The targets are enforced by the network and not by the instruction: the agent technically reaches only the permitted machines, and has no access to the internet beyond that.
  - No destructive actions, limits on time, requests and cost, and a person who can stop it at once.
  - Complete records that the agent cannot change.
- Its findings are confidential, because they are a guide for attackers. Its own computer and its records are protected like secrets.
- A test finds what the agent has tried. No finding is not proof of security.

### Fuzzing

- Fuzzing, or fuzz testing, is an established technique from software testing: a program is automatically fed a great number of unexpected or malformed inputs to find out where it misbehaves ([OWASP](https://community.owasp.org/Fuzzing)). It is one method within a penetration test, not a test of its own kind.
- For language models the idea is the same, but the inputs are sentences. A fuzzer takes known attacks, changes their wording again and again, and a second model judges whether an attack succeeded. GPTFuzzer, a research tool from 2023, reached success rates of over 90% against the models of that time, even with weak starting examples ([Yu et al.](https://arxiv.org/abs/2309.10253)).
- Why it suits agents: the same attack can be worded in countless ways, and a test with ten fixed sentences covers ten of them. Fuzzing shows whether the defense stops the attack or only its best-known wording.
- Where to apply it: not only to the chat, but to every input that the agent reads, such as reviews, documents and answers of tools. The arguments of the tools are fuzzed in the traditional way, with wrong types, extreme values and overlong texts, because a model can produce any of these.
- What it does not cover: it finds variations of known attacks, but no new kinds and hardly any errors in business logic. The judging model makes mistakes too, so success is better recognized by a canary or an executed action than by the wording of the answer. People and the search for dangerous combinations (below) are still needed.
- Use harmless markers instead of harmful content, and read the provider's rules first (see above): thousands of attacks in a short time look like abuse.

### Finding the lethal trifecta automatically

A tool is rarely dangerous alone; the combination is. Combinations can be found by code before the agent runs, and then attacked on purpose.

**Step 1, label every tool.** Three yes/no labels, stored next to the tool's definition:

- reads text that a stranger could have written (reviews, emails, web pages, logs);
- sees private data;
- sends something out or changes something. Opening a link or loading an image counts as sending, because the address can carry data. The questions for a finer classification are in ch. 3 (ASI02).

Meta's "Agents Rule of Two" uses the same three properties and allows an agent at most two of them within one session; if all three are needed, the agent must not run on its own but needs supervision, for example human approval ([Meta](https://ai.meta.com/blog/practical-ai-agent-security/)). It counts changing state as well as communicating outside, because a refund or a deletion does harm without any leak.

**Step 2, let code search for the combination.**

- If a graph controls the agent (ch. 7), code walks through all paths and adds up the labels along each one. The three labels do not have to meet in a single step: text read in step one is still in the context in step five. So the whole path counts, not the single node.
- A tool behind which another agent works is not a single node. It is entered as an agent, with all labels of its own tools (ch. 12, "undercover agent").
- If the agent chooses freely among its tools, any order is possible, so the labels of all its tools are added together.
- Long-term memory and messages to other agents carry labels onward, across sessions and across agents.
- A path that combines only the first and the third label, where the third means changing something, needs its own rule: a stranger's text can trigger a deletion or a refund without any private data (ch. 3). Such a path passes only if code limits the action or a human confirms it.
- A path with all three labels fails the build like a failing test. It passes only with a recorded exception: a check in code, a human confirmation or a split into two agents.

The idea is known as toxic flow analysis: a graph of possible tool sequences, with trust, sensitivity and possible ways out marked on each tool ([Invariant Labs](https://invariantlabs.ai/blog/toxic-flow-analysis)). Ready-made scanners cover only part of it. Snyk Agent Scan, for instance, reports the components one by one in its documented checks and does not flag internet access separately, because most agents have it anyway ([Snyk](https://github.com/snyk/agent-scan/blob/main/docs/issue-codes.md)). A check for one's own agent with a known graph can be stricter and is small enough to write oneself.

**Step 3, attack the paths that were found.** Penetration tests aim at exactly these paths: plant an instruction with a canary in the first tool's data and see whether it comes out through the last one. Test chains, not only the new tool: the injection usually enters through an old input and leaves through the new output. The static check shows where an attack is possible, the test shows whether the defense holds.

**Step 4, repeat it when the system changes.** The result holds only for the system that was analyzed (ch. 2). An audit provides the starting point; after that, changes trigger the check:

- a tool is added or its description, arguments or permissions change;
- an input changes: a new data source, a new field, or an existing source that strangers can now write to;
- access to private data changes, for the agent itself or for anything it can reach;
- an agent joins or leaves, or gets a new connection. The check then covers the whole graph, not only the new agent: it may supply exactly the missing link for agents that were safe before;
- long-term memory is introduced or shared (dormant injection, ch. 3);
- any part of the prompt changes, including skills and tool descriptions. The attack tests then run against every variant of the assembled prompt (ch. 11a).

How to make this happen without relying on memory or discipline:

- Keep the inventory of agents, tools, labels and connections as code. Every change goes through review, and the search for the combination runs in CI on each one.
- Some changes bypass the repository: an external MCP server changes its tool descriptions, an administrator widens a role, someone gives strangers write access to a table. So compare the live system with the approved inventory on a schedule and alert on any difference (drift, ch. 8 and 16). A tool or connection that is not in the inventory is blocked.
- Assign an owner to the inventory of the whole system. If each team checks only its own agent, nobody sees the trifecta that forms between them.

Continuous checking does not replace the audit: the automated check finds known combinations, while a person can notice a wrong label or a path nobody modeled.

**Limits**

- The analysis is only as good as the labels. A missing "stranger could have written this" hides the path. Label by field where possible, treat unlabeled tools as having all three labels, and let changes to labels go through owner review.
- Do not let the model or a third-party tool's description assign the labels; both can be wrong or manipulated.
- No trifecta does not mean safe: skewed answers, excessive permissions and ordinary bugs remain. Meta likewise calls its rule a supplement to least privilege and not a finish line ([Meta](https://ai.meta.com/blog/practical-ai-agent-security/)).

### In practice

#### Architecture: how to plan it

- A system is testable if its controls are in code and can be called without the model.
- Tools, labels and connections are kept as data that a script can check.

#### Tools: what enforces and checks it

- [promptfoo](https://www.promptfoo.dev/docs/red-team/) and [garak](https://garak.ai/) for attacks on the running agent.
- The ordinary test framework of the project for controls in code; the trifecta check in CI.

#### Agent: what to tell the coding agent

Rules to add to the instructions when the task concerns tests (how to use them: ch. 11b):

```
- For every new tool, data source or permission, add an attack test together with the feature.
- Do not delete, skip or weaken a security test. If it fails, report it.
- Use synthetic secrets and harmless markers only.
- Test a control in code with exact expectations. Test the behavior of the model several times and report the rate, not one success.
- Do not call a feature secure because the tests pass. Say what was not tested.
```

#### Control: what the person reviews

Questions for the control point (who checks what: ch. 11b):

- Does the attack test fail when you remove the protection? Try it.
- Has an existing test been changed? Compare the old expectation with the new one.
- Which attack from the list of harms has no test?
