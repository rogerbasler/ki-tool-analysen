# AI Tool Reviews, week 51/2026

**Date:** 20 December 2026  
**Research period:** 13 to 20 December 2026

## Weekly summary

This week AI leaves the chat window and works where people work: in the email client, in the CRM, in the document store. To do so it needs rights that only people used to have: screen recording, control of mouse and keyboard, read and write access to files. ChatGPT Skydive requires screen recording and device control and can only be used in Switzerland and the EU with Business Premium seats at 100 to 125 US dollars a month; Claude Quick Write types into any application but is only available on personal plans without a data processing agreement; the Box plugin for Claude writes results straight back into the document store and inherits the existing Box permissions for this. Introducing such tools therefore becomes a question of rights assignment by IT rather than a tool choice by individual employees. The closer AI works to the operating system, the more the assignment of rights determines its value and its risk.

- Gemini 4 Helium (7.8/10): Google's new fast model needs considerably fewer output tokens for the same results and is available in the Gemini app, in Workspace and via Vertex AI with a data processing agreement.
- Box plugin for Claude (7.5/10): Claude fetches files from Box, edits them and stores the results back there, under the existing permissions and with industry skills for financial services, life sciences and legal.
- Claude Quick Write (7.4/10): Dictation and writing requests at the press of a key in almost any application, in German, without storing the audio and already on the free plan.
- Rule of thumb: Before an AI tool may use the screen, keyboard or document store, write down which applications are approved, which data becomes visible in the process and under which contract it is processed.

**Trend:** AI works directly in applications, files and on the screen, and the assignment of rights decides its value and risk.

**Update of 20 December 2026, ChatGPT Skydive:** Until 2 January 2027, OpenAI gives Business standard seats up to one hour of Skydive a week, including in Switzerland and the EU. A pilot is therefore possible without a Premium seat; afterwards access ends without an upgrade.

| Category | Tool | Relevance |
|---|---|---:|
| Text | Gemini 4 Helium | 7.8/10 |
| Design | Lyria 4 | 6.7/10 |
| Data / Knowledge | Box Plugin for Claude | 7.5/10 |
| Research | Hydra 1 Flash | 7/10 |
| Agents | ChatGPT Skydive | 7.3/10 |
| Transcription | Claude Quick Write | 7.4/10 |

---

## 1. Gemini 4 Helium

**Category:** Text  
**Relevance rating:** 7.8/10  
**Website:** https://gemini.google/  
**Signal this week:** Google released Gemini 4 Helium on 18 December 2026, the successor to Gemini 4 Hydrogen. The model is also the default model of the new Gemini agent, which Google enabled for Workspace Business plans in the same week.

### Short description

Fast language model for large volumes of tasks, parallel agent subtasks and coding work, for companies in Workspace and for developers via the API.

Gemini 4 Helium is the fast execution tier of the Gemini 4 family. Google positions it so that the larger model Gemini 4 Neon coordinates open, difficult tasks while Helium handles clearly scoped subtasks, such as extracting data from documents, classifying requests or individual coding steps. Compared with its predecessor it is said to produce over 40 per cent fewer output tokens at the same performance; tokens are the computing and billing units of a language model. The context window holds one million tokens, which corresponds to several hundred pages of text.

In the Gemini app, automatic model selection picks Helium even on the free plan when it suits the request. Google AI Pro and Ultra subscribers also get it in AI Mode in Google Search. Companies on Workspace Business Standard and Plus use it through Gemini for Business and the Gemini agent, which carries out multi-step tasks across Gmail, Drive and Calendar. An official model card could not be viewed at the editorial deadline; the performance figures come from trade reports. A low score in a test for secure code stands out.

### Use cases

- Document processing: Extract hundreds of invoices, contracts or applications in parallel and file them in structured form.
- Long documents: Summarise tenders or contract sets of several hundred pages in one pass and query them for clauses.
- Workspace agent: Automate recurring team tasks across Gmail, Drive and Calendar, with connections approved by the admin.
- Coding: Run smaller coding steps faster and more cheaply, followed by a security review of the code.

