# AI Tool Reviews, week 49/2026

**Date:** 6 December 2026  
**Research period:** 29 November to 6 December 2026

## Weekly summary

This week AI agents leave the chat window and take on permanent roles: they write alongside people in documents, look after creative projects with their own memory and keep working in the background when nobody is watching. As a result, the outcome depends less on the individual instruction than on the default settings a tool ships with. OpenAI switches dots on by default in Enterprise workspaces and opens them to individual plans in Switzerland for the first time, Krea lets its bots learn from feedback, and in AWS Quick Docs changes proposed by agents only take effect after human approval. Notion does not store meeting audio by default, and Chronos-3 and DR Tulu 2 run with open weights on in-house infrastructure. Anyone introducing agents decides on default settings first and on features second.

- Notion Notetaker (8.2/10): Meetings are recorded on the device without a bot, audio is not stored by default, and Enterprise customers can keep data in Frankfurt.
- ChatGPT Dots (7.9/10): Since 2 December the always-on agents are also available in Plus and in Switzerland, and they are switched on by default in Enterprise workspaces.
- Chronos-3 (7.4/10): Open forecasting models under Apache 2.0 that adjust sales or load forecasts with text context such as promotions or public holidays and run locally.
- Rule of thumb: For every new agent, first check what is switched on by default and record those settings in writing before the first person uses it in production.

**Trend:** Agents gain permanent roles and memory, and default settings decide how far they reach.

| Category | Tool | Relevance |
|---|---|---:|
| Text | AWS Quick Docs | 7.2/10 |
| Design | Krea Bots | 7/10 |
| Data / Knowledge | Chronos-3 | 7.4/10 |
| Research | DR Tulu 2 | 6.8/10 |
| Agents | ChatGPT Dots | 7.9/10 |
| Transcription | Notion Notetaker | 8.2/10 |

---

## 1. AWS Quick Docs

**Category:** Text  
**Relevance rating:** 7.2/10  
**Website:** https://aws.amazon.com/quick/  
**Signal this week:** AWS presented Quick Docs at re:Invent on 30 November 2026. The customer preview starts in December 2026 on request by the Quick administrator, and Quick Sheets and Quick Slides follow in January 2027.

### Short description

Document editor in AWS Quick in which people and AI agents work on the same document at the same time, for companies that produce reports and papers from business data.

Quick Docs drafts a document from the requester's earlier work and business data and adopts their writing style. The team edits the draft together in real time. An agent here is an AI program that carries out work steps on its own. Quick and specialised agents, for example for a legal review, check the document and propose corrections. Anyone who mentions Quick in a comment receives the answer in the same comment thread. Every change shows who made it and where the information comes from.

Figures in the document can be linked to data sources such as Amazon S3, Amazon Aurora or applications connected to Quick. When the values change, an agent proposes an update with a link to the source, which only applies after human approval. Agents have the same data access as the people in the document and work with their own cursor and tracked changes. AWS says more than 150,000 Amazon employees use the underlying technology every month. Quick Docs runs on the web and as a desktop application; exchange with Word is announced but not described in detail.

### Use cases

- Finance: Link a monthly report to key figures from an Aurora database and accept updates only after review.
- Legal: Have a specialised review agent check a draft contract for deviations from internal requirements.
- Sales: Maintain proposal documents that receive change suggestions with a source link when a new opportunity appears in the CRM.
- Project management: Ask Quick open questions in comments on the status report and keep the answers in the thread.

### Pricing

Quick Docs is included in existing Quick subscriptions at no extra charge. Organisation plans (with an AWS account) carry an additional infrastructure fee of USD 250 per account per month: Essentials USD 3 per person per month (1 agent hour, three until 31 January 2027, 1 GB storage), Professional USD 20 (8 agent hours, 25 GB), Enterprise USD 40 (18 agent hours, 50 GB). Plans for individuals and teams without an AWS account: Free USD 0 (1 GB), Plus USD 20 billed annually or USD 25 monthly, Max USD 100 or USD 125. An Enterprise trial runs for 30 days for up to 25 people without fees. Whether the Docs preview is tied to specific plans is not documented, nor are CHF prices.

### Data protection

