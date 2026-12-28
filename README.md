# AI Agent Security — a Textbook

**Approach:** claims rest on published sources: research papers, security standards, provider documentation and reports of real attacks.

## Who this book is for

The book is for people who build AI agents or use them in their work and who are not security experts. It also covers applications that use a language model without being agents, because the basic weaknesses are the same ([chapter 1](chapters/01-foundations.md#applications-with-a-language-model-and-agents)). Terms are explained, and examples come from practice: a support bot, a coding agent. The tone is not academic.

- **Developers who build agents** learn which decisions make an agent defensible and how to put them into code.
- **Developers who work with coding agents** learn what such an agent can be tricked into and how to instruct, restrict and check it.
- **People who decide about agents or use them**, such as product owners and team leads, learn which questions to ask before an agent receives access to data and tools. The introductions of the chapters and the descriptions of real cases need no programming knowledge.
- **Security specialists** who are new to AI find out which of their methods carry over to agents and where agents are different.

Readers should know roughly how a web application works. Knowledge of security or of machine learning is not required. [Chapter 1](chapters/01-foundations.md#how-the-book-is-built-and-how-to-read-it) suggests an order of reading for each group.

## Why this book

AI agent security is a new field, and what is known about it is scattered across papers, vendor blogs and conference talks. The first goal of this book is to capture that knowledge in one place and keep it current, as a backup of what the field has learned so far.

The second goal is to draw attention to the risks. Many people adopt agents without much thought: they are impressed by the speed and convenience and rarely stop to ask what could go wrong or how an agent could be attacked. The technology is moving faster than most people can follow. Attackers are catching up, and once they build good tools, those who rely on agents most carelessly will be the first targets. The absence of major incidents today is not proof of safety: the breaches that have already happened show that even well-defended companies are not ready for this technology.

The third goal, and the main focus, is practical defense. Much of today's discussion describes threats; far less explains what to do about them. Defense patterns exist, but there is little guidance on how to apply them in practice. This book names the threats and risks, but concentrates on concrete tools, methods and practices, including training the people who build and use agents.

## The central idea: security-driven development

People build software for what it does. On the first day a team thinks about the business logic and the features, and rightly so: that is why the product exists. Security usually appears as something the logic does not need and that at some point makes it more complicated.

This book does not ask to put security above the product. It suggests one additional question from the first day on. Next to "what should this do?" stands "what can somebody make it do?" Asked early, the question costs little and shapes the design; asked after the launch, it can mean rebuilding the system. We call this way of working security-driven development, and it runs through the whole book.

It serves the business logic instead of competing with it. "A refund goes only to the customer who paid" is a business rule and a security rule at the same time. An agent that breaks it does not work correctly, whether an attacker or its own mistake was the cause.

The price of the question has also fallen. Much code is now written with coding agents, and the same agent that writes a feature can write the check, the narrow tool and the attack test for it. What remains for people is to decide what must never happen and to verify the result.

The parts of the book follow from it:

- **Threats** show what somebody can make an agent do.
- **Defense and architecture** show how to design the system so that it cannot be made to do it, or so that little happens if it is.
- **Operations and testing** show how to keep asking the question while the system, its tools and the attacks change.
- **The cookbook** turns the answers into steps for daily work.

The practice itself is described in [chapter 11](chapters/11-secure-development.md), its opposites, "deferred security" and "security as an add-on", in [chapter 12](chapters/12-insecure-defenses.md).

## What makes this book different

- **A living book.** It is never finished. AI agent security changes every month: new attacks, new research, new defenses from model providers. When new information appears, the relevant chapters are updated quickly, so the book reflects the current state of the field rather than a snapshot from the day it was published.
- **Written together with an AI agent.** The book is written in collaboration with an AI agent. This is not "write me a chapter" generation: every topic is worked through in brainstorming sessions where ideas are questioned, weak arguments are challenged and claims are checked against sources before anything is written down. The agent helps with research, drafting and translation, and keeps the repository up to date. The author decides what goes into the book and reviews the result. A book about AI agent security is itself a working example of a human and an agent writing together.

Key terms are collected in the [glossary](GLOSSARY.md); every source is listed in [SOURCES.md](SOURCES.md).

## Contents

### Part I. Foundations

- [Ch. 1. Foundations](chapters/01-foundations.md)
- [Ch. 1a. Why agents are at risk: two root causes](chapters/01a-root-causes.md)
- [Ch. 1b. Threat modeling: from the use case to a defensible design](chapters/01b-threat-modeling.md)
- [Ch. 2. Thinking traps: defense anti-patterns](chapters/02-thinking-traps.md)

### Part II. Threats

- [Ch. 3. OWASP risks: LLM applications and agents](chapters/03-owasp-risks.md)
- [Ch. 4. Threats to agents and mitigations (OWASP "Agentic AI — Threats and Mitigations")](chapters/04-agentic-threats.md)
- [Ch. 4a. Model behavior risks](chapters/04a-model-behavior-risks.md)
- [Ch. 4b. Training-related model risks](chapters/04b-training-risks.md)
- [Ch. 4c. Reconnaissance through the agent](chapters/04c-reconnaissance.md)
- [Ch. 4d. Injections that copy themselves](chapters/04d-self-replicating-injections.md)
- [Ch. 4e. Notes the agent writes for itself](chapters/04e-self-written-context.md)
- [Ch. 4f. When a test does not show what the agent will do](chapters/04f-tests-that-mislead.md)
- [Ch. 4g. Forgotten agents: the end of the life cycle](chapters/04g-forgotten-agents.md)
- [Ch. 4h. The weaker model in the background](chapters/04h-forced-fallback.md)
- [Ch. 4i. The unsafe harness: holes in the program around the model](chapters/04i-unsafe-harness.md)
- [Ch. 4j. The agent under your name: access to other processes](chapters/04j-access-to-other-processes.md)
- [Ch. 4k. The right harness in the wrong place](chapters/04k-harness-in-the-wrong-place.md)

### Part III. Defense

Defense is organized by what is being protected: model behavior (chapters 5–6), actions and tools (7–8), data (9), secrets and infrastructure (10); general practices and common implementation mistakes are chapters 11–12. Chapter 12a puts the pieces together: how to design an agent application from scratch.

- [Ch. 5. Defenses on the model provider's side](chapters/05-provider-defenses.md)
- [Ch. 6. Prompt injection defense patterns and CaMeL](chapters/06-prompt-injection-patterns.md)
- [Ch. 7. The "plan + tool + human" scheme](chapters/07-plan-tool-human.md)
- [Ch. 8. Agent containment mechanisms](chapters/08-containment.md)
- [Ch. 8a. Agent hardening: removing what the task does not need](chapters/08a-agent-hardening.md)
- [Ch. 9. Data protection](chapters/09-data-protection.md)
- [Ch. 10. Secrets and infrastructure](chapters/10-secrets-infrastructure.md)
- [Ch. 11. Secure agent development practices (OWASP "Securing Agentic Applications")](chapters/11-secure-development.md)
- [Ch. 11a. Secure Prompting](chapters/11a-secure-prompting.md)
- [Ch. 11b. Instructing a coding agent to write secure code](chapters/11b-instructing-coding-agents.md)
- [Ch. 12. Insecure ways to implement defenses](chapters/12-insecure-defenses.md)
  - Anti-patterns, that is, mistakes to avoid: "God agent", "Swiss Army knife", "Open-ended tool", "Open-ended agent", "Ultimate prompt security", "Bomb in the safe", "AI security superbrain", "Agent telegraph", "Undercover agent", "Poisoned well", "Agent keymaster", "Gift horse", "Approval avalanche", "Self-leashed agent", "Sky's the limit", "Noisy neighbor", "Dev harness in prod", "Deferred security", "Security as an add-on"
  - Anti-patterns of coding agents: "Developer's twin", "Path to production", "Shell without a sandbox", "Unreviewed merge", "Trusted repository content"
- [Ch. 12a. Secure architecture: designing an agent application from scratch](chapters/12a-secure-architecture.md)

### Part IV. Application areas

- [Ch. 13. Coding agent security](chapters/13-coding-agents.md)
- [Ch. 14. MCP security](chapters/14-mcp.md)
- [Ch. 15. RAG security risks](chapters/15-rag.md)

### Part V. Operations

- [Ch. 16. Monitoring and incident response](chapters/16-monitoring.md)
- [Ch. 16a. Agents as intruders: from outside and from inside](chapters/16a-agents-as-intruders.md)

### Part VI. Testing and evaluation

- [Ch. 17. Agent security testing and auditing](chapters/17-testing-audit.md)

### Part VII. Requirements and regulation

- [Ch. 18. Application security requirements (OWASP ASVS)](chapters/18-asvs.md)
- [Ch. 19. Regulation](chapters/19-regulation.md)

### Part VIII. Cookbook: a practical guide for developers

- [Cookbook: a practical guide for developers](chapters/20-cookbook.md)

### Part IX. Self-assessment

- [Ch. 21. Security questionnaire for LLM applications, production agents and coding agents](chapters/21-security-questionnaire.md)
