---
title: "Secure agent development practices (OWASP \"Securing Agentic Applications\")"
chapter: "11"
part: "Part III. Defense"
status: "Not started"
---
# 11. Secure agent development practices (OWASP "Securing Agentic Applications")

**Core principle: no single practice is an ultimate defense.** Each one reduces risk only partially, so they work only together, in layers (defense in depth). Deterministic code is the most predictable layer, but it isn't absolute either: it checks only what was anticipated, can contain bugs itself, and its dependencies can be swapped (a supply chain attack, like polyfill.io).

## Traditional security still applies

Defenses against AI attacks don't replace classic application security; they work alongside it. The essentials (in detail, a topic for a separate book):

- Supply chain: pinned dependency versions (lock files), vulnerability scanning of libraries (SCA), package provenance checks.
- Code: review, static and dynamic analysis (SAST, DAST), input validation.
- Access: least privilege, secrets management (vault, rotation), network segmentation.
- Operations: timely updates, logging, backups.

**Where to look:** OWASP Top 10 (web), OWASP ASVS (chapter 18), OWASP Cheat Sheet Series, NIST SSDF (SP 800-218) for secure development practices, SLSA for supply chain protection.

A guide to agent development practices. Chapter to come.

- Prompts as a defense layer — separate chapter 11a.
