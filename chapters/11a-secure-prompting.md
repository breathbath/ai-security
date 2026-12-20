---
title: "Secure Prompting"
chapter: "11a"
part: "Part III. Defense"
---
# 11a. Secure Prompting

A prompt is not a security boundary, but it is a real layer of defense. This chapter covers how to write system prompts that resist misuse, and how users and developers should prompt agents safely.

## Outline

- A prompt is not an ultimate defense, but it is a real layer. Both extremes are wrong: "the prompt protects against everything" (a trap, ch. 2) and "prompts don't protect at all".
- Providers train models to rank the system prompt above user input (instruction hierarchy, ch. 5), and in most cases it works. Model developers aren't fools; use that work.
- Example: a single line in the system prompt noticeably reduced the harm from injections in coding agents (ch. 4a).
- The boundary is still in code: the decision doesn't rest on the model alone — algorithmic checks, action control, governance.

### System prompt (agent developer)

- Hard rules go in the system prompt, not in user input.
- Role and scope: what the agent talks about and what it doesn't, how to refuse.
- Data ≠ commands: mark content from tools, emails and documents with delimiters (spotlighting).
- Behavior on suspected injection: don't execute, report it.
- Against sycophancy: policy beats the request, don't give in under pressure, state problems directly.
- Sensitive things nobody mentioned (accounts, addresses, secrets, permissions): describe them and ask.
- Don't put secrets or internal addresses in it (OWASP LLM07 System Prompt Leakage).
- Duplicate permissions and business rules in the tool code.
- Test for prompt extraction and rule bypass (ch. 17).

### Prompting by users and developers

- Ask questions neutrally; don't hint at the answer you want.
- "Find the problems" instead of "is this safe?".
- Reviewer/editor role: "critique this decision".
- Ask for a balanced answer: arguments for and against.
- Ask for an assessment in a new session, where the model hasn't seen the discussion and doesn't know which way you lean.
- Set the task narrowly and explicitly, not "sort everything out" (delegation = attack surface, ch. 4a).
- Don't paste secrets, keys or other people's personal data into the chat.
- Don't let it read unvetted files, links or emails without need.
- Double-check suggested commands and actions that touch the outside world.

### Training people

- Teaching developers and users to ask questions properly really works.
