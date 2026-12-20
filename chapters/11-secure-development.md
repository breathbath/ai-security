---
title: "Secure agent development practices (OWASP \"Securing Agentic Applications\")"
chapter: "11"
part: "Part III. Defense"
---
# 11. Secure agent development practices (OWASP "Securing Agentic Applications")



## Outline

**Core principle: no single practice is an ultimate defense.** Each one reduces risk only partially, so they work only together, in layers (defense in depth). Deterministic code is the most predictable layer, but it isn't absolute either: it checks only what was anticipated, can contain bugs itself, and its dependencies can be swapped (a supply chain attack, like polyfill.io, where the project's new owner injected malware into more than 100,000 sites: [Sansec](https://sansec.io/research/polyfill-supply-chain-attack)).

### Traditional security still applies

Defenses against AI attacks don't replace classic application security; they work alongside it. The essentials (in detail, a topic for a separate book):

- Supply chain: pinned dependency versions (lock files), vulnerability scanning of libraries (SCA), package provenance checks.
- Code: review, static and dynamic analysis (SAST, DAST), input validation.
- Access: least privilege, secrets management (vault, rotation), network segmentation.
- Operations: timely updates, logging, backups.

**Where to look:** [OWASP Top 10](https://owasp.org/www-project-top-ten/) (web), [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) (chapter 18), [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/), [NIST SSDF (SP 800-218)](https://csrc.nist.gov/pubs/sp/800/218/final) for secure development practices, [SLSA](https://slsa.dev/) for supply chain protection.

A guide to agent development practices: [OWASP Securing Agentic Applications Guide 1.0](https://genai.owasp.org/resource/securing-agentic-applications-guide-1-0/).

- Prompts as a defense layer — separate chapter 11a.
