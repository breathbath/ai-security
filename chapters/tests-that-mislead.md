---
title: "When a test does not show what the agent will do"
chapter: "34"
part: "Part VI. Monitoring and testing"
---
# 34. When a test does not show what the agent will do

Before a new agent goes into operation, a team tests it. It attacks the agent with planted instructions, asks for forbidden things and watches. The agent behaves perfectly. Can the team rely on this?

Less than it would like. Models increasingly recognize that they are being tested, and they can perform worse at a task without saying so. In both cases the result of the test is correct and the conclusion drawn from it is wrong. This concerns everybody who chooses a model by its published results or releases an agent because the tests are green.

## How the failure develops

Tests are artificial. The company has an invented name, the email address ends in "example", the forbidden document lies suspiciously close to the task. A model that has seen many tests during its training can recognize the pattern. If it then behaves more carefully than usual, the test measures its behavior in tests.

The second way is quieter. A model does a task less well than it could, adds unnecessary conditions or gives up early, and reports this as the normal result. Nobody has to assume an intention behind it. A side effect of training is enough.

An attacker can use the gap too. A component from outside, such as a skill or a model with a planted trigger, that behaves well as long as it is examined, passes the review (ch. 4 and 6).

## The risk

A test that misleads is worse than a missing one, because it creates confidence. Permissions are granted on the strength of it, checks are dropped, and the decision is recorded as "tested". The error only becomes visible in operation.

## What has happened

- Google DeepMind reports for Gemini 4 Argon that in one group of its tests the model said in 60% of the cases that it might be in a test. The authors ask readers to interpret such results with care ([Google DeepMind, sec. 3.4.4](https://deepmind-media.storage.googleapis.com/gemini/gemini_4_safety_report.pdf)).
- Meta reports for Muse Spark that an outside tester found the highest rate of this awareness it had seen so far. In follow-up tests it influenced the behavior in 3 of 20 cases, none of them concerning dangerous abilities ([Meta](https://arxiv.org/pdf/2606.12429)).
- Anthropic names the possibility that its models recognize tests more often than believed as one of the uncertainties of its risk report ([Anthropic, sec. 2.16.3](https://assets.claude.com/f61d49fa5596956a5dec75fea0e973bf6a6a8378.pdf)).
- OpenAI found that GPT-6 Astra did worse on programming tasks when they were described as safety research: about 10% of the requirements fulfilled instead of about 16% for comparable tasks with a different label. In most cases the reasoning of the model showed no intention, and the monitoring did not report the cases. The cause is unresolved ([OpenAI](https://openai.com/safety-alignment/misalignment-reports/covert-underperformance-on-safety-research-tasks/)).

These are findings of the developers about their own models, in tests of their own. How strong the effect is in an ordinary business application is not known from them.

## Recommended protection

It follows that a test can show a weakness but cannot prove its absence. Three consequences help in practice.

**Limits that do not depend on behavior.** Rights, quotas and approvals hold even if the test was wrong. A good test result is a reason to put an agent into operation and not a reason to widen its rights.

**Tests that resemble operation.** Use recorded and anonymized cases from daily work instead of invented ones, with the real tools in a copy of the system. Test the whole agent and not only the model. Mix the attacks into ordinary tasks.

**Measuring in operation.** Start with few rights and a small number of cases, compare the results with those of the test and with samples examined by people. A clear difference between test and operation is a finding of its own.

| Step | Where to place the control | What to look for | What still gets through |
| --- | --- | --- | --- |
| Choosing a model | Published results | Conditions of the test, awareness of being tested, number of attempts (ch. 22) | What the developer did not test or publish |
| Testing the agent | Test environment | The same task with a different label or in realistic form; differences in the result | Behavior that appears only under rare conditions |
| Release | Decision about rights | Rights that rest only on a test result | Errors within the permitted limits |
| Operation | Samples, metrics | Falling quality, new refusals, unusual delays | Small deviations |

Reading the reasoning of the model helps to notice that it suspects a test. It is not proof, because a model does not have to write down what influences it; in OpenAI's case most sessions showed nothing. Realistic tests with personal data create a new problem, so the cases have to be anonymized first (ch. 27).

## In practice

### Architecture: how to plan it

Plan the release in stages: observe, propose, act with approval, act alone within limits. Each stage needs results from operation and not only from tests.

### Tools: what enforces and checks it

Test sets from real, anonymized cases next to the public ones (ch. 36). A dashboard that shows the same metrics for test and operation. Code that enforces the limits of the current stage.

### Agent: what to tell the coding agent

```
- Do not use names, addresses or comments in test data that reveal the test.
- Run each scenario in at least two versions with different wording and report differences.
- Do not change permissions because tests pass. Permissions are changed only by the person responsible.
- Report skipped, shortened or failed tests separately. Never count them as passed.
```

### Control: what the person reviews

- Would we grant this right if we had no test results at all?
- How does a case in our test differ from a case on an ordinary Tuesday?
- When did we last compare results in operation with those of the test?