Server location: The preview runs in the N. Virginia, Oregon, Ireland, London and Sydney regions. There is no Swiss region. Professional and Enterprise offer region selection through the AWS console. Training: AWS does not use data from any Quick plan to train models. Which model powers Quick Docs and whether requests are processed across regions is not documented. Policies: Privacy information in the Quick FAQ, references to the AWS Trust Center and compliance pages. GDPR and Swiss FADP: The Ireland region allows processing in the EU; a statement on GDPR, the FADP or data processing terms specific to Quick Docs is missing from the pages reviewed. Self-hosting is not possible; the desktop application is only an access point to the cloud service.

### Strengths

- Traceability: Every change shows author and source, and agent suggestions require approval.
- Data connection: Figures stay linked to S3, Aurora and connected applications.
- Cost: No extra charge in existing Quick subscriptions, entry from USD 3 per person.
- Region: Operation in Ireland and London possible.

### Weaknesses

- Maturity: Preview on request only, no date for general availability.
- Transparency: Model, document storage location and Word exchange not documented.
- Fixed costs: Organisation plans carry a base fee of USD 250 per month.
- Switzerland: No Swiss region, no reference to the FADP.

### Practical assessment

Quick Docs suits organisations that already work on AWS and produce reports from databases or CRM data. Too much is still missing for a rollout: the model, storage location and contractual basis of the preview are open. A sensible step is a preview request with one clearly scoped report built on test data in the Ireland region, checking how reliable the source links and change suggestions are. Productive customer data should only go in once the contract terms are clear.

**Relevance rating:** 7.2/10

---

## 2. Krea Bots

**Category:** Design  
**Relevance rating:** 7/10  
**Website:** https://www.krea.ai/krea-bots  
**Signal this week:** Krea presented the bots on 3 December 2026 and enabled them for the Max, Business and Enterprise plans.

### Short description

Permanent AI team members in Krea that turn a brief into images, videos, motion graphics, sound and 3D, for marketing and creative teams.

A Krea bot has a name, a role, a memory and its own Linux computer in the cloud. It plans the work steps, picks the right image or video model for each step, cuts and converts video and keeps working once the browser window is closed. Every workspace receives six ready-made bots: Clapper for art direction, Wobble for motion graphics, Thumby for graphic design, decks and storyboards, Pirouette for image and video generation, Thrum for sound and music, and Meta Optimizer for performance marketing. Custom bots are created from a role description of up to 500 characters.

The memory has three levels: lessons per bot drawn from feedback, where lessons from other people need the owner's approval, project notes (the newest 40) and a house style of up to 30 rules set by admins. Freeze memory stops the learning. Bots work through the connected apps of the person they serve, such as Slack, Notion, Linear, Figma, Google Drive and Gmail, and label messages they send as sent by AI. They also run on schedules and can be controlled through Krea MCP and a Bots API. A general approval step before sending is not documented.

### Use cases

- Campaigns: Have a brief turned into a mood board, a key visual and short social videos in several formats.
- Brand management: Store the house style as rules so that all bots respect colours, tone and visual language.
- Presentations: Have storyboards and draft slides prepared for client meetings.
- Social media: Cut variants of existing videos for different channels on a weekly schedule.

### Pricing

Free tier: USD 0 with 100 compute units per day. Basic USD 9 monthly or USD 5 billed annually (5,000 units per month), Pro USD 35 or USD 21 (20,000), Max USD 105 or USD 63 (60,000), Business USD 200 or USD 160 per person (80,000, expandable to 1.5 million), Enterprise on request. Bots carry no fee of their own; they consume compute units like manual generations plus the bot's language model. Anyone starting with bots on Max or Business receives 10,000 additional units for 30 days. Limits can be set per bot and per project. The pricing page lists bots in all plans, while the blog and documentation name only Max, Business and Enterprise; this should be clarified before purchase. CHF prices not documented.

### Data protection