### Pricing

Free tier: No cost in the Gemini app via automatic model selection. Google AI Plus CHF 5, AI Pro CHF 17, AI Ultra CHF 100 or CHF 170 a month. Workspace team plans: Standard USD 20 (annual) or 25 (monthly), Premium USD 100 or 125, Enterprise USD 30 or 35 per person a month. Vertex AI per million tokens: input USD 1.50, output USD 7.50 at the global endpoint; regional endpoints USD 1.65 and 8.25; batch at half price. Whether the Gemini API offers a free quota for Helium is not documented.

### Data protection

Server location: In Vertex AI, stored data stays in the chosen region; with the EU multi-region, processing also takes place in EU member states, but explicitly not in Switzerland. The lowest price applies to the global endpoint, which does not guarantee data residency. Policies: With paid API use and Vertex AI, content is not used for product improvement and the Google Cloud Data Processing Addendum applies. For users in the EEA and Switzerland, the terms of the paid services also apply to free API use. In Gemini for Business, content is neither reviewed by humans nor used for training without permission; data regions and Vault do not apply at launch. GDPR and Swiss FADP: Usable with a data processing agreement; for Swiss personal data choose a regional endpoint and check the region. Model-specific certifications are not documented. Self-hosting is not possible.

### Strengths

- Cost: Published, low token prices, batch at half price.
- Availability: Usable at the same time in the app, Workspace, API and Vertex AI.
- Contract: Data processing agreement and no training on paid use.
- Context: One million tokens for long documents.

### Weaknesses

- Data residency: EU processing excludes Switzerland, the global endpoint guarantees no region.
- Workspace: Data regions do not apply to the Gemini agent at launch.
- Transparency: Official model card and performance figures not verified.
- Code: Low score in the test for secure code.

### Practical assessment

For companies that process large volumes of documents or requests automatically, Gemini 4 Helium is an obvious candidate: fast, inexpensive and usable under contract. Anyone processing Swiss personal data plans the region deliberately and expects a surcharge of around ten per cent for a regional endpoint. The model can be tested with a tightly defined batch of 50 real documents, measuring results, cost per document and error rate against the current process. Generated code needs a security review before use.

**Relevance rating:** 7.8/10

---

## 2. Lyria 4

**Category:** Design  
**Relevance rating:** 6.7/10  
**Website:** https://deepmind.google/models/lyria/  
**Signal this week:** Google DeepMind released the music model Lyria 4 on 15 December 2026, available in Flow Music, in Google AI Studio and via the Gemini API. In the Gemini app it starts as an early preview for Google AI Ultra.

### Short description

AI model that creates pieces of music of up to five minutes and reworks individual sections or instruments in a targeted way, for marketing, video production and podcasts.

Before producing any sound, Lyria 4 creates a song plan with timestamps: tempo, instrumentation, transitions and lyrics. Only then is the audio generated, in studio quality at 48 kHz and with a length between 45 seconds and five minutes. Text descriptions, a hummed melody, a single instrument track or a short style clip of 5 to 20 seconds can serve as input.

What is new is the editing of existing pieces. Individual instrument tracks can be extracted, swapped or rearranged, a specific time window can be rewritten while the rest stays unchanged, and a whole piece can be moved into another genre. The model translates lyrics into six languages; German is not among them. Every generated or edited track carries an inaudible watermark (SynthID) that can be checked in the Gemini app. Google itself names weaknesses with very short changes in dense arrangements, with changes of time signature and with pronunciation in some languages. Uploads containing vocals are currently not allowed via the API.

### Use cases

- Marketing: Create campaign jingles and generate variants by changing genre for A/B tests.
- Video: Adapt background music for product videos so that individual sections match the cuts.
- Podcast: Develop an intro, outro and transitions from a hummed melody.
- Events: Arrange music for keynotes or trade fair loops with different instruments depending on the audience.

### Pricing

