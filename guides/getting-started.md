# Getting Started with N8N

N8N is the automation layer between your AI tools and your business platforms.

---

## What N8N Does

Takes triggers (a keyword comment, a new lead, a time of day) and runs a sequence of actions without you touching it.

Examples:
- Someone comments a keyword → ManyChat sends them a DM → their info gets logged in a Google Sheet
- 9am every day → pull yesterday's ad spend from Meta → send summary to Telegram
- New product review comes in → classify sentiment → flag negative ones to your phone

---

## Setup Options

### Option 1: N8N Cloud
Easiest. Go to [n8n.io](https://n8n.io), create an account, start building.
$24/month. No servers. Recommended for most people.

### Option 2: Self-hosted
More control, lower cost at scale. Requires a server (DigitalOcean, Railway, etc.).
Use the [N8N Docker setup](https://docs.n8n.io/hosting/installation/docker/).

---

## Importing a Workflow

1. Download a `.json` file from the `/workflows` folder
2. In N8N, click "Import from file"
3. Select the JSON
4. Add your credentials (API keys, OAuth connections)
5. Activate the workflow

---

## Key Concepts

**Trigger** — What starts the workflow. Can be: a webhook, a schedule, a form submission, an API event.

**Node** — A single action. Examples: "Send Telegram message," "Add row to Google Sheet," "Call HTTP endpoint."

**Credential** — Your API key or OAuth login for a platform. Set these up once in N8N settings, then reuse them across workflows.

---

## First Workflow to Build

**Daily brief → Telegram**

What it does: Every morning at 8am, pulls a message you define and sends it to your Telegram chat.

Use this to:
- Get a reminder of your top 3 priorities for the day
- Get an overnight metrics summary
- Get the content plan for the day from Claude

Start here. Get familiar with the basics before building more complex flows.