Server location: The services are hosted and operated in the USA, and transfers rely partly on the EU-U.S. Data Privacy Framework. Where the bots' cloud computers are located is not documented. Policies: Privacy policy dated 20 May 2024, terms of service under Californian law with arbitration in San Francisco. Krea acts as controller and lists rights for people in the EU, the UK and Switzerland. Neither the terms nor the privacy policy say whether inputs and outputs are used for training. Users grant Krea a perpetual, royalty-free licence to their content, and without Private Mode content can be visible to others. A data processing agreement is not mentioned in the privacy policy; SAML SSO is available from Business upwards. GDPR and Swiss FADP: Suitable for client material only once training, visibility and data processing terms are clarified. Self-hosting is not possible.

### Strengths

- Division of labour: Roles for art direction, motion, graphics, sound and marketing work together.
- Controllable memory: Lessons from others need approval, and learning can be frozen.
- Cost control: Limits per bot and project, no fee per bot.
- Integration: Slack, Notion, Figma, Google Drive, MCP and API.

### Weaknesses

- Legal texts: Privacy policy from 2024, training on user content not addressed.
- Visibility: Without Private Mode content can be publicly viewable.
- Control: No documented approval step before sending through connected apps.
- Plan information: Contradictory statements on which plans include bots.

### Practical assessment

Krea Bots suit marketing and creative teams that need many variants in several formats and have a fixed house style. Before a test, Private Mode, the training question and data processing terms should be clarified in writing. A sensible pilot uses public material such as campaign images already published, a single bot with a compute limit and no connected mailboxes. After two weeks, a comparison with the previous effort shows whether the use pays off.

**Relevance rating:** 7/10

---

## 3. Chronos-3

**Category:** Data / Knowledge  
**Relevance rating:** 7.4/10  
**Website:** https://amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language  
**Signal this week:** Amazon released Chronos-3 on 4 December 2026 with open weights under the Apache 2.0 licence.

### Short description

Open time series forecasting models from Amazon that take text context into account alongside historical figures, for data teams in planning, controlling and operations.

A time series is a sequence of measurements over time, such as daily sales or hourly electricity consumption. Chronos-3 is a pretrained model that extends such series without prior training on in-house data. What is new is steering with text: a language model translates hints such as a planned promotion or a public holiday into a fixed vocabulary that Chronos-3 processes as additional information. An aggregation layer directly answers questions about totals, maximums or minimums over a period, instead of adding up individual forecasts afterwards.

The model comes in five sizes, from Tiny with 25 million to Large with 1.5 billion parameters. Base with 473 million parameters needs a GPU, while Tiny and Mini run on ordinary processors. Input covers up to 32,768 time steps; fine-tuning is announced but not yet available. Text steering calls a language model through Amazon Bedrock and requires AWS credentials. The benchmark figures come from Amazon: Large leads on fev-bench, GIFT-Eval and TIME, and text context lowers the forecast error on fev-text by about 30 percent on average. The training data run to 15 January 2025.

### Use cases

- Retail: Adjust sales forecasts per branch with hints about promotions, public holidays or weather.
- Energy: Produce load forecasts for buildings or production plants and query weekly peak values directly.
- Controlling: Extend monthly revenue series and report the quarterly total as a forecast in its own right.
- Logistics: Derive warehouse staffing needs from order series and announced campaigns.

### Pricing

Free tier: The weights are free to use under Apache 2.0, including commercially. Costs arise for in-house computing power. Optional text steering incurs per-token costs for the chosen language model on Amazon Bedrock; Amazon puts one example at about USD 27 per 1,000 forecasts. A hosted offering with its own price is not documented for Chronos-3, nor are CHF prices.

### Data protection

Server location: Without text steering, Chronos-3 runs entirely on in-house hardware or in the organisation's own cloud, and the data does not leave that infrastructure. With text steering, the context hints go to a language model on Amazon Bedrock, and the location depends on the chosen Bedrock region. Policies: Apache 2.0 licence, model card on Hugging Face, code in the chronos-forecasting repository. There is no contractual relationship with Amazon for the model itself. GDPR and Swiss FADP: When run locally, compliance lies entirely with the organisation and is easy to control; time series rarely contain personal data, and context texts should not contain any either. Self-hosting is possible and the normal case.

### Strengths

- Openness: Apache 2.0, usable commercially, can run locally.
- Context: Promotions and events feed into the forecast as text.
- Scaling: Five sizes, the smallest run without a GPU.
- Questions over periods: Totals and peaks are forecast directly.

