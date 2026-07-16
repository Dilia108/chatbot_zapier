# API Integration Support Assistant

A working AI chatbot + automation demo, built to explore how conversational AI and no-code automation can support technical customer support workflows — the same territory as 2nd/3rd-level API integration support.

**Live chatbot:** https://api-integration-support.zapier.app/

---

## What it does

The chatbot acts as a first-line technical support assistant for a fictional SaaS API integration platform. It answers common partner questions — authentication, onboarding timelines, XML/API troubleshooting, SLAs, sandbox access — using a defined knowledge source, and clearly redirects to human support for anything outside its scope (billing, account issues, unrelated topics) rather than guessing.

Every completed conversation is automatically logged to a Google Sheet via a connected Zap, so the conversation history is captured without any manual work (https://docs.google.com/spreadsheets/d/19B4Dn9UugBrfK8rqPTY-LL9SsBL7W7PD8l0eyR6g6GI/edit?usp=sharing)

## Why I built it

This project ties directly to my background in technical/API support at Carnect (HBX Group) — I wanted to see the same kind of support workflow built from the automation side, using tools (Zapier, no-code chatbot builders) that are increasingly part of how support and operations teams scale. It was also a hands-on way to apply what I learned in my AI Consulting & Integration certification (Ironhack, 2026).

## How it's built

- **Chatbot:** [Zapier Chatbots](https://zapier.com/chatbots) (free tier) — custom directive + FAQ-based knowledge source, with an explicit out-of-scope fallback response.
- **Automation:** A Zap connecting:
  - **Trigger:** Zapier Chatbots → *Chatbot Conversation Completed*
  - **Action:** Google Sheets → *Create Spreadsheet Row*
- **Logging:** Each completed conversation writes a row containing timestamp, full conversation transcript, and a unique conversation ID.

## Files in this folder

| File | Description |
|---|---|
| `Zap setup.md` | Full build notes: directive text, knowledge source content, and step-by-step Zap configuration |
| `FAQ_knowledge_source.txt` | The support knowledge base used by the chatbot |
| `Screenshots/` | Screenshots of the chatbot in action and the Zap configuration |

## What I ran into (and fixed)

Building this surfaced a few real, non-obvious issues — worth noting since diagnosing them is arguably the more interesting part of the project:

- **Free-tier knowledge source limits:** custom knowledge-source uploads weren't consistently available on the free plan, so the FAQ content was folded into the chatbot's directive instead — functionally similar for a knowledge base this size, just less scalable.
- **Trigger testing in Preview vs. live link:** conversations run in Zapier's in-app Preview pane don't reliably fire the "Conversation Completed" trigger — testing had to go through the public chatbot link instead.
- **Google Sheets "used range" issue:** new rows were being appended after row 1000 instead of directly below the actual data, due to Google Sheets' internal "used range" tracking on the original tab. Fixed by starting a clean worksheet.
- **Trigger latency:** the "Conversation Completed" trigger only fires after 5 minutes of inactivity, not instantly after the last message — so there's a natural delay between a conversation ending and the row appearing in the sheet. This is expected, documented behavior, not a fault in the automation.
- **Resumed conversations don't re-log (platform limitation, not a bug in this build):** the "Chatbot Conversation Completed" trigger appears to fire only once per conversation ID. If a visitor returns to the same session hours later and continues chatting, that follow-up exchange does not create a new row — only the first completed segment gets logged. Verified directly: a conversation that resumed after 15+ minutes of inactivity fired the trigger once (confirmed in Zap History and the Sheet), but a second resumption of the same conversation later that day never re-triggered, despite far exceeding the 5-minute inactivity window. In practice this affects repeated manual testing more than real usage, since most real visitors start a fresh session rather than reopening the same conversation — but it's a genuine platform constraint worth knowing, not something fixable from the Zap side with the current trigger set. Reported to the Zapier Chatbots team for clarification.
- **Cross-validated the logging pipeline against the platform's own Analytics dashboard** (Chatbots → Build → Analytics), comparing conversation counts there against row counts in the Google Sheet to confirm the automation wasn't silently dropping data during normal (non-resumed) use.

## Other trigger types explored

While debugging, I also reviewed **New Chatbot Feedback** — a separate instant trigger that fires per-message whenever a visitor rates a bot response with 👍/👎, rather than logging a full conversation. Not used in the current build, but a natural "phase 2" addition: a second Zap (New Chatbot Feedback → Google Sheets/Slack) could track which specific answers get rated poorly, complementing the conversation-level log with message-level quality signal.

## Possible next steps

- Add a second Zap using the **New Chatbot Feedback** trigger to track thumbs-down responses separately, for answer-quality monitoring
- Add a Slack notification branch for unanswered/out-of-scope questions
- Move from a static FAQ to a proper knowledge source once on a paid/trial tier
- Track resolution rate (how often the bot answers vs. redirects to human support)

---

*Built by Dilia Navarro — [www.linkedin.com/in/dilia-navarro-661a20179]*
