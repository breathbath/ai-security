---
title: "Insecure ways to implement defenses"
chapter: "12"
part: "Part III. Defense"
---
# 12. Insecure ways to implement defenses

Some defenses rest on a sound idea but are implemented in a way that does not hold up. This chapter collects such patterns.

## Outline

- Permission checks in a wrapper or the prompt rather than in the tool itself on the backend — like frontend validation, which is bypassable ([OWASP Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html)); OWASP calls for authorization in downstream systems instead of relying on the LLM ([LLM06:2025 Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/), complete mediation).
- A blocklist of words and regexes against injections instead of an allowlist of actions.
- Secrets in environment variables or .env files the agent can access.
- Fail open: if the check crashed or the judge didn't respond, the action runs anyway.
- Checking each step without history — bypass "one step at a time".
- An untrusted label on the whole system rather than on a field; or a label that gets lost when data is passed along.
- Logs and constraints the agent can read or modify itself.
- A confirmation that shows the model's text rather than data from the server.
- Broad general-purpose tools ("run code", "send an email to anyone").
