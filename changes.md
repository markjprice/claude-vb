# Changes for *Claude Visual Bible*

> **Last checked:** December 8, 2026

- [Changes for *Claude Visual Bible*](#changes-for-claude-visual-bible)
- [Chapter 1.4 Have Your First Useful Conversation by Typing, Talking, or Showing](#chapter-14-have-your-first-useful-conversation-by-typing-talking-or-showing)
  - [Select a model and effort level](#select-a-model-and-effort-level)
  - [Claude Haiku 4.5 has left the model selector](#claude-haiku-45-has-left-the-model-selector)
  - [Claude Sonnet 4.6 leaves the model selector on December 8, 2026](#claude-sonnet-46-leaves-the-model-selector-on-december-8-2026)
- [Chapter 2.2 Choose the Right Mode for Each Task](#chapter-22-choose-the-right-mode-for-each-task)
  - [Figure 2.2B: The mode selectors in the Claude desktop app](#figure-22b-the-mode-selectors-in-the-claude-desktop-app)
- [Other changes since September 2026](#other-changes-since-september-2026)
  - [Docs, Slides, and Design in any conversation](#docs-slides-and-design-in-any-conversation)
  - [Claude Sheets and Claude Whiteboards (beta)](#claude-sheets-and-claude-whiteboards-beta)
  - [Claude Dashboards and Claude Motion (beta)](#claude-dashboards-and-claude-motion-beta)
  - [Claude Duet (research preview)](#claude-duet-research-preview)
  - [Projects (beta) on Team and Enterprise](#projects-beta-on-team-and-enterprise)
  - [Claude on more devices](#claude-on-more-devices)
  - [Claude Meetings (beta) and Claude Science](#claude-meetings-beta-and-claude-science)
  - [Plans and billing](#plans-and-billing)
  - [Plugins and connectors](#plugins-and-connectors)
  - [Team and Enterprise features](#team-and-enterprise-features)

# Chapter 1.4 Have Your First Useful Conversation by Typing, Talking, or Showing

## Select a model and effort level

Here's a table of Claude models and versions that were released from April 2026 to November 2026 and notes about why they are relevant:

| Date             | Model                  | Tier   | Notes                                                                                                                                                                                                    |
| ---------------- | ---------------------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| April 16, 2026     | Opus 4.7               | Opus   | Point release ahead of the 4.8 update. Note the six-week gap between minor point releases (4.7 to 4.8).                                                                                                  |
| May 28, 2026     | Opus 4.8               | Opus   | Anthropic called it a "modest but tangible" improvement over 4.7, with a focus on reducing unsupported claims/overconfidence; same pricing as 4.7.                                                       |
| June 9, 2026      | Fable 5 & Mythos 5     | Mythos | First "Mythos-class" models. Fable 5 is the generally available version with added safety classifiers for cybersecurity/biology/model-distillation topics; Mythos 5 is the same underlying model without those extra guardrails, limited to vetted orgs via Project Glasswing. |
| June 30, 2026     | Sonnet 5               | Sonnet | Became the new default model for Free and Pro plans; pitched as "the most agentic Sonnet," with performance closer to Opus-class at Sonnet pricing.                                                      |
| July 24, 2026     | Opus 5                 | Opus   | Described as coming close to Fable 5's frontier intelligence at roughly half the price; became the default model on Claude Max.                                                                          |
| September 1, 2026      | Fable 5.1 & Mythos 5.1 | Mythos | Fable 5.1 is generally available; Mythos 5.1 is invite-only for vetted cybersecurity/life-sciences organizations. Headline pricing unchanged.                                                            |
| September 22, 2026     | Opus 5.5               | Opus   | First model in the Claude 5.5 family. Anthropic says it performs at the level of Fable 5.1 on most work and costs 40% less to run than Opus 5 on typical workloads.                                   |
| September 28, 2026     | Sonnet 5.5             | Sonnet | Second model in the 5.5 family. A faster, lower-cost complement to Opus 5.5: Anthropic says it runs 30%+ faster than Sonnet 5 and costs up to 30% less for most work.                                  |
| October 7, 2026      | Haiku 5.5              | Haiku  | Replaces Haiku 4.5 as the small/fast tier model. Anthropic calls it the cheapest, fastest, and most capable small model it has released. 1M token context window.                                      |
| November 9, 2026      | Fable 5.2 & Mythos 5.2 | Mythos | Same underlying model with two access levels. Fable 5.2 is available on all paid plans. Anthropic says it is up to 30% faster than Fable 5.1 and 20% cheaper for long technical work. Mythos 5.2 is only for organizations in Anthropic's cyber and life sciences verification programs. Third-party reports say its default effort in the Claude apps is **Medium**. |

## Claude Haiku 4.5 has left the model selector

On **October 29, 2026**, Anthropic removed Claude Haiku 4.5 from the model selector in chat, Claude Cowork, and Claude Design on the Free, Pro, and Max plans, including in Claude Desktop and Claude Mobile. Claude Haiku 5.5 replaces it.

- If Haiku 4.5 was your selected model, Claude switches you to Haiku 5.5.
- Your existing Haiku 4.5 chats are kept. If you continue one, Haiku 5.5 answers.
- Haiku 4.5 is still available in Claude Code, on Team and Enterprise plans, and on the Claude Platform (API).

To change the model in a chat, click the model name next to the send button, and then select a model, or click **More models** to see more options.

Source: [Claude Haiku 4.5 is leaving the model selector – Claude Help Center](https://support.claude.com/en/articles/17444146-claude-haiku-4-5-is-leaving-the-model-selector)

## Claude Sonnet 4.6 leaves the model selector on December 8, 2026

On **December 8, 2026**, Anthropic is removing Claude Sonnet 4.6 from the model selector in chat and Claude Cowork on the Free, Pro, Max, and Ultra plans, including in Claude Desktop and Claude Mobile. Anthropic recommends Claude Sonnet 5.5 instead.

- Nothing is deleted. Your Sonnet 4.6 chats stay in your account.
- When you continue an old Sonnet 4.6 chat, it moves to Sonnet 5.5 or your default model.
- Some chats, tasks, and scheduled tasks don't switch on their own. Open each one you still use, and select Sonnet 5.5.
- In Claude Code, Sonnet 4.6 stays in the model list until December 17, 2026.

Source: [Claude Sonnet 4.6 is leaving the model selector – Claude Help Center](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector)

# Chapter 2.2 Choose the Right Mode for Each Task

## Figure 2.2B: The mode selectors in the Claude desktop app

In the print book, the mode selector uses **Home**, as shown in *Figure 2.2B*:

![Old mode selector: Home / Code](docs/assets/figure2-2b-book.png)

Since **September 16, 2026**, Anthropic has been rolling out a new experience that merges chat and Claude Cowork into a single conversation. You no longer choose a mode before you start. You just ask for what you need, and Claude decides whether to answer quickly or work through a bigger task, such as research, a report, a spreadsheet, or a presentation.

The following screenshot shows the Claude desktop app on December 9th, 2026:
- The old Home/Code switch are now icons in the top bar and labelled **Claude** and **Code**.
- **Search** has moved into the left navigation sidebar.
- **Design** has moved from a separate app into the left navigation sidebar.
- **Plugins** replaces **Customize** and groups **Connectors** and **Skills**.
- The chat box doesn't have a Chat/Cowork switch any more. Claude will decide how to handle your request from what you prompt.
- The model and effort selector as moved below the chat box.
- A **Project or folder** selector and a **Permission mode** selector have been added below the chat box.

![The new Claude desktop app with merged chat and Cowork](docs/assets/figure2-2b-new.png)

**How to tell whether you have it:** If your message box still shows **Chat** and **Cowork** options, you don't have the new experience yet. Keep using chat and Cowork as the book describes until your account moves over. Once it does, you can't switch back.

**Who gets it:** It is rolling out gradually, starting with Pro and Max plans on web, desktop, and mobile. On Team (in beta) and Enterprise plans, it's available where an administrator has turned on **Chat and Cowork unified**.

**What stays the same:** The model picker and the **Code** tab are where they were. Your chats, Cowork tasks, projects, connectors, skills, artifacts, and files carry over.

**What has moved or changed:**

| Before | In the new experience |
| --- | --- |
| Chat and Cowork options in the message box | Gone. One conversation does both. |
| Cowork tasks listed separately | Listed with your chats in **Recents**. |
| Cowork **Global instructions** | Part of **Instructions for Claude** in **Settings** \| **Your Claude** (or **Settings** \| **Account** in the older Settings layout). |
| Web search toggle | Gone. Claude searches the web when it helps. |
| Research | Type `/deep-research`, or click **+** below the chat input, and then choose **Research**. |
| Permissions in Cowork | A permission setting in the message box: **Auto** (default on Pro, Max, and Team) or **Manual** (default on Enterprise). |

**Current limitations:** Add from GitHub isn't supported, you can't branch a conversation from an earlier point, and incognito chats open in the previous experience, so Claude can't create files or run code in them. Dispatch isn't available to new users.

> **Book refresh planned for February 2027:** A new screenshot of the message box without the Chat and Cowork options would replace the second image above for readers who have the new experience.

Source: [Claude Cowork and chat are one Claude – Claude Help Center](https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude)

# Other changes since September 2026

These changes don't map to a single section of the book, but readers may notice them.

## Docs, Slides, and Design in any conversation

- **September 16, 2026:** You can ask for a design, deck, or document in any conversation, including in Claude Code and the **Artifacts** tab, and then edit it with Claude or directly yourself. **Claude Design** makes on-brand visuals and mockups, **Claude Slides** makes presentations, and **Claude Docs** makes living documents you write with Claude and your team.
- **October 8, 2026:** Docs, Slides, and Design came out of beta and are available on every plan, including Free. On Enterprise plans, they turned on by default on October 15, 2026.
- The standalone Claude Design site (claude.ai/design) closes on **December 14, 2026**. Claude Design now works inside your conversations instead.
- **December 1, 2026:** Anthropic confirmed that Claude Design has moved into Claude. If you still have projects on claude.ai/design, move or download them before December 14, 2026.
- **November 19, 2026:** Design and Slides are in beta for organizations that run Claude Desktop (version 4.16336.0 or later) through a third-party cloud provider.

## Claude Sheets and Claude Whiteboards (beta)

On **November 10, 2026**, Anthropic added two more artifact types in beta:

- **Claude Sheets:** Claude builds a spreadsheet, with tabs and formulas, from a prompt. You and Claude can then edit it together.
- **Claude Whiteboards:** A shared board for brainstorming with Claude. You can turn a board into a doc or a deck, or take it into another tool.

Source: [Claude changelog](https://claude.com/changelog)

Sources: [Release notes – Claude Help Center](https://support.claude.com/en/articles/12138966-release-notes), [Claude Dashboards and Motion enter beta – AI Catchup](https://aicatchup.com/news/claude-dashboards-motion-beta)

## Claude Dashboards and Claude Motion (beta)

On **October 8, 2026**, Anthropic launched two new artifact types in beta:

- **Claude Dashboards** (paid plans): Ask a question in plain language, and Claude builds a live dashboard from your connected company data, such as Snowflake, BigQuery, Databricks, Amazon Redshift, ClickHouse, or Salesforce.
- **Claude Motion** (Team and Enterprise plans): Turns reports, charts, and product walkthroughs into short animated explainers that you can edit and export as MP4 files.

On Enterprise plans, both are off by default until an administrator turns them on.

> **Update (November 10, 2026):** Claude Dashboards is now generally available and has a new name: **Claude Data**. It adds data stories, certified queries, live sharing, design systems, caching, and tracked changes. Certified queries and live sharing are still in beta. Source: [Claude changelog](https://claude.com/changelog)

Sources: [Claude Dashboards and Motion enter beta – AI Catchup](https://aicatchup.com/news/claude-dashboards-motion-beta), [Anthropic launches Dashboards and Motion – Unite.AI](https://unite.ai/anthropic-launches-claude-dashboards-and-motion-takes-docs-out-of-beta)

## Claude Duet (research preview)

On **October 21, 2026**, Anthropic opened a research preview of **Claude Duet**, a separate app in which Claude works as a proactive agent. It:

- comes to you with what needs your attention, such as a morning briefing from your inbox and calendar
- completes tasks you give it, and keeps working in the cloud when you step away
- asks for your approval before important actions, such as sending messages, making payments, or signing documents

It runs on Opus 5.5, uses the apps, memory, and skills already set up in your Claude account, and shares your plan's usage limits. The preview is waitlist-only for Pro and Max subscribers in the United States, on iOS, Android, and claude.ai.

Sources: [Release notes – Claude Help Center](https://support.claude.com/en/articles/12138966-release-notes), [Claude Duet research preview – Let's Data Science](https://letsdatascience.com/news/anthropic-opens-claude-duet-research-preview-for-proactive-a-16522f5d)

## Projects (beta) on Team and Enterprise

- **November 30, 2026:** A new version of **Projects** is in beta on Team and Enterprise plans. Claude can run related pieces of work in a project as parallel threads.
- **November 13, 2026 (beta):** You can share a thread from a personal project by link. People who open the link must be signed in to read it.

Source: [Claude changelog](https://claude.com/changelog)

## Claude on more devices

- **November 20, 2026:** Claude for iOS has a new look. It is rolling out gradually on iOS 26 or later.
- **November 24, 2026:** The Claude iPhone and Android apps can now answer with quiz, translation, and link cards, as claude.ai already does.
- **November 24, 2026 (beta):** You can install a Claude artifact as a desktop app on Mac or Windows, with its own icon and window.
- **December 1, 2026:** Claude is available on Apple Watch, on all plans.

Source: [Claude changelog](https://claude.com/changelog)

## Claude Meetings (beta) and Claude Science

- **November 12, 2026:** **Claude Meetings** is in beta. It adds Claude to a Google Meet call, where Claude can take notes, answer questions, and build docs during the meeting.
- **December 2, 2026 (beta):** Access to **Claude Science** is moving into Claude on the web and in the Claude desktop app. Access through the standalone Claude Science app will close.

Source: [Claude changelog](https://claude.com/changelog)

## Plans and billing

- **October 7, 2026:** Max and Team plans now include **monthly API credits** for running your own apps and agents on the Claude Platform. To claim them, link a Claude Console organization in **Settings** | **Billing** (Max) or **Organization settings** | **Billing** (Team).
- **October 30, 2026:** Anthropic renamed its two Max plans. **Max 5x** is now called **Max** (US$100 a month), and **Max 20x** is now called **Ultra** (US$200 a month for web subscriptions). Existing subscribers moved over automatically, with no price change.
  - Anthropic's help article says Ultra gives 10 times the Pro plan's usage each week, with a weekly limit across all models and a separate weekly limit for Fable.
  - Verified Ultra accounts have no five-hour limit. Anthropic verifies accounts automatically from account and payment history. New accounts have a temporary five-hour limit until verification finishes.
  - To check whether your Ultra account is verified, go to **Settings** | **Usage**. If you don't see a **Current session** bar, your account is verified.

> **Book update:** Wherever the book names the **Max 5x** or **Max 20x** plans, readers will now see **Max** and **Ultra**.

Sources: [Release notes – Claude Help Center](https://support.claude.com/en/articles/12138966-release-notes), [What is the Ultra plan? – Claude Help Center](https://support.claude.com/en/articles/17728952-what-is-the-ultra-plan)

## Plugins and connectors

- **September 15, 2026:** **Salesforce in Claude** (beta) brings a seller's accounts, opportunities, and pipeline into Claude, with 37 pre-built sales skills. It's on all paid plans, for organizations that Salesforce approves through its beta sign-up.
- **September 25, 2026:** Developers can now submit plugins to the Claude directory through a new developer portal, track them through review, and see usage analytics.
- **October 6, 2026 (reported):** Claude for Google Workspace entered public beta on paid plans, letting Claude create and edit in Google Docs, Sheets, and Slides. This comes from third-party reporting and isn't in Anthropic's release notes, so check it before relying on it.
- **November 10, 2026:** Where a connector supports it, you can open the connected tool itself beside the conversation or full screen, and Claude can make changes in it.
- **November 12, 2026:** With the Gmail connector, Claude can download attachments, such as PDFs and Office files, and work with them.
- **November 17, 2026:** **Claude for Outlook** left public beta. It is available on all paid plans.
- **November 20, 2026:** Plugins, skills, and connectors moved to one **Plugins** page on the Free, Pro, Max, and Ultra plans. It replaces the separate tabs. The same page started rolling out to Team plans on November 30, 2026, with Enterprise to follow.
- **November 24, 2026:** Connectors (MCP servers) can now pause to ask you for information through a form or a link (Pro, Max, and Ultra plans). Some connectors can also start a background task, and Claude picks up the result when it's ready. Connectors can bring their own skills (beta).

Sources: [Release notes – Claude Help Center](https://support.claude.com/en/articles/12138966-release-notes), [What are the new features of Claude? – The Oxford AI School](https://www.theoxfordaischool.com/new-features-of-claude)

## Team and Enterprise features

- **September 10, 2026:** **Smart reports** (beta, Enterprise) analyze how a team uses Claude: the work getting done, what it costs, where sessions run into friction, and which repeated patterns are worth turning into shared skills.
- **November 5, 2026 (beta):** Enterprise plans get a **security center** page in Organization settings. It shows each security control's current value, the recommended value where there is one, and where to change it.
- **November 20, 2026 (beta):** Computer use is rolling out to Team and Enterprise plans. It stays off until an Owner or Primary Owner turns it on.
- **December 1, 2026:** **Auto-connect** is generally available. After an admin turns it on, members connect to supported apps the first time they use them, with no sign-in screen.
- **December 2, 2026:** Owners on Team and Enterprise plans can restrict or block access from the Claude mobile apps.

Sources: [Release notes – Claude Help Center](https://support.claude.com/en/articles/12138966-release-notes), [Claude changelog](https://claude.com/changelog)
