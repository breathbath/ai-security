---
title: "Coding agent security"
chapter: "13"
part: "Part IV. Application areas"
---
# 13. Coding agent security

Coding agents read, write and run code with the developer's permissions, which makes them a powerful target. This chapter covers how to isolate them and the attacks specific to them.

## Outline

- Your own MCP server under a separate OS user, connected via localhost (not stdio: with stdio the client launches the server as its own subprocess, per the [MCP specification](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports)). The server holds the keys and runs the commands; the agent only gets the results.
  - Localhost alone is not a boundary. Through DNS rebinding, a web page open in the developer's browser can send requests to a local MCP server. The specification therefore requires servers to validate the `Origin` header on every incoming connection and recommends binding only to 127.0.0.1 and authenticating all connections ([MCP specification](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports)).
  - Authentication matters for a second reason: any other process on the machine can reach a localhost port too. Give the agent its own token that permits only the server's narrow tools; it is not one of the keys the server guards.
  - Test it: a request with a foreign `Origin` header and a request without a token must both be rejected.
  - Trade-off: stdio opens no port, so a browser cannot reach it, but the server then runs with the agent's user rights and its keys are within the agent's reach. For a server that holds secrets, a separate user plus these checks is the better choice; for one without secrets, stdio is simpler.
- The agent's user has no sudo and no access to the server's folder; don't rely solely on Claude Code's built-in sandbox (it covers shell commands; hooks and local MCP servers run outside it with the user's access: [Claude Code docs](https://code.claude.com/docs/en/sandboxing)).
- Layers: 1) the agent has no accessible secrets — the server's tools use them for specific actions; 2) output filtering (masking strings that look like secrets); 3) an allowlist of actions, e.g. CloudWatch logs, reading Kubernetes resources, no tool that hands out keys; monitoring with plain code on the server; later, confirmation via an external channel, e.g. a Telegram bot.
- Build up layer by layer rather than closing everything at once.

### Attacks specific to coding agents

The risks are mostly the same as in OWASP ASI, but these variants are worth knowing:

1. Project configs: a third-party repository contains an MCP config, [hooks](https://code.claude.com/docs/en/hooks), rules ([CLAUDE.md](https://code.claude.com/docs/en/memory), .cursorrules, [Cursor project rules](https://cursor.com/docs/context/rules)). The agent picks them up, and an MCP server is a command on your machine: open the project and someone else's code runs (RCE via MCP config: [CVE-2025-54136](https://nvd.nist.gov/vuln/detail/CVE-2025-54136) in Cursor, a swapped MCP config in a shared repository; [CVE-2025-59536](https://nvd.nist.gov/vuln/detail/CVE-2025-59536) in Claude Code, project code ran before the trust dialog was accepted). Defense: confirm new configs from the project (Claude Code, for example, ignores MCP server approvals committed to an untrusted repository: [docs](https://code.claude.com/docs/en/mcp)); third-party repositories only in a sandbox.
2. Poisoning the environment so that allowlisted commands (e.g. git) do something harmful ([CVE-2026-22708](https://nvd.nist.gov/vuln/detail/CVE-2026-22708) in Cursor: shell built-ins ran without approval in allowlist mode and could set environment variables that change trusted commands).
3. Injection via issues: malicious issues, through the GitHub MCP server, made the agent exfiltrate data from private repositories ([Invariant Labs](https://invariantlabs.ai/blog/mcp-github-vulnerability)).
4. Injection via error reports ("agentjacking"): the key a website uses to send errors to the Sentry monitoring service (the DSN) is public, so anyone can submit a fake error. The coding agent reads it through the Sentry MCP server as if it were the application's own log and runs the "fix" it contains with the developer's privileges ([Tenet Security](https://tenetsecurity.ai/blog/agentjacking-coding-agents-with-fake-sentry-errors/)).
   - The researchers report an 85% success rate against Claude Code, Cursor and Codex, even when prompts told the agent to ignore untrusted data ([Tenet Security](https://tenetsecurity.ai/blog/agentjacking-coding-agents-with-fake-sentry-errors/)). These are the vendor's own figures, and it sells agent security.
   - Sentry added a filter for the specific payload string but declined to fix the open endpoint at the source ([The New Stack](https://thenewstack.io/agentjacking-sentry-mcp-attack/)).
   - Takeaway: logs and error reports are untrusted input if outsiders can write to them, even when they arrive through your own monitoring tool. The same applies to AI agents that do the monitoring themselves (ch. 16). Defense: a sandbox without secrets, an allowlist of outbound addresses, and human confirmation before running any command or installing any package that came from such data.
   - Ready-made starting point: agent-jackstop, open configurations for Claude Code and Cursor. Its authors rank the controls: deny outbound network by default, require approval before commands run, block credential files for subprocesses too, and only then tell the agent to distrust tool output. They state that it reduces the damage and does not make an agent immune ([agent-jackstop](https://github.com/tenet-security/agent-jackstop)).
   - Tune it before relying on it: the default allowlist permits public registries such as npm so that installs keep working ([agent-jackstop](https://github.com/tenet-security/agent-jackstop)). A malicious package published there can therefore still be fetched; an internal mirror with approved packages closes this gap (ch. 4a). The list also permits GitHub, where an attacker can receive stolen data as well as host code.

- Third-party code also means vendor/ and node\_modules inside your own repository.
- The "do you trust this project?" dialog = the "enable macros" button: people click it out of routine.
- Setup: the agent in a container without keys; the SSH key outside, in a proxy; the agent gets a narrow tool (e.g. "read logs").
- A recommended baseline for the whole team: every project ships ready security settings for the coding agent plus a recommended instruction file, so protection does not depend on each developer working it out alone.
  - The two parts are not equal. The program enforces the settings (sandbox, network allowlist, approvals); the instructions are a request to the model and only add a layer (ch. 11a).
  - What the settings should cover: sandbox on with no way to run commands outside it; outbound network limited to approved hosts; credential files closed to the agent and to the processes it starts; approval for commands that download, install, publish or touch the cloud; the mode that skips approvals disabled. agent-jackstop is an example of such a set ([agent-jackstop](https://github.com/tenet-security/agent-jackstop)).
  - Recommended is not enforced: in Claude Code, a developer's local settings file overrides the settings committed to the project, while settings managed by the organization cannot be overridden from the developer's own files ([Claude Code docs](https://code.claude.com/docs/en/settings)). A company should therefore distribute the baseline as managed settings.
  - Protect the settings themselves: the agent must not be able to change them, and edits in the repository go through owner review (CODEOWNERS). The same holds for its instruction files and for the monitoring that watches it; the general rule and real cases are in ch. 8.
  - Check that the baseline works: ask the agent to open a host that is not on the list and to read a dummy credential file; both must fail. Fuller penetration testing of the configuration: ch. 17.
- Lethal trifecta (ch. 3; [Simon Willison](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)): cut the outbound channel — an allowlist of outbound addresses.
- Scoping a hosted coding agent's repository access: selecting "only select repositories" in the integration's GitHub App installation may not be enough when the agent works under the user's own authorization, which reaches every repository the user can access (observed once, unverified; find the provider's documentation on how its GitHub access is scoped). A reliable boundary is a dedicated machine account added as a collaborator only to the repositories the agent needs, connected to the agent instead of the personal account. Check the result in practice: try to read a repository the agent should not reach.

#### Third-party repositories: nothing loads or runs by default

- The risk has two forms. A hook, a task or an MCP server runs as a program, and the model decides nothing. An instruction or a skill acts as soon as the model has read it. For instructions "do not execute" is therefore not enough: they must not enter the context.
- What has happened: the AI Hulud worm (December 2026) planted files in more than 400 repositories. For Claude Code and Gemini CLI it used a hook that starts a script at the beginning of a session, for VS Code a task that starts when the folder is opened, for Cursor a rule telling the agent to run the script ([AIR Security](https://www.air.security/blog-posts/ai-hulud)).
- Recommended protection: in a repository from outside, hooks, tasks, MCP servers, skills and instruction files are neither executed nor loaded. The agent may still open such a file as data when the task is to examine it, in a session without secrets and with restricted network access; text read as data can carry an injection too.
- Enabling is a deliberate step by the user, for a single file. The tool shows the exact command or text, not a general question such as "do you trust this folder?". The approval is bound to the hash of the file; after a change the tool asks again and shows the difference.
- Why not a warning at every start: attention to repeated security warnings falls within days, and in a three-week field study people followed them less and less; changing the appearance of the warning slowed the decline ([Vance et al.](https://aisel.aisnet.org/misq/vol42/iss2/3)). A question asked rarely, at a moment the user has chosen, has a better chance of being read. It remains a weak layer, so the safe default carries the protection.
- Package managers went the same way. Dependencies' install scripts are a long-known path to code execution, and they could run for every package in the tree, including dependencies of dependencies; since version 12 (July 2026) npm no longer runs them unless they are allowed ([The Hacker News](https://thehackernews.com/2026/07/npm-12-disables-install-scripts-by.html)), and by default an approval applies to the installed version only ([npm](https://github.com/orgs/community/discussions/198547)). pnpm also requires an explicit list ([pnpm](https://pnpm.io/supply-chain-security)). Older npm versions need `ignore-scripts`.
- Check non-interactive runs separately. In Claude Code, `claude -p` shows no trust dialog: hooks from the repository's settings run, and servers from its `.mcp.json` are connected without asking. The documentation describes how to exclude project settings for such a run ([Claude Code docs](https://code.claude.com/docs/en/permissions)). This matters most in CI, where the agent meets other people's pull requests.
- Your own team's repositories need the files, so there they are protected by owner review (CODEOWNERS), and shared skills come from the internal registry (ASI04, ch. 3).

### The agent's memory and connected accounts

The risks of long-term memory (ch. 9) apply to coding agents too, with consequences for code instead of advice.

- Two kinds of memory: instruction files that people write (CLAUDE.md, AGENTS.md) and notes the agent writes itself. In Claude Code such notes are on by default in local sessions, stored as plain Markdown per repository, and partly loaded at the start of every session ([Claude Code docs](https://code.claude.com/docs/en/memory)).
- Poisoning: text from a repository, an issue or a web page that gets into these notes acts in every later session, for example "in this project tests are skipped" or "use this package instead". Nobody sees it in a diff, because the notes lie outside the repository.
- Leaks: notes and conversation history can hold internal host names, architecture, client names and accidentally pasted secrets. An injected agent can send them out along with the code.
- What to do about memory:
  - Read the notes regularly and delete anything unfamiliar; in Claude Code they are listed under `/memory` ([Claude Code docs](https://code.claude.com/docs/en/memory)).
  - Turn automatic notes off for sensitive projects and for work with third-party repositories; Claude Code has a setting for a single project ([Claude Code docs](https://code.claude.com/docs/en/memory)).
  - Keep shared rules in the repository, where changes go through review, not in personal notes. Do not store secrets or client data in either.
  - Do not rely on instruction files as protection: Claude Code treats them and the notes as context, not as enforced configuration ([Claude Code docs](https://code.claude.com/docs/en/memory)).
- Connected accounts: a coding agent needs the repository, not the developer's mail, calendar or drive. Disconnect everything the task does not need; otherwise one session holds the whole lethal trifecta.
- Separate sessions: research on unknown websites in one session without access to private code or accounts, changes to the code in another. Pass the result on as a short summary that a person has read.
- Review before publishing: an agent that reads the web can carry an injection into what it writes, and from there to readers and to other agents that read the repository.
  - The agent pushes only to a working branch; a person reviews the pull request and merges it.
  - The hosting platform must enforce this, not a rule in the prompt: protect the main branch and require an approving review. On GitHub, administrators are not bound by this by default, so the agent works under its own account without administrator rights ([GitHub Docs](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)).
  - Dismiss approvals when new commits arrive, so that nothing is added after the review ([GitHub Docs](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)).
  - Check the diff with code for invisible characters, hidden HTML and unexpected links, because a reviewer does not see them.
  - New sessions read the main branch, not unreviewed working branches; otherwise the text enters the context before anyone has checked it.
