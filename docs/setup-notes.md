For multi-role support, use a dynamic subject:

```text
AI-Coach Roadmap - {{ $('On form submission').item.json['Target Role'] }}
```

Examples:

```text
AI-Coach Roadmap - AI Engineering
AI-Coach Roadmap - Data Analyst
AI-Coach Roadmap - Python Developer
```

---

## Workflow 2: AI Coach Chat Agent

This workflow answers user questions after the roadmap is created.

### Current Flow

```text
When chat message received
→ AI Agent
   ↳ OpenAI Chat Model
   ↳ Simple Memory
   ↳ Gmail Tool: Get many messages
   ↳ Gmail Tool: Send a message
   ↳ Google Calendar Tool: Get availability
   ↳ Google Calendar Tool: Create event
   ↳ Google Calendar Tool: Update event
   ↳ Google Docs Tool: Create document
   ↳ Google Docs Tool: Update document
   ↳ Google Docs Tool: Get document
```

---

## AI Agent Purpose

The AI Agent should help the user:

```text
Read roadmap from Gmail
Answer roadmap questions
Summarize study topics
Explain the personalized study plan
Create calendar study sessions
Check calendar availability
Send coaching emails
Create or update Google Docs
```

---

## Simple Memory

Simple Memory is used to keep short chat context.

Recommended setting:

```text
Context Window Length: 10
```

Memory should remember:

```text
Selected roadmap role
Recent user questions
Quiz questions
Recent answers
```

Memory should not be used as the source of truth for the roadmap.

The roadmap should come from Gmail or Google Docs.

---

## Gmail Tool: Get Many Messages

Purpose:

```text
Find roadmap emails and return message IDs.
```

Recommended search query:

```text
in:anywhere subject:"AI-Coach Roadmap"
```

Old test subject:

```text
in:anywhere subject:"Your AI Engineering Interview Roadmap"
```

Recommended settings:

```text
Operation: Get Many
Limit: 5
Simplify: On or Off
Search: in:anywhere subject:"AI-Coach Roadmap"
```

---

## Gmail Tool: Get Message

Recommended addition:

```text
Resource: Message
Operation: Get
Simplify: Off
```

Purpose:

```text
Read the full roadmap email body after Get Many finds the message ID.
```

Message ID field:

```text
{{ $fromAI("message_id", "The Gmail message ID selected from the Gmail Get Many Messages search results.", "string") }}
```

---

## Gmail Tool: Send Message

Purpose:

```text
Send coaching emails, reminders, or summaries when the user asks.
```

Fields:

```text
To:
{{ $fromAI("to", "The recipient email address.", "string") }}

Subject:
{{ $fromAI("subject", "The email subject.", "string") }}

Message:
{{ $fromAI("message", "The full email body.", "string") }}
```

---

## Google Calendar Tool: Get Availability

Purpose:

```text
Check whether the user is free before creating a calendar event.
```

Recommended start time:

```text
{{ $fromAI("availability_start_time", "The start date and time from the user's message in ISO 8601 format with timezone.", "string") }}
```

Recommended end time:

```text
{{ $fromAI("availability_end_time", "The end date and time in ISO 8601 format with timezone. If no duration is provided, use 1.5 hours after the start time.", "string") }}
```

Timezone:

```text
US/Pacific
```

---

## Google Calendar Tool: Create Event

Purpose:

```text
Create study sessions, mock interviews, reminders, or coaching events.
```

Start:

```text
{{ $fromAI("event_start_time", "The confirmed available start date and time in ISO 8601 format with timezone.", "string") }}
```

End:

```text
{{ $fromAI("event_end_time", "The confirmed available end date and time in ISO 8601 format with timezone.", "string") }}
```

Recommended title field:

```text
{{ $fromAI("event_title", "A short event title such as RAG Study Session, Python Practice, or Mock Interview.", "string") }}
```

Recommended description field:

```text
{{ $fromAI("event_description", "A short description of what the user should study during this session.", "string") }}
```

---

## Google Docs Tools

Current tools:

```text
Create document
Update document
Get document
```

Use Google Docs for:

```text
Coaching notes
Study plans
Progress logs
Topic notes
Mock interview feedback
```

---

## Recommended Build Order

1. Make Workflow 1 work completely.
2. Confirm the roadmap email is sent.
3. In Workflow 2, make Gmail search find the roadmap email.
4. Add Gmail Get Message with Simplify Off.
5. Make the agent answer roadmap questions.
6. Add Calendar availability checking.
7. Add Calendar event creation.
8. Add Google Docs create/update/read.