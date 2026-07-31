# Lead Qualification & Response Automation

## The Problem
Businesses that rely on inbound leads (law firms, consultancies, agencies) often lose potential clients simply because responses are too slow. A lead submitted in the evening might not get a reply until the next business day; by then, they've already contacted a competitor. Manually reading every inquiry, judging its urgency, and drafting a personalized reply for each one doesn't scale.

## The Solution
This project automates the entire process from the moment a lead submits an inquiry to a fully drafted, tone-matched response, with zero manual triage:

1. **Lead Intake Form** — collects the lead's name, email, phone, case type, and a description of their situation
2. **AI Classification** — Google Gemini reads the inquiry and classifies it as Hot / Warm / Cold based on urgency and intent, with a one-sentence explanation
3. **AI-Drafted Reply** — a second Gemini call drafts a tone-matched reply: urgent and reassuring for Hot leads, friendly for Warm, low-pressure for Cold
4. **Logging** — every lead, its classification, reasoning, and drafted reply are automatically logged into a Google Sheet
5. **Auto-Send** — the drafted reply is sent directly via Gmail
6. **Dashboard** — a live pie chart shows the Hot/Warm/Cold breakdown at a glance

## Why I Built This
In a previous role, I worked on freelancing platforms, where responding quickly to new job postings with a tailored proposal was critical; a slow response often meant losing the opportunity to a competitor who replied first. This experience made the cost of delay very real to me. This project applies that same principle to inbound business leads: instead of a person manually reading, judging, and responding to every inquiry, AI handles the triage and drafts a tailored response instantly, so no lead goes cold while waiting.

## Tools Used
- **n8n** (self-hosted, free) — workflow automation engine
- **Google Gemini API** (free tier) — AI classification and reply drafting
- **Google Sheets** — lead log and live dashboard
- **Gmail API** — automated email sending

## Workflow Overview
<img width="1159" height="568" alt="image" src="https://github.com/user-attachments/assets/c6dff9cb-0253-4cd0-801c-8a4e78d083f6" />


## Dashboard
<img width="931" height="502" alt="image" src="https://github.com/user-attachments/assets/2c027f7a-af5b-4850-842b-263fa15f4917" />
<img width="1338" height="549" alt="image" src="https://github.com/user-attachments/assets/f5e4d374-f316-40a2-ac39-265479a4ada9" />



## Demo Video
*(link to be added)*

## Workflow File
The full n8n workflow is included in this repo as [workflow.json](./workflow.json) importable directly into any n8n instance.