### Weaknesses

- Expertise: Use requires Python and basic knowledge of forecasting methods.
- Text steering: Documented only via Amazon Bedrock, languages for hints not specified.
- Fine-tuning: Not yet available.
- Evidence: Benchmarks come from the vendor.

### Practical assessment

Chronos-3 is of interest to companies that plan regularly and have so far forecast with spreadsheets or simple statistical methods. A test is worthwhile with a data series for which forecasts already exist: hold back the last twelve months, forecast with Base or Small and compare the error with the current method. Test text steering only in a second step, because it involves a cloud service. Without in-house data skills or external support, the benefit remains limited.

**Relevance rating:** 7.4/10

---

## 4. DR Tulu 2

**Category:** Research  
**Relevance rating:** 6.8/10  
**Website:** https://huggingface.co/allenai/DR-Tulu2-4B  
**Signal this week:** The Allen Institute for AI (Ai2) released DR Tulu 2 on 1 December 2026 as the second of four releases in its Beyond the Model series.

### Short description

Open research agent with 4 billion parameters that searches the web, reads pages and builds answers with evidence from them, for organisations with their own AI infrastructure.

A deep research agent does not answer a question from memory; it searches in several rounds, reads sources and summarises the results. DR Tulu 2 uses two tools for this: a search that returns excerpts from the top ten results, and a web terminal that fetches full pages and searches them with commands such as grep. The model is based on Qwen3.5-4B and was trained with reinforcement learning, that is by rewarding successful research runs, without imitating a larger model. Ai2 publishes the weights, the code and the DR-Anything framework, which simulates search environments for training.

Ai2 reports that the average across ten benchmarks rises from 30.8 for the starting model to 49.3, which puts it 0.9 points behind a model roughly a hundred times larger. No independent review is available. The model works in English only and is not intended for coding tasks or for answers from its own knowledge. For one session with 128,000 tokens of context, Ai2 recommends a GPU with 24 GB of memory, 32 GB of RAM and 10 GB of free disk space. Live web search runs through the Serper and Jina services, or alternatively through a local search index. There is no hosted demo.

### Use cases

- Market monitoring: Have English-language questions about competitors or regulation researched on in-house hardware.
- Knowledge management: Run the agent with a local search index over internal English documents, without web search.
- IT and innovation: Build an in-house research assistant and align training with DR-Anything to the organisation's own field.
- Universities: Study research workflows transparently, because weights, code and training data are open.

### Pricing

Free tier: Model and code are free under Apache 2.0. Costs arise for hardware or cloud GPUs and for the Serper and Jina search APIs when live web search is used; their prices are not given in the Ai2 sources. Ai2 offers no commercial service, and CHF prices are not documented.

### Data protection

Server location: The model runs on in-house hardware or in the chosen cloud. With live web search, queries and fetched addresses go to Serper and Jina, that is to third parties; with a local search index everything stays internal. Policies: Apache 2.0 licence; the model card names research and education as the intended purpose under Ai2's Responsible Use Guidelines and lists misuse risks such as compiling dossiers on people. GDPR and Swiss FADP: When run locally without external search, compliance lies with the organisation; live search requires a review of the search services. Research on individuals is sensitive under data protection law and should be excluded. Self-hosting is possible and the intended mode of operation.

### Strengths

- Openness: Weights, code and training environment under Apache 2.0.
- Data sovereignty: Can run fully internally with a local search index.
- Resources: Runs on a single GPU with 24 GB.
- Traceability: Tool calls can be inspected.

### Weaknesses

- Language: English only.
- Effort: Not a finished product, set-up requires expertise.
- Evidence: Benchmarks come from Ai2, with no independent review.
- Purpose: The model card names research and education, so commercial use should be checked in advance.

### Practical assessment

DR Tulu 2 is a building block for IT departments, universities and consultancies that want to run research agents themselves, not a tool for business units. It is not suitable for German-language research. A test is worthwhile if a GPU with 24 GB is available: set ten English research tasks with known answers, once with a local index and once with web search, and record source quality and run time. Research on individuals does not belong in the test.

