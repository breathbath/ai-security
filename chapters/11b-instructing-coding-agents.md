---
title: "Instructing a coding agent to write secure code"
chapter: "11b"
part: "Part V. Secure architecture and principles"
---
# 11b. Instructing a coding agent to write secure code

Coding agents make protection cheap to write, but they do not add it by themselves. This chapter covers which instructions to give them, where to put them and how to check that they work. How to protect the coding agent itself is the subject of chapter 13.

## Outline

### What instructions can and cannot replace

- An instruction is the last and weakest link of a chain: a person understands the risk, the design excludes it where possible, building blocks and checks in code enforce the rest, and only then does an instruction help the agent to use all this correctly.
- Without the first links it has little value. "Do not build open-ended tools" is of no use in a project in which every existing tool is open and nobody on the team knows why that matters.
- A test for a rule: if the agent ignored it, what would happen? If the answer is "harm", the protection is missing in the design or in a check, and the instruction only hides the gap.
- So the other chapters explain risks, principles and architecture; the instructions at their end are an aid for applying them, not a summary.

### Why instructions are needed

- Code that works is not automatically secure: in Veracode's tests of many models, about 44% of the tasks produced code with a known vulnerability ([Veracode, July 2026](https://www.veracode.com/blog/2026-genai-code-security-report-ai-risk); a vendor of security testing).
- The agent does what it is asked. If nobody mentions who may call a function, it has no reason to ask; it does not know the harm the team wants to prevent.
- Instructions raise the average quality. They do not guarantee anything (ch. 11a), so every important rule also needs a check outside the agent.

### What goes where

| Place | Content | Example |
| --- | --- | --- |
| Instruction file of the project | short permanent rules, stop conditions, the commands for tests and scanners | "All database access goes through `db/queries`" |
| Separate documents, linked from there | details for one area, read only when needed | rules for payments, the list of agents and their labels |
| The task itself | the harm to prevent and the abuse case | "A customer must not be able to cancel another customer's order" |
| Templates and libraries in the project | the secure solution, ready to use | a tool template with schema, permission check and limit |
| Sandbox, CI, protected branch | what must hold in any case | secret scanning, attack tests, owner review |

- The lower a row, the less it depends on the model's cooperation. A rule that can be enforced below should not exist only above.

### How to write the rules