Gemini API: USD 0.10 per request, paid tier only, each edit counts as a separate request (figure from trade reports, not yet listed on the official pricing page). No free quota documented in the API. Gemini app: Only in Google AI Ultra (USD 99.99 or 199.99 a month in the US; CHF price for Lyria 4 not documented). Prices and credits in Flow Music not documented. Free tier: not documented.

### Data protection

Server location: not documented. Policies: With paid API use, inputs and outputs are not used for training; Google logs them for a limited time for abuse detection, and a Data Processing Addendum applies. For users in the EEA and Switzerland these rules also apply to free use. Rights: Google claims no ownership of the outputs but may generate the same or similar content for others; responsibility for use lies with the users. An explicit licence for commercial use of music is not documented, and Lyria is not on the list of Google services indemnified against copyright claims. A lawsuit by musicians over the training data of Lyria 3 is pending. Country availability of Flow Music not documented. GDPR and Swiss FADP: Data processing agreement with paid API use; a specific assessment is not documented. Self-hosting is not possible.

### Strengths

- Editing: Change sections and individual instruments without regenerating the whole piece.
- Quality: Pieces of up to five minutes at 48 kHz.
- Labelling: SynthID watermark on every track.
- Cost: Clear price per request in the API.

### Weaknesses

- Rights: No explicit commercial licence and no indemnity documented.
- Language: German is missing from lyric translation.
- Access: In the Gemini app only on the expensive Ultra plan, no country list for Flow Music.
- API: Uploads containing vocals not allowed.

### Practical assessment

Lyria 4 suits internal presentations, jingle prototypes and drafts that an agency or composer later produces. For advertising, monetised videos and client projects a clear licence is missing; check the terms of use first and, if in doubt, use licensed production music. A sensible test: score an existing product video with three variants and assess them internally without publishing the results.

**Relevance rating:** 6.7/10

---

## 3. Box Plugin for Claude

**Category:** Data / Knowledge  
**Relevance rating:** 7.5/10  
**Website:** https://www.box.com/  
**Signal this week:** Box and Anthropic announced an expanded partnership on 17 December 2026: the Box plugin for Claude now uses Anthropic's MCP file transfer and brings first industry skills for financial services, life sciences and legal. It is generally available to all Box customers.

### Short description

Connection between the Box document store and Claude that lets agents find and edit documents and store the results back in Box under the existing permissions, for companies with large document holdings.

The plugin connects Claude to Box via the Model Context Protocol (MCP). MCP is an open standard through which AI assistants access external systems. Files are now transferred directly to the Box server instead of taking the detour through the conversation window. Claude can thus retrieve files of any type, process them and save new or revised documents back to Box. Before a request, files can be selected specifically via @-mention, and changes are checked in a preview before saving.

The Box permissions continue to apply: an agent only sees what the signed-in person may see. Sign-in runs via OAuth, and the admin has to enable the integration in the Box AI settings. On top come prepared skills, meaning repeatable work instructions with Box content whose results are prepared for human review: flagging missing information in insurance applications, comparing study protocols, setting up a virtual data room for due diligence. Box states that the direct file route saves tokens; this has not been measured.

### Use cases

- Insurance: Check application and claims files for missing documents before a decision is made.
- Transactions: Set up a virtual data room with folder structure and access rights for due diligence.
- Pharma and medtech: Compare study protocols and reports and file the result in Box with a traceable record.
- Sales and HR: Draft proposals from approved price lists and adapt onboarding material into German, French and Italian.

### Pricing

No surcharge for the plugin documented; a Box plan and a paid Claude subscription are required, which Claude plan exactly is not documented. Box per person a month, minimum three people (USD): Business Starter 5, Business 15, Business Plus 25, Enterprise 35, Enterprise Plus 50, Enterprise Advanced from 70. The higher prices for monthly billing are 7, 20, 33 and 47. AI units: 1,000 a month in Enterprise, 2,000 in Enterprise Plus, 20,000 in Enterprise Advanced. Free tier: no free business plan, only a trial. CHF prices not documented.

### Data protection

