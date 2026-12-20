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

### What to do: what gets slipped in → how to catch it

A bank account is just one example. For each group: what appears in the code → which tools and techniques catch it.

- **Where things go** (bank accounts/IBANs, payout recipients, webhooks and callbacks, emails for reports and password resets, external hosts, log and analytics endpoints) → Semgrep with custom rules (IBANs, new URLs and domains); bank accounts only in the database, with confirmation; an allowlist of outbound addresses.
- **Who is allowed** (admin lists, role checks, authorization exceptions, test/backdoor logins, gateway bypasses) → CODEOWNERS + branch protection on auth and routing; Semgrep on exceptions in checks; conftest (OPA) in CI and Kyverno/OPA Gatekeeper in the cluster.
- **Protections** (disabled TLS, CORS open to everyone, removed limits, logging and auditing turned off, weakened validation, debug in production) → Semgrep rules for these patterns; policies for configs; owner review.
- **Business logic** (prices, discounts, coupons, refunds, rounding, fees, approval thresholds, flags) → CODEOWNERS on the modules; invariants enforced by the tools' code; hidden control tests.
- **Code execution** (new dependencies, postinstall, CI pipelines and hooks, agent and MCP configs) → lock files, an internal mirror with an allowlist, CODEOWNERS on CI and agent configs, a sandbox without network access.
- **Secrets and bank accounts in code are a red flag** → gitleaks, TruffleHog, detect-secrets; GitHub secret scanning with push protection; a pre-commit hook; custom patterns for bank accounts.
- **One thing claimed, another changed** → Danger in CI checks the PR description against the diff ("payments touched, not a word in the description"); test status comes from CI, not from the agent's word.
- **Models** → trusted authors, pinned version and hash, safetensors, `trust_remote_code` off.
