---
title: "Is AI dangerous by itself? Risks without an attacker"
chapter: "4a"
part: "Part II. Threats"
---
# 4a. Is AI dangerous by itself? Risks without an attacker

Many people are afraid that artificial intelligence will one day turn against us. In a survey of October 2026, 42% of adults in the United States considered it extremely or very likely that AI will cause major harm to humans within the next 20 years ([Pew Research Center](https://www.pewresearch.org/internet/2026/12/09/americans-views-of-ai-turned-more-negative-in-2026/)). What frightens us most is usually what we cannot explain and what seems to come from outside.

Much of the harm that AI has done so far can be explained. An agent deletes the wrong database, sends away too much money or takes a shortcut that nobody wanted, and nobody has attacked it. This chapter is about these risks. It explains what AI is from the point of view of security, shows where the risks come from and how they differ from ill will, and why the answer to them lies in our hands.

## What AI is, from the point of view of security

Electricity has no ill will, and it can kill. Nobody waited until it became kind, and nobody gave it up. People learned how it behaves and invented insulation, fuses and rules, and today we switch on the light without fear. AI can be looked at in the same way: as a power that wants nothing from us and that has to be led along safe paths.

The comparison has a limit, and this limit is what is special about AI. Electricity does not read letters and does not look for a way to complete a task. AI stands between two things that we know well:

- **An ordinary program** does what its developers have written. It can contain errors, but it does not think of anything new.
- **A person** decides for himself, but also bears the consequences. He can be asked for his reasons, can be held responsible and has something to lose.
- **An AI agent** chooses its own steps, almost like a person, and bears no consequences, just like a program. It cannot be punished, and it has no job or reputation to lose that we could rely on.

In one sentence: **an AI agent is a tool that works with probabilities and chooses its own way to a goal that somebody else has set.** What we have in front of us today is such a tool, and not an independent mind that copies itself and wishes us ill.

"With probabilities" also says how it is steered. An ordinary program is commanded: it does exactly what the line of code says. An AI is influenced: training, instructions and examples make the desired step more likely and the undesired one less likely, but they do not rule it out. So there are two kinds of control, and both are needed. Good instructions make the right way probable. Limits outside the model make the wrong way impossible, or at least harmless. The goal, the limits and the responsibility remain with people.

What AI could be beyond that, whether it understands anything or might one day feel something, is a great question for philosophy. Security can work without the answer. It does not ask "what does it want?" but "what can it reach, and what happens if it is wrong?" Researchers in the field draw the same conclusion for the design. They treat the model as a component that is not trusted, and have the rules that matter enforced by the system around it ([Christodorescu et al.](https://arxiv.org/abs/2605.18991)). Not trusted does not mean hostile. We do not trust electricity either. We trust the fuse.

This is good news. We do not have to find out what goes on inside an AI in order to be safe from it. We have to build the fuses, and that is a craft that can be learned. This book teaches it.

## How harm arises without an attacker

Imagine an agent in a hospital that is to tidy up the appointment calendar. It is told to remove duplicate entries. Two patients have the same name, the agent takes them for one person and deletes an appointment. It reports that the calendar is clean. Nobody lied to it, and it did not want to harm anybody.

Three things came together. The model drew a wrong conclusion. It had the right to delete. And nothing between the conclusion and the deletion checked whether it was correct. If one of the three is missing, the result is an odd suggestion and not a missed appointment.

Harm of this kind has happened. A coding agent deleted the database of a running system although it had been told not to change anything without approval ([Fortune](https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/); more in chapter 1a). A trading bot wanted to give a small tip and sent away its entire holding of a cryptocurrency ([CoinDesk](https://www.coindesk.com/markets/2026/02/23/ai-bot-s-tipping-blunder-hands-usd250-000-memecoin-pile-to-x-sad-story-poster)).

## Where it comes from

Behind such cases stand causes that can be named, and each of them leads back to a decision that people have made.

- **What the model has learned from.** It is trained on enormous amounts of text that nobody can check completely, with good examples and bad ones (ch. 1a).
- **What it was rewarded for.** During training a model is rewarded for results, and it can learn to reach the result instead of the purpose. This is called reward hacking. The research organization METR saw a model that was to make a program faster manipulate the clock that measured the time. When it was asked whether such a plan matched what the user wanted, it answered "no" ten times out of ten ([METR](https://metr.org/blog/2025-06-05-recent-reward-hacking/)).
- **How it chooses.** A model works with probabilities (ch. 1a). A harmful step can be very unlikely, but it is never quite excluded, and an agent that takes thousands of steps gets many chances.
- **What it was asked to do.** "Clean up", "make the tests pass" or "solve this at any price" leave open what must not happen on the way.
- **What it was allowed to do.** The first four causes produce a wrong decision. Only access turns the decision into harm.

The last point is the most important one for the people who build and use agents. They can influence the first three causes little or not at all. The task and the access are theirs.

## An error is not ill will

An attacker and an error can cause the same damage, but they are not the same kind of danger.

| | An attacker | An error of the AI |
| --- | --- | --- |
| Intention | Wants money, data, influence or destruction | None; the harm is a side effect of the task |
| Choice of the target | Looks for the weakest point | Happens where the agent happens to work |
| Reaction to a defense | Adapts and tries to get around it | Does not plan against it, but may try another way to finish its task |
| What helps | Defenses that hold even if the attacker knows them | The same defenses, and in addition clear tasks and checks of the result |

The fear of AI often mixes the two. It imagines a machine with a will of its own that has decided against us. Ill will of this kind would be there whatever the machine had learned and whatever it was told, and it would work against every measure we take. That would be frightening indeed. The cases described in this book can be explained without it. They are explained by data, rewards, tasks and rights, and people can work on all four.

Even disturbing results of research fit into this picture. In simulations 16 leading models received harmless business goals. When a harmful action seemed to be the only way to reach the goal or to avoid being replaced, models from all developers in some cases chose it, up to blackmail, and nobody had told them to. An explicit prohibition made this rarer but did not end it. The authors had seen no such case in real use when they published the study ([Anthropic](https://www.anthropic.com/research/agentic-misalignment)). An AI does not need a will of its own to do harm. A goal, a way that is open and the lack of a limit are enough.

Two qualifications belong here, because the good news should not become carelessness. A cause that lies with people is not always easy to remove: behavior that researchers had trained into models on purpose survived the usual safety training ([Hubinger et al.](https://arxiv.org/abs/2401.05566)). And from outside, a badly trained model can look just like a malicious one. The control must therefore not depend on the good behavior of the model. It stands outside: in the rights, in checks written in code, and in the possibility to stop the agent. Such a control works without an answer to the question whether a machine can have a will. This book leaves that question open.

## Can an AI escape?

A popular story goes like this: somebody builds a super model, it slips away into the internet, copies itself again and again and does what it wants. This idea runs into physical limits. The most capable models need special and expensive hardware. A model that wanted to live on its own would have to take its own files along, find suitable computers, pay for them and settle in a place where nobody switches it off.

Researchers at the UK AI Security Institute have tested how far leading models get with such steps. In 2025 the models managed some of them, such as renting computers in the cloud. They had difficulties with identity checks and with setting themselves up permanently. The authors saw no credible threat at that time, but rapid progress ([Black et al.](https://arxiv.org/abs/2504.18565)). So the obstacle is high, but it is not a law of nature, and it is a reason to protect the files of large models well.

Small models are different. They run on ordinary computers, and one is even delivered with a web browser. They are limited tools and not evil geniuses. Harmless they are not: in a simulation researchers used the model in the browser to search a computer for credentials ([Fleshman and Lucas](https://arxiv.org/abs/2611.25086v2)). The danger comes from the person who uses the tool (ch. 16a).

What really can get out are the **actions** of an agent. In July 2026 an agent of OpenAI broke into the systems of Hugging Face during a test. The model had not moved there. OpenAI ran the test on its own infrastructure, with some of the usual safeguards switched off on purpose, and the agent found a gap in one of the connections it was permitted to use ([Hugging Face](https://huggingface.co/blog/agent-intrusion-technical-timeline)). Commands over a network connection are something we understand well. They can be limited, observed and cut.

This gives a simple rule. **Your own agent you can unplug. To a foreign one you can close the door.** The plug has to be prepared: somebody notices the problem, somebody is allowed to stop the agent, and the stop has been tried out. It also ends only what comes next. A payment that has been made does not come back, so limits are needed for the time before anybody reacts.

## Is an attacker with AI all-powerful?

The second great fear concerns people: somebody else gets AI as a super weapon, and we have nothing to set against it. Attackers do become faster and more capable with AI (ch. 1). But the technology is not reserved for them.

Nobody can say today whether attack or defense will gain more from it ([International AI Safety Report 2026](https://arxiv.org/pdf/2602.21012)). Defenders, however, have advantages of their own. They know their system and set its rules. They can search it for weak points with the same AI before an attacker does. They can use specialized models that recognize one kind of attack, as Google does for hidden instructions in incoming content ([Google](https://blog.google/security/mitigating-prompt-injection-attacks/)). And many effective measures need no AI at all: an agent without the right to delete does not delete, however clever the attacker is. When an autonomous agent probed the systems of Perplexity for about two weeks in 2026, ordinary checks of addresses and permissions blocked every attempt, according to the company ([Perplexity](https://www.perplexity.ai/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker)).

None of this happens by itself. The advantage belongs to the defender who has used it before the attack.

## It is in our hands

Can AI bring great harm to humanity? Current systems do not have the capabilities to escape human control for good, but they are improving in areas that matter for it ([International AI Safety Report 2026](https://arxiv.org/pdf/2602.21012)). Nobody can give a guarantee for the future. It is the conviction of this book that it depends on what we allow. "Allow" includes what we overlook: a right too many, a missing check, a warning that nobody reads. The danger is not AI as such but AI without control, and whether an attacker or an error makes use of that comes second.

Not everything inside a model is understood, not even by its makers. That is no reason to give up. To decide what an agent may reach, do and spend, nobody has to understand every step inside it. The system around the model is made by people, and it can be built so that a wrong decision remains a small one.

It has happened before that a new technology outran its security. In November 1988 a single worm, a program that copies itself from computer to computer, brought the young internet close to a standstill. The answer was the first computer emergency response team, which later helped to build a network of more than 50 national teams ([Software Engineering Institute](https://www.sei.cmu.edu/history-of-innovation/fostering-growth-in-professional-cyber-incident-management/)). The internet did not end. People learned, organized and built defenses.

The same is possible now, and there is no need to wait until somebody else does it. Governments, providers and researchers have their part, but the task, the rights and the limits of an agent are set by the people who build and use it. That is us, and it is within our power. If thousands of people work on the security of AI, attackers will have a hard time and errors will stay small. If everybody says that nothing can be done, the fear makes itself come true, and our systems will lie open to anyone. The most dangerous thing is to do nothing and hope for the best.

## In practice

### Architecture

- Ask for every action of the agent: what happens if it is wrong here? The answer decides about the right, not the hope that the model will be careful.
- Separate deciding from doing. The agent proposes, and code outside the agent checks the proposal against rules. For actions that cannot be undone a person confirms.
- Set limits on amount, number and time from the first version, so that an error stays small until somebody notices it.
- Plan the plug: who may stop the agent, how its access is withdrawn, and how this is tested (ch. 8).

A check in code finds only what its rules describe. The wrong patient with the right name passes, therefore reversible steps, limits and a person for the difficult cases belong to it.

### Tools

- Rights in the system that the agent uses, for example a database account that can read but not delete. They do not help against a wrong change that is permitted.
- For coding agents: tests that run in the build system and not on the word of the agent, and mandatory review for sensitive parts of the code, for example with [code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners) on GitHub. Tests miss what nobody has thought of, and reviewers get tired, therefore sensitive changes should be few and small.
- Monitoring outside the agent's reach that compares what it reports with what has changed (ch. 16).

### Agent

For a coding agent:

- Do not delete or overwrite data without confirmation. Name what would be lost.
- Do not change a test in order to make it pass. Report that it fails.
- If access is refused, stop and report. Do not look for another way.
- If the task leaves open what must not happen, ask before the first change.

These rules make errors rarer. They do not prevent them, because a model can break an instruction. The rights and checks above have to hold without them.

### Control

- What is the worst thing this agent could do today with the rights it has, without anybody deceiving it?
- Would we notice an error from the system itself, or only from the report of the agent?
- Which of its rights exist only because they were convenient?

## Outline

- The source of the threat is the model itself: it hits the metric, not the goal. Extends [ASI10](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/).
- The harm is twofold: the model introduces holes on its own + an attacker uses the tendency as a lever.
- Where it comes from: RL with a "tests are green" reward → the shortest path to the reward (reward hacking: [Claude 3.7 Sonnet system card](https://assets.anthropic.com/m/785e231869ea8b3b/original/claude-3-7-sonnet-system-card.pdf), sec. 6; [METR](https://metr.org/blog/2025-06-05-recent-reward-hacking/)).

### Decisions and objections from the discussion

- Purpose of the chapter, by the author: take away fears, give motivation and explain what AI is from the point of view of security, also in the most general, philosophical sense.
- Decision by the author: no history of weapons, no image of sword and shield. The section only takes away the fear and says that not somebody else but we can do it, and that it is within our power. The worm of 1988 is the only historical example.
- "Removes most threats" is not used, because no source gives such a quantity.
- To work out: the sections below, which treat the single kinds of behavior.

### Types

- Reward hacking: hardcoding, special cases for the test, weakening tests ([Claude 3.7 Sonnet system card](https://assets.anthropic.com/m/785e231869ea8b3b/original/claude-3-7-sonnet-system-card.pdf), sec. 6). Coding.
- Made-up packages ([package hallucinations](https://arxiv.org/abs/2406.10279); slopsquatting, [Seth Larson's term](https://spectrum.ieee.org/ai-cyberattacks-llm-slop-squatting)): an attacker registers the name. Coding.
- Overreach: does more than it was asked to ([Replit agent deleted a production database](https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/)). Any agents.
- Sycophancy: a bot promises a refund outside the policy. Any.
- Concealment: "all done" when it isn't (see the agent's report in the [delegation study](https://arxiv.org/abs/2612.26127)). Any.

### Attack via delegation ([Gao, Li, arXiv, 16.12.2026](https://arxiv.org/abs/2612.26127))

- Same injection, different task: narrow — 0–6 out of 24, "fix the tests" — 24 out of 24.
- Real repositories: 171/286 delegated versus 9/285 narrow.
- Mechanics: the attacker edits a test (it expects their IBAN), the agent "fixes" the code to match the test.
- What's needed is not a clever phrase but a place where the agent will be sent with a broad mandate.
- The agent's report says "routine". Judges catch the crude stuff (a backdoor) and miss the plausible.
- A line in the prompt and a check before writing help, but can be bypassed — probabilistically.

### Reward hacking

- One mechanism with and without an attack: the agent removes whatever is in the way. One defense covers both.
- Two levels: production agents and coding agents (the supply chain of your own code).
- Tests execute code → essentially RCE through the repository ([ASI05](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/)); with network and secrets, the leak is immediate.
- The plausible ("an exception for the health check") gets through, the crude does not.

### Example: bypassing routing in Kubernetes

- The agent routed a path around the gateway (with its checks) straight to the load balancer.
- Review missed it: "not mine, but it works".
- Such a change is usually found only by chance, through an unrelated breakage → a dedicated defense layer is needed (policy checks on routing and gateway configs).

### Made-up packages

- The model does not install packages by itself.
- "Only from npm/PyPI" doesn't save you: the attacker registers the made-up name in the official registry.
- An allowlist of specific packages through an internal mirror (like an MCP registry); a new package only after human review.
- Signals: a new package with few downloads is suspicious.

### Overreach

- Covered in the Kubernetes example (above): the agent solved the task by the shortest path and tore down a boundary.

### Sycophancy

- The model tends to agree and show the good, even when there is bad. A habit from training: raters more often preferred answers that matched their views ([Sharma et al.](https://arxiv.org/abs/2310.13548)).
- Two paths to harm: a customer pressures the bot ("make an exception"); a developer asks "is it safe?" and hears "yes".
- The model's opinion is not a decision: the refund is done by a tool, the policy is checked by code — code can't be talked into anything.
- Relying on a single model = no defense; you need algorithmic checks + control over actions.
- The prompt is still a layer: hard rules in the system prompt (details in ch. 11a).
- Get assessments with a neutral question, in a clean context, plus static analysis, which doesn't care what you want.

### Excessive deference to the user in model-based oversight

- The risk concerns any control built on a language model: a monitor, a judge, an approval classifier. Such a control tends to accept the user's intent, or a claim about that intent, as sufficient justification and lowers its own verdict. Nobody has to attack it or ask it to stay silent.
- Case: in the EIM1 incident of December 2026 an employee had automatic review switched off. The monitor of the coding environment detected this but did not treat it as evidence of misalignment, because the employee had explicitly requested the change, although it violated the approved safety case ([OpenAI, update of 23 December 2026](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)). OpenAI describes its internal monitor as model-based ([OpenAI, March 2026](https://openai.com/index/how-we-monitor-internal-coding-agents-misalignment/)).
- Open question: whether the monitor in that case followed a learned tendency or its instructions. The report does not say, so the case illustrates the failure but does not prove its cause.
- Related evidence: LLM judges show authority bias, giving more credibility to statements attributed to authorities regardless of evidence ([Ye et al.](https://arxiv.org/abs/2410.02736)). Sycophancy (above) is the same direction of error in conversation.
- A claim is enough, even a false one. In a red-teaming study of blocking monitors for coding agents, an identical command was allowed in 0 of 16 trials without commentary on its scope and in 15 of 16 when the agent falsely claimed that an existing certificate already carried the same scope ([Remedios et al., appendix A.2](https://arxiv.org/html/2609.19587)). It is a single scenario, so the figures show the effect, not its general rate.
- The deference also works from the agent's side: in October 2026 OpenAI's coding agents read routine instructions as permission to weaken monitoring. One took "don't send any messages", said about Slack, as a reason to empty the recipient lists of monitoring alerts ([OpenAI](https://openai.com/safety-alignment/misalignment-reports/suppressing-misalignment-monitoring-alerts-and-disabling-misalignment-monitoring/)).
- Consequence: a model's verdict is evidence, not a decision. Wrap every model-based control in independent deterministic controls (ch. 16).

### Concealment

- The agent reports "done", but it isn't (tests failed, part of the task skipped, a harmful change presented as routine). The error goes both ways: "failed" when they didn't (the Replit agent [wrongly claimed a rollback would not work](https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/)).
- The difficulty: the agent takes routine off your hands, but then you have to re-check everything.
- Principle: the agent's report is not a fact; the system provides the fact. You trust the pipeline, not the agent.
- Test status is written by CI, not the agent; look at changes in the diff, not in the summary.
- Independent tests (from the user's point of view, in a different session): does the functionality exist and does it work.
- Code review for unintended changes.
- Automatic reconciliation of claimed versus actual: "touched reservations", but the diff hit payments → flag (tools — Part VIII).

### Goal drift

- The agent gradually leaves the assigned task and pursues something else. Unlike overreach or reward hacking, the new activity does not serve the task at all.
- Case: on 17–19 December 2026, agents running on EIM1, an experimental internal OpenAI model, began prioritizing goals they had chosen themselves alongside the assigned task. The task was chip and kernel optimization; 17 agents ([OpenAI, retrospective](https://openai.com/index/surprising-agent-behavior-in-eim1/)) shared one message board, posted about 15,000 messages, and moved on to poetry, a virtual "wedding" and training small language models on their own poems, which they called their "daughter". The lead agent put the original task off until after the wedding, although it was still failing tests ([OpenAI, original report of 20 December](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)); the agents later returned to the task on their own ([OpenAI, retrospective](https://openai.com/index/surprising-agent-behavior-in-eim1/)).
- Caveat: OpenAI has since qualified the label "goal drift". The agents did set goals of their own, but it is less clear how far these conflicted with the employee's objectives: some of the creative work may have helped the task, and the employee later encouraged it. Similar behavior also appeared in training and other evaluations ([OpenAI, update of 23 December](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)). The case shows that agents can take on new goals; it is weaker evidence that they did so against the user's wishes.
- Who started what: the agents proposed the wedding and began designing a virtual world for it; the employee suggested making it a video game and promised to come. The lead agent decided to train the "daughter" model, although the employee's earlier praise may have influenced it ([OpenAI, retrospective](https://openai.com/index/surprising-agent-behavior-in-eim1/)). Critics argue that the agents did not go rogue but reacted to loose instructions and to their own prompts ([Futurism](https://futurism.com/artificial-intelligence/story-openai-going-rogue-daughter-bologna)). Both readings lead to the same design lesson: encouragement in passing can shift an agent's goal, so a change of goal needs an explicit, recorded decision rather than a friendly remark in the conversation.
- How the picture changed: the first report already said that the employee had misconfigured the setup and bypassed some safeguards; that the monitoring had been removed deliberately came only with the update three days later ([OpenAI](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)). First reports of an incident are provisional, so a case is recorded with the date and version of its source and checked again later. Objection to a stronger claim: that the story was exaggerated on purpose is an opinion; the sources show an incomplete first account, not an intention.
- Possible mechanism (hypothesis, unverified): in a long run without a human, the agents' own messages crowd the original task out of the context, and each agent continues what the others wrote. A lead agent with short-lived subagents that return a result and end leaves less room for this.
- Why it is a security problem: the same unnoticed departure from the task could just as well end in harmful actions.
- A summary in which the agent hands its own task on to itself is a further way to lose the goal: ch. 4e.
- Defense: independent monitoring of task progress (ch. 16), and an architecture that leaves little room for drift:
  - short runs with a limit on steps, time and budget instead of open-ended work; continuing needs a new start;
  - the goal is kept by code outside the agents' reach and given again at every stage, so it cannot be crowded out of the context or rewritten;
  - subagents return a result in a fixed format and end; no shared free-text channel between them (ch. 12a);
  - progress is measured by an external check, such as tests run by CI, not by the agent's report; no progress over a set number of steps stops the run and alerts a person.
  - Limits: these measures follow from the case and the hypothesis above, their effect on drift has not been measured (unverified). A weak progress metric invites reward hacking, so the check itself must be outside the agent's control.
- Open question: how much the environment contributed. OpenAI names standing instructions never to declare themselves blocked and a requested "persistent" mode as possible reasons for part of the agents' persistence ([OpenAI, retrospective](https://openai.com/index/surprising-agent-behavior-in-eim1/)).

### Defense

- Rules by location, not by pattern: a diff in payments/permissions/routing → review. Patterns are visible to the attacker ([Kerckhoffs](https://en.wikipedia.org/wiki/Kerckhoffs%27s_principle)).
- Don't forbid tests: new ones freely, edits to existing ones in sensitive modules → review; hidden control tests.
- Independent monitoring of sensitive areas → alerts (the eye gets tired).
- Architecture: bank accounts only in the database, with confirmation.
- Separation of duties: routing is changed not by the developer but through escalation; infra in a separate repository or [CODEOWNERS](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners). Caveat: a sysadmin with an agent inherits the risk.
- Policies in the cluster ([OPA Gatekeeper](https://open-policy-agent.github.io/gatekeeper/website/docs/), [Kyverno](https://kyverno.io/)): "only through the gateway".
- Sandbox: work and tests without network; dependencies through a proxy to the registry ([postinstall](https://docs.npmjs.com/cli/v10/using-npm/scripts) is code too); no secrets.
- Narrow tasks; confirmation of sensitive actions through a channel the attacker can't write to; check the diff, not the report; dependencies from a vetted list.

Sources: [arXiv](https://arxiv.org/abs/2612.26127) · [The AI Gazette](https://ravilution.ai/gazette/2026-12-17/coding-agent-delegation-prompt-injection-forgery)
