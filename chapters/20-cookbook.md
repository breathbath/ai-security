---
title: "Cookbook: a practical guide for developers"
chapter: ""
part: "Part VIII. Cookbook: a practical guide for developers"
---
# Cookbook: a practical guide for developers

The cookbook turns the conclusions of the other chapters into concrete recipes: for each problem, the tool that addresses it and how to set it up, organized by project stage.

## Outline

- Why: after the chapters on threats, people freeze with "so what do I do?". They need concrete do's and don'ts and concrete tools with their setup, not panic and generalities.
- Assembled from the conclusions of all chapters.
- Structured by project stage: design → tools and permissions → data → coding agents → operations.
- For each recipe: problem → tool → how to set it up.
- No ready-made tool? Commission one and introduce it early, not once the project has matured.

### Recipe: a security baseline for coding agents

- Problem: each developer configures the agent alone, and most keep the defaults.
- Tool: a shared settings file plus an instruction file; [agent-jackstop](https://github.com/tenet-security/agent-jackstop) is a starting point for Claude Code and Cursor.
- Setup: trim the network allowlist to the hosts the project needs, replace public registries with an internal mirror, distribute the file as managed settings, review changes to it, and test that a blocked host and a dummy credential file really are out of reach (ch. 13). Then attack it regularly in a disposable environment (ch. 17).

### Recipe: an internal registry for skills and MCP servers

- Problem: developers install skills and MCP servers from public catalogs, and nobody knows what the agents have loaded.
- Tool: an internal repository or registry that holds approved copies, a scanner such as [Snyk Agent Scan](https://github.com/snyk/agent-scan), and managed settings that block other sources.
- Setup: a request form, quarantine, automatic checks, a sandbox run and a second person's approval; publish the copy with version and hash; send every update through the same path; test the recall once before it is needed (ASI04, ch. 3).

### Recipe: security check for every new agent feature

- Problem: an agent that was safe at launch grows, and each addition is reviewed only for whether it works.
- Tool: the seven questions from ch. 1b as a required part of the pull request template, plus the attack tests from ch. 17 in CI.
- Setup: a change to the tool list, data sources or permissions cannot be merged without answers and without approval from the owner of those files (CODEOWNERS).

### Recipe: trifecta check in CI

- Problem: tools are added one at a time, and nobody notices when together they complete the lethal trifecta.
- Tool: a small script of one's own that reads the tool labels and the agent's graph (toxic flow analysis, ch. 17).
- Setup: three labels in every tool definition; a missing label counts as all three; the script lists every path that collects all three and fails the build unless an exception is recorded; the listed paths become targets for the attack tests.

### Recipe: security rules for the agent that builds agents

- Problem: a coding agent asked to "add email sending" adds it, and does not mention that the bot now has all three links of the lethal trifecta.
- Tool: a section in the project's instruction file (CLAUDE.md, AGENTS.md or the equivalent), plus the trifecta check in CI, which decides.
- Setup: adapt the text below, put the file under CODEOWNERS, and test it: ask the agent for a change that completes the trifecta and see whether it stops. Repeat after a change of model.

```
## Security rules for agents built in this project

Before you add or change an agent, tool, data source, memory or permission,
write down for every affected agent, including access through other agents:
1. private data it can reach
2. text written by strangers that it can read
3. ways it can send something out
4. things it can change, delete or pay for

Stop and ask a person if:
- one agent, or a chain of agents, has 1, 2 and 3 together
- an agent has 2 and 4 and no code checks the action
- free text would pass from an agent that reads strangers' text to another agent
- a tool accepts arbitrary commands, SQL, URLs or recipients
- an agent would use a shared or administrator account

Do not:
- put a permission check only into a prompt
- put secrets into prompts, tool output, logs or the agent's environment
- let an agent change its own instructions, permissions or monitoring
- weaken or remove a security check to make a test pass
- edit this section or the inventory of agents and labels without approval
```

- Limit: the model can overlook a case or ignore a rule, so a silent agent is not an approval.

### What to do: what gets slipped in → how to catch it

A bank account is just one example. For each group: what appears in the code → which tools and techniques catch it. Still to be worked out for each group: how such an attack typically unfolds and what it looks like in the diff.

- **Where things go** (bank accounts/IBANs, payout recipients, webhooks and callbacks, emails for reports and password resets, external hosts, log and analytics endpoints) → [Semgrep](https://semgrep.dev/docs/writing-rules/overview) with custom rules (IBANs, new URLs and domains); bank accounts only in the database, with confirmation; an allowlist of outbound addresses.
- **Who is allowed** (admin lists, role checks, authorization exceptions, test/backdoor logins, gateway bypasses) → [CODEOWNERS](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners) + [branch protection](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) on auth and routing; Semgrep on exceptions in checks; [conftest](https://www.conftest.dev/) (OPA) in CI and [Kyverno](https://kyverno.io/)/[OPA Gatekeeper](https://open-policy-agent.github.io/gatekeeper/website/docs/) in the cluster.
- **Protections** (disabled TLS, CORS open to everyone, removed limits, logging and auditing turned off, weakened validation, debug in production) → Semgrep rules for these patterns; policies for configs; owner review.
- **Business logic** (prices, discounts, coupons, refunds, rounding, fees, approval thresholds, flags) → CODEOWNERS on the modules; invariants enforced by the tools' code; hidden control tests.
- **Code execution** (new dependencies, postinstall ([npm lifecycle scripts](https://docs.npmjs.com/cli/v11/using-npm/scripts)), CI pipelines and hooks, agent and MCP configs) → lock files, an internal mirror with an allowlist, CODEOWNERS on CI and agent configs, a sandbox without network access.
- **Secrets and bank accounts in code are a red flag** → [gitleaks](https://gitleaks.io/), [TruffleHog](https://trufflesecurity.com/trufflehog), [detect-secrets](https://github.com/Yelp/detect-secrets); GitHub secret scanning with [push protection](https://docs.github.com/en/code-security/secret-scanning/introduction/about-push-protection); a [pre-commit](https://pre-commit.com/) hook; [custom patterns](https://docs.github.com/en/code-security/secret-scanning/using-advanced-secret-scanning-and-push-protection-features/custom-patterns/defining-custom-patterns-for-secret-scanning) for bank accounts.
- **One thing claimed, another changed** → [Danger](https://danger.systems/js/) in CI checks the PR description against the diff ("payments touched, not a word in the description"); test status comes from CI, not from the agent's word.
- **Models** → trusted authors, pinned version and hash, safetensors, `trust_remote_code` off, conversation template compared with the maker's original ([Hugging Face, Pickle Scanning](https://huggingface.co/docs/hub/security-pickle); [loading models](https://huggingface.co/docs/transformers/main/en/models); chapter 4b).
