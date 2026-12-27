---
title: "MCP security"
chapter: "14"
part: "Part IV. Application areas"
---
# 14. MCP security

[MCP](https://modelcontextprotocol.io/specification/2025-06-18) connects agents to external tools and data, so each MCP server becomes part of the agent's attack surface.

## Outline

- Authorization via OAuth ([MCP authorization spec](https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization)).
- Tokens ([MCP security best practices](https://modelcontextprotocol.io/specification/2025-06-18/basic/security_best_practices): token passthrough, confused deputy).
- Connecting remote servers.

### A hostile repository attacks through the Git server

- The risk: an MCP server for Git runs the `git` program inside a repository that the agent chose. A repository's own configuration can name programs that Git starts. If the server does not override these settings, opening someone else's repository runs their code with the rights of the server. The model decides nothing here, so no prompt injection is needed and no instruction to the model helps.
- What has happened: in `mcp-server-git` before version 2026.11.11, even read-only tools such as `git_status` could start a program named in the repository's `.git/config`. It ran as the user of the server and inherited its environment, including credentials passed to it; the tool output could look normal ([GitHub advisory](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-6hqx-gqrx-c5r2)). On 5 December 2026, release 2.7.0 of the MCP reference servers fixed 32 further advisories, 5 of them critical. All five concern the Git server, among them programs started from a repository's configuration through filters, GPG settings and submodules ([release notes](https://github.com/modelcontextprotocol/servers/releases)). These are reported vulnerabilities; the sources describe no real attack that used them.
- Lesson: "read-only" describes what a tool is meant to do, not what the program behind it can start. The November fix was followed by further ways to the same result, so a patch alone is not the boundary.
- Recommended protection:
  - Upgrade to `mcp-server-git` 2026.12.5 or later and pin the version. Check the copies that actually run, on workstations, in CI images and in desktop clients, and restart them ([DeepInspect](https://www.deepinspect.ai/blog/mcp-servers-v270-2026-12-5-security-release-repository-trust-boundary), a vendor of agent security).
  - The November advisory lists no CVE ([GitHub advisory](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-6hqx-gqrx-c5r2)), so a scanner that matches only CVE numbers cannot report it. Compare installed versions with the project's advisories.
  - Open third-party repositories only in a disposable, isolated environment without secrets (ch. 13), also after the upgrade.
  - Do not pass credentials to the Git server through its environment when it only reads local repositories: code that breaks in inherits them.
  - Limit the server to named directories by operating system permissions, not only by its own path check: the same release also fixed bypasses of the filesystem server's read-only option ([release notes](https://github.com/modelcontextprotocol/servers/releases)).