**Relevance rating:** 6.8/10

---

## 5. ChatGPT Dots

**Category:** Agents  
**Relevance rating:** 7.9/10  
**Website:** https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/  
**Signal this week:** On 2 December 2026 OpenAI extended dots to ChatGPT Plus and Business Standard, switched them on by default in Enterprise workspaces and expanded availability to the EEA, the UK and Switzerland. Enterprise teams can use dots at no extra cost until 13 January 2027.

### Short description

Always-on AI agents in ChatGPT with their own cloud computer that pursue tasks over several days and use app connections, for knowledge workers and teams.

A dot is an agent that keeps working between conversations, handles several projects in parallel and can act on its own initiative. Each dot has its own cloud computer with a browser. When idle, it looks for ways to help with read-only access to connected apps. Custom rules define which actions are allowed, require approval or are blocked; sensitive steps such as password changes stay manual, and the activity view shows what a dot is working on. After approval it signs in to websites with saved credentials from 1Password or the ChatGPT password manager.

Dots can be reached in ChatGPT, in Slack, by voice in ChatGPT and Apple CarPlay and, for eligible Pro users, via iMessage or RCS. Connections cover email and calendar from Google, Microsoft or iCloud, Google Drive and more than 10,000 plugins, including HubSpot, Atlassian and Figma. Purchases through ChatGPT Wallet are only possible in the USA. Dedicated email addresses for dots are announced, and meeting notes are in development. In Plus, dots mainly run on GPT-6.2 Sol.

### Use cases

- Management: Have a dot read the inbox and calendar daily and track open commitments in a list.
- Sales: Have information from HubSpot and the web compiled into a briefing before client meetings.
- Project management: Monitor open items in Atlassian projects and have a summary sent to Slack when something falls behind.
- Assistance: Have travel or orders researched and compared, while the booking stays with the person.

### Pricing

Dots have no price of their own. They are included in Plus (USD 20 per month), Pro (USD 100 per month), Business Standard and Business Premium, temporarily with extended usage; specific limits are not published. Free and Go have no access. Tasks that a dot starts in Codex or ChatGPT Work count towards the normal allowance. Enterprise: no extra cost until 13 January 2027, charged from 14 January 2027, rate not published. Business prices and CHF prices not documented.

### Data protection

Server location: For Enterprise and Edu, OpenAI offers data residency in Europe (EEA and Switzerland) for storage and inference. For dots, the help article lists storage in the residency regions and inference in Europe or the USA. Data sent to third parties through apps and MCP can be processed outside the chosen region. Training: OpenAI does not use content from Business, Enterprise and Edu to improve its models by default; in personal plans this can be controlled. Policies: New dots Privacy Center with an overview of access, removal of plugins and approval before emails are sent. In Enterprise, dots are active by default and must be switched off by admins if they are not wanted. GDPR and Swiss FADP: For personal data of clients only Business or Enterprise are an option, Enterprise with European data residency; Plus with a personal account is not. Self-hosting is not possible.

### Strengths

- Availability: Usable for individual plans in Switzerland and the EEA for the first time.
- Control: Custom rules, approval before emails and purchases, activity view.
- Integration: Mail, calendar, Drive and more than 10,000 plugins.
- Data residency: Storage and inference in Europe possible for Enterprise.

### Weaknesses

- Default setting: Switched on by default in Enterprise.
- Transparency: Usage limits in Plus and the Enterprise rate are not published.
- Attack surface: Access to mailboxes, calendars and saved logins.
- Rollout: Gradual activation in Plus, Wallet only in the USA.

### Practical assessment

Enterprise admins should decide before Christmas whether dots stay active and clarify the rate before 14 January 2027. For teams, a pilot with two people is worthwhile, with read-only access to the calendar and one project tool, mandatory approval for every message sent and a weekly review of the activity view. Saved logins and access to mailboxes with client data do not belong in the pilot. Individuals in Switzerland can test dots with Plus but should not connect third-party data.

**Relevance rating:** 7.9/10

---

## 6. Notion Notetaker

