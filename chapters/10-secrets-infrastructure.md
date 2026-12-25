---
title: "Secrets and infrastructure"
chapter: "10"
part: "Part III. Defense"
---
# 10. Secrets and infrastructure

Keys, sandboxes, access: no secret in the agent's environment, a proxy injects the key, everything issued is narrow and short-lived (see ASI05 in chapter 3 and chapter 13).

## Outline

### In practice

#### Architecture: how to plan it

- The process that runs the model holds no secrets; the tool service or a proxy adds them.
- Each service has its own narrow, short-lived credentials.
- Logs are treated as a place that will leak at some point: code masks secrets before an entry is written, and a secret found in a log is replaced.

#### Tools: what enforces and checks it

- [HashiCorp Vault](https://developer.hashicorp.com/vault/docs/secrets/databases) for database credentials that are generated per service and expire.
- [Gitleaks](https://gitleaks.io/) or [TruffleHog](https://trufflesecurity.com/trufflehog) before every commit and in CI.

#### Agent: what to tell the coding agent

Rules to add to the instructions when the task concerns secrets and access (how to use them: ch. 11b):

```
- Do not write a secret into code, configuration in the repository, prompts, tool output or tests.
- Do not pass a secret to the process that runs the agent, not even as an environment variable. The tool service or a proxy adds it.
- Do not reuse an existing key for a new purpose. Describe the narrowest permission needed and ask for it.
- If you come across a secret, do not repeat it in your answer; report the file and the line.
```

#### Control: what the person reviews

Questions for the control point (who checks what: ch. 11b):

- Which process can see the secret after this change?
- What could somebody do with this key if it leaked, and how would it be revoked?
