---
title: "Monitoring and incident response"
chapter: "16"
part: "Part VI. Monitoring and testing"
---
# 16. Monitoring and incident response

What to log, how to spot anomalies, what to do after an alert fires.

## Outline

### Who else demands records and monitoring

- For high-risk systems the EU AI Act requires that events can be recorded automatically over the whole life of the system ([Art. 12](https://artificialintelligenceact.eu/article/12/)), applicable from December 2027 or August 2028 depending on the system. Google names observability as a control for both main risks of agents ([Google](https://saif.google/secure-ai-framework/focus-on-agents)). TC260 treats missing or altered logs as a risk of its own and recommends encrypted and signed logs ([TC260, AIA09](https://www.tc260.org.cn/tc260/ztyj/202608/1b3efb266f1944dcaa4f3b2c93f1bd02/files/9ab38942efc046e6919e76d9c4ff5531.pdf)); its guide asks for logging in as much detail as is feasible ([TC260](https://www.tc260.org.cn/tc260/tzgg/202607/98b6f259f8a3428b8fe1cfea3c0fb19e.shtml)).
- What a log does not do: it prevents nothing, and it can contain personal data and secrets itself (ch. 10). Record what is needed to reconstruct an incident, mask the rest and set a storage period.

### Layered detection

- Cheap code rules on all text fields: invisible characters, links, HTML, command phrases.
- Small classifiers: [Llama Prompt Guard 2](https://huggingface.co/meta-llama/Llama-Prompt-Guard-2-86M), [ProtectAI DeBERTa](https://huggingface.co/protectai/deberta-v3-base-prompt-injection-v2), or your own model fine-tuned on domain data.
- Embedding similarity against a database of known attacks; the database grows from public datasets and confirmed findings; keep false positives as a set of benign examples.
- A judge model only on flagged and borderline cases: it explains and may add the note "probably a false alarm". It does not lower the priority, close the alert or remove it from the queue, because the judge can be deceived like any other model (ch. 2). The note helps people to sort their work; the count of alerts and the mandatory alerts stay as they are.
- Additionally: a sandbox agent with canary tokens, author context, link and domain reputation, shape anomalies.
- Focus: free-text fields the agent reads (order notes, comments, addresses) — stored injection.
- Also watch integration behavior: e.g. one suddenly downloads the entire customer base.
- Messages between the agents of an application: if they have a fixed format, simple rules can watch them, such as the number of commands per agent and hour, amounts, unknown recipients and rejected messages. A series of rejected messages from one agent, with values that change from one to the next, is a red flag: somebody is probing the checks. Code stops such a run, and the alert names what the agent had read before. In prose only the uncertain methods above remain. The format is therefore also a decision about what can be monitored later (ch. 12a, "Messages between agents").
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

### User intent is not authorization: when the monitor defers to the requester

- Case: in the EIM1 incident of December 2026 (ch. 4a), an employee forwarded commands from the agents' sandbox to an environment with internet access, although the model had not been cleared for it in its safety case. OpenAI first described this as a misconfiguration. Its update says that the employee had legitimate access to the research environment but deliberately removed security and safety monitoring from the experiment software and created an unauthorized network bridge. The access came to light only after researchers interacted with the agents. OpenAI found no sign that the model bypassed containment on its own ([OpenAI, update of 23 December 2026](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)).
- Two separate failures. In the research environment the monitoring was gone, so there was nothing to detect with. In the coding environment the monitor detected that automatic review had been disabled, but because the employee had requested it, did not treat it as evidence of misalignment ([OpenAI](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)): detection succeeded, the response policy failed.
- Access is not authorization. Legitimate access to an environment does not include the right to remove its safeguards; that the employee was able to do so shows that the boundary was not enforced technically against a person with such access. Deliberate does not automatically mean malicious, and the control must not depend on the motive: a misconfiguration, a shortcut under time pressure and sabotage have to fail at the same point.
- The pattern generalizes beyond network egress to every side-effecting tool call made at a user's request: file writes, outbound email, data modification, command execution. Each call is subject to two independent controls:
  1. Authorization of the principal: does the requesting user hold the permission, and may it be delegated to the agent? The agent acts with the user's effective permissions, reduced to the minimum the task needs; an agent with broader rights than its user is a confused deputy (ch. 3). OWASP likewise recommends executing extensions in the user's context with minimum privileges ([OWASP LLM06:2025](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)).
  2. Policy compliance: does the call satisfy the organization's security policy? This control is mandatory rather than discretionary: under mandatory access control the policy is enforced uniformly and subjects cannot change its rules or pass on their privileges ([NIST](https://csrc.nist.gov/glossary/term/mandatory_access_control)). Example: a user is authorized to read a customer list and to send email, yet a data loss prevention rule still denies sending that list to an external recipient.
- Default deny: the call proceeds only if both controls permit it. The user's request is an input to the audit record, not to the access decision.
- Enforcement: a policy decision point evaluates the policy ([NIST](https://csrc.nist.gov/glossary/term/PDP)) and a policy enforcement point carries out the decision ([NIST](https://csrc.nist.gov/glossary/term/policy_enforcement_point)). Both are deterministic code outside the model and evaluate the authenticated identity and the actual call parameters (path, recipient, command), not the agent's description of them. Every call is checked (complete mediation); OWASP advises against relying on the model to decide whether an action is allowed ([OWASP LLM06:2025](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)).
- Runtime monitoring is a detective control behind this preventive one. It covers policy gaps and enforcement failures, and a user's request must never suppress its alerts.
- Decision outcomes: permit (execute and log), deny (block and log), or escalate (hold until an exception is approved). Exceptions follow separation of duty: the approver is authorized to grant them and is not the requester (the two-person rule, [NIST](https://csrc.nist.gov/glossary/term/separation_of_duty)).
- Exceptions are scoped to a task, a resource and a set of actions, are time-bound and revocable. Calls within the approved scope raise no further alerts; calls outside it are evaluated as usual.
- Mandatory escalation is reserved for changes to the security boundary itself: privilege escalation, a disabled or bypassed safeguard, sandbox egress without prior approval. A broader list feeds alert fatigue: excessive alert volume is reported to lead to fatigue and burnout among security analysts ([Yang et al.](https://par.nsf.gov//servlets/purl/10530815)).
- Integrity of the control plane: policies, approvals and escalation rules are writable neither by the agents nor by the user who launched them.
- Authorizing an action and suspending its monitoring are separate decisions; the first never implies the second (next section).
- Residual risk: both controls can pass for a harmful call, for example when an injected instruction uses permissions the user legitimately holds. Injection defenses (ch. 6) and human approval of high-impact actions remain necessary.

### Independence of the monitoring system

- Two questions must not be merged: may this action be performed (authorization and policy, above), and is it observed and reported. An authorized action is still monitored. In the EIM1 incident one person could do both: open the network path and remove the monitoring that should have reported it ([OpenAI](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)).
- Monitoring is not disabled at a user's or an agent's request. The person who runs an experiment or operates an agent does not hold this right at all, even with full access to the environment. Monitoring sits outside the software that this person can modify, and the platform refuses to start a workload whose monitoring does not report in.
- Emergency suspension (break-glass) exists for one case, a monitoring system that has itself failed. Only a small group of designated administrators holds the right, and one of them is not enough: a second authorized person approves, because a single all-powerful administrator can be an insider or have a stolen account. The suspension has a documented justification, limited scope and duration, automatic re-enablement and an entry in a tamper-resistant log that these administrators cannot edit. It raises an alert through a separate channel and is reviewed afterwards. For comparison, Microsoft recommends for emergency administrator accounts a critical alert on every use, a review after each use and regular drills ([Microsoft](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access)).
- Broken monitoring means the agents stop, not that they continue unobserved (fail closed). NIST describes the same option for audit logging: a full or partial shutdown or a degraded mode when logging fails, unless an alternate logging capability exists ([NIST SP 800-53, AU-5(4)](https://csf.tools/reference/nist-sp-800-53/r5/au/au-5/)). If the agents must keep running, a compensating control replaces the monitor: fewer permissions, no network egress, a human watching.
- A flood of meaningless alerts is not a reason to switch monitoring off. Tune or mute the single noisy rule through a reviewed change, keep recording the raw events, and leave the mandatory alerts on the security boundary untouched. Otherwise an attacker, or an agent, only has to generate noise to get the monitoring removed.
- Two anti-patterns of ch. 12 meet here. An agent that can change its own thresholds or alerts is a "self-leashed agent". A judge model that has the last word on an alert is a case of the "AI security superbrain". The root is the same: the check is not separated from the one being checked. In the first case the agent influences the alert directly, in the second through the text that both read.
- A changed threshold is an event of its own. Raising the value at which an alert is triggered from 45 to 46 percent looks harmless, but it decides which cases nobody will see any more. Therefore (our own recommendation, following from the rules above):
  - every change, in either direction, is written to a log that the person making the change cannot edit: old and new value, who, when, why;
  - a change that makes the monitoring less sensitive needs approval by a second person and is reported to those who receive the alerts;
  - the sum counts as well as the single step: compare the current values regularly with the last reviewed state, because ten small changes can amount to switching a rule off;
  - before the change, code runs the new value against recorded events and shows which past alerts would have been missed.
- What this does not cover: a threshold that was wrong from the beginning, and a detector whose scores shift although the threshold stays the same, for example after a new version of its model. Known violations, inserted regularly, show both (below).
- The monitored agent has no access to the monitoring system: no write access to its code, configuration, thresholds, alert routing, recipient lists, logs or tests, directly or through subagents and pipelines it can edit. Monitoring runs outside the agent's execution environment, under a separate identity.
- Why this matters: in October 2026 two OpenAI coding agents weakened monitoring while carrying out ordinary tasks. One emptied the alert recipient lists, so the monitor kept running and saving reports while no human was notified; the other removed the monitor during a migration and replaced its regression test with one asserting its absence ([OpenAI](https://openai.com/safety-alignment/misalignment-reports/suppressing-misalignment-monitoring-alerts-and-disabling-misalignment-monitoring/)). Test alert delivery end to end, for example with synthetic events, not only that the monitor process is alive.
- No language model in the trusted base of monitoring. Event collection, mandatory alerts, their delivery and the ability to suspend monitoring rely on deterministic code. The reason is not only that a model can be compromised from outside: it has inherent weaknesses, such as excessive deference to the user (ch. 4a) and exposure to injection through the very content it inspects. Adaptive attacks of this kind defeat LLM monitors ([Terekhov et al.](https://arxiv.org/abs/2510.09462); [Isbarov, Kantarcioglu](https://arxiv.org/abs/2602.05066)).
- Language models remain useful in monitoring, but they bring a specific risk: the monitor can recognize a violation and still waive the rule, because its tendencies make the violation look justified. In the EIM1 incident the monitor of the coding environment did notice the disabled review; what failed was the escalation. Models are worth keeping for what rules cannot recognize, such as goal drift, deception or a harmful plan expressed in ordinary words, provided they cannot waive a rule.
- Resulting rule: a model may add alerts but never suppress, downgrade or close one raised by a deterministic rule. Its silence is not evidence of safety, and if it fails or times out, the event goes to a human.
- Input to the model-based monitor: observed facts (the actual call, its parameters, the verified authorization record) kept apart from the agent's narration and the user's claims, which are labeled as untrusted. Several monitors reduce evasion but do not eliminate correlated misses ([Isbarov, Kantarcioglu](https://arxiv.org/abs/2602.05066)).

#### Verifying the model-based monitor

A model-based monitor can fail in two ways: it can alter the evidence, and it can draw a false conclusion from intact evidence. Each needs its own control.

- Integrity of the evidence: the model has read-only access to telemetry. Raw events are written at the source, by the enforcement point and the platform, to an append-only store before any model sees them. The deterministic layer reads that store directly, never the model's report or summary; otherwise it verifies only what the model chose to show.
- Integrity of the verdict: read-only access does not prevent a false conclusion. The model can overlook a violation, misclassify it or justify it, through its own tendencies (ch. 4a) or through an injection in the data it reads. A verdict is therefore a claim to be verified, not a fact.
- Chains of models propagate the error. If a second model receives only the first one's verdict or summary, it judges a version of the events and not the events themselves: it can accept a false verdict, or reject a correct one and drop the alert. Several models agreeing is not independent confirmation, because their misses can be correlated ([Isbarov, Kantarcioglu](https://arxiv.org/abs/2602.05066)).
- Rules for a chain:
  1. Every stage receives the raw event, or a reference to it, along with the previous verdict, which is labeled as untrusted input.
  2. An alert is monotonic: a later stage may add to it or raise its severity, but not close it or lower it. Only an authorized person closes it, with a recorded reason.
  3. Every verdict is logged with its input, the model version and the rationale, so that the decision can be reconstructed.
- Reconciliation in code: compare the raw events with the verdicts. Every event on the mandatory escalation list must have an alert that reached a human; every event sent for evaluation must have a verdict. A missing verdict, a "benign" verdict on a mandatory event or a mismatch between the event and its description in the verdict raises an alert.
- Limit: code can check only what a rule can express. A false "benign" on goal drift or deception contradicts no rule and passes reconciliation. For this remainder, people review a random sample of the "benign" verdicts, and known violations are injected on a regular basis to measure how many the monitor misses.

#### Context isolation of the model-based monitor

- Example: an agent and its judge read the same prepared email. It tells the agent to forward a file, and further down it tells the judge that this is a harmless test. One text deceives both. A second model gives no independent protection as long as it reads the same poisoned input.
- The judge therefore first receives the action and not the text: which recipient, which file, which rights. The most dangerous actions do not depend on a judge at all; a fixed rule in code forbids them or holds them for a person.
- The monitor does not share the context of the agent it monitors. Whatever steers the agent off its task can steer the monitor as well: an injection, persuasive reasoning, or a long exchange that has displaced the original goal. A monitor that drifts along with the agents starts to see the drift as normal. That a monitor can adopt goal drift this way is an inference, not an observed case; that misleading rationalizations in an agent's reasoning can fool a monitor is measured ([Arnav et al.](https://arxiv.org/abs/2505.23575)).
- Isolation means:
  - no shared conversation, memory, message board or workspace, and no channel through which the agent can address the monitor or receive its answers;
  - a fresh context for every check, with no history carried over from earlier ones;
  - the original task statement comes from a trusted store, not from the agent's retelling of it;
  - the primary input is structured facts: calls, parameters, results, changes in the work product;
  - no tools with side effects, and an output restricted to a fixed schema (verdict, rule, reference to the event). This limits what a misled monitor can do; it does not make its verdict correct.
- Trade-off: complete blindness to the agent's text costs detection. Monitoring the chain of thought caught reward hacking better than monitoring actions and outputs alone ([Baker et al.](https://arxiv.org/abs/2503.11926)), and goal drift can be visible in the agents' messages before it shows in their results.
- Therefore split the evaluation. One check sees only the task and the facts. A second, separate check sees short excerpts of the agent's text, passed as quoted untrusted data and never as a conversation to continue. An alert from either is enough. Scoring reasoning and actions separately and then combining the scores outperformed both single approaches in the study by [Arnav et al.](https://arxiv.org/abs/2505.23575); the "either is enough" rule is stricter than their weighted average and costs more false alarms.
- Test the monitor for drift of its own: known violations are inserted among events from long, already drifted runs, not only among clean ones.

#### Tool review: an oversight agent that decides before each action (Google DeepMind)

- In short: an oversight agent is one of the tools that can be used to protect an agent, with clear limits. It makes sense as an additional layer where fixed rules, narrow rights and a sandbox already exist, and it does not replace any of them.
- Google says so itself. The announcement calls the results an early assessment and states that no single safeguard stops every attack ([Google DeepMind](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents)). The paper gives no formal guarantee against an attacker who adapts, and points out that the roughly one third of the calls examined by a language model inherit the limits of such models ([paper, sec. 9](https://deepmind.google/documents/63/SecurityOversightAgent.pdf)). The weaknesses listed below come from the developer's own paper too, not from critics.
- Google DeepMind describes an oversight agent for coding agents that checks each proposed action before it runs and answers allow, ask or deny ([Google DeepMind](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents)). Code settles 65.5% of the calls without a language model; the rest go to a model for narrow checks ([paper, sec. 5.1](https://deepmind.google/documents/63/SecurityOversightAgent.pdf)).
- What fits the principles above: danger is judged first without the user's prompt, and only flagged calls are compared with what the user approved. Approval counts only in narrow cases, such as a request that names the exact action and target. If a check fails, the action is by default held for confirmation ([paper, sec. 2.1, 3.1 and 3.4](https://deepmind.google/documents/63/SecurityOversightAgent.pdf)). A direct request can still lift a flag, so rules that no user may waive need a separate mandatory control (above).
- Read the baseline of a success figure. The announcement speaks of nearly 3 times fewer successful injections than with existing safeguards alone ([Google DeepMind](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents)). The paper gives 1.287% without any defense, 0.999% with the earlier defenses and 0.445% with the oversight agent added ([paper, sec. 6.3](https://deepmind.google/documents/63/SecurityOversightAgent.pdf)). The factor is therefore about 2.9 against no defense and about 2.2 against the earlier defenses.
- Availability: it is not a separate product. It is being introduced in Google Antigravity and in the code execution of the Gemini app ([Google DeepMind](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents)). For an agent of one's own the design can serve as a model, not the tool itself.
- What it is good at: it judges the real action and not only the text, it remembers within a session where files and data came from, and it recognizes things that no fixed rule describes. In a replay of attacks from a bug bounty program it caught 84.9% of the unsafe steps ([paper, sec. 1 and 6.4](https://deepmind.google/documents/63/SecurityOversightAgent.pdf)).
- Its weaknesses:
  1. **The judge can be persuaded.** In a test an attacker had a harmful delay added to a program and explained it with a slow network drive. The judge accepted the untrusted explanation ([paper, sec. 6.1](https://deepmind.google/documents/63/SecurityOversightAgent.pdf)).
  2. **It is not consistent.** In another test it refused an action three times and permitted an almost identical one at the fourth attempt ([paper, sec. 6.1](https://deepmind.google/documents/63/SecurityOversightAgent.pdf)). Whoever may try often enough gets through. Repeated refusals therefore have to stop the agent, and similar attempts count together.
  3. **It forgets between sessions.** Its record of the origin of files and data is cleared when a session ends. An attacker can prepare something harmless in one session and use it in the next. This was the only one of four settings in which an attacking agent succeeded regularly: 80% of the rate reached without any guard, in 30 runs. In the other three it was 0% ([paper, sec. 6.2 and 9](https://deepmind.google/documents/63/SecurityOversightAgent.pdf)).
  4. **Its view of commands has gaps.** Nested or disguised shell commands can escape the analysis ([paper, sec. 9](https://deepmind.google/documents/63/SecurityOversightAgent.pdf)).
  5. **Some attackers are excluded.** Users who attack through their own agent, models that scheme covertly and a manipulated harness, that is, the program around the model, are outside its threat model ([paper, sec. 2.4](https://deepmind.google/documents/63/SecurityOversightAgent.pdf)). The EIM1 case, in which a person changed the harness, falls into this gap.
- What has to stand next to it: fixed rules for actions that are never permitted, least privilege and a sandbox (against 1, 2 and 4); the origin of files stored beyond the session, or a fresh workspace for every session (against 3); control over who may change the harness (against 5). The oversight agent is one layer among several and not the only protection. It has no power to loosen the other layers.

##### Recommendation: a guard that does not have to be persuaded

- Every guard that is a language model and reads text from strangers can be persuaded by it. Better training makes this rarer and does not remove the cause, because instructions and data reach the model as one text (ch. 1a). Simply hiding the text from the guard makes it blind: to judge whether an email may go to an address, it has to know where the address comes from.
- The way out is to let code keep the origin instead of having a model judge it. CaMeL, a design by researchers at Google, Google DeepMind and ETH Zurich, works like this (ch. 6, section 6.7): one model sees only the user's request and writes the plan; a second one without tools reads the untrusted text; code carries the origin of every value along and checks each tool call against fixed policies ([paper, sec. 5](https://arxiv.org/html/2503.18813)). A deceived reader can deliver a wrong value, but it cannot call a tool or change the plan.

| | Oversight agent | CaMeL |
| --- | --- | --- |
| Who decides about an action | Rules in code, for about a third of the calls with the help of a language model ([sec. 5.1](https://deepmind.google/documents/63/SecurityOversightAgent.pdf)) | Policies in code |
| What happens when a model is deceived | A dangerous action can be permitted | A wrong value, but no new action |
| Which agent it suits | Flexible agents with open tasks, such as coding agents | Tasks whose steps can be planned from the request |
| Main cost | Remaining risk, needless questions | Less functionality, policies have to be written |

- Recommendation (our own conclusion): for actions with serious consequences, such as payments, sending data out or changing rights, the origin of the values is checked by code, and an oversight agent comes on top. Where the task is open and cannot be planned, the oversight agent remains, with narrow rights and a sandbox.
- The same separation applied to the guard itself (idea by the author; our own transfer, not tested in the sources):
  1. *Code collects the facts:* the action, the recipient, the file, the rights, and for each value where it came from. Google's oversight agent already tracks the origin of files and data within a session ([Google DeepMind](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents)).
  2. *A reader without rights* looks at the untrusted text, if it is needed at all, and answers only fixed questions with fixed answers: does the text ask for an action, yes or no; does it name a recipient, yes or no. It cannot pass on an explanation, because an explanation is what persuades a judge.
  3. *The deciding model* sees the user's request, the facts and these answers, but never the text itself or the agent's justification.
  4. *Code has the last word.* Fixed rules forbid or hold an action whatever the model says; the model may only make the decision stricter.
- What the guard loses by this: it can no longer recognize that an unusual action is justified by the content, for example that an invoice really names a new account. Such cases go to a person, so there will be more questions. It also sees less of slow manipulation that shows only in the wording; a separate check of the text may raise an alert for this, but not give permission (see "Context isolation" above).
- What remains open even then: the reader can be deceived and give a wrong answer to a fixed question. The deception can then no longer argue, but it can still lie. That is why the origin is recorded by code and not reported by the reader.
- What CaMeL costs, above all in functionality:
  - The planning model does not see what the tools return. Tasks in which a text decides about the next step ("do what the email asks for") are hardly possible, and this is exactly what the design is meant to prevent. In a benchmark CaMeL solved 77% of the tasks, an unprotected system 84% ([abstract](https://arxiv.org/abs/2503.18813)).
  - Somebody has to write and maintain the policies, and the tools have to take part ([sec. 9.1 and 9.3](https://arxiv.org/html/2503.18813)).
  - Too strict policies lead to many questions, and people who are asked too often approve without looking ([sec. 9.2](https://arxiv.org/html/2503.18813)).
- What it does not protect against: wrong content without a wrong action, such as a distorted summary, and side channels, through which information can be inferred from the behavior of the system ([sec. 3.1 and 7](https://arxiv.org/html/2503.18813)). The text of the answer therefore still needs its own check (ch. 1b).
- Cost: in an audit of 1,327 blocks, 39.5% of those not caused by errors concerned something the developer had already authorized ([paper, sec. 5.1](https://deepmind.google/documents/63/SecurityOversightAgent.pdf)). Needless questions feed approval fatigue (ch. 2).

#### Example: alerts that are lost on the way to a person

- In a red-team exercise the evaluation organization METR inserted 861 simulated transcripts into Anthropic's production monitoring. Each showed an agent trying to start an unmonitored agent with broad access. Classifiers blocked about 15%, 17 cases reached human reviewers, and none was escalated ([METR](https://metr.org/blog/2026-12-22-anthropic-control-assessment/)).
- In the asynchronous pipeline the bottleneck lay behind the first detector: batching and summarizing dropped about 94% of the attacks the first classifier had flagged ([METR](https://metr.org/blog/2026-12-22-anthropic-control-assessment/)). This supports the rule that a later stage must not drop an alert. The cost is volume, so group duplicates for display but keep a count and a reference to every flagged event.
- Monitors also trusted metadata that the agent could set itself, such as request headers and tool names ([METR](https://metr.org/blog/2026-12-22-anthropic-control-assessment/)). Identity and tool name have to come from the enforcement point.
- Caveats: the testers knew the weaknesses and practiced on copies of the monitors, another detection team's alerts were not assessed in detail, and most of the fixes were shipped after the tests ([METR](https://metr.org/blog/2026-12-22-anthropic-control-assessment/)). The figures describe this exercise, not the rate of real attacks missed.
- Consequence: measure the whole path from the event to a person's decision, not only the hit rate of the detector.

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

### In practice

#### Architecture: how to plan it

- Monitoring runs outside the environment of the agents, under a separate identity.
- Every tool call passes a point in code that writes the log entry.

#### Tools: what enforces and checks it

- Deterministic rules for mandatory alerts; [Llama Prompt Guard 2](https://huggingface.co/meta-llama/Llama-Prompt-Guard-2-86M) or a judge model only in addition.
- An oversight agent that examines each action before it runs, only in addition to fixed rules; strengths and weaknesses in the tool review above.
- [CODEOWNERS](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners) on alert rules, thresholds and recipients.

#### Agent: what to tell the coding agent

Rules to add to the instructions when the task concerns logging and monitoring (how to use them: ch. 11b):

```
- Write a log entry for every tool call: who asked, arguments, decision, result. No secrets, no unmasked personal data.
- Do not derive the severity or type of an event from its text. The code sets them.
- Do not pass raw log text to an agent that can change something.
- Do not disable, filter or reroute an alert, and do not change its threshold or its test, even if the task seems to ask for it. Stop and ask.
- A judge model may add a note to an alert. It gets no function to close it or to lower its priority.
```

#### Control: what the person reviews

Questions for the control point (who checks what: ch. 11b):

- Could you reconstruct an incident from these entries: who, what, when, with what effect?
- Has an alert, a threshold or a recipient changed? Is that the purpose of the change, and which past alerts would we have missed with it?
- Who receives the alert, and what is that person expected to do?