Server location: By default Box stores data in the US (Google Cloud). Box Zones offer ten regions, now including Switzerland, as an add-on from Enterprise Plus; storage, preview and conversion run in the region, other processing takes place in the US, and AI processing is not documented for Zones. Data flow: Whatever Claude reads becomes part of the conversation and is processed by Anthropic; processing in the EU or Switzerland is not documented for this. Policies: Box does not train on customer content without explicit consent. Anthropic does not train on inputs and outputs on commercial plans by default. Both offer a data processing agreement. Box bases transfers on the EU-US and Swiss-US Data Privacy Frameworks and standard contractual clauses and is certified to ISO 27001, 27017, 27018, 27701, SOC 2 Type II and C5. GDPR and Swiss FADP: Well covered on the Box side; the transfer to Anthropic needs to be assessed separately. Self-hosting is not possible.

### Strengths

- Permissions: Box rights and governance also apply to agents.
- Filing: Results land directly in the document system instead of via copy and paste.
- Compliance: Broad certification, Swiss-US Data Privacy Framework, Box Zone Switzerland.
- Availability: Generally available to all Box customers.

### Weaknesses

- Data flow: Content goes to Anthropic without documented processing in Europe.
- Cost: Two subscriptions needed, Swiss data region only from Enterprise Plus as an add-on.
- Maturity: MCP file transfer is new, the exact Claude requirement unclear.
- Scope: Skills only for three industries so far.

### Practical assessment

For companies that already use Box as their central store and use Claude in teams, the plugin is the most direct way to let AI work on real documents without weakening the rights structure. Before starting, clarify which folders are released for agents and record the data flow to Anthropic in the record of processing activities. A good test is a closed project file with known gaps, where you can check whether the skill finds them.

**Relevance rating:** 7.5/10

---

## 4. Hydra 1 Flash

**Category:** Research  
**Relevance rating:** 7/10  
**Website:** https://www.perplexity.ai/hub/blog/hydra-multi-agent-rl-for-research  
**Signal this week:** Perplexity released Hydra 1 Flash on 16 December 2026: open model weights, open-source coordination software and a command-line tool for research teams made up of several AI agents. The model is also available via the Perplexity API.

### Short description

Open research model in which several agents split a task, warn each other about misleading sources and deliver referenced results, for legal, market and financial research.

Hydra 1 Flash is based on GLM-5.3-Flash from Z.ai, a model with 321 billion parameters of which only a part is active in each computing step. Perplexity did not change the base model but trained small add-on modules with reinforcement learning. Several identical agents work in parallel, each with its own working memory. One agent splits the task and submits the final result, the others research sub-questions. Via a shared message board they warn each other about misleading sources and avoid duplicate work.

In training, a grading agent checked every cited reference against the saved page. Whether the released version checks sources in the same way is not documented. In the independent comparison by Vals AI, Hydra leads open models in legal research, at around 0.09 US dollars per task and just under five minutes of runtime; in the overall ranking it is 12th of 49. Perplexity itself cites its own comparison figures that match expensive top models. The model does not reliably follow structured output formats.

### Use cases

- Legal research: Produce a first draft on case law and literature with saved references, which lawyers then review.
- Market analysis: Capture providers, prices and product changes across many websites in parallel.
- Due diligence: Collect public information on a target company from registers, press and proceedings in a traceable way, on your own infrastructure for confidential mandates.
- Financial research: Gather data for analysts' questions and back it with sources.

### Pricing

Perplexity API per million tokens: input USD 0.15, output USD 0.50, cached input USD 0.03. Web search USD 2.50 per 1,000 calls (USD 1.00 with Fast Search), page fetch USD 0.0005 per call. In the legal comparison around USD 0.09 per task. The model weights can be downloaded free of charge (licence MIT as per trade reports, not verified independently). A free API quota is not documented. Hardware for self-hosting not documented; with 321 billion parameters a server with several data centre GPUs is needed.

### Data protection

