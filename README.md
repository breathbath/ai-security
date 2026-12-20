# AI Agent Security — a Textbook

**Who it is for:** developers and users of AI agents who are not security experts. Every term is explained, and examples come from practice (a support bot, a coding agent), without academic tone or needless complexity.

**Approach:** claims rest on sources (OWASP, papers, provider documentation). The text is a working draft written as concise theses rather than prose; chapters are marked with their status and are expanded over time.

Key terms are collected in the [glossary](GLOSSARY.md).

## Contents

Statuses: **Studied** · **In progress** (some parts covered, some not) · **Not started**.

### Part I. Foundations

- [Ch. 1. Foundations and threat modeling](chapters/01-threat-modeling.md) — Not started
- [Ch. 2. Thinking traps: defense anti-patterns](chapters/02-thinking-traps.md) — In progress (draft)

### Part II. Threats

- [Ch. 3. OWASP risks: LLM applications and agents](chapters/03-owasp-risks.md) — In progress: agents ASI01–ASI10 studied, LLM Top 10 not started
- [Ch. 4. Threats to agents and mitigations (OWASP "Agentic AI — Threats and Mitigations")](chapters/04-agentic-threats.md) — Not started
- [Ch. 4a. Model behavior risks](chapters/04a-model-behavior-risks.md) — Studied
- [Ch. 4b. Training-related model risks](chapters/04b-training-risks.md) — Not started (draft exists)

### Part III. Defense

Defense is organized by what is being protected: model behavior (chapters 5–6), actions and tools (7–8), data (9), secrets and infrastructure (10); general practices and common implementation mistakes are chapters 11–12.

- [Ch. 5. Defenses on the model provider's side](chapters/05-provider-defenses.md) — In progress
- [Ch. 6. Prompt injection defense patterns and CaMeL](chapters/06-prompt-injection-patterns.md) — In progress: Action-Selector, Plan-Then-Execute, LLM Map-Reduce, Dual LLM, Code-Then-Execute studied; CaMeL and Context-Minimization not started (section 6.6 is a placeholder)
- [Ch. 7. The "plan + tool + human" scheme](chapters/07-plan-tool-human.md) — In progress (concept)
- [Ch. 8. Agent containment mechanisms](chapters/08-containment.md) — In progress: list exists, detailed analysis not started
- [Ch. 9. Data protection](chapters/09-data-protection.md) — Not started
- [Ch. 10. Secrets and infrastructure](chapters/10-secrets-infrastructure.md) — Not started
- [Ch. 11. Secure agent development practices (OWASP "Securing Agentic Applications")](chapters/11-secure-development.md) — Not started
- [Ch. 11a. Secure Prompting](chapters/11a-secure-prompting.md) — In progress (draft)
- [Ch. 12. Insecure ways to implement defenses](chapters/12-insecure-defenses.md) — In progress (draft)

### Part IV. Application areas

- [Ch. 13. Coding agent security](chapters/13-coding-agents.md) — In progress
- [Ch. 14. MCP security](chapters/14-mcp.md) — Not started
- [Ch. 15. RAG security](chapters/15-rag.md) — Not started

### Part V. Operations

- [Ch. 16. Monitoring and incident response](chapters/16-monitoring.md) — Not started (draft theses exist)

### Part VI. Testing and evaluation

- [Ch. 17. Agent security testing and auditing](chapters/17-testing-audit.md) — In progress (draft)

### Part VII. Requirements and regulation

- [Ch. 18. Application security requirements (OWASP ASVS)](chapters/18-asvs.md) — Not started
- [Ch. 19. Regulation](chapters/19-regulation.md) — Not started

### Part VIII. Cookbook: a practical guide for developers

- [Cookbook: a practical guide for developers](chapters/20-cookbook.md) — In progress (draft)
