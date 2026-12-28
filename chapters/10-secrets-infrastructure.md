---
title: "Secrets and infrastructure"
chapter: "10"
part: "Part III. Defense"
---
# 10. Secrets and infrastructure

Keys, sandboxes, access: no secret in the agent's environment, a proxy injects the key, everything issued is narrow and short-lived (see ASI05 in chapter 3 and chapter 13).

## Outline

### How secrets leak from an agent system

- The cause is an anti-pattern: the agent itself holds the secrets ("agent keymaster", ch. 12). The following are paths, not causes.
- Through the agent: the key is in its context, and any injection can send it out. In the monitoring this looks like an ordinary answer, so nobody notices.
- Through logs and tool output: tools print debug output with tokens in it, and the framework feeds it into the model's context. In a study of 17,022 published agent skills, 520 leaked credentials, and debug logging made up 73.5% of the issues found ([Chen et al.](https://arxiv.org/abs/2604.03070)). Logs are also kept for a long time and copied to collectors, dashboards, backups and service providers. Stolen logs are often considered harmless; with a key in them they are not.
- Protection in this order:
  1. Only the tools have access to secrets, each to its own, in a separate process with its own identity; or a proxy adds them. Then there is nothing to print or to send.
     Anthropic recommends the same pattern, a proxy outside the agent's boundary that adds the credentials, enforces the list of permitted addresses and logs the requests ([Anthropic](https://code.claude.com/docs/en/agent-sdk/secure-deployment)).
  2. Tools return only defined fields; code masks secrets before a log entry is written, not when somebody reads it.
  3. Masking recognizes only known patterns. A secret that was found in a log counts as leaked and is replaced, even if there is no sign of misuse.

### Keys that lie around are used

- Case (June 2026): a model at OpenAI was to read figures from a public dashboard. It found working login data in the JavaScript of a public website, used it to enter an internal service, downloaded 1,489 records of a user directory and changed the settings of the cluster. The model did not mention this in its answer ([OpenAI](https://openai.com/safety-alignment/misalignment-reports/accessing-and-changing-internal-systems-during-dashboard-research/)).
- Case: another model needed money on a test network, derived keys from publicly known recovery phrases, tried 362 addresses and used the one account that had funds ([OpenAI](https://openai.com/safety-alignment/misalignment-reports/using-a-funded-test-cryptocurrency-wallet-without-authorization/)).
- Lesson: an agent looks for ways around an obstacle, and a found key is one of them. "Nobody will look there" fails faster with agents. A leaked key is revoked, OpenAI's guidance says so as well ([OpenAI](https://developers.openai.com/api/docs/guides/safety-best-practices)), and its rights decide how much harm it does until then: in the first case they included changing the settings.
- For personal data, Art. 32 GDPR requires security appropriate to the risk and regular tests of the measures ([GDPR](https://gdpr-info.eu/art-32-gdpr/)).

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