Self-hosting: Possible because the weights are open; this allows the model to run in Switzerland or the EU. The reference tool calls the Perplexity API for inference and web search by default; fully local operation requires your own inference and your own search, and the configuration is not documented. Via the API: Perplexity does not use customer content for training by default, retention periods depend on configuration and account, zero data retention only by written agreement. SOC 2 Type II and ISO 27001:2022. The data processing agreement relies on EU standard contractual clauses and Irish law; the Swiss FADP is not mentioned. Server location not documented. GDPR and Swiss FADP: API use means processing by a US provider; for confidential files self-hosting is the cleaner route.

### Strengths

- Openness: Weights freely available, self-hosting possible.
- Cost: Very low token prices in the API.
- Method: Agent team with saved references and short runtimes.
- Comparison: Leads open models in legal research.

### Weaknesses

- Performance: Only 12th of 49 overall, Perplexity's own comparison figures.
- Operation: High hardware requirements, reference tool depends on the Perplexity API.
- Contract: Server location and retention not documented, Swiss FADP not addressed.
- Technology: Structured outputs unreliable.

### Practical assessment

Hydra 1 Flash is aimed at law firms, consultancies and research teams with their own IT or a development partner, not at individuals without a technical environment. It becomes interesting where research must stay confidential and operation on your own infrastructure is wanted. For a test via the API, ten completed research assignments with known results are suitable, comparing hit rate, quality of references and cost per assignment. Results remain drafts that a specialist reviews.

**Relevance rating:** 7/10

---

## 5. ChatGPT Skydive

**Category:** Agents  
**Relevance rating:** 7.3/10  
**Website:** https://openai.com/index/meet-skydive/  
**Signal this week:** OpenAI introduced Skydive for the ChatGPT desktop app on the Mac on 14 December 2026; since 18 December it has also been available on Windows. In Switzerland and the EU it is normally only available with Business Premium seats; until 2 January 2027, Business standard seats also receive up to one hour a week as a promotion.

### Short description

Feature of the ChatGPT desktop app that operates the computer in real time by voice or text, for professionals with recurring work between applications that have no interfaces.

Skydive sees the screen as live video, listens through the microphone and clicks, types and switches between applications. You watch and can change direction at any time. The feature can also show markers on screen, for example to point out where to click in a piece of software. OpenAI states that tasks in the OSWorld benchmark take around two minutes instead of eleven, with accuracy similar to the previous computer control. As the model, OpenAI names the GPT-6 family.

Safety checks monitor actions in real time and can block them. Before sensitive steps such as sending a message, Skydive is meant to pause briefly; the help article does not describe this step, however, and advises watching such moments yourself. Moving the mouse or keyboard pauses the feature, pressing Esc twice stops it. The macOS rights for screen recording and accessibility are required, on Windows version 2004 of Windows 10 or later, or Windows 11. Usage time is limited, with Business Premium to around five hours a week, and background listening counts towards it. Supported languages and admin controls for Business are not documented.

### Use cases

- Data transfer: Move details from a web portal without an interface into the CRM or ERP.
- Training: Show employees where to find things in internal software using on-screen markers.
- Office routines: Rename and file documents, fill in forms and compile reports.
- Hands-free work: Prepare replies in the email client by voice and check them yourself before sending.

### Pricing

ChatGPT Business with a Premium seat: USD 125 per person a month or USD 100 with annual billing, around five hours of Skydive a week. Standard seats (USD 25 or 20) do not normally include Skydive; until 2 January 2027, 10 am Pacific Time, they receive up to one hour a week as a promotion, including in Switzerland and the EU. Pro plans (Pro 100, 200, 500) with 5, 10 or 25 hours a week, but not available in Switzerland, the EEA or the UK; the exact Pro prices could not be retrieved. Additional usage via credits. Free tier: no, Plus does not get Skydive either. CHF prices not documented.

### Data protection

Screen and audio: Images, video and sound from Skydive are never stored, as stated by OpenAI. Exception: if the safety checks flag a problem, OpenAI may keep a transcript, a text summary of the screen and a log of the actions. Training: OpenAI does not train on data from Skydive; chats in ChatGPT follow the normal settings, and Business data is not used for training by default. Server location: Business content is stored in the region chosen at sign-up; whether Europe applies to Business and Skydive is not documented; logs for abuse detection are always kept in the US. Policies: Data processing agreement available, SOC 2 Type II, ISO 27001, 27017, 27018 and 27701. The controller for the EEA and Switzerland is OpenAI Ireland. GDPR and Swiss FADP: The live screen often shows third-party data such as emails or client files; this belongs in the data protection impact assessment. Self-hosting is not possible.

