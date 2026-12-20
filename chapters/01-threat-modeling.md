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
