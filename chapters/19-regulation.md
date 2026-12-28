---
title: "Regulation"
chapter: "19"
part: "Part VII. Requirements and regulation"
---
# 19. Regulation

The [EU AI Act](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai) (Regulation (EU) 2024/1689, [text](https://artificialintelligenceact.eu/the-act/)) and [GDPR](https://commission.europa.eu/law/law-topic/data-protection/legal-framework-eu-data-protection_en) (Regulation (EU) 2016/679) as applied to agents; data access requirements in sensitive industries — banking, insurance, healthcare (local models as an option and the related trap — chapter 2).

## Outline

### Duty to report incidents: the New York RAISE Act

- The RAISE Act is a law of the state of New York for developers of frontier models, that is, models trained with more than 10^26 operations. It takes effect on 1 January 2027 ([bill S8828](https://www.nysenate.gov/legislation/bills/2025/S8828)). A company that only builds an application on somebody else's model is not a frontier developer in this sense.
- All frontier developers have to report a critical safety incident to an office in the Department of Financial Services within 72 hours of determining that it occurred, or of learning facts that give a reasonable belief that it did. If there is an imminent risk of death or serious injury, an authority has to be told within 24 hours. Developers with more than $500 million in annual revenue also have to publish a safety framework ([bill S8828](https://www.nysenate.gov/legislation/bills/2025/S8828)).
- The definition is narrow. Theft of model weights and loss of control count only if they lead to death or bodily injury. The other two cases are harm from a catastrophic risk that materializes, and a model that deceives its developer to get around controls, outside a test, in a way that materially increases catastrophic risk ([bill S8828](https://www.nysenate.gov/legislation/bills/2025/S8828)).
- Consequence (inference, not legal advice): an ordinary breach, a data leak through prompt injection or an agent that deletes a database falls outside the definition as long as none of the four cases applies. Other duties, such as data protection law, are separate. An incident like EIM1 (ch. 4a), with no reported injury and no sign of malicious intent by the model ([OpenAI](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)), would probably not have to be reported either.
- The reports are exempt from public disclosure; from 2028 the office publishes an anonymized annual summary. California's comparable law, SB 53, allows 15 days instead of 72 hours ([Morrison Foerster](https://www.mofo.com/resources/insights/260403-new-york-amends-the-raise-act-to-align-more-closely)).
- Limit for readers of this book: most of what is known about an incident inside a developer comes from the developer. A duty to report changes who is told and when, not who writes the account.

### Published safety frameworks of model developers

- Three developers describe in public which severe risks they test their models for and what follows from the result: Anthropic's Responsible Scaling Policy, version 3.4 of 8 July 2026, which calls itself voluntary ([Anthropic](https://www.anthropic.com/responsible-scaling-policy)); OpenAI's Preparedness Framework, version 2 of 15 April 2025 ([OpenAI](https://cdn.openai.com/pdf/18a02b5d-6b67-4cec-ab64-68cdfbddebcd/preparedness-framework-v2.pdf)); Google DeepMind's Frontier Safety Framework, version 3.1 of 17 April 2026 ([Google DeepMind](https://deepmind.google/frontier-safety/)). OpenAI has a second document that relates its practice to the law of California and the EU ([OpenAI](https://openai.com/index/openai-frontier-governance-framework/)).
- What they are useful for here: OpenAI's framework tracks cybersecurity as one of three categories and lists security controls such as least privilege, defense in depth and round-the-clock monitoring ([OpenAI](https://cdn.openai.com/pdf/18a02b5d-6b67-4cec-ab64-68cdfbddebcd/preparedness-framework-v2.pdf), appendix C.3).
- What they do not give: a statement that an application built on the model is safe. They concern severe risks of the model, not the permissions, tools and data of a particular agent. That part stays with whoever builds the agent.
