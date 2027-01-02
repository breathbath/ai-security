---
title: "MCP security"
chapter: "12"
part: "Part II. Risks and vulnerabilities"
---
# 12. MCP security

[MCP](https://modelcontextprotocol.io/specification/2025-06-18) connects agents to external tools and data, so each MCP server becomes part of the agent's attack surface.

## Outline

- Authorization via OAuth ([MCP authorization spec](https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization)).
- Tokens ([MCP security best practices](https://modelcontextprotocol.io/specification/2025-06-18/basic/security_best_practices): token passthrough, confused deputy).
- Connecting remote servers.

### A hostile repository attacks through the Git server

- The attacker's view:
  - *Goal:* run code on a developer's computer, because source code, keys and access to further systems are within reach there.
  - *What the attacker sees:* an agent that is asked to "look into this project" calls Git on the folder without wondering where it came from. Git obeys settings stored inside that folder.
  - *What the attacker controls:* only the content of the folder. No access to the victim's computer and no influence on the model is needed.
  - *The path:* prepare a repository whose settings name a program, deliver it in a form that keeps the `.git` directory, and wait until a Git tool is called.
  - *What has to come together:* a vulnerable version of the server is installed, the prepared folder reaches the victim, and the agent points the server at it. If one of the three is missing, the attack fails. Each is therefore a place for a defense: upgrade, isolate material from outside, restrict the directories.
- Severity is not the same as risk. A critical rating describes the damage once the conditions are met; how likely they are to meet depends on one's own setup. The Git server has to be added to the agent deliberately, and an agent with a terminal can call Git without it. Whoever does not run the server is not affected by its flaws, although an agent that calls Git directly in an untrusted folder needs the same caution.
- The risk: an MCP server for Git runs the `git` program inside a repository that the agent chose. A repository's own configuration can name programs that Git starts. If the server does not override these settings, calling a Git tool on a prepared repository runs the attacker's code with the rights of the server. The model decides nothing here, so no prompt injection is needed and no instruction to the model helps.
- How the repository gets there: it is data the agent works on, not a dependency of the server. For the `.git/config` attack it has to arrive with its `.git` directory intact, for example in a project archive, a CI artifact, a backup, a shared network folder or a copied workspace. The Git documentation describes this as intended behavior and warns against running Git in a `.git` directory from an untrusted source ([Git documentation](https://git-scm.com/docs/git)). A plain `git clone` does not transfer this file, and GitHub's source ZIP does not contain it ([GitHub advisory](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-6hqx-gqrx-c5r2)). The principle resembles install scripts in npm packages (ch. 33): material from outside starts a program as a side effect of an ordinary step.
- Who is affected: whoever runs the server, whatever agent is connected to it. Coding agents are the typical case, because they work on repositories. The advisory names the same class of flaw in GitHub Copilot CLI (CVE-2026-45033), Goose (CVE-2026-72718) and Hermes Agent (CVE-2026-71963) ([GitHub advisory](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-6hqx-gqrx-c5r2)).
- What has happened: in `mcp-server-git` before version 2026.11.11, even read-only tools such as `git_status` could start a program named in the repository's `.git/config`. It ran as the user of the server and inherited its environment, including credentials passed to it; the tool output could look normal ([GitHub advisory](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-6hqx-gqrx-c5r2)). On 5 December 2026, release 2.7.0 of the MCP reference servers fixed 32 further advisories, 5 of them critical. All five concern the Git server, among them programs started from a repository's configuration through filters, GPG settings and submodules ([release notes](https://github.com/modelcontextprotocol/servers/releases)). These are vulnerabilities that were reported and fixed.
- Lesson: "read-only" describes what a tool is meant to do, not what the program behind it can start. The November fix was followed by further ways to the same result, so a patch alone is not the boundary.
- Recommended protection:
  - Upgrade to `mcp-server-git` 2026.12.5 or later and pin the version. Check the copies that actually run, on workstations, in CI images and in desktop clients, and restart them ([DeepInspect](https://www.deepinspect.ai/blog/mcp-servers-v270-2026-12-5-security-release-repository-trust-boundary), a vendor of agent security).
  - The November advisory lists no CVE ([GitHub advisory](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-6hqx-gqrx-c5r2)), so a scanner that matches only CVE numbers cannot report it. Compare installed versions with the project's advisories.
  - Open third-party repositories only in a disposable, isolated environment without secrets (ch. 33), also after the upgrade.
  - Do not pass credentials to the Git server through its environment when it only reads local repositories: code that breaks in inherits them.
  - Limit the server to named directories by operating system permissions, not only by its own path check: the same release also fixed bypasses of the filesystem server's read-only option ([release notes](https://github.com/modelcontextprotocol/servers/releases)).
