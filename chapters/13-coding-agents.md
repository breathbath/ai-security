---
title: "Coding agent security"
chapter: "13"
part: "Part IV. Application areas"
---
# 13. Coding agent security

Coding agents read, write and run code with the developer's permissions, which makes them a powerful target. This chapter covers how to isolate them and the attacks specific to them.

## Outline

- Your own MCP server under a separate OS user, connected via localhost (not stdio). The server holds the keys and runs the commands; the agent only gets the results.
- The agent's user has no sudo and no access to the server's folder; don't rely solely on Claude Code's built-in sandbox.
- Layers: 1) the agent has no accessible secrets — the server's tools use them for specific actions; 2) output filtering (masking strings that look like secrets); 3) an allowlist of actions, e.g. CloudWatch logs, reading Kubernetes resources, no tool that hands out keys; monitoring with plain code on the server; later, confirmation via an external channel, e.g. a Telegram bot.
- Build up layer by layer rather than closing everything at once.

### Attacks specific to coding agents

The risks are mostly the same as in OWASP ASI, but these variants are worth knowing:

1. Project configs: a third-party repository contains an MCP config, hooks, rules (CLAUDE.md, .cursorrules). The agent picks them up, and an MCP server is a command on your machine: open the project and someone else's code runs (RCE via MCP config). Defense: confirm new configs from the project; third-party repositories only in a sandbox.
2. Poisoning the environment so that allowlisted commands (e.g. git) do something harmful (CVE-2026-22708 in Cursor).
3. Injection via issues: malicious issues, through the GitHub MCP server, made the agent exfiltrate data from private repositories.

- Third-party code also means vendor/ and node\_modules inside your own repository.
- The "do you trust this project?" dialog = the "enable macros" button: people click it out of routine.
- Setup: the agent in a container without keys; the SSH key outside, in a proxy; the agent gets a narrow tool (e.g. "read logs").
- Lethal trifecta (ch. 3): cut the outbound channel — an allowlist of outbound addresses.
