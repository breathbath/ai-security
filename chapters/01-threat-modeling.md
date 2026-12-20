---
title: "Foundations and threat modeling"
chapter: "1"
part: "Part I. Foundations"
status: "Not started"
---
# 1. Foundations and threat modeling

Terminology, trust boundaries, and how to find the dangerous spots in your own system: the STRIDE and MAESTRO methodologies. Chapter to come.

## Parallels with traditional security

Almost every defense for AI agents is an adaptation of a traditional technique, but the root of the problem is new: a model has no separation between commands and data. SQL injection has parameterized queries, which solve it completely; prompt injection has no such solution, and model behavior is probabilistic.

| Traditional security | AI agents |
| --- | --- |
| SQL injection, XSS | Prompt injection; indirect injection = stored XSS |
| Confused deputy, least privilege | Agent with a broad token (ASI03) — user's own permissions, short-lived tokens |
| "Never trust the client", backend validation | Agent as a client; permissions are checked by the tools, not by the prompt |
| Supply chain attack (polyfill.io) | Swapped MCP servers, rug pull, backdoor in model weights |
| CSP, output escaping | Domain allowlist for links and images in model output |
| Taint tracking | Data provenance labels (CaMeL, custom scheme) |
| Fail closed | Plan check rejects the action when the check itself fails |
| Sandboxes, containers | Sandbox for coding agents |
| mTLS, signing, nonces between microservices | Securing inter-agent communication (ASI07) |
| Circuit breaker, kill switch | Agent containment mechanisms |
| Social engineering | Deceiving people through an agent (ASI09) |
| Web form field validation | Strict validation of tool arguments |
