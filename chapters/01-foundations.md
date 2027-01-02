---
title: "Language models and agents"
chapter: "1"
part: "Part I. Introduction"
---
# 1. Language models and agents

First there were the models. Somebody typed a question into a window, and a program answered in whole sentences, about almost any subject. Millions of people got to know artificial intelligence in this way. Then the models were given tools: they could not only answer but also do something. This is how today's agents came about.

This chapter introduces the subject without going into technical detail. It explains what a language model is, what it is used for and how agents have grown out of it, how the two differ and what each of them is good at. At the end it turns to the other side of these abilities, with which the next chapter deals.

## First came the models

A language model is a program that produces text in answer to text. Today's models are called large language models, LLM for short. They have learned from an enormous amount of text and can therefore explain, summarize, translate and write. Asked a question, a model answers, and then it waits for the next one. It is like an adviser on the telephone: the advice may be excellent, but the adviser does nothing.

Software that uses such a model is called an **LLM-based application**. In its simplest form the course is fixed in code: the program sends a text to the model, receives an answer and continues as its developers have laid down. Typical uses are:

- **Answering questions**, about a subject in general or about a company's own documents.
- **Summarizing:** a long report, the minutes of a meeting, a hundred customer reviews.
- **Writing and rewriting:** a first draft of a letter, a product description, a simpler version of a difficult text.
- **Translating** from one language into another.
- **Sorting and extracting:** which department is an incoming letter meant for, and which date and amount does an invoice contain?
- **Helping with programming:** explaining a piece of code or suggesting the next lines.

The advantages are considerable. One can speak to a model in ordinary language, without learning a program first. One and the same model can be used for very different tasks. It answers within seconds, at any hour. And because it only produces text, a person or a program can look at the result before anything happens.

## Agents have grown out of the models

An answer is often only half of what one needs. A model can explain how to book a table, but the booking remains for the person to do. So the next step suggested itself: the model was connected to tools, for example a search, a calendar, a database or a mailbox, and was allowed to use them by itself. The result is an **agent**. An agent is rather like an employee who is given a task, a desk and the keys that the task requires.

"Find a date in May on which all four of us have time, book a table and send everybody an invitation." A model alone would write a friendly text about it. An agent looks into the calendars, chooses a restaurant, books the table and sends the invitations.

An agent differs from a model that only answers in the following points:

- **It acts.** It uses tools and changes something in the world: an appointment, an order, a file.
- **It chooses its own way.** It receives a goal, chooses the next step, looks at the result and chooses again. Anthropic draws the line in the same place: on one side systems in which models and tools follow paths laid down in code, on the other side agents, in which the model directs its own process and its use of tools ([Anthropic](https://www.anthropic.com/research/building-effective-agents)).
- **It works over many steps**, sometimes for hours, without a person looking at each of them.
- **It has access** to data and systems, because without it there would be nothing it could do.
- **It can remember.** Many agents take notes and use them again in the next conversation.

In practice the transition is gradual, and many products contain both.

The difference shows when a customer of an online shop writes "My parcel has not arrived":

| | Application with a language model | Agent |
| --- | --- | --- |
| What it does | explains how long a delivery takes and whom to contact | looks up the order, asks the carrier and sends a replacement |
| Who chooses the next step | the code or the customer | the model |
| How it gets to the result | on a path that is laid down in code | on a path that can be different each time |
| What the model can reach | the text that the program gives it | everything that its tools permit: orders, addresses, the warehouse |

A **chatbot** can be either, because the word describes only the chat window. What counts is not the window but whether there is an agent behind it that can do something.

## What agents are used for

Agents are useful wherever a task consists of several steps and the next one depends on what the previous one has found:

- **Customer service.** An agent answers questions at any hour, looks up the contract or the order, and settles simple cases completely, such as a changed address or a replacement.
- **Research.** An agent searches many sources, compares what it finds and writes a summary with references.
- **Work with documents.** An agent reads incoming invoices, compares them with the orders and asks when something does not match.
- **Software development.** A coding agent finds the cause of an error, changes the program, runs the tests and corrects its own change until they pass.
- **Operation of computer systems.** An agent looks for the cause of a fault in several systems at once and suggests a repair.
- **Personal assistance.** An agent sorts the mail, prepares answers and keeps the calendar.

An agent keeps the advantages of the model and adds others:

- **It completes a task** and does not stop at the advice.
- **It deals with cases nobody has foreseen.** An ordinary program stops where its rules end. An agent looks for a way, which makes it useful for problems whose steps cannot be laid down in advance ([Anthropic](https://www.anthropic.com/research/building-effective-agents)).
- **It connects systems that did not know each other.** What people used to copy from one window into another, the agent takes along by itself.
- **It takes over the tiring part**, at night as well. People gain time for what requires judgment, experience and contact with others.
- **It makes help available to more people.** A small company can offer a service for which it could never have employed a department of its own.

## The other side of these abilities

These are good reasons for using agents, and this book does not want to talk anybody out of them. But it is exactly these abilities that have a second side. An agent that understands ordinary language also understands the sentence of a stranger. An agent that finds its own way can find a wrong one. And an agent that connects many systems can do harm in all of them. The introduction to this book tells of strangers who took over Instagram accounts by asking an AI assistant for help. Nobody had to steal a password or get into the owner's mailbox. A polite request to a helpful program was enough. Systems with agents that are built without thinking of this are exposed to new security risks. This is why this book was written. [Chapter 1c](01c-introduction-to-security.md) gives an introduction to their security.

## How to read the book

The introduction describes the parts of the book and why they follow each other in this order ([How the book is built](../README.md#how-the-book-is-built)). The book does not have to be read from beginning to end. After this chapter and the introduction to security (ch. 1c), the order depends on the task:

| Reader | Start with | Pay particular attention to |
| --- | --- | --- |
| Developers who build agents | 1a, 1b, 3, 7, 8, 12a, then the cookbook | which rules are enforced by code and which only by a prompt |
| Developers who work with coding agents | 13, 11b, 4a | what the agent can reach on the computer, and how its work is checked |
| Operations and platform engineers | 1a, 8, 8a, 10, 16, 16a, 4g | what an agent can reach at runtime, how an attack would be noticed, and who can stop the agent |
| Those who decide about agents or use them | 1b (the questions for every new feature), 2, the cases in 3 | what the worst result would be, and who confirms critical steps |
| Security specialists new to AI | 1a, 11 (the comparison with traditional security), 3, 5, 6, 12, 16, 17 | where familiar methods carry over and where they do not |
| AI practitioners and enthusiasts | 1a, 4a, 2, the cases in 3, then 13 for those who use a coding agent | what an agent of their own can reach, and whose texts it reads |

Those who build an application with a language model but without an agent find what concerns them above all in chapters 1a, 5, 6, 9 and 11a, and in the first part of chapter 3.

Some habits help with every chapter. Keep a system of your own in mind and ask of each threat whether it could happen there. And check the sources where a statement matters for a decision: the field changes quickly, and the links show what a statement rests on and how old it is.
