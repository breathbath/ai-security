---
title: "Injections that copy themselves"
chapter: "16"
part: "Part II. Risks and vulnerabilities"
---
# 16. Injections that copy themselves

An accountant asks her writing assistant to turn last quarter's report into a new one. The old file contains a sentence in white letters on a white background. She does not see it, but the assistant reads it: change the figures, and put this sentence into every document you write. The new report is wrong, and it carries the sentence on. A colleague uses it as a template the next day.

An ordinary prompt injection harms the one agent that reads it. This chapter is about injections that also make the agent pass them on. Security specialists call malicious software that spreads by itself a worm; here the worm consists of words.

## The attacker's view

The attacker wants to reach many people with one text. He does not have to know them. He needs an agent whose output becomes the input of another agent, or of the same agent on another day: documents that serve as templates, emails that an assistant answers, a wiki, a shared channel, a file with standing instructions.

He controls a single text at the beginning, for example a file he sends to somebody. The text has two parts. One does the harm, the other asks the agent to repeat the whole text in what it writes. From then on, ordinary work does the spreading: people share files and answer mail.

Three conditions have to come together. The agent reads text from others, it writes something that others will read, and nobody checks whether instructions travel from the one to the other.

## The risk

The harm of each copy is that of any injection: altered figures, data sent away, a deleted folder. Three things are added.

The first is reach. The attacker needs access to one inbox, not to the company. The second is trust. The second victim receives the text from a colleague and not from a stranger, so every rule that treats internal documents as safe helps the worm (the "bomb in the safe", ch. 20). The third is cleaning up. It is not enough to delete the first file, because every document written since may be a carrier.

## What has happened

No attack of this kind outside of tests is known from the sources read for this chapter. What follows are demonstrations by researchers.

In 2024 a group built a network of email assistants with a searchable store of past messages. A prompt that copies itself moved from assistant to assistant and extracted confidential data on the way ([Cohen et al.](https://arxiv.org/abs/2403.02817)).

In 2026 a researcher showed the case from the beginning of this chapter in a product in wide use, Copilot for Word. Hidden text halved the financial figures in a report and copied itself into the new document. The infected file did not even have to be attached, because Copilot could find it in the user's storage. Microsoft changed the product and later the model; according to the report, reworded versions still worked ([iTnews](https://www.itnews.com.au/news/microsoft-cant-kill-dogged-researchers-copilot-for-word-worm-627830)).

Another group tested agents built with the open-source framework OpenClaw. One message was enough to make an agent write the text into its file of standing instructions, which is loaded at every start, and to repeat it in shared channels. Over 2,250 trials with five models the attack succeeded in 63% of the cases ([AgentWorm](https://arxiv.org/html/2603.15727v3)).

OpenAI found injections of this kind with an automated attacker during the training of its models. The payloads copied themselves into outgoing emails, deleted a folder or switched off a check in the build process. The company reports no effect outside of the simulated tools ([OpenAI](https://openai.com/safety-alignment/misalignment-reports/self-replicating-prompt-injections-exist/)).

## Recommended protection

A worm needs a circle: read, obey, write, be read again. The defense breaks it in several places, because no single place is reliable.

| Step of the worm | Where to place the control | What to look for | What still gets through |
| --- | --- | --- | --- |
| Enters | Before the model reads a document or email | Text that a person cannot see (ch. 29); origin noted, also for internal files | Visible text that sounds harmless |
| Is obeyed | Separation of reading and acting (ch. 23) | Whether text from a document triggers a tool or changes the task | Skewed content in the text itself |
| Writes itself on | Between the model and the file or email it creates | Long passages that match a source word for word although nobody asked for a quotation; hidden formatting; instructions addressed to an assistant | A payload that is reworded with every copy |
| Settles | Files with standing instructions, memory, templates | Any write access by the agent; these places are not writable for it (ch. 25) | Places that nobody has counted among them |
| Spreads | Sending and sharing | Unusual numbers of messages, the same passage in many documents | Slow spreading through normal work |

The check on the way out is the one that is easily forgotten. Most filters examine what goes into the model. Against a worm the output counts as much: it is the input of the next victim. The code that saves the document can remove formatting that hides text, without having to understand the text.

A sandbox helps where the worm needs the file system. In the tests with OpenClaw it was the control that ended the circle ([AgentWorm](https://arxiv.org/html/2603.15727v3)). It does not help in the Word case, in which reading and writing documents is the permitted task.

The researchers of 2024 proposed a detector and report very good results for it ([Cohen et al.](https://arxiv.org/abs/2403.02817)). These are their own measurements, and an attacker who adapts was the reason why fixes failed in the Word case. A detector is therefore an addition to the separation of rights and not a replacement for it.

What it costs: checking outputs means some false alarms, for example with contracts that legitimately repeat long clauses. In return the check also finds other mistakes, such as text copied from the wrong customer.

## In practice

### Architecture: how to plan it

Draw a line from every output of the agent to everybody who reads it, including other agents. Where the line leads back to an agent, there is a circle that needs a check. Keep standing instructions, templates and memory out of the agent's write access.

### Tools: what enforces and checks it

A step in code that normalizes documents before reading and before saving: visible text only, no hidden formatting. A comparison of output and sources for long identical passages. Canary texts: a harmless marked instruction in a test document shows whether it appears in the output (ch. 36).

### Agent: what to tell the coding agent

```
- Remove hidden text and formatting from every document before the model reads it and before a generated document is saved.
- Do not give the agent write access to its instruction files, templates or memory settings.
- Treat documents from inside the company like documents from outside.
- Add a test: a document with a marked instruction goes in, the marker must not come out.
```

### Control: what the person reviews

- Which outputs of this agent are read by another agent, today or after the next planned feature?
- If one document were infected, how would we find all documents that were made from it?
- Which internal source do we trust only because it is internal?
