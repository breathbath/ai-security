---
title: "Foundations and threat modeling"
chapter: "1"
part: "Part I. Foundations"
---
# 1. Foundations and threat modeling

Terminology, trust boundaries, and how to find the dangerous spots in your own system: the [STRIDE](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats) and [MAESTRO](https://cloudsecurityalliance.org/blog/2025/02/06/agentic-ai-threat-modeling-framework-maestro) methodologies.

## Outline

### Parallels with traditional security

Almost every defense for AI agents is an adaptation of a traditional technique, but the root of the problem is new: a model has no separation between commands and data. SQL injection has [parameterized queries](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html), which solve it completely; prompt injection has no such solution, and model behavior is probabilistic ([UK NCSC](https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection)).

| Traditional security | AI agents |
| --- | --- |
| SQL injection, XSS | Prompt injection; [indirect injection](https://arxiv.org/abs/2302.12173) = stored XSS |
| [Confused deputy](https://en.wikipedia.org/wiki/Confused_deputy_problem), least privilege | Agent with a broad token ([ASI03](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/)) — user's own permissions, short-lived tokens |
| "Never trust the client", backend validation | Agent as a client; permissions are checked by the tools, not by the prompt |
| Supply chain attack ([polyfill.io](https://sansec.io/research/polyfill-supply-chain-attack)) | Swapped MCP servers, [rug pull](https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks), [backdoor in model weights](https://arxiv.org/abs/2401.05566) |
| CSP, output escaping | Domain allowlist for links and images in model output |
| Taint tracking | Data provenance labels ([CaMeL](https://arxiv.org/abs/2503.18813), custom scheme) |
| Fail closed | Plan check rejects the action when the check itself fails |
| Sandboxes, containers | Sandbox for coding agents |
| mTLS, signing, nonces between microservices | Securing inter-agent communication ([ASI07](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/)) |
| Circuit breaker, kill switch | Agent containment mechanisms |
| Social engineering | Deceiving people through an agent ([ASI09](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/)) |
| Web form field validation | Strict validation of tool arguments |

### Start with the use case: general-purpose or narrow agent

How well an agent can be protected depends first on what it is for.

- A general-purpose assistant or coding agent has to handle anything: read any page, run commands, open links, use private files. All three parts of the lethal trifecta (ch. 3) are part of the product, so defenses can reduce the risk but not remove it.
- A narrow agent has a known task, so it is known in advance which data and which ways out it needs. Everything else can be removed.
- Research supports this split: the authors of the design patterns paper consider it unlikely that general-purpose agents can give reliable safety guarantees as long as they rely on current language models, while application-specific agents can be secured through system design ([Beurer-Kellner et al.](https://arxiv.org/html/2506.08837)).
- User expectations help. Someone writing to a support bot does not expect it to browse websites, open links or send data elsewhere, so removing these abilities costs almost nothing in convenience.
- Example, a support bot: no web access, no code execution; tools only for the current user's orders; links only to the company's own pages, inserted by code; no external images; critical actions confirmed by the user on a page that the server generates.
- Narrow does not mean safe by itself. A support bot still sees private data and reads text written by strangers, such as reviews, emails and order notes. It becomes defensible because its limits can be strict, not because it is small.
- Practical rule: do not take a general-purpose agent and forbid things one by one. Start from the task with no abilities at all and add only what the task needs. Where one agent would need everything, split it into several narrow ones (ch. 3).
- When a general-purpose agent is unavoidable, separate by session: private data in one, unknown content in another (ch. 9 and 13).
- Open question: how much convenience does principled protection really cost? CaMeL solves 77% of the tasks in a benchmark with provable security, against 84% for an undefended system ([Debenedetti et al.](https://arxiv.org/abs/2503.18813)). That gap is smaller than the common argument "secure means useless" suggests, but a benchmark is not everyday use.