**Category:** Transcription  
**Relevance rating:** 8.2/10  
**Website:** https://www.notion.com/releases/2026-12-01  
**Signal this week:** On 1 December 2026 Notion relaunched its former AI meeting notes as Notion Notetaker, with calendar sync, speaker labels for Zoom and Google Meet and new admin rules for consent and retention.

### Short description

Transcription and summaries of meetings directly in Notion, with tasks, project plans and follow-up emails created from the notes, for teams that already organise their work in Notion.

Notion Notetaker records online meetings and in-person conversations, transcribes them and produces a summary with tasks. Recording happens on the user's own device: the desktop app from version 4.7.0 for macOS 13 and Windows captures microphone and system audio and therefore works with Zoom, Google Meet and Microsoft Teams. In the browser and the mobile app only the microphone is captured, which suits in-person conversations. A bot that joins the meeting as a participant is not part of the design. With calendar sync, recording starts automatically.

The notes can become shared documents, project plans with owners and dates, or follow-up emails in the user's own tone. Speaker labels are available in supported languages, including German, French and Italian; speaker names from Zoom require a Mac, and from Google Meet a Chrome add-on. Each person can record 10 hours per day, and the feature does not work offline. Audio files in AAC, M4A, MP3 and WAV can be uploaded. Connected agents can use transcripts as context.

### Use cases

- Leadership: Create tasks with owners and dates on the project board directly from the weekly team meeting.
- Sales: Have a follow-up email drafted in one's own tone after a client call and review it before sending.
- Workshops: Record in-person conversations through the mobile app and file the summary in the project document.
- Knowledge management: Make decisions from meetings searchable and available to agents as context.

### Pricing

Free tier: Free and Plus (USD 10 per person per month) include only a limited trial of Notion AI, and Notetaker is not listed there. Business: USD 20 per person per month with 1,500 Standard and 500 Select AI credits per person per month, Notetaker included. Enterprise: price on request, with automatic transcript deletion and data residency. Up to 20 percent cheaper with annual billing. No separate surcharge for Notetaker. CHF prices not documented.

### Data protection

Bot and audio: No visible bot, recording happens on the device. Audio is not stored permanently by default: for live recordings a local copy remains for up to 24 hours, the sub-processors do not store audio, and after errors it stays with Notion for up to three days. Mobile recordings are deleted after processing, and after errors within 30 days at the latest. Local audio storage is off by default. Speech recognition: In the cloud at sub-processors; OpenAI, Anthropic, Baseten Labs, X.AI and AssemblyAI are named, without their regions. Sub-processors retain data for one day, and in Enterprise the language model providers apply zero retention. Notion does not train models on customer content. Server location: Data residency only in Enterprise, with Frankfurt as the region and Ireland as backup; processing by sub-processors can take place elsewhere, and whether transcripts are covered is not explicitly documented. Consent: Notion requires the consent of all participants; owners can enforce an automatic spoken notice for everyone. GDPR and Swiss FADP: For confidential meetings, Enterprise with data residency and transcript deletion is the appropriate tier; Business stores data in the USA. Self-hosting is not possible.

### Strengths

- No bot: Recording on the device, including for Teams meetings.
- Audio: No permanent storage by default.
- Consent: An automatic spoken notice can be enforced for all members.
- Follow-through: Notes turn directly into tasks, plans and emails.

### Weaknesses

- Paid tier: Only from Business upwards, data residency and transcript deletion only in Enterprise.
- Sub-processors: Five providers without a stated processing region.
- Invisibility: Without a bot, external participants do not see the recording, so consent depends on users' discipline.
- Speaker names: For Zoom only on a Mac, for Meet only with a Chrome add-on.

### Practical assessment

For teams that already work with Notion Business or Enterprise, the Notetaker is the obvious choice, because notes turn into tasks without detours. Before use, owners should enforce the automatic spoken notice and, in Enterprise, activate transcript deletion after the summary. A two-week test with internal meetings shows how well German and Swiss German are recognised. Conversations with external people should only be recorded once the consent procedure is set.

**Relevance rating:** 8.2/10

---

## Sources