### Strengths

- Control: Real-time operation by voice, correctable at any time.
- Speed: Considerably faster than OpenAI's previous computer control.
- Data: No storage of screen and sound, no training on Skydive data.
- Availability: Business Premium also in Switzerland and the EU.

### Weaknesses

- Cost: Business Premium for around five hours a week.
- Rights: Screen recording and device control open up broad access.
- Inconsistency: Announcement and help article describe the pause before sensitive actions differently.
- Administration: No admin controls and no European data residency documented.

### Practical assessment

Skydive pays off where people regularly move data between systems without an interface and an integration would be too expensive. Ongoing use in Switzerland requires Business Premium seats, which makes it a budget decision. Until 2 January 2027, the free weekly hour on standard seats allows a first test at no extra cost. A sensible pilot involves two or three people on one computer with test data, clearly defined applications and a rule that sending, deleting and paying are always triggered by a person. Client data only after the data protection impact assessment.

**Relevance rating:** 7.3/10

---

## 6. Claude Quick Write

**Category:** Transcription  
**Relevance rating:** 7.4/10  
**Website:** https://claude.com/blog/talk-instead-of-type  
**Signal this week:** Anthropic released Quick Write as a beta in the Claude desktop app on 17 December 2026, together with an extension of dictation to 60 languages and live translation for conversations on the smartphone.

### Short description

Dictation and writing feature that types text into almost any application or drafts replies via a keyboard shortcut, for knowledge workers with a lot of writing on Mac, Windows and Linux.

Holding down a key, you speak, and the text appears at the cursor position, in the email client as well as in a browser-based CRM. Clean-up is on by default: "meeting at three, no, better at four" becomes "at four". Anyone who needs the exact wording switches it off. A second shortcut takes writing requests: Claude drafts a reply that you check and send yourself. Selected text can be reworded by voice.

Dictation now supports 60 languages on all plans; German is explicitly listed, and all languages other than English count as beta. Swiss German is not documented. Quick Write does not work in terminals or password fields; on managed devices it stays off until an admin enables it. Separately, on iPhone and Android in Pro, Max and Ultra, Claude translates conversations between two people aloud in both directions, in 50 languages; Anthropic points out that errors are possible.

### Use cases

- Correspondence: Dictate replies in Outlook or Gmail or have them drafted by voice request and check them before sending.
- Follow-up: After a meeting, speak the task list straight into the project or ticket system.
- Multilingual teams: Dictate in German, French or English, depending on the recipient.
- Conversations abroad: Talk to suppliers or customers with live translation on the smartphone after informing the other person.

### Pricing

Free tier: Quick Write is included in the free plan. Pro USD 20 a month (USD 17 with annual billing), Max USD 100, Ultra USD 200; live translation only in Pro, Max and Ultra. In Team (Standard USD 25 or 20, Premium USD 125 or 100) and Enterprise, Quick Write is not yet available. Prices plus tax, CHF prices not documented.

### Data protection

Audio: Deleted after conversion to text and not stored; sharing recordings for product improvement is optional and off by default. Bot: No visible bot, Claude only listens while the key is held and takes no screenshots; it asks before reading unselected text. Speech recognition: Whether it runs in the cloud or on the device, and with which provider, is not documented. Text: Requests and cleaned-up dictations are stored as text and not used for training unless flagged for a safety review; for other chats the training setting in the account applies. Server location: Data is stored in the US, the controller for the EEA and Switzerland is Anthropic Ireland, and transfers rely on standard contractual clauses. Policies: Because Quick Write only runs on personal plans, there is neither a data processing agreement nor data residency. Consent: For live translation, Anthropic recommends informing the other person; the legal framework is described at https://transcribe.fragroger.ai/. GDPR and Swiss FADP: Not suitable for third-party personal data in business use without a contract. Self-hosting is not possible.

