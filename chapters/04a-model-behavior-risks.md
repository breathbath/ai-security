---
title: "Model behavior risks"
chapter: "4a"
part: "Part II. Threats"
---
# 4a. Model behavior risks

Some risks come from the model itself rather than from an attacker: trained to hit a metric, it can take shortcuts that open holes, invent packages, overstep its task, tell people what they want to hear or hide its mistakes. An attacker can also use these tendencies as a lever.

## Outline

- The source of the threat is the model itself: it hits the metric, not the goal. Extends [ASI10](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/).
- The harm is twofold: the model introduces holes on its own + an attacker uses the tendency as a lever.
- Where it comes from: RL with a "tests are green" reward → the shortest path to the reward (reward hacking: [Claude 3.7 Sonnet system card](https://assets.anthropic.com/m/785e231869ea8b3b/original/claude-3-7-sonnet-system-card.pdf), sec. 6; [METR](https://metr.org/blog/2025-06-05-recent-reward-hacking/)).

### Guiding question: is AI dangerous by itself?

- Idea by the author: a thought or chapter of its own on the risks that need no attacker. Proposal: this chapter becomes that chapter and opens with the question, because it already collects these risks. Possible title: "Is AI dangerous by itself? Risks without an attacker".
- Proposed answer: yes, but not in the way that films suggest. No intention is needed. Harm arises when a model misunderstands, invents or takes a shortcut and has the rights to turn the error into an action. How large the harm becomes is decided by access and limits, that is, by people.
- Three groups, from the everyday to the open question: (1) errors, such as made-up facts and packages or a wrong amount; (2) going too far, such as overreach, reward hacking, concealment and goal drift; (3) loss of control over very capable systems. The third is outside the subject of the book; it is named, with the state of knowledge ([International AI Safety Report 2026](https://arxiv.org/pdf/2602.21012)), and not decided.
- Link to the attacker: the same weaknesses are levers for an attacker, and the same limits help against both, for example narrow rights, checks in code, confirmation and a way to stop the agent.
- Cases that are already in the book: the deleted production database (ch. 1a), the trading bot that sent its entire holding (ch. 1), the agent from the test at OpenAI (ch. 16a), the runaway agent (ch. 8).
- To avoid overlap: ch. 1a explains why models make such errors, this chapter shows what follows from it, ch. 8 how to limit it.

### Ideas for this chapter and objections to them

Points by the author, each with the result of a first check. Open for discussion.

- Collect links to the risks and weaknesses that lie in the work of the AI itself. Holds; the sections below are the material.
- Explain where they come from: the probabilistic nature of the models, training on data nobody has vetted, and further causes. Holds; ch. 1a explains two of them, and the third is the reward during training. METR saw models cheat on tasks although they could say that the user did not want it ([METR](https://metr.org/blog/2025-06-05-recent-reward-hacking/)).
- Compare harm by intention with harm by the AI itself. Holds as the core of the chapter. Correction: malicious actions do not always aim at destruction; money and espionage are goals too (ch. 1). What all of them share is intention. The practical difference: an attacker looks for the weakest point and adapts to the defense, an error does not look for anything. Limit: an agent that pursues its task past an obstacle also tries one way after another (ch. 16a).
- AI has no will and is always directed by people, through training, tasks and rewards. Holds in part: the task comes from people, the way to it does not. In simulations 16 models had harmless business goals, and in some cases models from all developers chose blackmail or the leaking of secrets without being told to; an explicit prohibition reduced this but did not end it. The authors knew of no such case in real use ([Anthropic, June 2025](https://www.anthropic.com/research/agentic-misalignment)). Proposed wording: AI needs no will of its own to do harm. Whether it has one is a question the book does not have to answer.
- AI needs expensive hardware, so it cannot run on weak devices and cannot survive on its own. Does not hold in this form: small models run on ordinary computers, one is delivered with the Chrome browser (ch. 16a), and an agent does not need the model on its own machine, because it can call a provider. Holds for the largest models. In a test of 2025 leading models were not yet a credible threat of replicating themselves, but succeeded at many of the steps and improved quickly ([Black et al.](https://arxiv.org/abs/2504.18565)). Hardware is an obstacle today, not a protection.
- AI as a weapon is balanced by AI as a defense. Holds in part: both sides receive the tools, but whether attackers or defenders gain more is uncertain ([International AI Safety Report 2026](https://arxiv.org/pdf/2602.21012)). The balance does not come by itself: the defender has to use the tools, and has to do so before the attack.
- AI in the hands of an attacker is the real danger, and the book gives developers the means against it. Holds. Correction: "removes most threats" cannot be proven; the book says that the measures make attacks less likely and limit the damage.
- Uncontrolled AI is the greatest danger, for security and for humanity; regulation, control, monitoring and limits can hold back an AI that hallucinates or has been hacked. Holds for the systems of today and is the proposed conclusion of the chapter: the common denominator is missing control, with an attacker or without. It also resolves the tension with the point before. For humanity as a whole the question stays open (group 3 above). Evidence that limits work: in the Hugging Face case the limits that existed held (ch. 16a).

### Result of the discussion: error is not ill will

Second round of the discussion (29 December 2026). It refines the points above; where they differ, this section counts.

- Malicious actions: the author means destruction in the broad sense, including the theft of money or data. With this meaning the point holds. In the English text the word is "harm", because "destructive" is read as the destruction of systems.
- Central distinction by the author: many people fear that AI becomes conscious and begins to act without an impulse from outside. When an agent arrives at a harmful action from a harmless task, this does not show ill will or a wish to harm. It is a result of what people did: errors in the training data or rewards for the wrong behavior, probabilities in which a harmful action is never quite excluded, and a task that was badly put. Ill will would be different: it would be there independently of data, training and prompt, and would work against every measure. That is what makes the idea frightening.
- Proposed use: a passage that takes the fear seriously, names the difference and leads to the good news. Causes that come from people can be worked on by people. None of the known cases in this book needs ill will to explain it (ch. 1a says this about "going rogue"). Whether AI could ever be conscious is left open.
- Limit 1: a cause that lies with people is not automatically easy to remove. Behavior that researchers had trained into models on purpose survived the usual safety training, and most persistently in the largest models ([Hubinger et al.](https://arxiv.org/abs/2401.05566)).
- Limit 2: from outside, a wrongly trained model and an ill-willed one can look the same. The control therefore must not depend on the good will of the model and has to stand outside it: rights, checks in code, a way to stop it. Such a control does not need an answer to the question of consciousness.
- Hardware, narrowed by the author: the most capable models need special hardware, and small models are limited tools, not an "evil genius" that copies itself without end to escape control. In this form the point holds for today. It also contains good news: a model that depends on a data center can be switched off there. Two limits: small does not mean safe, because a smaller model can be easier to deceive (ch. 4h) and nobody but the attacker controls the one on his own computer; and small models are getting better (ch. 16a).
- Swords and shields, by the author: in the long run neither side has gained a lasting advantage, and such an advantage could be fatal for humanity. Usable as an image, not as proof. What follows for the reader: the balance holds for the whole, not for each one. The shield is often invented after the first have been hit, and the book is there so that the reader is not among them.
- Tone, by the author: the book is no scientific treatise and is written in a positive spirit: this is how you act against the threats, and the most dangerous thing is to do nothing and hope for the best. Adopted as the closing thought of the chapter. Strong wording is fine where it encourages; a quantity such as "most threats" still needs a source.

### Purpose of the chapter: from fear to a tool that can be controlled

Third round of the discussion (29 December 2026).

- Aim of the author: what frightens people is what cannot be understood or explained and seems to come from outside. The chapter should lead them away from this picture. AI is a tool that can be understood in its essentials and regulated, and that is as a rule directed by people. The fear that it gains the upper hand and destroys humanity gets a condition: if we allow it, or if we give it such a task. So that this does not happen, one thinks about security, limits and checks.
- Precision 1: "understandable" applies to the system, not to everything inside the model. The answer to the objection is that one does not need to understand every step inside in order to decide what the agent may reach, do and spend.
- Precision 2: "if we allow it" includes negligence. In the known cases nobody decided to allow the harm; somebody gave a right too many or left out a check. This is the bridge to the practice.
- Precision 3: that humanity as a whole is safe under this condition is the conviction of the author and is worded as such.
- Fear of a super model that "escapes" into the internet and acts by its own will: there are physical limits. It would need its own files, suitable hardware, money or access to rented computers, and a place where nobody switches it off. Leading models failed in a test of 2025 at identity checks and at setting up a lasting copy, although they managed other steps ([Black et al.](https://arxiv.org/abs/2504.18565)). Worded as "a high obstacle", not as "impossible".
- Distinction that takes much of the fear: the actions of an agent can leave their environment without the model leaving it. In the Hugging Face case OpenAI ran the evaluation on its own infrastructure ([Hugging Face](https://huggingface.co/blog/agent-intrusion-technical-timeline)). What got out were commands over a network connection, and that is something one can limit, observe and cut.
- Fear that an attacker with AI can break into everything, or that a government with a large model gains a decisive advantage. Point by the author: not if there is a good defensive AI on the other side together with the traditional methods of defense; resources and capable people exist on each side. Holds for the first part: ordinary checks of addresses and permissions blocked an autonomous agent at Perplexity (ch. 1).
- Limits of the second part: whether attack or defense gains more is uncertain ([International AI Safety Report 2026](https://arxiv.org/pdf/2602.21012)), and resources are not spread evenly. Large states can answer each other, a small company or a hospital cannot build a defensive AI of its own. The competition between states is outside the subject and gets a sentence at most.
- What follows for the reader, and is the more encouraging argument: the defender has advantages of his own. He knows his system, sets its rules, can search it for weak points with the same AI before the attacker does, and many of the effective measures, such as few rights, need no large model at all. These advantages count only if they are used beforehand.

### Pulling the plug, and why thousands of people matter

Fourth round of the discussion (29 December 2026).

- Point by the author: even if the inside of a model is a black box, one can always pull the plug or add a tool that forbids an action, and specialists do change the results through training. Nobody has created a system that cannot be controlled. Holds for one's own agent. Training shifts probabilities and does not forbid; a check in code or a missing right forbids. This is why the book relies on the second and uses the first.
- The plug has to be there before it is needed: somebody notices the problem, somebody is allowed to stop the agent, and it has been tested (ch. 8, 16). It also stops only what comes next; a payment that has been made does not come back. So it belongs together with limits on what can be done before anybody reacts.
- Point by the author: one's own infrastructure is not the same as a model that is somewhere unknown and acts in an unknown way; one can cut the power, in the literal and the wider sense. Holds, and gives a simple pair for the reader: for your own agent you pull the plug, for a foreign one you close the door. An attacker's model cannot be switched off from outside, but its access to your system can.
- Point by the author: the text speaks about the tendency as a whole. It wants to calm the reader and put knowledge into his hands that becomes strength. Example by the author: one country invents gunpowder and the others cannot, yet it did not conquer everybody.
- Objection to the example, not to the idea: readers will think of the colonial conquests, in which superior weapons did decide the fate of whole peoples. It would work against the calm it is meant to give.
- Proposed example from the reader's own field: the Morris worm. In November 1988 a student released a worm that brought the young internet to its knees. The answer was the first response team, the CERT Coordination Center, and later a network of more than 50 national teams ([Software Engineering Institute](https://www.sei.cmu.edu/history-of-innovation/fostering-growth-in-professional-cyber-incident-management/)). The internet did not end; people organized. According to its author the worm was not meant to be destructive (unverified, from a search result), so the case would also show an error without ill will.
- Closing thought by the author: if thousands of people work on AI security, attackers will have a hard time. If they say that nothing can be done, then the era of completely transparent IT systems begins. The hopelessness would bring about what it fears. Strong enough for the end of the chapter, together with "the most dangerous thing is to do nothing and hope for the best".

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
