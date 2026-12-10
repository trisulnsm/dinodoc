---
title: Trisul AI
sidebar_label: Overview
description: What Trisul AI is, how it works, what it can do, and how it handles your data.
---

# Trisul AI

Trisul AI is a chat assistant inside WebTrisul. You ask a question about your network in plain language, and Trisul AI answers with tables, charts, reports, dashboards or step-by-step explanations, using the data already stored in Trisul.

**Applies to:** NetFlow Analyzer, NSM and ISP Analytics modes.
**Available from:** Trisul 8.0

:::tip New to Trisul AI?
See what it can do, watch the demo and book a walkthrough at
[trisul.org/trisul-ai](https://trisul.org/trisul-ai/).
:::

:::note Trisul AI is not Trisul IPDR AI
These pages cover **Trisul AI**, the general-purpose assistant. The IPDR compliance product has its own, separate AI layer that turns a plain-language request into an IPDR query form. That layer has its own setup and rules. See [IPDR AI](/docs/prodguide/ipdr/ai-query)
:::

## What you can do with Trisul AI

| Task | Example question | Result |
| --- | --- | --- |
| Find top talkers | "show top 5 hosts" | Table |
| Chart a host or app over time | "show the traffic chart of 172.18.8.194 for last 5 minutes" | Line chart |
| Look at raw flows | "show the raw flows of last 10 minutes" | Flow table |
| Build a report | "generate a pdf report with the top hosts traffic trend and a https traffic chart for last 1 hour" | PDF or Excel (.xlsx) download |
| Build a dashboard | "create a network overview dashboard" | Installed dashboard |
| Create a counter group | "Create a keyset counter group to show IPs 192.168.10.21–25 as Chennai and IPs 192.168.10.26–30 as Mumbai" | New counter group |
| Find out why data is missing | "i cant see today's traffic data in the UI can you debug what is the issue" | Diagnosis and suggested fix |
| Learn Trisul | "what is key set counter group" | Explanation from the Trisul docs |

For more questions you can ask, see [What you can ask](./prompts).

## How it works

Trisul AI has three parts. They can run on one machine or on separate machines.

```mermaid
flowchart LR
  U[You] -->|question| W[WebTrisul<br/>Trisul AI page]
  W -->|"question + LLM settings<br/>AI Endpoint IP:Port (default 8200)"| C[Trisul AI CLI]
  C <-->|prompt + tool results| L[LLM provider]
  C -->|MCP tools over TRP| H[Trisul Hub<br/>stored analytics data]
  H --> C --> W --> U
```

- **WebTrisul** shows the chat. It stores the LLM provider, model and API key for the chat page, and sends them with each question to the Trisul AI CLI.
- **Trisul AI CLI** runs in API mode on the Hub host. It asks the LLM what to do, then runs Trisul tools (MCP tools that use the Trisul Remote Protocol, TRP) to fetch data from the Hub. For the terminal chat, it uses its own LLM settings in a `.env` file.
- **Trisul Hub** stores the analytics data: counter groups, flows and alerts.
- **The LLM** plans the answer and writes the reply. You choose the provider. Trisul AI works with any OpenAI-compatible LLM, commercial or self-hosted.

The LLM never connects to the Hub or its database directly. It only sees what the CLI tools return.

## Data and privacy

- The WebTrisul chat's LLM API key is stored in **WebTrisul Options → Trisul AI** and sent to the Trisul AI API with each question. The API uses it for that question only and doesn't save it. The terminal chat's key is in the CLI's `.env` file.
- The LLM can't read packet captures and can't bypass the Trisul analytics engine.
- Trisul AI writes the questions asked, the tools called and errors to its log file, `trisul_ai_cli.log`.
- The data needed to answer a question (for example, top host IPs and byte counts) goes to the LLM provider you configure. To keep all data on your network, use a self-hosted LLM.

:::caution Trisul AI can change configuration
Most questions only read data. Some requests create things. For counter groups and custom key monitors, Trisul AI first shows a proposal and creates nothing until you confirm. Read the proposal before you confirm it. Dashboards are generated right away with a layout preview, and are installed only when you click **Install dashboard**.
:::

## Where to go next

1. **Admin:** [Set up Trisul AI](./setup).
2. **Everyone:** [Ask your first questions](./first-questions).
3. Then pick a task: [build a dashboard](./build-dashboard), [create reports](./create-reports), [create a counter group](./create-countergroup) or [find out why data is missing](./diagnose).
