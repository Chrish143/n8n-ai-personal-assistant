<div align="center">

# 🤖 AI Personal Assistant Agent

**A multi-tool AI agent built in n8n that runs your email, calendar, tasks and contacts from a single chat.**

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/GPT--4o--mini-412991?style=for-the-badge&logo=openai&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)
![Google Calendar](https://img.shields.io/badge/Google%20Calendar-4285F4?style=for-the-badge&logo=googlecalendar&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)

</div>

![Workflow](canvas.png)

---

## ✨ Highlights

| | |
|---|---|
| 🧠 **Autonomous tool use** | One agent with memory picks from **12 tools** to complete each request, including multi-step ones (look up a contact → draft an email → send). |
| ✋ **Human-in-the-loop** | Emails and deletions are shown as a draft first and run only after the user confirms. |
| ⏰ **Proactive, not just reactive** | Every morning it emails a briefing and every night a recap, with no prompt needed. |
| 🧪 **Evaluated** | A 10-case test suite checks that it picks the right tools and respects approval rules. |

---

## 💬 Example Conversation

```
You:   Email Mom that I'll reach home by 8
Agent: [looks up "Mom" in Contacts]
       Here's the draft:
         To: mom@example.com
         Subject: Reaching home by 8
         Body: Hi Mom, I'll be home by 8 tonight. See you soon! – [USER NAME]
       Should I go ahead?
You:   yes
Agent: Sent ✅
```

```
You:   Move my 4pm meeting to 6pm
Agent: [finds today's events → updates the matching one, same duration]
       Done. "Project Sync" is now 6:00–7:00 PM.
```

---

## 🛠️ Tools

| Area | Tools | What the agent can do |
|---|---|---|
| 📧 Gmail | `send_email` · `read_recent_emails` | Read, summarize and send emails |
| 📅 Calendar | `create` · `get` · `update` · `delete` events | Schedule, check, reschedule and cancel |
| ✅ Tasks | `log_task` · `get_tasks` · `update_task` · `delete_task` | Full task lifecycle with completion dates |
| 👥 Contacts | `lookup_contact` · `add_contact` | Resolve names to emails, save new contacts |

---

## 🏗️ Architecture

```
  Chat Trigger ──────────────┐
  ⏰ 8 AM  → Briefing Request ┤
  ⏰ 9 PM  → Recap Request ───┼──►  🤖 Personal Assistant Agent  ──►  Check If Evaluating ──► Outputs ──► Metrics
  🧪 Eval Dataset → Input ────┘              │
                                             ├── 🧠 Model:  OpenAI GPT-4o-mini
                                             ├── 💾 Memory: Simple Memory (per-session)
                                             └── 🛠️ Tools:  Gmail · Calendar · Sheets (12)
```

**Design choice:** chat, the two schedules and the evaluations all feed **the same agent**. Each entry point passes a `chatInput` and a `sessionId`, so one brain serves every use case while memory stays separate per conversation or run.

---

## ⏰ Scheduled Automations

| Trigger | What happens |
|---|---|
| **8:00 AM** Morning Briefing | Gathers today's events, pending tasks and unread emails, then emails a prioritized summary |
| **9:00 PM** Evening Recap | Reviews tasks completed today, overdue items, tomorrow's deadlines and calendar, then emails a recap |

---

## 🧪 Evaluation

The `Evals` sheet holds **10 test prompts**, each with expected tools and expected behaviour, covering:

- Correct tool choice for reads, writes and multi-step requests
- **Safety cases:** the agent must *ask for approval* rather than send an email or delete a task

Runs from n8n's **Evaluations** tab, scored on **tool usage** and **AI-judged correctness**.

---

## 🚀 Setup

1. **Import** `workflow.json` into n8n (**⋯ → Import from File**).
2. **Create a Google Sheet** with three tabs:

   | Tab | Columns (row 1) |
   |---|---|
   | `Tasks` | Task, Due Date, Status, Completed On |
   | `Contacts` | Name, Email, Relation |
   | `Evals` | input, expected_tools, expected_behavior, output, tools_used |

3. **Connect credentials:** OpenAI API key, plus Gmail, Google Calendar and Google Sheets (OAuth). Grant all requested permissions.
4. **Select your sheet and calendar** in every Sheets and Calendar node.
5. **Replace placeholders:** `YOUR_EMAIL@example.com` (Briefing and Recap nodes) and `[USER NAME]` (agent system message).
6. Set the workflow **timezone** (**⋯ → Settings**).
7. Click **Open chat** to test, then **Publish** to enable the schedules.

---

## 🔐 Safety & Privacy

- The exported JSON contains **no API keys or OAuth tokens**; you connect your own accounts.
- Approval is enforced through the system prompt and tool descriptions. For a hard guarantee, swap in n8n's native tool-approval step.
- Calendar times are sent with an explicit timezone offset to avoid scheduling errors.

---

## 🗺️ Roadmap

- [ ] 📄 **RAG over personal documents:** upload PDFs to Pinecone and ask questions about them
- [ ] 💻 **Custom web chat interface** hosted on GitHub Pages
- [ ] 🆓 **Free-tier model option** (Google Gemini / Groq)
- [ ] 🔀 **Multi-agent setup:** separate Email, Calendar and Research sub-agents under an orchestrator

---

## 📚 What I Learned

- Designing **tool descriptions** that steer an LLM toward the right tool, and the right *order* (e.g. "always get_tasks before update_task")
- Handling **timezones**, **exact-match updates** and **row-based deletes** reliably with Google APIs
- Building **safety rails** (approval flows, fixed delete limits) into agents that take real actions
- **Measuring** agent behaviour with evaluations instead of judging it by eye

---

<div align="center">

Built by **Chrish Chhabra** · [LinkedIn](https://www.linkedin.com/in/chrish-chhabra-87606227b) · [GitHub](https://github.com/Chrish143)

</div>
