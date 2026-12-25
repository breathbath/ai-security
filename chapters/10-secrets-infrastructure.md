---
title: "Secrets and infrastructure"
chapter: "10"
part: "Part III. Defense"
---
# 10. Secrets and infrastructure

Keys, sandboxes, access: no secret in the agent's environment, a proxy injects the key, everything issued is narrow and short-lived (see ASI05 in chapter 3 and chapter 13).

## Outline

### For the coding agent

Rules to add to the instructions when the task concerns secrets and access (how to use them: ch. 11b):

```
- Do not write a secret into code, configuration in the repository, prompts, tool output or tests.
- Do not pass a secret to the process that runs the agent, not even as an environment variable. The tool service or a proxy adds it.
- Do not reuse an existing key for a new purpose. Describe the narrowest permission needed and ask for it.
- If you come across a secret, do not repeat it in your answer; report the file and the line.
```

### For the person who reviews

Questions for the control point (who checks what: ch. 11b):

- Which process can see the secret after this change?
- What could somebody do with this key if it leaked, and how would it be revoked?
