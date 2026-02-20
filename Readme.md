<p align="center">
  <img src="https://drive.google.com/uc?export=view&id=10D5qKSJfCnR6aaFYMebMDg3uTJpxnNxA" alt="Nexviatech" width="320"/>
</p>

<h1 align="center">🔍 Automated Technology Stack Identifier</h1>

<p align="center">
  <strong>Built by <a href="https://nexviatech.online">Nexviatech</a></strong> · A client needed to know what tech every prospect is running — before the first call. We automated it.
</p>

<p align="center">
  <a href="https://nexviatech.online"><strong>→ Want this built for your business? nexviatech.online</strong></a>
</p>

---

## The Problem We Solved

A client was manually researching dozens of company websites before sales calls — checking what CMS they use, what hosting, what analytics tools. It was taking hours every week with no consistency.

> *"We need to know a prospect's tech stack before we reach out. Doing it by hand doesn't scale."*

We built an n8n workflow that reads their Google Sheet of company domains, automatically identifies every technology each company uses, and writes it all back — categorised and ready to use.

**Result:** What took hours per week now runs in minutes, fully automated, with zero manual effort.

---

## What It Does

Drop a list of company domains into a Google Sheet. Run the workflow. Every row gets filled with the company's complete technology stack — hosting, CMS, analytics, security tools, and more.

That's it.

---

## How It Works

```
Google Sheet (domains list)
         │
         ▼
  Loop through each domain
         │
         ▼
  Jina AI + BuiltWith
  (fetches clean tech profile)
         │
         ▼
  GPT-4o-mini
  (categorises technologies)
         │
         ▼
  Google Sheet (auto-updated)
  Hosting · CMS · Analytics · Security · Other
```

**Tools used:** n8n · Google Sheets · Jina AI · BuiltWith · OpenAI GPT-4o-mini

---

## Setup (5 Steps)

**1.** Import the `.json` workflow file into your n8n instance

**2.** Create a Google Sheet with these column headers:
```
Company Domain | Hosting & Servers | CMS & Content Management | Analysis & Tracking Tools | Security & Performance | Other Technologies
```

**3.** Connect credentials in n8n:
- Google Sheets (OAuth2)
- OpenAI API key
- Jina AI bearer token

**4.** Paste company domains into the `Company Domain` column

**5.** Click **Test Workflow** — watch it fill itself in

---

## This Is One of Many

This workflow is one example of what Nexviatech delivers. We've also built:

- **AI research agents** that answer complex questions in seconds
- **Telegram bots** for real-time lead and business alerts
- **Email inbox assistants** that triage and respond automatically
- **Lead enrichment pipelines** that qualify prospects before your team touches them

Every project starts with a client problem. We build the solution.

---

## Work With Us

If you're spending time on tasks that should be automated, let's talk.

<p align="center">
  <img src="https://drive.google.com/uc?export=view&id=10D5qKSJfCnR6aaFYMebMDg3uTJpxnNxA" alt="Nexviatech" width="200"/>
</p>

<p align="center">
  <strong><a href="https://nexviatech.online">nexviatech.online</a> · info@nexviatech.online</strong>
</p>

---

*Built by Nexviatech · We turn client problems into working AI systems.*
