# AI-Coach n8n Workflow

AI-Coach is an n8n automation project that helps users prepare for job interviews by generating a personalized interview preparation roadmap and supporting follow-up coaching through chat, Gmail, Google Calendar, and Google Docs.

The workflow can generate a roadmap based on the user's target role, skill level, selected topics, preparation date, and weekly study time.

---

## Features

- Form-based interview preparation intake
- Personalized roadmap generation using an LLM
- Roadmap created for the user's selected skill level
- Study plan based on preparation date and weekly study time
- Gmail delivery of the roadmap
- Chat-based coaching assistant
- Gmail roadmap retrieval
- Google Calendar availability checking
- Google Calendar event creation
- Google Docs create, read, and update support
- Simple memory for chat context

---

## Workflows

### Workflow 1: Roadmap Generation

This workflow creates and sends the interview roadmap.

```text
On Form Submission
→ user_profile
→ Basic LLM Chain
→ OpenAI Chat Model
→ Code in JavaScript
→ Gmail: Send Message
```

The form collects:

- Full Name
- Email
- Target Role
- Current Skill Level
- Topics You Want Help With
- Preferred Roadmap Style
- Expected Preparation Date
- Weekly Study Time

The roadmap includes:

- Quick Assessment
- Skill-level topics
- Personalized Study Plan
- Top 3 Priorities
- Practice Plan for Selected Topics
- Practice Projects
- Mock Interview Questions
- Coaching Note
- Follow-up Question

---

### Workflow 2: AI-Coach Chat Agent

This workflow lets the user ask follow-up questions after receiving the roadmap.

```text
Chat Message Trigger
→ AI Agent
   ↳ OpenAI Chat Model
   ↳ Simple Memory
   ↳ Gmail Tool
   ↳ Google Calendar Tool
   ↳ Google Docs Tool
```

The chat agent can:

- Read the user's roadmap from Gmail
- Answer questions about the roadmap
- Summarize study topics
- Explain the personalized study plan
- Schedule study sessions on Google Calendar
- Check calendar availability before creating events
- Send coaching emails
- Create or update Google Docs

---

## Example User Requests

```text
What are the main topics I should study?
```

```text
What is my personalized study plan?
```

```text
Add RAG study to my calendar tomorrow at 6 PM.
```

```text
Based on my personalized plan, fill my calendar next week from 9 AM to 5 PM and add review from 7:30 PM to 9 PM.
```

```text
Test me on system design.
```

---

## Tech Stack

- n8n
- OpenAI Chat Model
- Gmail
- Google Calendar
- Google Docs
- JavaScript Code node

---

## Repository Structure

```text
ai-coach-n8n/
├── README.md
├── .gitignore
├── workflows/
│   ├── AI Coach Roadmap Generation.json
│   └── AI Coach - Chat Agent.json
└── docs/
    ├── prompts.md
    └── setup-notes.md
```

---

## Setup

1. Clone this repository.

```bash
git clone https://github.com/SagharBahrami/ai-coach-n8n.git
```

2. Open n8n.

3. Import the workflow JSON files from the `workflows/` folder.

4. Configure credentials in n8n:

- OpenAI credentials
- Gmail credentials
- Google Calendar credentials
- Google Docs credentials

5. Run Workflow 1 and submit the form.

6. Confirm that the roadmap email is sent.

7. Run Workflow 2 and test the chat agent.

---

## Important Notes

The roadmap email subject should be easy for the chat agent to find.

Recommended subject format:

```text
AI-Coach Roadmap - [Target Role]
```

Example:

```text
AI-Coach Roadmap - AI Engineering
```

For Gmail search, use:

```text
in:anywhere subject:"AI-Coach Roadmap"
```

Use `in:anywhere` because the roadmap email may be in Inbox, Sent, or All Mail.

---

## Security

Do not commit secrets or credentials to GitHub.

Do not upload:

- OpenAI API keys
- Gmail OAuth credentials
- Google Calendar credentials
- Google Docs credentials
- `.env` files
- Private user data
- Personal email content

Recommended `.gitignore` entries:

```gitignore
.env
*.env
credentials.json
secrets.json
node_modules/
.DS_Store
.n8n/
```

---

## Documentation

Additional documentation is stored in the `docs/` folder.

- `docs/prompts.md` — AI prompts and tool descriptions
- `docs/setup-notes.md` — workflow setup instructions

---

## Current Status

Completed:

- Form submission workflow
- User profile formatting
- Roadmap generation
- Gmail roadmap delivery
- Chat agent setup
- Reliable full roadmap retrieval from Gmail
- Google Docs coaching notes
- Gmail, Calendar, and Google Docs tools connected

In progress:

- Calendar scheduling from personalized study plan


---

## Future Improvements

- Add database storage for user profiles
- Support multiple roadmaps per user
- Add automatic weekly reminders
- Add mock interview scoring
- Add progress tracking
- Add dashboard for study progress

---

## Author

Built by Saghar Bahrami as an AI-Coach automation project using n8n.