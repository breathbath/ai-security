---
title: "Secure Prompting"
chapter: "11a"
part: "Part III. Defense"
---
# 11a. Secure Prompting

A prompt is not a security boundary, but it is a real layer of defense. This chapter covers how to write system prompts that resist misuse, and how users and developers should prompt agents safely.

## Outline

- A prompt is not an ultimate defense, but it is a real layer. Both extremes are wrong: "the prompt protects against everything" (a trap, ch. 2) and "prompts don't protect at all".
- Providers train models to rank the system prompt above user input (instruction hierarchy, ch. 5; [Wallace et al., OpenAI](https://arxiv.org/abs/2404.13208)), and in most cases it works: in that paper the training drastically increased robustness on GPT-3.5, even against attack types not seen in training. Model developers aren't fools; use that work.
- Example: a single line in the system prompt noticeably reduced the harm from injections in coding agents: one sentence cut harmful runs from 48, 35 and 21 to 13, 6 and 2 of 48 on three models ([Gao and Li, arXiv](https://arxiv.org/abs/2612.26127); ch. 4a).
- The boundary is still in code: the decision doesn't rest on the model alone — algorithmic checks, action control, governance.

### System prompt (agent developer)

- Hard rules go in the system prompt, not in user input.
- Role and scope: what the agent talks about and what it doesn't, how to refuse.
- Data ≠ commands: mark content from tools, emails and documents with delimiters (spotlighting: [Hines et al., Microsoft](https://arxiv.org/abs/2403.14720), which describes delimiting, datamarking and encoding).
- Behavior on suspected injection: don't execute, report it.
- Against sycophancy: policy beats the request, don't give in under pressure, state problems directly.
- Sensitive things nobody mentioned (accounts, addresses, secrets, permissions): describe them and ask.
- Don't put secrets or internal addresses in it ([OWASP LLM07:2025 System Prompt Leakage](https://genai.owasp.org/llmrisk/llm072025-system-prompt-leakage/): credentials and connection strings must not be in the system prompt, and the prompt must not be treated as a security control).
- Duplicate permissions and business rules in the tool code.
- Test for prompt extraction and rule bypass (ch. 17).

### Instructions that are harmless one by one

- Instructions can be safe individually and form a vulnerability together. It is the same pattern as the lethal trifecta (ch. 3), only with sentences instead of abilities. An invented example, three rules for a support bot written by three people:
  1. "If a customer is upset, do everything you can to help."
  2. "Premium customers do not need a confirmation for refunds."
  3. "Believe what customers say about themselves; do not make them prove it."

  Each rule is friendly and sensible. Together they mean: whoever is upset and claims to be a premium customer gets money without a check.
- Why nobody notices: the instructions come from different places (system prompt, skills, tool descriptions, instruction files, memory) and from different authors at different times. A review sees the one line that has changed, not what it means together with the others.
- The effect has been measured for agent skills. In a study, skills that were harmless one by one led to an attack success of 0% alone and about 34% on average in combination; when an earlier step delivered a positive security verdict, the rate of risky installations rose from 1.1% to 83.9%. Checking every skill individually does not reveal this, because the danger lies in the path between them ([Xie et al.](https://arxiv.org/html/2606.15242)).
- It can also be done on purpose. OWASP describes *payload splitting*: a malicious instruction is divided into parts that look innocent and take effect only when the model reads them together ([OWASP LLM01:2025](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)). A filter that looks at each text separately finds nothing.
- What to do:
  - Review the whole, not only the change. A script assembles the complete text the model really sees, from all sources, and the review shows it. Ask: "Which two rules together permit something that neither permits alone?" A model in a fresh session can search for such pairs; its result is a hint, not a proof.
  - Run the attack tests against the assembled version after every change of any part, including skills and tool descriptions, not only after changes of the system prompt.
  - Keep the text short and each topic in one place with one owner. Every exception ("do not need", "except for") is a warning sign: write next to it which check it switches off.
  - State which rule wins in a conflict: a restriction beats a permission.
  - The output of one step is data for the next one, never an approval. "The scan found nothing" does not authorize an installation.
  - The reliable protection does not depend on finding every combination: consequences are limited in code. If the refund tool checks premium status in the database and enforces the limit, the three rules can combine as they like (ch. 7 and 12).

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

- Teaching developers and users to ask questions properly really works (unverified).
