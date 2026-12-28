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

### A proxy or a temporary key?

- Both replace the permanent key in the agent's environment, but they solve different problems. A temporary key limits how long a stolen key works. A proxy makes sure that the agent has no key to the resource that could be stolen.
- While an attacker controls the agent, a short lifetime helps little: the agent can ask for a fresh key again and again. The lifetime counts after the attacker has been thrown out. Until then the rights decide: which data, reading or also writing.
- Temporary database users, as HashiCorp Vault creates them: Vault holds an account that may create and delete users, makes a new user for each request and removes it when the time is up ([HashiCorp](https://developer.hashicorp.com/vault/docs/secrets/databases)). The agent still sees a working password, unless a tool or a proxy fetches it.
  - Expired does not always mean disconnected. In MySQL, deleting a user does not close that user's open sessions; the deletion takes effect only when the session ends ([MySQL](https://dev.mysql.com/doc/refman/8.4/en/drop-user.html)). Other databases behave in their own way. Therefore end the open sessions when access is withdrawn, and test it: open a connection, let the access expire, send another query.
- A proxy in front of the resource: the agent connects to the proxy, and the proxy logs in to the database or the service. There are ready-made proxies that speak the protocols of databases and add the credentials on the last stretch ([StrongDM](https://docs.strongdm.com/concepts/security/credentials-and-secrets-management)). For web interfaces it is simpler, because the key is often only a header; with encrypted connections, however, the proxy has to open the encryption or be addressed directly as the endpoint ([Anthropic](https://code.claude.com/docs/en/agent-sdk/secure-deployment)).
  - To withdraw access, the proxy closes the connection on its side. No user has to be deleted in the database.
  - The proxy's own password is rotated. Vault can do this on a schedule for an existing database user ([HashiCorp](https://developer.hashicorp.com/vault/docs/secrets/databases)). Only the proxy has to know the new one.
- The proxy must know who is asking. Each agent gets an identity of its own, which opens nothing but the proxy. For this there are open standards: SPIFFE gives programs short-lived identity documents ([SPIFFE](https://spiffe.io/docs/latest/spiffe-about/overview/)). Cloud providers accept such proofs instead of permanent keys; Google calls this Workload Identity Federation ([Google Cloud](https://docs.cloud.google.com/iam/docs/workload-identity-federation)).
- What the proxy does not solve:
  - It hides the key, not the power. An injected agent can still do through the proxy everything the proxy permits, and the request does not show whether the user or the attacker wanted it. So the rights behind the proxy have to be narrow too.
  - It is a valuable target, because the credentials are collected there. The same is true of Vault. It runs separately, with few functions, and the agent cannot change its configuration (ch. 8).
  - If all agents share one database user behind the proxy, the database no longer knows who did what, and every agent has the same rights. Our recommendation: one database user per role, and the identity of the agent in the proxy's log.
  - Rules on the content of queries ("no deletion of tables") require the proxy to understand the query, and that is error-prone. Such limits belong first of all into the rights of the database user.
- Our recommendation for agents: a tool or a proxy with an identity of its own, a narrow database user behind it, rotation of the password there. The price is one more service that has to run, be updated and be monitored. For a single internal tool with read access, a tool service that keeps the key itself is often enough.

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
- A proxy that adds credentials: for web interfaces for example Envoy, which Anthropic names for this purpose ([Anthropic](https://code.claude.com/docs/en/agent-sdk/secure-deployment)), for databases one that speaks their protocol ([StrongDM](https://docs.strongdm.com/concepts/security/credentials-and-secrets-management)). Neither replaces narrow rights behind the proxy.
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
- What could somebody do with this key if it leaked, and how would it be revoked? Does this end open connections too?
- What can an agent under an attacker's control still do through the proxy, without ever seeing the key?
