---
title: "The weaker model in the background"
chapter: "13"
part: "Part II. Risks and vulnerabilities"
---
# 13. The weaker model in the background

Many applications have a substitute for their language model. If the main model is overloaded, too expensive or refuses a request, another one takes over. Often the user does not notice. An attacker can notice, and can bring the change about on purpose.

The idea is known from other fields. In encrypted connections attackers used to persuade both sides to agree on an old, weak method; specialists call this a downgrade attack. With agents, the weak method is an older or smaller model that is easier to deceive.

## The attacker's view

The attacker has a planted text that the main model ignores and an older model obeys. He knows from public documentation or by trying that the application switches under certain conditions. So he adds something to his text that causes the switch: content that sets off a filter, or a request that is so long or so frequent that the main model is no longer used.

What has to come together: the application switches automatically, the substitute is easier to deceive, and it has the same tools and rights as the main model.

## The risk

The team has tested the main model, and the approval rests on this test. In operation, the attacker chooses which model answers. The resistance of the application is therefore that of its weakest substitute and not that of its best model.

The same applies without an attacker. On the day the main provider has an outage, the substitute does all the work, perhaps for the first time.

## What has happened

Anthropic describes the effect for its own product in the system card of Claude Opus 5.6. If a filter for cyberattacks or biological dangers is triggered, an older model answers. In its apps the user is told about this; developers who use the interface can switch it on ([Anthropic](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)). In tests, attacks that contained unrelated content about cyberattacks caused this switch in more than 99.5% of the attempts, and the success rate of the injections came close to that of the older model. The company advises developers who use the automatic switch to look up the results of the substitute models as well ([Anthropic, sec. 5.2](https://assets.claude.com/7996e9381a207d0a7254bfc3aa6d8a39cb4f5fa9.pdf)).

This is a finding from the developer's own tests. No attack on a product in operation is known from the sources read.

## Recommended protection

The safest substitute is none: if the main model does not answer, the agent stops, says so and hands over to a person. For an agent with access to payments, patient data or production systems this is often the better choice than an answer at any price.

Where a substitute is needed, it receives fewer rights. The agent continues to give information and stops acting, or it only prepares actions that a person approves. Code makes this decision, on the basis of which model has actually answered.

| Attacker's step | Where to place the control | What to look for | What still gets through |
| --- | --- | --- | --- |
| Finds out that there is a substitute | Answers and error messages | Model names and reasons for the switch that no user needs | Differences in style; assume the switch is known |
| Triggers the switch | Code that selects the model | Many switches from one source, switches shortly after a document was read | A single switch at the right moment |
| Lets the weaker model act | Rights by model, checked at the tool call | Which model asked for the action | Harmful content in mere answers |
| Repeats it | Monitoring | Share of answers by each model over time | Rare attempts |

Test every model that can answer with the same attacks, not only the main one, and again after each change (ch. 36). Read in the provider's documentation whether it switches by itself, because the change may take place outside of your own code. The result of the test is a snapshot and does not replace the reduced rights.

The cost is availability. An agent that stops during an outage annoys users. Which tasks may wait is a business decision and should be made before the outage.

## In practice

### Architecture: how to plan it

List all models that can answer, including those the provider uses as a substitute. Assign rights to the pair of agent and model. Decide for each task whether it waits, continues with fewer rights or goes to a person.

### Tools: what enforces and checks it

The routing component that selects the model writes its choice into the log. The check of the tool calls reads it. The tests against injections run for each model on the list.

### Agent: what to tell the coding agent

```
- Record for every answer which model produced it.
- If a substitute model answers, disable all tools that change or send something.
- Do not add a substitute model without running the injection tests for it.
- If the answering model cannot be determined, stop.
```

### Control: what the person reviews

- Which model would answer if the main one failed this afternoon, and has anybody tested it?
- Does our provider switch models by itself, and how do we find out?
- Which tasks may simply wait?