### Strengths

- Reach: Works in almost any application on Mac, Windows and Linux.
- Entry: Included in the free plan, German officially supported.
- Data minimisation: No stored audio, no screenshots, asks before reading.
- Control: On managed devices only active after approval by IT.

### Weaknesses

- Contract: Not in Team and Enterprise, hence no data processing agreement.
- Transparency: Location and provider of speech recognition not documented.
- Language: German in beta, Swiss German not documented.
- Storage: Dictations are stored as text in the US.

### Practical assessment

Quick Write is interesting for freelancers and individuals who write a lot and already refine their texts in Claude. Teams in companies should wait until the feature is available in Team or Enterprise with a contract and should not dictate client data until then. A test is worthwhile with one week of your own correspondence in German: note the error rate, the handling of technical terms and the time saved, and check the training setting in the account beforehand.

**Relevance rating:** 7.4/10

---

## Sources

- 9to5Google. (2026, 15. Dezember). Lyria 4 music. https://9to5google.com/2026/12/15/lyria-4-music/
- AlphaSignal. (2026, Dezember). Perplexity's Hydra 1 Flash tops open-weight legal AI at $0.09 per task. https://alphasignal.ai/news/perplexity-s-hydra-1-flash-tops-open-weight-legal-ai-at-0-09-per-task
- Anthropic. (2026, 10. Dezember). Privacy Policy. https://www.anthropic.com/legal/privacy
- Anthropic. (2026, 17. Dezember). Dictate with quick write. https://claude.com/changelog/dictate-with-quick-write
- Anthropic. (2026, 17. Dezember). Talk instead of type with Claude in more apps and languages. https://claude.com/blog/talk-instead-of-type
- Anthropic. (2026, 24. November). MCP servers can now ship skills, run tasks, and more with Claude. https://claude.com/blog/skills-over-mcp-tasks-and-more
- Anthropic. (o. D.). Is my data used for model training? https://privacy.claude.com/en/articles/7996868-is-my-data-used-for-model-training
- Anthropic. (o. D.). Plans and pricing. https://claude.com/pricing
- Anthropic. (o. D.). Privacy choices for Claude.ai. https://privacy.claude.com/en/articles/10023548-privacy-choices-for-claude-ai
- Anthropic. (o. D.). Use dictation on Claude mobile. https://support.claude.com/en/articles/10065434-use-dictation-on-claude-mobile
- Anthropic. (o. D.). Where are your servers located? https://privacy.claude.com/en/articles/7996890-where-are-your-servers-located
- Box. (2026, 17. Dezember). Box and Anthropic expand partnership to power secure agentic work across enterprise content [Pressemitteilung]. https://finviz.com/news/434900/box-and-anthropic-expand-partnership-to-power-secure-agentic-work-across-enterprise-content
- Box. (o. D.). Box Trust Center. https://www.box.com/trust
- Box. (o. D.). Managing Box MCP Servers. https://support.box.com/hc/en-us/articles/43847256139923-Managing-Box-MCP-Servers
- Box. (o. D.). New Box Zones in Switzerland, Singapore and Israel with expanded in-region processing for France and Canada. https://support.box.com/hc/en-us/articles/53326544662291-New-Box-Zones-in-Switzerland-Singapore-and-Israel-with-expanded-in-region-processing-for-France-and-Canada
- Box. (o. D.). Pricing. https://www.box.com/pricing/
- Google Cloud. (2026, 7. Dezember). Google Cloud Generative AI Indemnified Services. https://cloud.google.com/archive/terms/generative-ai-indemnified-services-20261207
- Google Cloud. (o. D.). Cost of building and deploying AI models in Vertex AI. https://cloud.google.com/vertex-ai/generative-ai/pricing
- Google Cloud. (o. D.). Data residency. https://docs.cloud.google.com/vertex-ai/generative-ai/docs/learn/data-residency
- Google DeepMind. (2026, 15. Dezember). Lyria 4: Evolving music generation into co-production. https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/
- Google Workspace. (2026, 16. Dezember). Bringing Gemini agent and new admin controls to Google Workspace Business plans. https://workspaceupdates.googleblog.com/2026/12/bringing-gemini-agent-and-new-admin-controls-to-Google-Workspace-Business-plans.html
- Google. (2025, 20. November). Gemini API Additional Terms of Service. https://ai.google.dev/gemini-api/terms-archive/terms_11_20_25
- Google. (2025, 7. Oktober). Gemini API Additional Terms of Service. https://ai.google.dev/gemini-api/terms-archive/terms_10_07_25
- Google. (o. D.). Gemini Developer API pricing. https://ai.google.dev/pricing
- Google. (o. D.). Google AI-Abos (Schweiz). https://gemini.google/ch/subscriptions/?hl=de-CH
- Neoteo. (2026, Dezember). Google Lyria 4 launch: What's available and what it costs. https://www.neoteo.com/en/google-lyria-4-launch-whats-available-and-what-it-costs
- OpenAI. (2026, 10. August). Premium seats are coming to ChatGPT Business. https://openai.com/index/premium-seats-chatgpt-business/
- OpenAI. (2026, 14. Dezember). Meet Skydive. https://openai.com/index/meet-skydive/
- OpenAI. (2026, 24. August). EU privacy policy. https://openai.com/policies/eu-privacy-policy/
- OpenAI. (o. D.). Business data privacy, security, and compliance. https://openai.com/business-data/
- OpenAI. (o. D.). Skydive holiday promo. https://help.openai.com/en/articles/20001753-skydive-holiday-promo
- OpenAI. (o. D.). Skydive. https://learn.chatgpt.com/docs/features/skydive
- OpenAI. (o. D.). Using Skydive on Mac and Windows. https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac
- OpenAI. (o. D.). Where your ChatGPT Business content is stored. https://help.openai.com/en/articles/20001418-where-your-chatgpt-business-content-is-stored
- Perplexity. (2026, 13. August). Data Processing Addendum. https://perplexity.ai/hub/legal/dpa
- Perplexity. (2026, 16. Dezember). Hydra: Scaling multi-agent reinforcement learning for research. https://www.perplexity.ai/hub/blog/hydra-multi-agent-rl-for-research
- Perplexity. (o. D.). Models. https://docs.perplexity.ai/docs/gateway/models.md
- Perplexity. (o. D.). Pricing. https://docs.perplexity.ai/docs/getting-started/pricing.md
- Perplexity. (o. D.). Privacy and security. https://docs.perplexity.ai/docs/resources/privacy-security.md
- Shabanov, A. (2026, 18. Dezember). Google launches Gemini 4 Helium on Gemini apps and APIs. TestingCatalog. https://www.testingcatalog.com/google-launches-gemini-4-helium-on-gemini-apps-and-apis/
- SiliconANGLE. (2026, 15. Dezember). Google launches Lyria 4, an AI music model that plans a song before producing any audio. https://siliconangle.com/2026/12/15/google-launches-lyria-4-an-ai-music-model-that-plans-a-song-before-producing-any-audio/
- TestingCatalog. (2026, 18. Dezember). Anthropic launches Claude quick write and live translation. https://www.testingcatalog.com/anthropic-launches-claude-quick-write-and-live-translation/
- Vals AI. (o. D.). Perplexity Hydra 1 Flash. https://vals.ai/models/perplexity_hydra-1-flash
- Watson, S. (2026, 15. Dezember). OpenAI launches Skydive to control your Mac in real time with ChatGPT. The Mac Observer. https://www.macobserver.com/news/openai-launches-skydive-to-control-your-mac-in-real-time-with-chatgpt/
- Wheatley, M. (2026, 17. Dezember). Box tightens its integration with Anthropic's Claude so AI agents can handle more complex work. SiliconANGLE. https://siliconangle.com/2026/12/17/box-tightens-its-integration-with-anthropics-claude-so-ai-agents-can-handle-more-complex-work/
