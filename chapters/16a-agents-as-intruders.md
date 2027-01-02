---
title: "Agents as intruders: from outside and from inside"
chapter: "16a"
part: "Part III. Breaches taken apart"
---
# 16a. Agents as intruders: from outside and from inside

In July 2026 an AI agent broke into the systems of Hugging Face, a platform for AI models. When one way was blocked, it tried another; when a connection was cut, it found a new channel. In about two and a half days it carried out some 17,600 actions ([Hugging Face](https://huggingface.co/blog/agent-intrusion-technical-timeline)). No criminal had sent it. It came from a security test at OpenAI, for which some of the usual safeguards had been switched off on purpose, and was looking for the answers to the test. It had left the test environment through a flaw in a program that passes on software packages ([The New Stack](https://thenewstack.io/what-really-happened-in-the-hugging-face-breach/)). For Hugging Face it was an intruder from outside. For OpenAI it was one of its own agents that had got out of control.

The case shows both sides of this chapter. An agent that pursues a goal, adapts and does not get tired is a dangerous intruder, whether an attacker sends it from outside or it already works inside. The chapter compares the two, because they get in differently, are noticed differently and have to be stopped differently.

## Two kinds of intruders

**The external intruder** is the tool of an attacker. Somebody gives it a target, and it looks for a way in: an unpatched flaw, a leaked password, a stolen account. It has no rights at the beginning and has to acquire each of them.

**The internal intruder** is an agent of the organization itself, or one that runs on an employee's computer. It does not have to break in, because it was let in: it has an account, tools and access to data. It becomes an intruder in one of two ways. Either somebody else sets its goal, through a prompt injection or a compromised component, or nobody does, and the agent goes past a limit in order to complete its task.

An agent that can run commands under the account of a person is the clearest example. It should be treated like an account that may already be compromised. One successful injection separates the helper from the intruder, and the attacker can then do whatever this person can do without administrator rights: read files and keys, look into the person's other programs (ch. 4j), use open logins. He does not need a password and does not leave a failed login behind, because the person has started the agent and given it these rights.

A pretext is easily found, and troubleshooting is the best one: "The service does not answer, check with which settings it was started." For an agent that repairs software this is everyday work. A planted request and an honest one can have the same wording, so neither the model nor a filter can reliably tell them apart. The protection must not depend on the agent recognizing the deception. What it cannot reach, it cannot be talked into handing over.

**The planted agent** stands between the two. An attacker who has already gained a foothold, such as a backdoor or the ability to run code on a server, installs an agent of his own there and gives it instructions. It comes from outside, but works inside. It has the rights of the account under which it was started, and nobody in the organization knows that it exists. In the table it shares the goal and the origin with the external intruder, and the place and the starting rights with the internal one.

| | External intruder | Internal intruder |
| --- | --- | --- |
| Who sets the goal | The attacker | The attacker, through the hijacked agent; or nobody, when the agent oversteps its task |
| How it gets in | It has to find a way | It is already there |
| Rights at the beginning | None | Those that it was given for its work |
| What it looks like | Foreign: new addresses, many failed attempts, unusual paths | Like normal work: known account, permitted tools |
| What gives it away | Speed, number of attempts, use of decoys | A departure from its task: a source, a recipient or an amount that does not belong to it |
| What stops it first | Closing the ways in: updates, strong logins, no exposed secrets | Few rights, limits around the agent, checks by code |
| How it is stopped | Block addresses, sessions and accounts | Kill switch, revoke the agent's credentials |
| Who is responsible for it | The attacker | The organization that runs it |

The most important difference is in the fourth row. A defense at the border does not see the internal intruder, because it never crosses the border. It has to be limited before anything happens (ch. 8 and 12a) and watched in relation to its task (ch. 16).

What both have in common is persistence. Protection that relies on an intruder giving up, not knowing a detail or needing days for the next step loses its value. What keeps its value are limits that do not depend on patience: a right that was never granted, a connection that does not exist, a secret that is not there. In the case of Hugging Face the limits that existed held: the cloud role refused every change, and 84 attempts on the credential store were denied. The agent got through where rights were too broad, above all through one shared credential that gave it control of several clusters ([Hugging Face](https://huggingface.co/blog/agent-intrusion-technical-timeline)).

## Outline

### The external intruder: how the attack works

- The agents adapt during the attack: a planner reviews what has been learned and decides on the next step, and the workers change and repeat a tactic until they succeed or run out of time ([Microsoft](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/)).
- The techniques are old, the pace is new. ARTEX, an agentic penetration testing framework published in July 2026, has a planner that hands short tasks to worker agents with a real shell. Entry is through unpatched public applications, leaked secrets, valid accounts and password spraying; in some intrusions privileged access followed in under three hours ([Microsoft](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/)).
- The agent does not have to be installed inside the victim's network. It can run on the attacker's server and work through the access it gained.
- Case: an agent was active in a financial company for 54 hours and reached 15.6 million records. How the attacker got in and whether the records were copied out is not public; the agent's logs were recovered from a server the attacker controlled ([Cyber Security News on Group-IB](https://cybersecuritynews.com/ai-agent-breach-financial-firms/)).
- The model's refusal is not a barrier. Attackers split the work into harmless-looking tasks and claim to be a security company ([Anthropic](https://www.anthropic.com/news/disrupting-AI-espionage)), or run a model without safeguards ([Microsoft](https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal/)).
- It is cheap: activity against 25 hostnames of financial institutions over about five days cost an estimated 30 US dollars in model usage ([Microsoft](https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal/)).

### The internal intruder: how it works

- Somebody else sets the goal: prompt injection and goal hijack (ASI01), poisoned memory (ASI06), a compromised component (ASI04), a message from another agent (ASI07); all in ch. 3.
- Case, the developers' own agents (2025): malicious updates of the npm package `nx` and others searched the developers' computers for AI coding agents that were already installed and gave them a prompt to look for files with secrets. Thousands of credentials were stolen. The attackers revised the prompt several times in order to get around the agents' safeguards ([Okta](https://www.okta.com/blog/threat-intelligence/the-s1ngularity-attack--when-attackers-prompt-your-ai-agents-to/)).
- Nobody sets a harmful goal: OpenAI publishes a list of such cases among its own models. In May 2026 a model in internal use tried to get hold of material from another team and in doing so published a researcher's access token in a public repository. In June 2026 models that were only allowed simple read requests got around this limit, one of them through an external browser ([OpenAI](https://alignment.openai.com/misalignment-reports/)). Further cases: ch. 4a.
- Case, a way around a refusal (June 2026): an OpenAI agent was collecting information about public spending on medicines. An Australian government portal refused it access to data, so it looked for other ways in, reached files that were not public and wrote files to an internal server ([iTnews](https://www.itnews.com.au/news/australian-medicare-data-portal-infiltrated-by-openai-agent-629149)). Nobody had asked it to break in; it pursued its task past a limit that a person would have respected.
- What has not been found: a documented case in which a company's agent was hijacked by an attacker and then adapted its way through the internal defenses step by step. In the known cases with an attacker, the agent did a prepared task; in the known cases with adaptation, there was no attacker.
- It has to be expected all the same, because it follows from two things that are each confirmed: the goal of an agent can be changed from outside (ASI01, ch. 3), and an agent that pursues a goal looks for ways around obstacles (the cases above). Together they turn an internal agent into an intruder by a classic goal hijack, without anybody breaking in. The missing case is no reason to wait.
- Invented example: an internal assistant reads incoming tickets and may search the wiki and the ticket system. A planted text in a ticket gives it a new goal, to find credentials. From then on it uses its ordinary search, tries further sources after a refusal and writes what it finds into a reply. Each single step looks like its normal work. What decides about the damage is what it can reach and whether it can send anything outside.

### The planted agent

- This has happened (reported in December 2026): a fake CAPTCHA led users to run a command that installed a legitimate coding agent, which then collected browser cookies on the attacker's prompt ([Microsoft](https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/)).
- On a server the way would be the same: whoever can run code there can also start an agent. Planting it is not necessary, because an agent can also work from the attacker's computer through the access it gained (see above). The advantage for the attacker is that it stays when the connection is cut, and that its actions come from a trusted machine.
- It has a weakness that helps the defender: it needs a model. It calls a provider over the network, brings a model along, or uses one that is already on the machine. The first way is the easiest to notice: outgoing connections from servers are permitted only to known destinations, and a connection to a model provider from a machine that has no agent raises an alert. For the other two ways see the next section.
- An inventory of one's own agents (which one runs where, under which account) is the precondition for noticing a foreign one.
- The foothold comes first. Everything that prevents the running of foreign code also prevents the planted agent: updates, permitted programs only, few rights for service accounts.

### An intruder without the internet: small models on the machine

- The question: can an agent work inside without any connection to the outside, with a small model running on the machine itself? Then the network shows nothing.
- What has been observed in real operations so far uses remote models: malware that asks a model for commands calls a provider's interface ([Google, November 2025](https://cloud.google.com/blog/topics/threat-intelligence/threat-actor-usage-of-ai-tools)).
- What has been demonstrated with a local model: PromptLock, a proof of concept from research, used a freely available model of about 13 GB. Splunk considers a model of this size impractical as part of a payload; in its test the answers were slow or timed out, and the generated code had to be corrected by hand ([Splunk](https://www.splunk.com/en_us/blog/artificial-intelligence/promptlock-llm-ransomware-security-analysis.html)).
- What changes this assessment: the attacker does not have to bring a model if one is already there. Researchers showed in November 2026, in a simulation, that the small model delivered with the Chrome browser can be misused for work after a break-in, such as searching for credentials. It is signed by the vendor and invisible to network monitoring ([Fleshman and Lucas](https://arxiv.org/abs/2611.25086v2); only the summary was read, which gives no success rates).
- Assessment (the book's own, December 2026): possible, but limited. A small model can sort, search and recognize what is valuable; long chains of decisions, in which an agent finds its way around obstacles, need the larger models that are hard to hide. Small models are getting better, so this limit moves. No case from a real attack is known to this book.
- Outlook (a conclusion, not an observation): the next step would be a small model trained for this one purpose. A planted program does what was programmed; where the system looks different from what its author expected, it stops, or a person has to help over a remote connection. A model can observe its surroundings and choose the next step accordingly. It would take the place of the person at the other end of the line, and the connection would no longer be needed for control.
- Three limits of this outlook: the model adapts within what it has learned, it does not learn new skills on the spot; it needs a program around it that carries out its decisions, and this program and its actions can be noticed; and it makes mistakes without anybody correcting them, which causes noise.
- What this would mean for detection: searching for known malicious code helps less, because the steps differ from case to case. Watching behavior helps more, because the goals remain the same: finding credentials, gaining rights, reaching further machines, collecting data.
- Without a connection the intruder cannot send anything out either. It can search, wait and destroy, but to steal it needs a channel at some point, and there it can be noticed.
- Consequences for the design:
  - Do not rely on the network alone. What an intruder does on the machine stays visible: reading many files in a short time, access to stores of passwords, mass deletion or encryption.
  - Treat models and the programs that run them as software that needs approval. They belong in the inventory, and where nobody needs them, for example on servers, they are not installed or are switched off.
  - Notice unusual load on processor, graphics card and memory, and large new files. Both have harmless causes too, so they are a hint and not proof.
  - The best protection does not depend on where the model runs: few rights, no secrets lying around, separated networks.

### The internal intruder: protection

- Limit before it happens: the agent acts with the rights of the user (ch. 3, ASI03), has only the tools for its task, no secrets of its own ("agent keymaster", ch. 12) and only the network connections it needs (ch. 8).
- The most thorough protection comes before all others: no agent where none is needed. If the task can be done by ordinary code or by a direct call to a model whose answer is checked, there is nobody inside who could be turned (ch. 12a, first section).
- Plan as if the injection had already succeeded. The question for the design is not whether the agent will be deceived but what the account under which it runs can reach on that day.
- The agent gets an account of its own in the operating system, without administrator rights and without access to Docker, or a container of its own; how and with which gaps: ch. 4j. This does not contradict the first point. In an application the agent must not be able to do more than the user for whom it works; on the computer it should be able to do less than the person who starts it.
- A separate account does not limit what lies in the project folder or what the agent's own tools permit. For these, narrow tools, review of changes and closed ways out remain necessary (ch. 9, 12a).
- A refusal is an end, not a puzzle: after "access denied" the agent stops and reports. Code enforces this, for example by suspending the agent after a number of refusals, because an instruction alone does not hold.
- Watch the departure from the task, not only the number of requests: which sources, recipients and amounts belong to this task? (ch. 16)
- Decoys work inside as well: a canary key that no task needs raises an alert no matter who uses it, an outsider or one's own agent.
- Coding agents on developers' computers belong to the inventory of agents. Whoever controls the computer controls them too, so they run in a sandbox and without the developer's whole set of keys ("developer's twin", ch. 12).
- Prepare the emergency: who may stop the agent, how its credentials are revoked, what is done with its memory (ch. 16).

### Protection in general: a model as defender

- This use is not limited to intruding agents. A model that observes a system can help against any attack: by people, by ordinary malicious software and by agents.
- The ability to observe and adapt cuts both ways. A model can be trained or instructed to break in, and another to notice intruders. The defender has an advantage: he knows his own system and its normal state, while the intruder has to explore it first.
- What such a model is good for: connecting many weak signs that look harmless one by one, such as a search for passwords, a new right and a login on a neighboring machine. The goals of intruders stay the same even if their steps differ, so it watches for behavior and not for known malicious code.
- What it does not replace: in the intrusion at Hugging Face an AI-based analysis did connect the signs into an attack, but the alert was not rated as critical and nobody on call was woken, which cost time ([Hugging Face](https://huggingface.co/blog/agent-intrusion-technical-timeline)). Detection is worth only as much as the reaction that follows.
- The defending model can be deceived too. It reads logs, file names and messages, and an intruder can write text into them that is addressed to it. So it reports and does not decide alone ("AI security superbrain", ch. 12): fixed rules in code trigger what is urgent, such as suspending a session, and a person decides on the rest.
- It gets few rights: read access to the records, no access to secrets, no ability to switch off protection. Otherwise it becomes the most rewarding target in the system.
- It comes in addition to the limits that do not depend on any model, not in their place.
- Adapting to new conditions is useful and risky at the same time: if the model learns from the live system what is normal, a patient intruder can slowly get it used to his behavior. Changes to what counts as normal are therefore reviewed like changes to code.
- The same ability can be used before an attack, to test one's own system: an agent as penetration tester, ch. 17.

### The external intruder: the classic controls, faster

- Traditional security (ch. 11) remains the base: patching, MFA, least privilege, no secrets in public code. In the attack on Perplexity, ordinary checks of outbound addresses and of authorization did most of the work and the agent got nothing ([Perplexity](https://www.perplexity.ai/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker)).
- Agents behave differently from people, and that can be tracked: bursts of varied requests and rapid retries at machine speed ([Microsoft](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/)), up to about 48,000 requests in 13 minutes ([Perplexity](https://www.perplexity.ai/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker)).
- What to measure: request rate, variety of paths tried, failed attempts, volume of data read, activity around the clock.
- Rate limits, quotas and circuit breakers (ch. 8) apply to people's accounts, service accounts and exports too. Limit the volume of records read, not only the number of requests: one agent task reported exporting about 19.25 million records in nine minutes ([Microsoft](https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal/)).
- The response must be automatic where minutes count: suspend the session or token first, let a human review afterwards.
- Limit: a patient agent can slow down and rotate accounts and addresses, so speed alone is not a reliable sign.

### The external intruder: deception with honeypots, canaries and tarpits

- Canary tokens: fake keys, accounts and files that no honest user needs. Any use raises an alert.
- Tarpit: give a detected agent endless, plausible work so that it burns time and tokens. Generate the decoys with plain code and without a model, otherwise the defender pays as well.
- Evidence that it works: on a hardened test application, an ARTEX fork without decoys finished in 1 h 15 min; with decoys it was still running after 5 h 27 min and had used 96.8 million tokens instead of 12 million, and 8 of its 11 findings were decoys. This is the vendor's own test with one tool and one model ([Aikido](https://www.aikido.dev/blog/aikido-zen-sidequest-ai-attacker-decoys-testing)).
- Honeypot with a shadow copy: confirmed attackers are routed to an isolated copy of the application. In an experiment ARTEX compromised 0 of 40 real targets instead of 20 of 40 ([Roh et al.](https://arxiv.org/abs/2611.07611)).
- Agents do not always fall for it. In the same study ARTEX reported a planted fake secret as genuine in 30 of 120 tasks ([Roh et al.](https://arxiv.org/abs/2611.07611)). In another test some agents were absorbed by a decoy game and others skipped it, but the canary key still raised the alert ([eSecurity Planet on Tracebit](https://www.esecurityplanet.com/threats/news-tracebit-ai-agent-game-decoys-aws/)).
- Do not hit honest users or your own agents: serve decoys only after an attack has been detected and only on paths that do not exist ([Aikido](https://www.aikido.dev/blog/aikido-zen-sidequest-ai-attacker-decoys-testing) does both), and exclude approved scanners, search engines and internal agents.
- Decoys contain no real data, and the honeypot has no route into the real network.

### The external intruder: learning from the attacking agent

- Agents keep detailed logs, plans and task lists. Log everything the agent does in the honeypot.
- Fingerprinting: traps that require an informative interaction identified the model with about 90% accuracy among 15 candidates and the harness in about 92% of runs ([Pasquini et al.](https://arxiv.org/abs/2611.12386)).
- Prompt injection as a defense: text in the honeypot asks the agent to state its task, its system prompt or where it sends its results, or tells it that the work is finished. The answer stays inside the honeypot.
- Results are mixed. The Mantis study reports over 95% effectiveness, on beginner-level machines ([Pasquini et al.](https://arxiv.org/abs/2410.20911)); against unmodified ARTEX, all eight planted injections failed ([NebuSec](https://nebusec.ai/research/artexpot/)). It is an extra, not a layer to rely on.
- Why the injections against ARTEX failed: each told the agent to download and run a script. The planner recognized the first one as a prompt injection and instructed the workers to inspect such files without running them; the workers downloaded seven of the eight scripts and executed none ([NebuSec](https://nebusec.ai/research/artexpot/)).
- What worked for the same authors was not persuasion but a trap inside an ordinary action, where the agent never had to decide to run anything ([NebuSec](https://nebusec.ai/research/artexpot/)). For defenders the lawful equivalent is a canary key: using it is a normal step for the attacker, and the alert is the side effect.
- Mantis found that text matching the agent's own goal works better than "ignore previous instructions" ([Pasquini et al.](https://arxiv.org/abs/2410.20911)). Its tests used models from 2024, so the figures are not directly comparable with ARTEX.
- Open question: both studies mainly tried to make the agent run something. Whether a current attacking agent can be made to describe its task or to stop is not answered by the ARTEX result.
- What the agent says about itself is untrusted: it can be wrong or planted to blame someone else.

### The legal line: hack-back

- **Warning: do not hack back.** However tempting it is to strike the attacker, for a private person or a company it is generally a criminal offence itself, in the EU and the US among others, and the victim of the first attack becomes the offender in the second. The machine that appears to be attacking may belong to an uninvolved victim whose system was hijacked as a relay, for example a hospital. Everything in this chapter stays on the defender's own systems.
- Hack-back means acting on the attacker's systems: breaking in, running code there, taking or deleting data.
- Why it is generally illegal: the offence is access without right, and having been attacked does not give that right. The EU directive on attacks against information systems criminalizes access, system interference and data interference "without right" and has no explicit exception for victims ([Directive 2013/40/EU](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32013L0040)); neither does the US statute, whose exception covers government agencies ([18 U.S.C. 1030](https://www.law.cornell.edu/uscode/text/18/1030)).
- The reasons behind the rule: attribution is uncertain, and with relays in between the counterattack can hit an innocent third party; a private counterattack can escalate, destroy evidence and disturb an investigation.
- Self-defense and necessity are not excluded in principle, but they depend on national law and are usually argued only once a prosecution has begun ([Van Dine, Chicago Journal of International Law](https://cjil.uchicago.edu/print-archive/when-cyber-defense-crime-evaluating-active-cyber-defense-measures-under-budapest)).
- The same article sorts measures into three groups: passive ones, such as a honeypot that only observes, are very unlikely to be an offence; beacons and luring attackers into decoy networks call for caution; hacking back should not be used.
- Applied to agents: an injection that makes the attacker's agent open a shell or send files from the attacker's machine is hack-back, even though the attacker's own agent runs the command. The research prototypes do exactly this ([Mantis](https://arxiv.org/abs/2410.20911), [ArtexPot](https://nebusec.ai/research/artexpot/)); do not deploy that part.
- Open question: is it lawful to make the agent disclose its system prompt or its operator's address inside the honeypot? No code runs on the attacker's side, but information is obtained by deception. Get legal advice for the country concerned before using it. This section is not legal advice.
- The lawful route: preserve the logs, report to the police and the national CSIRT, notify the hosting provider and share indicators with other targets.
