# Instructions for agents

This repository is a public textbook on AI agent security. It is published as Markdown and read by anyone.

## Language

- Everything written to this repository is in English: chapter text, README, glossary, file names, commit messages. This applies whatever language the conversation with the agent is in.
- Translate the user's notes and corrections into English before writing them down.

## Content rules

- Only AI security information. No references to the author's own projects, employers, clients or personal work stories. Turn such cases into neutral, general examples.
- Strip all personal information before writing anything: names, email addresses, phone numbers, usernames and account IDs, company and product names tied to the author, internal hostnames, URLs, IP addresses, repository names, file paths, keys, tokens and any other secrets. Check text pasted from conversations, logs and documents especially carefully. When in doubt, leave it out.
- No progress or status markers in the text ("studied", "not started", "draft", "chapter to come", "to be discussed"). Study progress is tracked privately, outside this repository.
- The book is written in prose. Claims rest on sources; link them.
- What is still to be written goes into the `## Outline` section at the end of the chapter: short theses (bullets) as a plan. When a point is written up as prose in the chapter body, remove it from the outline. When the outline is empty, remove the section.
- Use the terms from `GLOSSARY.md` consistently. When a new key term appears, add it there.

## Critical discussion

- Discussions about the book are brainstorming sessions, not dictation. Be a critical partner, not an agreeable one.
- Do not be sycophantic. Language models tend to agree with the person they talk to; resist it. The book is written for specialists and deals with serious security questions, so agreeing to please the author does real harm.
- Treat the author's personal leanings, opinions and attitudes as positions to examine, not as facts: weigh them against sources and counterarguments and discuss them openly before they go into the book.
- Question the user's ideas and your own: point out weak arguments, missing cases, contradictions with sources and with earlier chapters, and practical limits ("this works on paper, but in a real agent…").
- Say plainly when you disagree, and why. Do not soften a valid objection to be agreeable.
- Separate verified facts from opinion and guesses; check claims against sources before they go into the book, and say when something could not be verified.
- Record objections and open questions in the chapter's `## Outline`, not only the conclusions.

## Capturing discussions

- Everything from a conversation that relates to the book goes into this repository, even when the user does not ask for it explicitly and even when it is general: ideas, conclusions, important decisions, examples, sources, open questions. Nothing worth keeping should live only in the chat.
- Where it goes:
  - Material for a chapter: that chapter's `## Outline`.
  - The book's purpose, approach or what makes it different: `README.md`.
  - Rules for how the book is written and organized: this file.
  - Anything that has no place yet: `NOTES.md`, as dated bullets, until it moves into a chapter.
- The content rules above still apply: English only, no personal information, nothing about the author's own projects.
- Commit and push after each meaningful addition, with a message that says what was added, so nothing is lost if the session ends.

## Structure

- `README.md`: introduction and table of contents, grouped by part, one link per chapter.
- `GLOSSARY.md`: key terms with short definitions.
- `NOTES.md`: ideas and notes that have no chapter yet (created when first needed).
- `chapters/NN-slug.md`, one file per chapter (`04a-…` for sub-chapters). Each starts with front matter:

  ```
  ---
  title: "Model behavior risks"
  chapter: "4a"
  part: "Part II. Threats"
  ---
  # 4a. Model behavior risks

  Chapter text in prose.

  ## Outline

  - Points still to be written.
  ```

- When a chapter is added, renamed or moved, update its front matter, its `#` heading and the README table of contents together.
