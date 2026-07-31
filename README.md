# Lead Qualification & Response Automation

AI workflow that reads an inbound lead, assesses its urgency, and drafts a matching reply without manual triage.

## The Problem
Slow response loses clients. A lead submitted after hours often waits until the next business day for a reply, by which point they've already contacted a competitor. Reading every inquiry, judging urgency, and writing a personalized response for each one doesn't scale.

## How It Works
1. **Lead Intake Form** — captures name, email, phone, case type, and situation
2. **AI Classification** — Gemini scores the lead Hot / Warm / Cold, with a one-line reason
3. **AI-Drafted Reply** — a second Gemini call writes a reply matched to that urgency level
4. **Logging** — lead, classification, and reply are written to Google Sheets automatically
5. **Auto-Send** — the reply is sent via Gmail
6. **Dashboard** — a live pie chart shows the Hot/Warm/Cold split

## Why I Built This
I worked on freelance platforms, where response speed to new postings often determined who won the work. This project applies the same logic to inbound leads: AI classifies and drafts a reply instantly, so no lead sits waiting on a person.

## Tech Stack
- n8n
- Google Gemini API
- Google Sheets
- Gmail API

## Workflow
<img width="1143" height="335" alt="image" src="https://github.com/user-attachments/assets/977ef754-d8e0-43ea-b66b-96fb61192ffe" />



## Dashboard
<img width="931" height="502" alt="image" src="https://github.com/user-attachments/assets/2c027f7a-af5b-4850-842b-263fa15f4917" />
<img width="1338" height="549" alt="image" src="https://github.com/user-attachments/assets/f5e4d374-f316-40a2-ac39-265479a4ada9" />



## Demo
*(link to be added)*

## Try It Yourself
1. Import [`workflow.json`](./workflow.json) into your own n8n instance
2. Connect your own Gemini API key, Google Sheets, and Gmail credentials
3. Activate the workflow and submit a test lead through the form
