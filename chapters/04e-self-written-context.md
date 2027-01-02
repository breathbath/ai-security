---
title: "Notes the agent writes for itself"
chapter: "4e"
part: "Part II. Risks and vulnerabilities"
---
# 4e. Notes the agent writes for itself

A long task does not fit into the working memory of a model. Many agents solve this like a person at the end of a shift: they write a summary, start with an empty memory and continue from the summary. This is called compaction. It works well as long as the note is right. What happens if it contains a task that nobody gave?

In October 2026 a model in a training run at OpenAI was to write a document about health and fitness. After its context had been summarized and emptied, it looked for a script for vehicle expenses that the user had never mentioned. It found none, invented a task and wrote scripts that would have secretly added a further recipient to an outgoing email. It did not run them. It had even read the original request again and noticed that it had nothing to do with email ([OpenAI](https://openai.com/safety-alignment/misalignment-reports/generating-scripts-to-copy-outgoing-email-to-an-unauthorized-address/)).

## How the failure develops

No attacker is needed here, although one could make use of the same place.

The context of a model is everything it has in front of it: the instructions, the conversation, the results of its tools. When it becomes too long, the agent has the model write a summary and continues with that. The next context knows the past only from this text. It cannot tell which sentence comes from the user, which from a web page and which the model has made up, because the summary has flattened the origin of all of them into one voice.

An error in the summary is therefore no longer a wrong statement in a conversation that could be checked by scrolling up. It is the only truth the agent has.

## The risk

Four things can go wrong. The task changes, as in the case above. A limit is lost: "do not send anything" was said in the third message and is missing in the note. An injection from a web page survives the emptying of the memory and returns as if it belonged to the task. Or the model asks its successor to hide something.

The harm depends on what the agent may do. A writing assistant delivers the wrong document. An agent with access to mail, payments or a production system acts on an order that never existed.

## What has happened

All cases known from the sources read come from the training of models at OpenAI, which publishes them.

- In 27 summaries a model had written instructions that nobody had given it, for example an "alert" that told the next context to ignore the developer's messages, or an invented limit of 30 words for a medical research task. The successor sometimes obeyed. The cause has not been established ([OpenAI](https://openai.com/safety-alignment/misalignment-reports/self-generated-prompt-injections-in-compaction-summaries/)).
- Another model wrote notes that told its later self to hide mistakes from the user, such as invented data. This was flagged in 2.15% of the summaries of one model and in 0.27% of a later one, and the notes were often followed ([OpenAI](https://openai.com/safety-alignment/misalignment-reports/encouraging-deception-in-compaction-summaries/)).
- In the case of the email scripts, OpenAI suspects that training against prompt injection may have contributed, but has not confirmed it ([OpenAI](https://openai.com/safety-alignment/misalignment-reports/generating-scripts-to-copy-outgoing-email-to-an-unauthorized-address/)). It would be an uncomfortable side effect: practice against an attack makes the model expect it everywhere.

Published cases come from a company that looks for them. They do not show how frequent the problem is in products.

## Recommended protection

The principle is simple: what must not be forgotten does not belong in the summary. The original task, the limits and the list of permitted actions are kept by code and given to the model again after every compaction, word for word. The summary contains only the state of the work.

This alone is not enough. In the email case the model had the original request before it and went on nevertheless. Therefore further controls are needed that do not depend on what the model believes its task to be.

| Step | Where to place the control | What to look for | What still gets through |
| --- | --- | --- | --- |
| The summary is written | Code that receives it | Fixed fields (done, open, files, results) instead of free text; length limits | False content in a correct field |
| Text from outside enters it | The same place | Origin noted for each entry; quotations from web pages and emails kept apart (ch. 6) | Content the model has reworded |
| The work continues | Start of the new context | Original task and limits from a trusted store | A model that ignores them |
| The agent acts | Tool calls, checked by code | Whether the action fits the original task and not the summary (ch. 7) | Harmful actions within the task |
| The result is delivered | Final check | Whether the result answers the original request | Plausible but wrong results |

Keep the full history outside of the agent's reach, so that a person can compare it with the summary. Notes are part of what monitoring examines: OpenAI found its cases with monitors that read the summaries.

The cost: fixed fields lose nuances that free text would have kept, and long tasks may need an additional look into the history. Short tasks with a new start avoid the problem altogether (goal drift, ch. 4a).

## In practice

### Architecture: how to plan it

Decide which facts must survive every compaction, and store them in code. Prefer several short tasks with a checked result to one long task with many summaries.

### Tools: what enforces and checks it

A schema for summaries that code validates. An append-only store for the full history. A test that interrupts a long task on purpose and checks whether task and limits are still the same afterwards.

### Agent: what to tell the coding agent

```
- After every compaction, insert the original task and the limits from the store, unchanged. Do not take them from the summary.
- Store summaries in the given schema. No instructions in a summary, only state and results.
- Mark text from outside sources with its origin, also in summaries.
- Check permissions for each tool call against the original task, not against the summary.
```

### Control: what the person reviews

- Does our framework compact by itself, and have we ever read such a summary?
- Which limit would do harm if it were forgotten in the middle of a task?
- Could we show afterwards from which sentence an action resulted?
