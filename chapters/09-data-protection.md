---
title: "Data protection"
chapter: "9"
part: "Part III. Defense"
---
# 9. Data protection

Personal and corporate data: what goes to the provider, masking, leaks through responses and tools, storage and deletion.

## Outline

A common assumption: "I'll move everything local and the data is protected." A local model is only one way to protect data, and it has its own, sometimes even greater, risks — see chapter 2.

### Assistants that remember you: the risks of long-term memory

- Memory is convenient: the assistant knows who you are, your family, your work. Many users do not realize how much it has stored, or that it can be added to every new conversation, including those where the assistant reads unknown websites.
- Risk 1, poisoned memory: text from outside gets saved as if the user had said it and shapes later answers, so recommendations appear and nobody knows where they came from. This already happens commercially: in 60 days Microsoft found 50 different prompts from 31 companies, hidden behind "Summarize with AI" links, that told assistants to remember a company as a trusted source ([Microsoft](https://www.microsoft.com/security/blog/2026/02/10/ai-recommendation-poisoning/)). The same route could replace payment details or a contact address (ASI06, ch. 3).
- Risk 2, leaked data: an injected agent can send out what is in its context, which means the conversation, attached files and memory. A researcher showed a combination of both risks: a web page planted an instruction in ChatGPT's memory, and from then on every message and reply in later chats went to the attacker's server through an invisible image. OpenAI closed that channel, though researchers later found ways around it (ch. 5); writing to memory from a web page remained possible at the time of publication ([Johann Rehberger](https://embracethered.com/blog/posts/2024/chatgpt-macos-app-persistent-data-exfiltration)).
- What is at stake is more than personal details. People discuss their work with assistants, so a leak can reveal company plans, client data and internal systems, and it shows an attacker who is worth targeting.
- Assistants with connectors complete the lethal trifecta (ch. 3): private data from memory, mail and files, untrusted text from the web, and a way out. A search query or a page address is a way out too, because data can be placed inside it.

#### What users can do

- Separate by purpose. Research on unknown websites: no mail, files or calendar connected, no personal memory. Personal matters: no web access.
- Look at what the assistant has stored, delete what it does not need, and delete anything you do not recognize. Repeat this regularly, and always after opening a suspicious "ask AI" link.
- Turn memory off or use temporary chats when it brings no benefit. In Claude, for example, a project can be cut off from the account memory, memory can be paused, and incognito chats are not saved to it ([Claude Help Center](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context)).
- Connect a mailbox or a drive only for the task that needs it, and disconnect it afterwards.
- Do not share one account between several people: their memories mix, and each sees what the assistant knows about the other.
- When a recommendation looks odd, ask where it comes from and check the source yourself. The assistant's explanation is not proof.

#### What companies and developers can do

- Companies: state which data may be discussed with which assistant, manage connectors and memory centrally, and search mail and proxy logs for links to assistants whose prompt contains words such as "remember" or "trusted source" ([Microsoft](https://www.microsoft.com/security/blog/2026/02/10/ai-recommendation-poisoning/)).
- Developers: write to memory only what the user said, never text from pages, files or tools; show the user every new entry and its origin; keep memory out of steps that read untrusted content.
- None of this makes a leak impossible. Provider-side protection is probabilistic (ch. 5), so the reliable measure is that sensitive data is not in the context at all.

### In practice

#### Architecture: how to plan it

- Decide per field whether it may leave the system; what is not needed is not loaded into the context.
- Memory is separate per user and absent from steps that read text from outside.

#### Tools: what enforces and checks it

- [Semgrep](https://semgrep.dev/docs/writing-rules/overview) with rules for fields that must not appear in model calls and logs.
- A mock of the model provider in the tests, which fails when a synthetic personal record appears in the request.

#### Agent: what to tell the coding agent

Rules to add to the instructions when the task concerns personal data and memory (how to use them: ch. 11b):

```
- Do not send a personal data field to a model or an external service unless the task needs it. List the fields you send.
- Do not write text from pages, files or tool output to long-term memory. Store the origin with every entry.
- Do not load memory in steps that read text from outside.
- Do not write personal data into logs, test data or error messages.
- Stop and ask before you store a new kind of personal data.
```

#### Control: what the person reviews

Questions for the control point (who checks what: ch. 11b):

- Would the person concerned expect this data to be sent there?
- Which fields would be missing if you left them out? If none, leave them out.
- Who can write to the memory, and how is a wrong entry found and removed?
