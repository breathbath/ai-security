# Instructions for agents

This repository is a public textbook on AI agent security. It is published as Markdown and read by anyone.

## Language

- Everything written to this repository is in English: chapter text, README, glossary, file names, commit messages. This applies whatever language the conversation with the agent is in.
- Translate the user's notes and corrections into English before writing them down.

## Content rules

- Only AI security information. No references to the author's own projects, employers, clients or personal work stories. Turn such cases into neutral, general examples.
- Strip all personal information before writing anything: names, email addresses, phone numbers, usernames and account IDs, company and product names tied to the author, internal hostnames, URLs, IP addresses, repository names, file paths, keys, tokens and any other secrets. Check text pasted from conversations, logs and documents especially carefully. When in doubt, leave it out.
- No progress or status markers in the text ("studied", "not started", "draft", "chapter to come", "to be discussed"). Study progress is tracked privately, outside this repository.
- The book is written in prose. New material may first be captured as short theses (bullets), as an outline of what to write; they are later turned into prose. Claims rest on sources; link them.
- Use the terms from `GLOSSARY.md` consistently. When a new key term appears, add it there.

## Structure

- `README.md`: introduction and table of contents, grouped by part, one link per chapter.
- `GLOSSARY.md`: key terms with short definitions.
- `chapters/NN-slug.md`, one file per chapter (`04a-…` for sub-chapters). Each starts with front matter:

  ```
  ---
  title: "Model behavior risks"
  chapter: "4a"
  part: "Part II. Threats"
  ---
  # 4a. Model behavior risks
  ```

- When a chapter is added, renamed or moved, update its front matter, its `#` heading and the README table of contents together.