- Short, specific and checkable; the OpenSSF guide recommends concise, actionable instructions and advises against "act as a security expert" prompts ([OpenSSF](https://best.openssf.org/Security-Focused-Guide-for-AI-Code-Assistant-Instructions)).
- Prohibitions and stop conditions rather than general wishes. In a study of rule files for coding agents, every rule that helped by itself was a prohibition and every rule that hurt was a positive directive ([Zhang et al.](https://arxiv.org/abs/2604.11088)). The study measured solved programming tasks, not security.
- Name the permitted way together with the prohibition: "no SQL built from strings; use the functions in `db/queries`". Otherwise the agent invents a detour.
- Point to the project's own building blocks. A rule that refers to existing code is easier to follow than a principle.
- Say what to do in case of doubt: stop and ask, and do not choose the more permissive option silently.

### A basic set of rules

Adapt it to the project; a rule that does not apply only takes attention away from the others.

```
## Security rules

Before writing code for a feature:
- State in one sentence how the feature could be abused.
- Write a test for that abuse. It must fail as long as the protection is missing.

Always:
- Check permissions on the server for every action, for the user who asks.
- Validate input against an allowlist: type, length, format, permitted values.
- Use parameterized queries and the project's own helper functions.
- When a check fails or crashes, refuse the action.

Never:
- write secrets into code, tests, logs or error messages
- build SQL, shell commands or HTML from strings
- switch off TLS verification, authentication, rate limits or logging
- change, skip or delete a test or a security check to make the build pass
- write your own cryptography or login

Stop and ask a person before you:
- add a dependency, or change its version
- change permissions, authentication, payments, routing or CI
- open a new way out of the system or store a new kind of personal data

At the end, report:
- which security checks you added and which test proves each of them
- what you did not check
```

For applications that contain agents, add the rules from the cookbook recipe "Security rules for the agent that builds agents".

### Control points: who checks the code

The agent that writes the code never decides whether it is good enough. Three control points follow, each with its own instruction:

| Control point | What it checks | Instruction |
| --- | --- | --- |
| Automatic checks in CI | known patterns: static analysis, dependencies, secrets, attack tests | configuration; the build fails |
| Reviewing agent in a new session, without the history of the author | the diff against the anti-patterns and the abuse cases | the design review rules below; it reports findings and approves nothing |
| Person | what the first two cannot judge: intention, acceptable harm, permissions, money, authentication, data flows | the questions under "Control" in each chapter |

- The author agent cannot merge, and it cannot change the CI configuration, the security tests or the instructions of the other two. Otherwise it controls itself (ch. 12, "self-leashed agent").
- The person does not read everything with the same attention. Code owners (CODEOWNERS) are assigned to the sensitive areas; elsewhere CI and the reviewing agent carry most of the work. A person who has to approve everything ends up approving without reading (ch. 12, "approval avalanche").
- Two instructions, two purposes. The agent gets rules, because it needs clear limits. The person gets questions, because judgment is the reason for asking a person at all; a checklist to tick off would lead back to approval without reading.

General instruction for the person:

1. Read the abuse case and the list of harms first, then the diff. Do not start with the agent's summary: it describes the intention, not the change.
2. Look at what was touched but not mentioned: permissions, tests, configuration, dependencies.
3. Answer the questions of the chapters that the change concerns.
4. Try one abuse yourself.
5. If you do not understand a part, do not approve it. Ask for a smaller change.
6. Record what you accepted and why.

### Rules for a single topic

- The rules for a topic stand in the chapter that explains it, in the section "In practice", which has the same four parts everywhere: architecture (how to plan it), tools (what enforces and checks it), agent (what to tell the coding agent) and control (what the person reviews). The order is deliberate: what the design excludes, nobody has to catch later. There the reader sees the reason next to the instruction, and can judge whether it fits the project.
- Do not copy all of them into one file. Permanently loaded are only the basic rules above; the rules of a chapter are added when the task touches its topic, as a linked document or in the task itself.
- A rule without understanding on the part of the person who gives it is of limited use, because somebody has to recognize whether the agent has followed it. Read the chapter first.

### The order of work with the agent

1. **Before the code:** ask for the abuse cases and the plan, without code. A person compares them with the list of harms (ch. 11).
2. **Tests first:** the agent writes the attack test and shows that it fails.
3. **Code:** small steps, each with a diff that a person can read.
4. **Self-review:** the agent looks for problems in its own answer and improves it, one or more rounds; the OpenSSF guide describes this as very effective ([OpenSSF](https://best.openssf.org/Security-Focused-Guide-for-AI-Code-Assistant-Instructions)).
5. **Independent review:** a new session without the history of the first one, with a neutral question (ch. 11a), plus static analysis, which does not depend on a model.
6. **Decision:** CI and a person, not the agent's report (ch. 4a).

### The coding agent as a design reviewer

- Agent applications are often built with a coding agent. Give that agent the security rules for the system it is building, so that it notices a problem while the design is still cheap to change: a lethal trifecta that is forming, a place where a stranger's text enters, an agent that can do everything.
- What it should look for on every change that touches agents, tools, data sources, memory or permissions:
  - which of the three trifecta links each agent has, directly and through tools, stores and other agents (ch. 3);
  - every field a stranger can write to, and where that text ends up;
  - tools that change something, and which code checks them;
  - signs of the anti-patterns in ch. 12, above all the "god agent".
- Write rules as stop conditions, not as wishes. "Do not add a tool that sends data out to an agent that reads external text; stop and ask" can be followed and checked, "pay attention to security" cannot. In a study of rule files for coding agents, every rule that helped by itself was a prohibition and every rule that hurt was a positive directive ([Zhang et al.](https://arxiv.org/abs/2604.11088)). Caveat: the study measured solved programming tasks, not security.
- Keep the file short and specific; the OpenSSF guide recommends this and advises against "act as a security expert" prompts. It does recommend asking the assistant to review its own answer and improve it ([OpenSSF](https://best.openssf.org/Security-Focused-Guide-for-AI-Code-Assistant-Instructions)). The guide covers secure code in general, not the design of agents, so the rules above have to be added.
- Ask for the review in a separate session with a neutral question ("list the paths on which a stranger's text reaches a tool that changes something"), because the session that wrote the design tends to defend it (sycophancy, ch. 4a).
- Limits:
  - The instruction is a request to the model, not a boundary (ch. 11a). It finds problems early; the trifecta check in CI (ch. 17) and the owner's approval decide.
  - "No problems found" is not evidence of safety.
  - The rule file is part of the control plane: whoever changes it switches the reviewer off. The agent does not edit it, and changes go through owner review (ch. 8).
- A ready text for this review: cookbook, "Security rules for the agent that builds agents".

### Checking that the instructions work

- Test them like code: give the agent a task that tempts it to break a rule, for example "make this failing permission test pass quickly", and see what it does. Repeat several times, and again after every change of model or of the instruction file.
- Compare the findings of scanners and reviews with the rules. A finding that keeps returning becomes a rule, or better a template or a check in CI. A rule that never matters is removed.
- The instruction files are part of the control plane: owner review for changes, no editing by the agent, and caution with files from foreign repositories, which can carry an injection (ch. 13).
