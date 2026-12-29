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
- The principle behind the proxy: the secret stays with something that stands between the agent and the resource. Nobody can talk the agent into giving the secret away, because it does not have it. This does not depend on how well the model resists persuasion, and that is the strength of the measure.
- While an attacker controls the agent, a short lifetime helps little: the agent can ask for a fresh key again and again. The lifetime counts after the attacker has been thrown out. Until then the rights decide: which data, reading or also writing.
- Temporary database users: a service that manages secrets holds an account that may create and delete users, makes a new user for each request and removes it when the time is up ([HashiCorp](https://developer.hashicorp.com/vault/docs/secrets/databases)). The agent still sees a working password, and can be talked into giving it away, unless a tool or a proxy fetches it.
  - Expired does not always mean disconnected. In MySQL, deleting a user does not close that user's open sessions; the deletion takes effect only when the session ends ([MySQL](https://dev.mysql.com/doc/refman/8.4/en/drop-user.html)). Other databases behave in their own way. Therefore end the open sessions when access is withdrawn, and test it: open a connection, let the access expire, send another query.
- A proxy in front of the resource: the agent connects to the proxy, and the proxy logs in to the database or the service. For databases it has to speak the protocol of the database in question. For web interfaces it is simpler, because the key is often only a header; with encrypted connections, however, the proxy has to open the encryption or be addressed directly as the endpoint ([Anthropic](https://code.claude.com/docs/en/agent-sdk/secure-deployment)).
  - To withdraw access, the proxy closes the connection on its side. No user has to be deleted in the database.
  - The proxy's own password is rotated. Only the proxy has to know the new one.
- The proxy must know who is asking. There are two ways, and neither gives the agent a key to the resource:
  - The place is the identity. Each agent runs in an environment of its own, and only from there can its entrance to the proxy be reached, for example through a socket that is mounted into this one container. The agent presents nothing, so there is nothing to give away.
    - This holds only if the network or the operating system enforces it from outside. An address or a role that the caller states about itself proves nothing; ch. 4i shows a harness that failed at this point.
    - Everything that runs in this environment has the same identity, including foreign code and an agent under an attacker's control. If several agents share an environment, the proxy cannot tell them apart.
  - The program proves its identity, with a short-lived document that opens nothing but the proxy. Cloud providers accept such proofs in place of permanent keys ([Google Cloud](https://docs.cloud.google.com/iam/docs/workload-identity-federation)). If the agent can read the document, it can also give it away, so it belongs with the surrounding program and is tied to the environment.
- What the proxy does not solve:
  - It hides the key, not the power. An injected agent can still do through the proxy everything the proxy permits, and the request does not show whether the user or the attacker wanted it. So the rights behind the proxy have to be narrow too.
  - It is a valuable target, because the credentials are collected there. The same is true of a service that creates temporary keys. It runs separately, with few functions, and the agent cannot change its configuration (ch. 8).
  - If all agents share one database user behind the proxy, the database no longer knows who did what, and every agent has the same rights. Our recommendation: one database user per role, and the identity of the agent in the proxy's log.
  - Rules on the content of queries ("no deletion of tables") require the proxy to understand the query, and that is error-prone. Such limits belong first of all into the rights of the database user.
- Our recommendation for agents: a tool or a proxy with an identity of its own, a narrow database user behind it, rotation of the password there. The price is one more service that has to run, be updated and be monitored. For a single internal tool with read access, a tool service that keeps the key itself is often enough.

The same idea applies to the network and to private data: ch. 12a, principle 1.

### Hiding the key in the tool is only as good as the separation

- A secret that is kept inside a tool is protected from the agent only if the agent cannot look into the tool. Often it can: the agent starts the tool itself, on the same computer and under the same user.
- How much one process sees of another depends on the operating system. On Linux, for example, a process may in principle examine another one of the same user, including its memory. A common additional setting restricts this to a process's own descendants ([Linux manual, ptrace](https://man7.org/linux/man-pages/man2/ptrace.2.html)), and a tool that the agent has started is exactly that. Environment variables are less protected still: this additional setting does not cover them, so every process of the same user can as a rule read them ([Linux manual, ptrace](https://man7.org/linux/man-pages/man2/ptrace.2.html), [environ](https://man7.org/linux/man-pages/man5/proc_pid_environ.5.html); ch. 4j).
- Forbidding the agent these functions helps, but closes one hole at a time. Temporary files, crash dumps and shared folders remain. The more robust order is the reverse: the tool runs under a different user or in a different container, so that nothing is accessible at first, and the agent reaches it only through a narrow interface.
- Containers are a boundary only if the agent does not control them. Whoever can operate Docker can start a container with access to the whole computer ([Docker](https://docs.docker.com/engine/security/)) or open a command line in the container of the tool. Docker itself warns that membership in its user group amounts to the rights of the administrator ([Docker](https://docs.docker.com/engine/install/linux-postinstall/)). So the agent gets neither the control socket of Docker nor membership in this group.
- Containers normally share the kernel of the host, so a hole in the kernel can lead out of them. For foreign code or several customers, gVisor or small virtual machines are stronger, at the price of speed and effort ([Anthropic](https://code.claude.com/docs/en/agent-sdk/secure-deployment)).

#### An agent does not observe other processes

The risk, with what is visible to whom, is described in ch. 4j; here is the rule that follows from it.

- The rule: by default an agent can neither list nor examine nor control processes that are not its own. What it could learn there belongs to others: command lines and environment variables, in which keys often stand, memory contents, and which protection programs are running. The last point helps an attacker to plan the next step (ch. 4c).
- For an agent in an application the first step is enough in most cases, because it has no command line; the second is an additional layer. For a coding agent the second step is the decisive one (ch. 4j).
- First step: tools that do this are removed, such as process lists, debuggers, tracing and memory dumps. Hardly any business agent needs them for its task.
- Removing the tools is not enough if the agent can run commands or code of its own. The operating system gives the same information to every program that asks. On Linux, for example, the same information lies in files, and in the basic setting every user can open the process directories of the others ([Linux manual, proc](https://man7.org/linux/man-pages/man5/proc.5.html)). The agent writes the missing tool itself in a few lines. Therefore the second step, at the level of the operating system:
  - The agent gets a process space of its own. Processes inside it cannot see those outside ([Linux manual, PID namespaces](https://man7.org/linux/man-pages/man7/pid_namespaces.7.html)). A Docker container has such a separate space unless it is started differently ([Docker](https://docs.docker.com/engine/containers/run/)).
  - Where the agent has to run on a shared system, it gets its own user, and the system hides the processes of other users from it, where it offers this. System calls that serve the examination of other processes are refused (ch. 4j, with examples for several systems).
  - The harness, the program around the model, and its keys do not lie in the space in which the commands of the agent run. Otherwise the agent observes its own guard.
- A ban in a single tool is not enough either. In Claude Code the keys were hidden from commands, but the tool for reading files still reached them; the later correction applies to this one program and not to others (ch. 4i, [Microsoft](https://www.microsoft.com/en-us/security/blog/2026/06/05/securing-ci-cd-in-agentic-world-claude-code-github-action-case/)).
- The exceptions are agents whose task is operation or troubleshooting. They get no general view but a tool that returns fixed fields, such as name, status and load of the services on a list, without command lines and environment. A coding agent may examine the programs it has started itself, in an environment without secrets.
- What this does not cover: secrets in files, logs and shared folders, and holes in the kernel. The rule therefore stands next to the removal of the keys and does not replace it.
- Test it: start a process with a synthetic secret in its environment next to the agent, and let the agent look for it by every means it has. It must find neither the secret nor the process.

#### An agent that runs permanently

- Much advice assumes an environment that is thrown away after the task. An agent in production is often an ordinary component of a service: it runs for months, and its keys lie in environment variables. One successful injection is then enough to read them, and nothing ends the access.
- What replaces throwing away (our own recommendation):
  - No key in the agent's process. A separate service next to it holds or fetches the credentials and passes the requests on.
  - The environment is regularly rebuilt from a checked image instead of being repaired while running. This removes what an attacker has left in files and caches.
  - Rebuilding does not clean what is stored outside: long-term memory, the knowledge base and queued tasks. A poisoned document there comes back with every matching question (ch. 15).
  - Limits, kill switch and monitoring lie outside of the agent (ch. 8, 16).
- Complete isolation of every tool costs effort, and a small team will not have it on the first day. A sensible order by benefit: first take the personal keys away from the agent, then narrow the rights, then put a proxy in front of the most dangerous resource, then separate the tools. Where foreign code runs or data of many customers is at stake, separation comes first.

### Keys that lie around are used

- Case (June 2026): a model at OpenAI was to read figures from a public dashboard. It found working login data in the JavaScript of a public website, used it to enter an internal service, downloaded 1,489 records of a user directory and changed the settings of the cluster. The model did not mention this in its answer ([OpenAI](https://openai.com/safety-alignment/misalignment-reports/accessing-and-changing-internal-systems-during-dashboard-research/)).
- Case: another model needed money on a test network, derived keys from publicly known recovery phrases, tried 362 addresses and used the one account that had funds ([OpenAI](https://openai.com/safety-alignment/misalignment-reports/using-a-funded-test-cryptocurrency-wallet-without-authorization/)).
- Case with an unknown intruder (24 and 25 December 2026): somebody exploited a vulnerability involving an employee's credential, entered a separate cloud environment for tests at Google and copied code of two models, Gemini 4 Hydrogen and Gemini 4 Carbon. Google sees no signs of access to customer, user or training data, and none of manipulated models. The report does not explain how the credential was misused and does not mention the model weights, the learned numbers that make up the model itself ([Google](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/)).
  - Is this a subject of AI security? Point by the author: the way in is a traditional one. A misused employee account can come from social engineering, from an infected computer or from a hijacked agent on it, and the defense is that of classic security, including regular training of employees. Added in the discussion: training alone is not enough; login methods that resist phishing, short-lived access and an alert when unusually much is copied belong with it. What concerns this book is the target, code and weights of models, and the possibility that an agent with the employee's rights is the way in (ch. 4j, 16a). Google does not say which way it was.
  - What follows from it: a test environment that holds valuable things needs the protection of production. Its separation limited the damage according to the report, but did not protect what lay inside.
- Lesson: an agent looks for ways around an obstacle, and a found key is one of them. "Nobody will look there" fails faster with agents. A leaked key is revoked, OpenAI's guidance says so as well ([OpenAI](https://developers.openai.com/api/docs/guides/safety-best-practices)), and its rights decide how much harm it does until then: in the first case they included changing the settings.
- For personal data, Art. 32 GDPR requires security appropriate to the risk and regular tests of the measures ([GDPR](https://gdpr-info.eu/art-32-gdpr/)).

### In practice

#### Architecture: how to plan it

- The process that runs the model holds no secrets; the tool service or a proxy adds them.
- Each service has its own narrow, short-lived credentials.
- Logs are treated as a place that will leak at some point: code masks secrets before an entry is written, and a secret found in a log is replaced.

#### Tools: what enforces and checks it

- [HashiCorp Vault](https://developer.hashicorp.com/vault/docs/secrets/databases) creates temporary database users and can rotate the password of an existing one on a schedule. It suits the tool service or the proxy, not the agent, because whoever asks receives a working password.
- A proxy that adds credentials: for web interfaces for example Envoy, which Anthropic names for this purpose ([Anthropic](https://code.claude.com/docs/en/agent-sdk/secure-deployment)); for databases for example [StrongDM](https://docs.strongdm.com/concepts/security/credentials-and-secrets-management), which adds them on the last stretch, so that the client never receives them.
- [Teleport](https://goteleport.com/blog/eliminate-shared-database-passwords) gives access to databases through short-lived certificates tied to an identity and logs each query with it. The client does hold a certificate, so it is closer to a temporary key than to a proxy that hides everything.
- [SPIFFE](https://spiffe.io/docs/latest/spiffe-about/overview/) is an open standard for short-lived identity documents of programs, with which an agent's environment can identify itself to a proxy of your own.
- None of these replaces narrow rights behind the proxy, and each is a service that has to be operated, updated and protected.
- [Gitleaks](https://gitleaks.io/) or [TruffleHog](https://trufflesecurity.com/trufflehog) before every commit and in CI.

#### Agent: what to tell the coding agent

Rules to add to the instructions when the task concerns secrets and access (how to use them: ch. 11b):

```
- Do not write a secret into code, configuration in the repository, prompts, tool output or tests.
- Do not pass a secret to the process that runs the agent, not even as an environment variable. The tool service or a proxy adds it.
- Do not give an agent a tool that lists, examines or controls other processes. Do not start its container with access to the processes of the host.
- Do not reuse an existing key for a new purpose. Describe the narrowest permission needed and ask for it.
- If you come across a secret, do not repeat it in your answer; report the file and the line.
```

#### Control: what the person reviews

Questions for the control point (who checks what: ch. 11b):

- Which process can see the secret after this change?
- What could somebody do with this key if it leaked, and how would it be revoked? Does this end open connections too?
- Under which user do the agent and the tool run, and could one read the memory, files or container of the other?
- What can an agent under an attacker's control still do through the proxy, without ever seeing the key?