- AI Weekly. (2026, 3. Dezember). AI news for Thursday, December 3, 2026. https://aiweekly.co/ai-news-today/edition/2026-12-03
- Ai2. (2026, 1. Dezember). DR Tulu 2. Hugging Face Blog. https://huggingface.co/blog/allenai/dr-tulu2
- Ai2. (o. D.). allenai/DR-Tulu2-4B [Modellkarte]. Hugging Face. https://huggingface.co/allenai/DR-Tulu2-4B
- Amazon Science. (2026, 4. Dezember). Introducing Chronos-3: Steering forecasts with natural language. https://amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language
- Amazon Web Services. (o. D.). AWS Quick FAQs. https://aws.amazon.com/quick/faqs/
- Amazon Web Services. (o. D.). AWS Quick pricing. https://aws.amazon.com/quick/pricing/
- Amazon. (o. D.). amazon/chronos-3 [Modellkarte]. Hugging Face. https://huggingface.co/amazon/chronos-3
- BornCity. (2026, 2. Dezember). AWS Quick: Essentials-Abo kostet 3 US-Dollar pro Nutzer und Monat. https://borncity.com/news/aws-quick-essentials-abo-kostet-3-us-dollar-pro-nutzer-und-monat/
- Classmethod. (2026, 30. November). AWS Quick Docs preview. https://dev.classmethod.jp/en/articles/20261130-aws-quick-docs-preview/
- Data Studios. (2026). ChatGPT dots: Plus worldwide, EU, UK, Switzerland, Enterprise default. https://www.datastudios.org/post/chatgpt-dots-plus-worldwide-eu-uk-switzerland-enterprise-default
- Krea. (2024, 20. Mai). Privacy policy. https://www.krea.ai/privacy
- Krea. (2026, 3. Dezember). Introducing Krea Bots. https://www.krea.ai/blog/introducing-krea-bots
- Krea. (o. D.). Bots overview. https://www.krea.ai/docs/user-guide/bots/overview
- Krea. (o. D.). Pricing. https://www.krea.ai/pricing
- Krea. (o. D.). Terms of service. https://www.krea.ai/terms
- Let's Data Science. (2026, 1. Dezember). Ai2 releases DR Tulu 2, open 4B deep research agent. https://letsdatascience.com/news/ai2-releases-dr-tulu-2-open-4b-deep-research-agent-4b8632cd
- Notion. (2026, 1. Dezember). December 1, 2026 [Release Notes]. https://www.notion.com/releases/2026-12-01
- Notion. (o. D.). AI Meeting Notes security & privacy. https://www.notion.com/help/ai-meeting-notes-security-and-privacy
- Notion. (o. D.). An admin's guide to setting up Notion Notetaker. https://www.notion.com/help/guides/an-admins-guide-to-setting-up-notion-notetaker
- Notion. (o. D.). Data residency for Notion. https://www.notion.com/help/data-residency
- Notion. (o. D.). How to use Notion Notetaker. https://www.notion.com/help/how-to-use-notion-notetaker
- Notion. (o. D.). Pricing. https://www.notion.com/pricing
- OpenAI. (2026). Introducing dots. https://openai.com/index/introducing-dots/
- OpenAI. (2026, 2. Dezember). Bringing dots to more people in ChatGPT. https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/
- OpenAI. (o. D.). Data residency and inference residency for ChatGPT. https://help.openai.com/en/articles/9903489-data-residency-for-chatgpt-enterprise-and-edu
- Reworked. (2026). AWS Quick expands into workplace productivity with three new apps. https://www.reworked.co/collaboration-productivity/aws-quick-expands-into-workplace-productivity-with-three-new-apps/
- Tech or Coffee. (2026, 1. Dezember). Notion launches Notetaker: AI meeting notes that file themselves into your workspace. https://techorcoffee.com/blog/notion-launches-notetaker-ai-meeting-notes-that-file-themselves-into-your-workspace
- TechRepublic. (2026, 30. November). AWS Quick unveils AI Docs, Sheets, and Slides. https://www.techrepublic.com/article/news-aws-quick-docs-sheets-slides-preview/
- TestingCatalog. (2026, 2. Dezember). OpenAI brings dots to ChatGPT Plus and expands in Europe. https://testingcatalog.com/openai-brings-dots-to-chatgpt-plus-and-expands-in-europe
