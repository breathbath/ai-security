# Notes

Ideas and decisions that do not belong to a single chapter.

## 2026-12-25: structure of the book, one chapter per risk

**Decision by the author:** the core of the book is built around risks. Each chapter covers one risk, vulnerability or problem and contains everything about it. At the end, the recommendations of all chapters are summed up as a recipe for secure AI development.

**Sections of every risk chapter, in this order:**

1. The risk: what it is, how it works, what harm it does, how to recognize it in one's own system.
2. What has happened: real cases with sources; demonstrations by researchers are labeled as such; if no case is known, the text says so.
3. Protection: the measures and their limits.
4. In practice: architecture (how to plan it), tools (what enforces and checks it), agent (instructions for the coding agent), control (what the person reviews).

**Proposed table of contents** (the assignment of existing material in brackets):

- Part I. Foundations
  - 1. Security-driven development: the central idea (README, ch. 11)
  - 2. How agent systems differ, and how to find the risks in one's own system: threat modeling, lethal trifecta, operational harm (ch. 1, 3)
- Part II. Risks, one chapter each
  - 3. Prompt injection, direct, indirect and stored (ASI01, ch. 5, 6)
  - 4. Data theft (lethal trifecta, ch. 9)
  - 5. Harmful actions: deleting, paying, sending (ASI02, ch. 7)
  - 6. Excessive rights: god agent, confused deputy (ASI03)
  - 7. Poisoned memory and dormant injection (ASI06, ch. 9)
  - 8. Poisoned knowledge bases (ch. 15)
  - 9. Compromised components: MCP servers, skills, models (ASI04, ch. 4b, 14)
  - 10. Unwanted code execution (ASI05)
  - 11. Infection between agents and cascading failures (ASI07, ASI08)
  - 12. Leaked secrets (ch. 10)
  - 13. The agent's own errors: overreach, goal drift, reward hacking, concealment (ASI10, ch. 4a)
  - 14. Misplaced trust of people: false claims, sycophancy, approval fatigue (ASI09, ch. 2, 4a)
  - 15. Runaway cost (denial of wallet, ch. 12)
  - 16. Failures nobody notices: missing or disabled monitoring (ch. 8, 16)
- Part III. Areas with their own rules
  - 17. Coding agents (ch. 13)
  - 18. Attackers who use AI agents
- Part IV. The recipe for secure AI development
  - 19. Architecture from scratch (ch. 12a)
  - 20. Anti-patterns to recognize (ch. 2, 12)
  - 21. Building with coding agents: instructions and control points (ch. 11a, 11b)
  - 22. Testing, monitoring and response as a routine (ch. 16, 17)
  - 23. The recipe: all recommendations by project stage (ch. 20)
- Appendices: mapping to the OWASP lists, requirements and regulation (ch. 18, 19), glossary, sources

**Problem to solve:** many measures protect against several risks (least privilege, policy check, isolation, closed tools). If each chapter explains them in full, the book repeats itself and the copies drift apart. Proposal: a measure is explained once, in the chapter of the risk it matters most for or in Part IV; other chapters say in one or two sentences what it does against their risk and link to it.

**Open questions:**

- Is the list of risks complete, and are any two of them really one?
- Do coding agents get their own part, or does each risk chapter have a paragraph about them?
- The OWASP entries lose their role as the outline of the book. The mapping in the appendix keeps the book usable for readers who come from OWASP.

**Order of the work:** the restructuring moves almost every file, so it starts from a main branch without other open changes and is done in its own pull request, without changing the content at the same time. New content follows afterwards.
