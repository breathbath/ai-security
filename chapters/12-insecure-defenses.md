---
title: "Insecure ways to implement defenses"
chapter: "12"
part: "Part III. Defense"
status: "In progress (draft)"
---
# 12. Insecure ways to implement defenses

The idea itself isn't bad; the implementation is. Draft list:

- Permission checks in a wrapper or the prompt rather than in the tool itself on the backend — like frontend validation.
- A blocklist of words and regexes against injections instead of an allowlist of actions.
- Secrets in environment variables or .env files the agent can access.
- Fail open: if the check crashed or the judge didn't respond, the action runs anyway.
- Checking each step without history — bypass "one step at a time".
- An untrusted label on the whole system rather than on a field; or a label that gets lost when data is passed along.
- Logs and constraints the agent can read or modify itself.
- A confirmation that shows the model's text rather than data from the server.
- Broad general-purpose tools ("run code", "send an email to anyone").

Chapter to come; the list will grow.
