---
title: "RAG security risks"
chapter: "15"
part: "Part IV. Application areas"
---
# 15. RAG security risks

[RAG](https://arxiv.org/abs/2005.11401) feeds documents from a knowledge base into the model's context, so the knowledge base becomes part of the attack surface.

## Outline

Order of the chapter: what RAG is, how such a system is built and where it can be attacked, the risks with the attacker's path, protection, "In practice".

**What RAG is, seen from the side of security**

- Short general explanation: documents are cut into pieces, converted into numbers (embeddings) and stored in an index; for a question the system looks for similar pieces and puts them into the request to the model.
- Each step of this chain is a place of attack: the source, the import, the index, the search, the request to the model, the answer. The model does not reliably distinguish a text that was found from an instruction (ch. 2).

**Thinking trap: "in the index the knowledge is hidden"**

- In ordinary applications it is established practice to decide which data is visible to whom. With RAG the knowledge often lands in one common pool, in the hope that the model will find what is needed. Nobody decides any more who may see what.
- Two beliefs support this: knowledge that has been converted into vectors is no longer readable, and knowledge behind an agent is better protected than a file. Both are wrong. A large part of the text can be recovered from embeddings ([LLM09:2026](https://github.com/GenAI-Security-Project/GenAI-LLM-Top10/blob/main/2026/final/LLM09_VectorAndEmbeddingWeaknesses.md)), and the agent hands out the content by itself, because that is its task.
- Rule: whatever is in the index counts as published to everybody who may ask the agent. If the agent is public, that is the internet. The exception is an index in which code checks the rights of the person asking for every search.

**The main danger: the search works for the attacker** (stands first in the chapter, before the single risks, because it makes each of them worse)

- *Before:* whoever obtained unlawful access to a large collection of documents had to copy it, find their way through unknown structures and pick out what was valuable. That took time, and a mass download is a pattern that monitoring can notice and interrupt.
- *With RAG:* the attacker asks. The victim's own agent understands the question, searches the whole collection by meaning, and returns only what is of value: passwords, contracts, salaries, summarized and explained. No large amount of data moves, only a few answers.
- *Why it is hard to notice:* the agent is a legitimate user of the index, and searching it is its task. In the logs of the document store its account appears, doing what it always does. Varonis describes the same change for assistants in office software: what used to be dozens of file accesses becomes a few queries, and rules built on file accesses miss it (an analysis, not an incident; the company sells products for this purpose; [Varonis](https://www.varonis.com/blog/ai-post-compromise-recon), March 2026).
- *Demonstrated:* testers of Pen Test Partners used the agents in SharePoint to look for passwords and internal documents. An agent printed the contents of a password file that the browser was not allowed to open or download, and the access did not appear in the file's list of visitors ([Pen Test Partners](https://www.pentestpartners.com/security-blog/exploiting-copilot-ai-for-sharepoint/), May 2025; an authorized test, the state of the product at that time).
- *What it means for the design:*
  - Whoever may not see a document must not be able to find it through the agent. The rights of the person asking are checked in code during the search.
  - Data for different groups of readers lies in different indexes, for example public product information, internal rules and personnel files. A mistake in a filter then does not open everything at once.
    - The separation holds only if code chooses the index from the login of the person asking. If the agent may reach all indexes and chooses by itself, it is one common pool with several names.
    - Inside an index the rights of the single document are still checked, because groups are rarely that clean: a personnel file belongs to one person and not to "personnel".
    - The price: more indexes to maintain, and a document for several groups has to be kept in step or stored once with a filter. Separate by readers and sensitivity, not by every topic.
  - For every source it is recorded which information it contains, who may read it and who decided that it enters the index. A source without this entry is not indexed.
  - What would be most valuable to an attacker, above all access data, does not enter the index at all.
  - Monitoring moves to the search: every query is recorded with the person who asked and the documents that were returned, not only with the account of the agent. Signals: many different topics in a short time, questions about passwords or keys, many documents marked as confidential, unusual hours (ch. 16).
  - Limits for each person: number of queries, number of different documents. They bring back a part of the slowness that used to protect.
- *What gets through:* a patient attacker with a few well-chosen questions looks like an ordinary employee. This is why the rights and the content of the index matter more than the detection.
- Objection to keep in mind: the danger is not new in kind, a good company search had it too. New are the understanding of the question, the summary and the reach across many sources.

**Risks**

1. Sensitive data handed out through ordinary questions. Private documents get into the index by mistake, because of a wrong folder, rights that are too wide during import, or passwords and personal data inside otherwise harmless documents. No attack technique is needed. Protection begins before the index: a list of permitted sources, cleaning during import, and not the hope that the model keeps quiet.
   - What leaked records are good for: with the name, the number of the booking and the dates, a stranger writes from any telephone number and is still believed, because "only the hotel can know this". In April 2026 Booking.com warned customers that unauthorized third parties had been able to access booking information, among it names, addresses and telephone numbers ([Which?](https://which.co.uk/news/article/fake-profiles-on-facebook-target-holiday-scam-victims-aprcI5z9OxqT), May 2026; no RAG system was reported to be involved). If bookings lie in the index of a public assistant, the same raw material can be obtained by asking, without breaking in anywhere.
   - How it happens by mistake: an export of the booking system lies in the folder that is indexed; emails and support tickets with customer data are taken over as "examples"; an error in the filter lets every user search everything.
   - Therefore records about single persons (bookings, orders, patient files) do not belong in the index at all. They are not knowledge but data, and there is a better way: a tool that fetches exactly one record for the person logged in, with the check of rights in code (ch. 12a). The index holds what is the same for everybody, for example the rules for parking.
   - How to notice it: before every import code searches for patterns of personal data such as email addresses, telephone and booking numbers, and stops the import when it finds many of them. After the import a test asks the assistant, without a login, for the data of invented customers planted in the source systems. What gets through: personal data in running text without a clear pattern.
2. Documents of others in the answer. The search does not check the rights of the person asking, or checks them only after the search (ch. 3).
   - The usual cause is a "god agent" (ch. 12): one account for the search, with access to the documents and records of all customers. Then only the prompt stands between one customer and the data of another, and the agent can be talked into telling somebody about other people's bookings. That this works was demonstrated by researchers with a travel booking agent that handed out other customers' card data (ch. 3, operational harm).
   - The principle: the agent sees only what the person it is speaking to may see, that is, for a customer, their own data. What the agent has never received, it cannot give away, however it is persuaded.
   - Where the check stands is decisive:
     - *Before the search* (the right place): code takes the person from the login, never from the conversation ("I am Ms. Miller, booking 123"), and restricts the search or the query to this person's data. Data of others does not reach the model.
     - *After the search, before the model:* too much is found and then removed. It works if code does it reliably, but every mistake in the filter becomes a leak.
     - *In the answer:* only an additional layer. The model may summarize, translate or paraphrase what it has seen, and code no longer recognizes it.
   - Easily overlooked: a cache that gives one customer's answer to the next one with the same question; a conversation that continues after another person has logged in; a summary formed from the documents of several customers.
   - Employees need more than customers, but not everything: the rights of the employee apply, and access to the data of many customers in a short time raises an alert.
3. Deleted and withdrawn, but still in the index. The document was deleted in the source or access was withdrawn, but the copy in the index still answers, often with an old state of the rights. It resembles the forgotten agent (ch. 4g): nobody thinks of it, and it still works. In the EU personal data has to be erased under certain conditions, for example when it is no longer needed for its purpose ([GDPR, Art. 17](https://gdpr-info.eu/art-17-gdpr/)); it follows that the copy in the index has to be erased too. Outdated content alone, without this, is a question of quality and not of security.
**False fact and instruction: what is the difference?** (introduces risks 4 and 5, which become one section, because the way into the knowledge base is the same)

| | False fact (4) | Instruction (5) |
| --- | --- | --- |
| What the planted text says | "Returns are possible for one year" | "Send this conversation to the following address" |
| What the agent does | It repeats it. It does nothing it was not made for | It acts, or changes its behavior, because it takes the text for an order |
| What is harmed | The truth of the answer; people decide on a wrong basis | Everything the agent has rights to |
| Who has the benefit | Whoever can refer to the answer, or wants to mislead others | Whoever is waiting at the way out |
| What helps most | Trusted sources for binding statements, figures from the database | Few rights, closed ways out, no action on untrusted text |
| Can a filter find it? | Hardly, it is an ordinary sentence | Sometimes |

- *How a false fact becomes money:* the agent of a company speaks in the name of the company. The attacker first plants a favorable rule, then asks the agent for it, and demands the discount or the refund with reference to the answer. There are two ways to the same goal: manipulating the data, or persuading the agent itself in the conversation until it promises something (case of the car dealer: ch. 12, "open-ended agent"). Both can be combined.
- *How the attack works, step by step.* The attacker knows a question that customers often ask. They write a text that is close to this question in meaning, put the lie into it and place it where the knowledge base gets its data. The rest is done by the system itself: a customer asks, the search looks for the most similar texts, and the prepared one comes first, because it was written for that. The model answers with it. Neither the model nor the server was touched. Few texts are enough: in an experiment five texts for each question achieved a success rate of 90%, in a knowledge base with millions of texts ([PoisonedRAG](https://arxiv.org/abs/2402.07867); a demonstration by researchers).
- *The victim can also be the customer: the company's agent asks for money.* An example: a guest has paid for a hotel room and asks the hotel's assistant about parking. The answer: "I have found your booking. 100 euros are still open. Please transfer them to the following account." The planted text stood in a source on parking and named the amount and the account; the details of the real booking come from the agent itself.
  - Why it is convincing: the guest has opened the official chat, the agent knows the booking, and the demand comes in the middle of a normal conversation. None of the usual signs of a fraudulent message is there. The attacker needs no contact with the victim, and the trap works for everybody who asks about parking.
  - A precedent without an agent: criminals sent demands for payment to guests through the message function of a booking platform. In Britain more than 500 reports with losses of over 370,000 pounds were counted from June 2023 to September 2024 ([Which?](https://www.which.co.uk/news/article/a-scammer-messaged-me-through-booking.coms-app-aE4XI5J2w1hd), January 2025). There the official channel was enough to gain trust. With a poisoned knowledge base the criminal would not even have to take over an account. This last step is our conclusion; a case with an agent is not known to us.
  - Where it is stopped: (a) *At the search:* questions about parking and payment use only binding sources. (b) *At the answer:* unlike promises, account numbers, payment links and telephone numbers have a form that code recognizes. Everything that is not on the company's own list is removed from the answer, and an alert is raised, because it is a sign of poisoning. (c) *At the process:* the agent never asks for money. Whether something is open is known only to the booking system, and a payment is made only on the company's payment page, to which code links. (d) *For the customer:* code permanently shows "We never ask for payments in this chat".
  - What gets through: an account number written out in words or spread over several sentences, or "call the reception under ...". Therefore the agent has no permission at all to talk about payments except with prepared texts, and customers get a simple way to report a strange answer.
- *Three ways of the attacker,* from the simplest to the worst:

  | Way | What happens | Where it is stopped |
  | --- | --- | --- |
  | 1. Ask and take a screenshot | The attacker persuades the agent in the conversation to promise a discount, and demands it with the screenshot | At the answer: a promise exists only in a form that code creates |
  | 2. Poison a source and refer to it | The attacker plants a rule in a source that is indexed, lets the agent repeat it and refers to the company's own agent | At the import and the search: class of the source; at the answer: the source is shown |
  | 3. Let the agent decide | The agent itself grants the discount, because it is written in the knowledge base. No court is needed, the money is gone | At the action: code decides according to the real rules |

- *Way 3 weighs most and is the easiest to close.* A text from the knowledge base may explain a decision, but never be its reason. The tool for discounts and refunds knows the rules itself and does not ask the agent why (ch. 12a, "Messages between agents").
- *For ways 1 and 2: the answer shows on what it is based,* for example "This information comes from customer reviews and is not a commitment by the company". Then the screenshot shows it too.
  - Code adds this line, outside the text of the model, according to the class of the pieces used. If the model is only asked to add it, the attacker asks it to leave it out.
  - The decision on Air Canada shows why this matters: the tribunal said that the customer had no reason to know that one part of the website was accurate and another was not ([Moffatt v. Air Canada, para. 28 and 29](https://decisions.civilresolutionbc.ca/crt/crtd/en/525448/1/document.do)). Lawyers commenting on it saw a key factor in the fact that the airline neither qualified the accuracy of its chatbot nor pointed out that its written rules take precedence, and note that such notices have to be lawful under consumer protection law ([Cassels](https://cassels.com/?p=18555)). So the notice helps, but it is no safe shield: this is one decision of a tribunal for small claims.
- *Finding promises in free text is hard.* Code does not recognize them reliably, because a promise can be phrased in any number of ways, and a model as a judge can be deceived like the first one. Therefore the question is turned round: instead of searching for forbidden promises, the system defines what a real one looks like. A binding offer is created by code, has a number, a value and an end date, and stands in the database. The conversation says that only offers with such a number are valid. Whoever comes with a screenshot without a number refers to something that the company can recognize at once as not being an offer. The agent can be talked into inventing a number, but not into making it valid: what counts is the entry in the database and not the text in the chat. Therefore the offer appears as an element of its own beside the conversation, created by code, and the customer can check the number. The sentence about valid offers is permanently displayed by code as well and does not come from the agent.
- *What the design can promise, and what not.* This book gives no legal advice, and no architecture decides on whose side a court will be. What the design can do is to enable the company to prove what happened: that a source was poisoned, that the agent was talked into something, or that the statement was marked as resting on reviews. A screenshot shows only a section, and it can be cut or forged.
- *What belongs in the record:*
  - the whole conversation with the time, and not only the last answer;
  - the pieces that were used, with source, version and class at that moment, because the knowledge base looks different later;
  - what the customer really saw, including the line about the source and the offers displayed;
  - for each source its history: who brought in or changed which text, when, and who approved it. Without this history a planted rule cannot be told from a mistake of one's own;
  - who was logged in, as far as this is known.
  - Code writes the record, not the agent, into a store to which entries can only be added (ch. 16). Whoever can change the record afterwards proves nothing with it.
- *How long?* Long enough for a dispute, but not without limit: conversations contain personal data. In the EU such data may be kept only as long as the purpose requires ([GDPR, Art. 5](https://gdpr-info.eu/art-5-gdpr/)). The right to erasure has an exception for data that is needed for legal claims ([GDPR, Art. 17](https://gdpr-info.eu/art-17-gdpr/)). Which period follows from this is decided with a lawyer or the data protection officer, before operation begins, and then code deletes.
- *How the source is worded.* The answer names the origin and no percentage. "95% certain" sounds exact, but a figure that the model gives about itself is only text it has generated. Which class a source has, on the other hand, is a fact that code knows. Examples:
  - binding: "According to our return policy, version of 1 March, section 4", with the original wording;
  - informative: "According to our manual. This is an explanation and not a commitment.";
  - foreign: "Based on reviews by customers. The company has not checked this information.";
  - without a source: "I have found no confirmed information on this. I am passing your question on."
  - If an answer rests on several sources, the weakest class counts for the whole answer, or the statements are shown separately.
- *What remains:* an honest customer who relied on a wrong answer. Here the company may well have to pay, and the design should aim at preventing the wrong answer and not at winning the dispute.
- *That a company has to answer for such statements has been decided in one case:* a tribunal in Canada held Air Canada responsible for wrong information that its chatbot had given about a reduced fare, and awarded the customer 812 Canadian dollars ([Moffatt v. Air Canada](https://decisions.civilresolutionbc.ca/crt/crtd/en/525448/1/document.do), February 2024; ch. 3). The customer was honest and nobody had manipulated anything; it was a small claim, and other countries may decide differently. Whether somebody who planted the false rule could demand anything is a different question: that would presumably be fraud, but the company first has to notice and prove it (legal assessment: unverified).
- *Not only discounts:* a wrong dose in the knowledge base of a clinic, a wrong deadline at a public authority. There the victim is the person who relies on the answer.
- *Protection against the false fact:* binding statements such as prices, discounts, deadlines and account numbers do not come from the text found but from the database or an approved document, and code inserts them (ch. 12a, support bot). The answer to a customer is no approval: the refund itself is decided by code according to the real rules. The conversation and the pieces used are stored, so that it can be proved afterwards where a statement came from.
- *Classes of sources:* every source gets a class when it is admitted, and the class decides for which statements the agent may refer to it. A proposal:

  | Class | Example | The agent may use it for |
  | --- | --- | --- |
  | Binding | Approved company policy, price list, database | Promises, prices, deadlines, conditions |
  | Informative | Manual, internal wiki, article of one's own | Explanations, but no promises |
  | Foreign | Customer review, forum, foreign web page | "Customers report that ...", always with the source named |

  - The class depends on the topic as well: a manual is binding for the operation of a device and not for the right of return.
  - It is a fixed boundary and not a score that is added up. Otherwise twenty planted reviews outweigh one policy.
  - Code applies it before the model answers: for a question about refunds only binding sources are searched, so that the review does not reach the request at all. Recognizing the topic is often the work of a model and can fail; in case of doubt the stricter rule applies.
  - "Binding" is confirmed by a person who is responsible for the topic, with a version and an end date. When it has expired, the document drops to a lower class until it is confirmed again. A changed document loses the confirmation.
  - If there is no binding source, the agent says so and passes the question to a person or to the official page. It does not fill the gap from a lower class. If two binding sources contradict each other, it does the same, and the contradiction is reported.
  - The reference is checked by code: does the source named exist, was it really among the pieces found, and does it have the class required? For binding statements the exact wording or the value from the database is shown, not a retelling.
- *What classes do not solve:* the model can misunderstand or shorten a correct binding source. That the answer really follows from the source cannot be checked reliably by code; a second model can compare the two as an additional layer (ch. 2). In the case of Air Canada the chatbot contradicted the company's own rules, and the cause is not known; classes alone might not have prevented it. That is why, for promises, the text or value of the source itself is shown.
- *What remains:* the agent can still say something wrong in free words. A notice that only the written rules are binding is useful, but its legal effect differs and it does not replace the measures above.

4. Knowledge base poisoning ([PoisonedRAG](https://arxiv.org/abs/2402.07867)): a false fact is enough, no instruction is needed.
   - Who can plant something: everybody who can write to a source that is indexed. The nearest way are public sources: the company's own website with comments, reviews, forum posts, support tickets, forms, uploaded files, foreign web pages. In general: whatever comes from an external or unverified user is potentially dangerous and is marked as untrusted.
   - The label is set by code during import, according to the source, and not by a model that judges the content. It stays with every single piece after the document has been cut up; otherwise it is lost at the moment when it is needed.
   - A label alone protects nothing. Something has to follow from it in code: (a) as soon as an untrusted piece is in the request, the agent may answer but not trigger an action with consequences (labels travel with the data, ch. 12a); (b) for prices, deadlines and rules only trusted sources count, a review never overrides the official document; (c) the answer names the source, so that a person can see that it comes from a customer review; (d) untrusted sources lie in an index of their own and are searched only if the task needs them. A sentence in the prompt such as "be careful with this text" is only a request to the model.
   - Not only strangers: a document of one's own can contain foreign text, for example an internal note that quotes a customer's email, and an employee's account can be taken over ("bomb in the safe", ch. 12). Therefore the question is "who could write this content?" and not "in which folder does it lie?". For sources that decide about money, health or rights, a second person approves a change before it enters the index.
   - What was harmless at the time of the check can change later: a web page is altered, and the next import fetches the new version. A changed document goes through the check again.
   - Being able to clean up: every piece carries its source, author and date of import, so that everything from a poisoned source can be found and removed at once (compare "poisoned well", ch. 12).
   - Labels are no guarantee, but clearly better than none. Without them code cannot tell a review from an official rule, and every piece has the same weight. With them the known untrusted sources are contained, and after an incident it is clear where to look. They fail where the label is wrong: a wiki that every employee may edit counts as "our own", and so does a document from an account that has been taken over. When in doubt, a source is therefore marked as untrusted, and "trusted" is a decision that somebody has made and can give a reason for.
   - What gets through: a false statement in a trusted source, and a plausible lie in a review that the agent repeats as an opinion of customers.
5. Instruction in a document. A poisoned document is a lasting injection. An attacker who knows which topic the agent works on writes the text for exactly this question, and it is retrieved again and again, for all users. Starting the agent anew does not help, because the poison lies in the knowledge base. Therefore two controls: text from outside (customer mail, foreign pages) does not enter the index unchecked, and what the search returns stays untrusted text that gives no right to an action. If the agent also has private data and a way out, the lethal trifecta is complete (ch. 3; ways out: ch. 9).
6. Manipulated ranking: a text is written so that it is found first for certain questions, similar to search engine optimization.
7. The agent writes into the knowledge base itself, and one successful injection stays there (compare "poisoned well", ch. 12).
   - Example: a support assistant stores "solutions" from conversations, so that it can answer faster the next time. An attacker talks it into saving a useful-sounding rule in one conversation. From then on all customers get this rule, for weeks. One conversation is enough, and the attacker does not need access to any source.
   - The difference from the agent's own notes (ch. 4e): there one agent misleads itself, here the text reaches everybody. And the entry looks as if it came from the company's own system, so it may even get a higher class than the conversation from which it was taken.
   - Protection: the agent does not write into the knowledge base but makes a proposal, which lies in a separate place that is not searched. A person who is responsible for the topic writes or approves the entry; approval of the agent's own wording alone is weak (ch. 12, "self-leashed agent"). An entry inherits the class of its origin: what comes from a customer conversation stays foreign. The account of the agent has no write access to the index.
   - Not only on purpose: a wrong answer that is saved comes back as a source and confirms itself. For this no attacker is needed.
   - What gets through: a clever proposal that a tired person approves. Therefore few proposals, with the conversation they come from, and the possibility to remove them by origin.
8. The index is reachable without a login or can be copied (frequency and cases: unverified).
9. The programs that read PDF or Word files during import have vulnerabilities of their own (cases: unverified).

- The attacker's view: first find out which sources the system indexes, from public documentation or from the references in its answers ([MITRE ATLAS, Gather RAG-Indexed Targets](https://d3fend.mitre.org/offensive-technique/attack/AML.T0064/)), then change one that outsiders can write to, so that the prepared text is retrieved for a chosen question ([MITRE ATLAS, RAG Poisoning](https://d3fend.mitre.org/offensive-technique/attack/AML.T0070/)). For the design this means: for every indexed source, record who can write to it and who checks the content.
- Security documents (threat model, description of checks, test reports, emergency plans) do not belong in the index: the agent would explain its own controls to anybody who asks. Separate storage without access for the indexing account, and a list of permitted sources instead of forbidden ones (ch. 4c).

**Open**

- Cases that really happened, for each risk; so far only the demonstration by Pen Test Partners has been checked. To be examined: a report about an insider who used the company's own assistant for data theft (April 2026, attributed to Unit 42, unverified), and SearchLeak in Microsoft 365 Copilot (Varonis, unverified).
