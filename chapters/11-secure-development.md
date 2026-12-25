---
title: "Secure agent development practices (OWASP \"Securing Agentic Applications\")"
chapter: "11"
part: "Part III. Defense"
---
# 11. Secure agent development practices (OWASP "Securing Agentic Applications")



## Outline

**Core principle: no single practice is an ultimate defense.** Each one reduces risk only partially, so they work only together, in layers (defense in depth). Deterministic code is the most predictable layer, but it isn't absolute either: it checks only what was anticipated, can contain bugs itself, and its dependencies can be swapped (a supply chain attack, like polyfill.io, where the project's new owner injected malware into more than 100,000 sites: [Sansec](https://sansec.io/research/polyfill-supply-chain-attack)).

### Security-driven development

- Security-driven development is first of all a philosophy of building software, and only then a set of techniques: an application is designed from the first day with the possible attacks on it in mind, and this never stops. In this book the term means the practice of designing the architecture of agent systems and writing their code on this basis.
- Security is not something external and not one more layer on top of a finished product. It is a property of how the product is built, in the same way as correctness. Developers, project managers and product owners all decide about it, with every feature, deadline and integration, whether they notice it or not. The opposite attitude is an anti-pattern: "security as an add-on" (ch. 12).
- Features come first in everybody's mind, and that is legitimate: nobody builds a product in order to secure it. Security-driven development does not reverse this order. It adds a question to the work on the feature, at the moment when the answer is still cheap.
- The objection that security only complicates the logic is partly right, and the book should not hide it: confirmations, checks and separate agents cost time, money and convenience. On the other side:
  - Many of the measures are also good engineering. A narrow agent, a tool with a fixed input and output and a limit on steps are easier to test, to debug and to predict.
  - Many security rules are business rules that nobody has written down, such as who may receive a refund and how much an agent may spend.
  - Where a measure really costs something, the possible harm decides whether it is worth it, and the product owner takes part in that decision.
- Coding agents lower the cost of protection. Validation, narrow tools, policy checks and attack tests are routine code that an agent writes quickly, so "we have no time for security" loses much of its force. What does not become cheaper:
  - The decision. Which harm is unacceptable and which rule applies is known by the team, not by the agent.
  - The verification. Agents do not write secure code by themselves: in Veracode's tests of many models, about 44% of the tasks produced code with a known vulnerability, hardly better than a year before ([Veracode, July 2026](https://www.veracode.com/blog/2026-genai-code-security-report-ai-risk); a vendor of security testing). And an agent can weaken a check in order to finish its task (ch. 4a). Security therefore has to be asked for explicitly, with rules and criteria (cookbook), and the result is checked by tests and review that the writing agent does not control.
- Make the secure way the easiest one. The established term is *paved road*: libraries, tools and processes close to the developers' work with which they build secure things by default; the concept was popularized by Netflix ([D'mello, 2024](https://www.oreilly.com/library/view/97-things-every/9781098152161/ch31.html)). For agent systems this means templates with a closed agent, ready-made closed tools, a policy check that is already connected and safe default limits. A coding agent benefits as well, because it builds on what it finds in the project.
- Protection also makes features possible. Nobody lets an agent pay out money on the strength of a prompt; with a limit in code and a confirmation above a threshold, the feature can be released.
- What changes in the thinking: next to "what should this do?" stands the question "what can somebody make it do?". It is asked for every feature, not once per project.
- What follows for the architecture: the risks decide how the system is divided, which design patterns are used (ch. 6 and 12a), and that input, logic and output of every agent and tool are controlled (closed agent and closed tool, ch. 12).
- What follows for daily work: it starts on day one and continues in operation, because the system, its tools and the attacks keep changing (ch. 16 and 17).
- What it means in practice, by stage:

  | Stage | Question | Result |
  | --- | --- | --- |
  | Idea | What must never happen? | a list of harms, agreed with the product owner |
  | Design | How could each of them be brought about? | data flows, narrow agents, places for the checks (ch. 12a) |
  | Each feature | How can this feature be abused? | an abuse case and an attack test before the code |
  | Review | Which anti-pattern is this? | a finding is fixed or the feature is not merged (ch. 12) |
  | Release | What can go wrong on the first day? | low limits, monitoring, a tested kill switch (ch. 8 and 16) |
  | Operation | What has changed since the last check? | a new check on every change, incidents turned into tests (ch. 16 and 17) |

  Each stage has a product, so that the philosophy can be verified and does not remain a statement of intent.
- The idea has established names. CISA calls it Secure by Design: customer security is a core business requirement and not only a technical feature, and it is applied in the design phase ([CISA](https://www.cisa.gov/securebydesign)). NIST notes that few development models address security in detail, so the practices have to be integrated into each one ([NIST SSDF](https://csrc.nist.gov/pubs/sp/800/218/final)).
- One technique that turns the philosophy into a habit is borrowed from test-driven development: there the test comes before the code. In security-driven development the question "how could this be abused?" comes before the feature. A similar practice has been described for web applications as security test-driven development ([Boström, 2017](https://blog.crisp.se/2017/03/20/gustavbostrom/security-test-driven-development-spreading-the-std-virus)).
- The cycle for each new ability of an agent:
  1. Write the abuse case in one sentence: "a customer's email makes the bot refund somebody else's order".
  2. Turn it into a test that attacks the system, and see it succeed or see that nothing prevents it.
  3. Build the control in code: rights, a closed tool, a policy check (ch. 12a).
  4. The attack fails, and the test stays in CI for good.
  5. Only now build the ability itself further.
- What is different for agents: the model does not behave the same way every time. A test of a control in code ("the tool refuses a foreign order number") has to pass always. A test of the model's behavior is run several times and compared with a threshold (ch. 17). Controls that matter belong in the first group.
- What makes it a routine and not a slogan: "abuse case written, attack test in CI" is part of the definition of done, a feature without it is not finished, and somebody on the team is responsible for it.
- Limits:
  - Tests show that a hole exists, not that none exists. Design review and red teaming remain necessary.
  - "Security first" does not mean every control for every system. The effort depends on the possible harm (ch. 12a); a read-only assistant over public documents needs less than a bot that pays money. What must not be skipped is the question itself.

### Traditional security still applies

Defenses against AI attacks don't replace classic application security; they work alongside it. The essentials (in detail, a topic for a separate book):

- Supply chain: pinned dependency versions (lock files), vulnerability scanning of libraries (SCA), package provenance checks.
- Code: review, static and dynamic analysis (SAST, DAST), input validation.
- Access: least privilege, secrets management (vault, rotation), network segmentation.
- Operations: timely updates, logging, backups.

**Where to look:** [OWASP Top 10](https://owasp.org/www-project-top-ten/) (web), [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) (chapter 18), [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/), [NIST SSDF (SP 800-218)](https://csrc.nist.gov/pubs/sp/800/218/final) for secure development practices, [SLSA](https://slsa.dev/) for supply chain protection.

A guide to agent development practices: [OWASP Securing Agentic Applications Guide 1.0](https://genai.owasp.org/resource/securing-agentic-applications-guide-1-0/).

- Prompts as a defense layer — separate chapter 11a.

### Hidden text on web pages: remove it before the agent reads it

- Rule: the agent gets only what a human visitor would see. Ordinary code renders the page and drops invisible text before anything enters the context; no AI is involved in the decision.
- What to drop: text positioned far off-screen, one-pixel or clipped blocks, `display:none` and `visibility:hidden`, zero opacity, text in the background color, microscopic fonts. Off-screen and one-pixel text has been used in a real campaign (GEO poisoning, ch. 3; [Unit 42](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-08-malicious-IDPI-for-GEO-Promoting-Casino-Websites.txt)).
- For an injection scanner such text is a red flag, but not proof of an attack: off-screen positioning, one-pixel blocks and clipping are also standard ways to give text to screen readers only ([WebAIM](https://webaim.org/techniques/css/invisiblecontent/)). An honest label is usually a word or two, such as "Search"; whole paragraphs with links are suspicious.
- Honest labels can be dropped too: only the agent's copy is cleaned and the site does not change, so screen reader users are unaffected. The cost is that the agent loses some icon labels, which matters more for an agent that operates the page than for one that only reads it.
- Rendering runs the page's own scripts, so do it in an isolated browser without the user's sessions or access to the internal network.
- Limits: the same advertising in visible text passes the filter, and a site can serve agents a different page than it serves people. The page therefore stays an untrusted source.

### The coding agent as a design reviewer

- Agent applications are often built with a coding agent. Give that agent the security rules for the system it is building, so that it notices a problem while the design is still cheap to change: a lethal trifecta that is forming, a place where a stranger's text enters, an agent that can do everything.
- What it should look for on every change that touches agents, tools, data sources, memory or permissions:
  - which of the three trifecta links each agent has, directly and through tools, stores and other agents (ch. 3);
  - every field a stranger can write to, and where that text ends up;
  - tools that change something, and which code checks them;
  - signs of the anti-patterns in ch. 12, above all the god agent.
- Write rules as stop conditions, not as wishes. "Do not add a tool that sends data out to an agent that reads external text; stop and ask" can be followed and checked, "pay attention to security" cannot. In a study of rule files for coding agents, every rule that helped by itself was a prohibition and every rule that hurt was a positive directive ([Zhang et al.](https://arxiv.org/abs/2604.11088)). Caveat: the study measured solved programming tasks, not security.
- Keep the file short and specific; the OpenSSF guide recommends this and advises against "act as a security expert" prompts. It does recommend asking the assistant to review its own answer and improve it ([OpenSSF](https://best.openssf.org/Security-Focused-Guide-for-AI-Code-Assistant-Instructions)). The guide covers secure code in general, not the design of agents, so the rules above have to be added.
- Ask for the review in a separate session with a neutral question ("list the paths on which a stranger's text reaches a tool that changes something"), because the session that wrote the design tends to defend it (sycophancy, ch. 4a).
- Limits:
  - The instruction is a request to the model, not a boundary (ch. 11a). It finds problems early; the trifecta check in CI (ch. 17) and the owner's approval decide.
  - "No problems found" is not evidence of safety.
  - The rule file is part of the control plane: whoever changes it switches the reviewer off. The agent does not edit it, and changes go through owner review (ch. 8).
- A ready text to start from: cookbook, "Security rules for the agent that builds agents".
