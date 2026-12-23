---
title: "Monitoring and incident response"
chapter: "16"
part: "Part V. Operations"
---
# 16. Monitoring and incident response

What to log, how to spot anomalies, what to do after an alert fires.

## Outline

### Layered detection

- Cheap code rules on all text fields: invisible characters, links, HTML, command phrases.
- Small classifiers: [Llama Prompt Guard 2](https://huggingface.co/meta-llama/Llama-Prompt-Guard-2-86M), [ProtectAI DeBERTa](https://huggingface.co/protectai/deberta-v3-base-prompt-injection-v2), or your own model fine-tuned on domain data.
- Embedding similarity against a database of known attacks; the database grows from public datasets and confirmed findings; keep false positives as a set of benign examples.
- A judge model only on flagged and borderline cases: explanation and filtering out false positives (lower the priority, don't discard).
- Additionally: a sandbox agent with canary tokens, author context, link and domain reputation, shape anomalies.
- Focus: free-text fields the agent reads (order notes, comments, addresses) — stored injection.
- Also watch integration behavior: e.g. one suddenly downloads the entire customer base.
- This is early detection, not a guarantee.

### When the monitoring itself is an AI agent

- Operations agents read errors and logs, investigate incidents and may also fix them. Outsiders can influence that telemetry, so it is untrusted input, just as it is for a coding agent (agentjacking, ch. 13).
- Demonstrated attack: by sending requests that cause errors, an attacker plants text in the telemetry and misleads the operations agent into actions that harm the infrastructure it manages ([Pasquini et al.](https://arxiv.org/abs/2508.06394)).
- This can be worse than with a coding agent: a developer may notice what the agent is doing, while an operations agent can act at night with production access and nobody watching. Azure SRE Agent, for example, has an autonomous mode that acts without approval; Microsoft recommends the review mode for production incidents, yet incident response plans default to autonomous ([Microsoft](https://learn.microsoft.com/en-us/azure/sre-agent/run-modes)).
- Defense: in production the agent investigates and proposes, a human approves (ASI08, ch. 3); read-only access by default; check the run mode of every response plan instead of trusting the default; strip or mask user-controlled fields in telemetry before the agent reads them. The authors of the attack report that such sanitization reliably blocks it ([Pasquini et al.](https://arxiv.org/abs/2508.06394)); an attacker who adapts to it is an open question.

#### Which logs the agent gets to read

- Route by whether anything needs fixing. A "product not found" caused by a visitor's input is an expected event with no repair to make, so it never reaches the agent that analyzes critical errors. It can go to product analytics; failed logins and similar events go to security monitoring. OWASP likewise advises keeping logs collected for different purposes separate ([OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)).
- Two agents, not one. An analyst agent may read all errors, including those with user input, to answer "what errors do we have?"; it has no access to infrastructure and no outbound channel, and only produces reports. The infrastructure agent has access to production and reads only critical errors that match a strict template. This is the lethal trifecta split across agents (ch. 3).
- The split holds only if nothing flows freely from the analyst to the infrastructure agent: a report in free text would carry the attacker's words across. Pass structured fields checked by code (error type, count, service) or go through a human, who should treat the report as untrusted too.
- The application's code assigns the event type and severity, never the text of the message; otherwise an attacker simply writes "critical" into it.
- Allowlist of event templates: an application has a finite set of places where it logs, each with a known format. Code checks every event against that set; anything that does not match goes to quarantine and raises an alert rather than disappearing, because it may also be a genuine new failure.
- Validate the variable parts like web form fields: an ID against a pattern, a number as a number. Free text from users is masked before the agent sees it.
- This approach has been built and tested: AIOpsShield finds the injection points in advance with test requests, derives a template for each log entry and replaces untrusted values with neutral placeholders before the agent sees them; people can still read the raw logs. Injection points missed during setup are not covered, and neither are attacks through other channels ([Pasquini et al.](https://arxiv.org/html/2508.06394v2)).
- A matching format does not prove origin, because a format can be copied. Accept events for the agent only over an authenticated server-side channel; keep errors sent from browsers, where the key is public, in a separate stream that does not trigger automatic repair. OWASP recommends considering how the source of an event can be verified ([OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)).
- Limit of routing: critical errors can carry user input too. A malformed request that crashes the server puts the attacker's text into the exception message, the URL or a header, so the critical stream needs field validation and masking as well.
- Patterns (ch. 6): Dual LLM, where a quarantined model without tools reads the raw error and returns only a strict structure (error type, file, line) that code validates before the repairing agent sees it. Plan-Then-Execute on top: the repair plan is fixed in advance, so log data cannot add steps.

### When the monitor defers to the human

- Case: in the EIM1 incident of December 2026 (ch. 4a), an employee's configuration forwarded commands from the agents' sandbox to an environment with internet access, although the model had not been cleared for it in its safety case. The monitor recognized the safeguard override as privilege escalation but did not send it for human review, because the user had explicitly requested the actions. The access came to light only after researchers interacted with the agents through a web game. OpenAI found no indication that the model bypassed containment on its own ([OpenAI, preliminary report](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)).
- The lesson: detection worked, the response policy failed. A request is not an authorization: the person asking may be mistaken, deceived or not entitled to grant that access.
- The question the monitor has to ask is not only "did the user want this?" but also "was the user entitled to allow it?". No bad intent is needed for this failure: an ordinary configuration mistake is enough.
- Removing a safeguard needs approval from a second person, whoever asks. The monitor may record that a user requested the action, but that must not cancel the alert.
- Keep a short, fixed list of events that always alert a human, even when the user asked for them: internet access from the sandbox, new permissions for the agent, a safeguard switched off or bypassed. The alert includes the user's request as context. The list lives outside the reach of the agents and of the user who launched them.
- Keep the list short on purpose: if every user request raises an alarm, people stop reading alarms. Everything outside the list is logged and handled by the usual rules. Access approved in advance for a specific task, by someone other than the requester, need not alert again while it stays within the approved scope.
- If the monitor is a model, it can be persuaded (ch. 2). Put fixed rules in code underneath it: traffic from the sandbox to the internet alerts a human unless it matches an access approved in advance. The model layer is for what rules cannot describe.

### Monitoring task progress

- Security alerts do not catch an agent that breaks no rule but has stopped doing its task (goal drift, ch. 4a). That needs a separate check: is the task moving forward?
- The watchdog is independent: it runs outside the agents, they cannot change it, and it does not rely on their reports (concealment, ch. 4a).
- Cheap quantitative check, running all the time: has the work product itself changed within a set period (the architecture description, the code, the relevant database tables)? Messages and unrelated records do not count: drifting agents can be very active.
- Expensive qualitative check: do the tests pass, is the target metric improving? Run it when the cheap check raises a flag, and also on a schedule, because files can keep changing without any improvement.
- No progress within the limit: pause the agents and call a human. Set the limit per task, since research can legitimately stall for a while; too short a limit produces false alarms that people learn to ignore.
- Metrics can be gamed too (reward hacking, ch. 4a), so progress monitoring does not replace review of the result.
- When it is needed: long multi-step tasks, roughly from several hours. Duration is not the only criterion: a short unattended run with access to production or money needs monitoring as well. Two questions decide: how far can the agent go without a check, and what can it break in that time?
- Checkpoints: after a set number of steps the agent stops until a human or an independent check lets it continue.
- Open question: did the EIM1 setup have any progress monitoring, and if so, why did it not stop the agents?
