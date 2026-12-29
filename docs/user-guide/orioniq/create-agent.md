---
sidebar_position: 2
title: Create an Agent
image: https://dytvr9ot2sszz.cloudfront.net/logz-docs/social-assets/docs-social.jpg
description: Learn how to create and configure AI agents in OrionIQ to automatically analyze your observability data.
keywords: [OrionIQ, AI agents, create agent, agent builder, triggers, scheduled, API, notifications]
---

OrionIQ agents are AI-powered tasks that analyze your observability data and generate reports based on the instructions you provide. You can create an agent using natural language, configure how and when it runs, and set up notifications for its results.

To create a new agent, open the [Agents Hub](/docs/user-guide/orioniq/agents-hub/) and click **Build an Agent**.

## Build your agent

The **Create** tab provides an interactive Agent Builder where you describe what your agent should do in natural language. Be specific about the signals the agent should look for, the scope of data it should analyze, and the expected output.

![Create New Agent - Agent Builder](https://dytvr9ot2sszz.cloudfront.net/logz-docs/orioniq/orioniq-create-agent.png)

For example:

- "Search through logs to find and extract email addresses. Identify patterns, frequency, and context in which email addresses appear in the logs."
- "Create an agent that detects unusually large log messages."
- "Find the top errors across all services and generate a weekly summary report."

As you provide instructions, OrionIQ generates an **Agent Definition** on the right side of the screen. The Agent Definition is a structured specification that represents how OrionIQ will interpret and execute your instructions. You can continue refining your instructions by adding more detail in the chat, and the definition updates in real time.

:::tip
You can add additional instructions at any time to expand the scope of your agent. For example, after creating a base agent, you might ask it to also check which hour of the day produces the largest logs.
:::

## Configure the agent

Switch to the **Configure** tab to set the agent's properties and behavior.

![Configure tab with agent settings](https://dytvr9ot2sszz.cloudfront.net/logz-docs/orioniq/orioniq-configure-agent.png)

The configuration is a series of sections. Work through them in order.

### General Information

| Field | Description |
|---|---|
| **Agent Name** | A descriptive name for your agent, up to 191 characters. It can't start with `logz-` or `orioniq-general`. |
| **Description** | A brief explanation of what the agent does, up to 191 characters. |
| **Active** | Enable or disable the agent. When disabled, it won't run regardless of its trigger. For an alert's AI Analysis agent, the toggle saves right away and also turns AI Agent Analysis on or off in the alert. A Cloud SIEM rule's agent is managed from the rule. |

### Agent Definition

The specification the agent runs from, generated for you on the **Create** tab. You can refine it field by field here:

| Field | Description |
|---|---|
| **Runbook** | Mandatory step-by-step procedure the agent follows, in order. |
| **Guidelines** | Custom instructions for the agent. |
| **Data sources** | What the agent reads: **Logs**, **Metrics**, **Logs + Metrics (Multi agent)**, or **Integrations**. This decides what the agent can query, so it has to match the data sources you pick below. |
| **Output detail** | Response verbosity — **Summary** or **Detailed**. Ignored when a structured output schema is set. |
| **Structured output** | A JSON Schema for the agent's response, enforced at inference. Use it when a downstream system consumes the output. |

A runbook can branch on what earlier steps find, and can call any integration action the agent has write access to, such as creating a Jira issue or updating a Logz.io alert. If your runbook lives in Confluence or GitHub, reference it in the **Runbook** field and add that integration to the agent: the agent pulls the current version at run time, so the runbook's version history stays in your own source control.

The raw JSON behind these fields is under **Advanced · Agent Definition**, which is where the agent's payload lives. Fields sent on an API invocation override the matching fields in it — see the [OrionIQ API](/docs/user-guide/orioniq/api/).

:::note
Structured output schemas must be flat: properties can be primitives or arrays of primitives, with no nested objects.
:::

### Configuration

| Field | Description |
|---|---|
| **Type** | The agent type. Determines how the agent is priced and which data it can reach. |
| **Trigger** | How the agent runs — see below. |
| **Schedule** | For a Scheduled trigger, the interval the agent runs on. An hourly interval must be a whole number of hours. A weekly schedule can run on several days: pick them with the day toggles, Mon to Sun. Picking all seven saves a daily schedule, and a weekly schedule needs at least one day. The agent saves the time zone you pick (**Local** uses your browser's time zone, or choose **UTC**), and runs at the hour and weekly days you set in that zone, following daylight saving changes. An agent saved before time zones were stored runs on UTC and shows its hour converted to your local time. When the agent's time zone differs from yours, the schedule summary and the marketplace plan name it, for example "Weekly on Monday at 09:00 (America/New_York)". |

Choose how the agent will run by selecting a trigger type:

| Trigger | Description |
|---|---|
| **API** | The agent runs when called via the [OrionIQ API](/docs/user-guide/orioniq/api/). Use this for on-demand or externally triggered invocations. |
| **Scheduled** | The agent runs automatically at defined intervals (for example, every 3 hours or once a day). |
| **Alert** | The agent runs automatically when a Logz.io alert is triggered. |

The Deployment trigger is no longer offered. An agent already set to it still shows it, but nothing starts it, so switch it to another trigger.

### Daily Invocation Cap

Each agent invocation incurs a cost. Set the maximum number of invocations per day to control your usage budget. Leave it empty for unlimited invocations, or set it to 0 to block the agent completely.

You can also set a **soft limit**: when daily invocations reach it, a warning notification is sent but invocations are not blocked.

Account-wide limits are set separately — see [Settings → Capping](/docs/user-guide/orioniq/settings/#capping).

### Data Sources

Pick the observability platforms and accounts this agent can query. Toggle the scope chips to choose Logs, Metrics, or both. Each scope has its own accounts list. Select **Add data source** to add another platform, so one agent can read, for example, Logz.io logs and metrics from another connected platform. The same applies when you test an agent manually.

With **Logs + Metrics (Multi agent)**, a coordinating agent plans the investigation and assigns each part to specialized logs, metrics, and integration sub-agents, then combines their findings. It decides each next step from what the previous step returned rather than following a fixed sequence.

Data Sources is available for every trigger type. Which scopes you have to fill in follows the **Data sources** you chose above: a scheduled agent that reads logs needs a logs data source, and it won't save until every declared scope has one. A scheduled Multi agent needs only one source: logs, metrics, or an integration. For API and Alert agents, picking a data source is optional. In Cloud SIEM, the Logz.io card offers Logs only. The same holds in Open 360 when the account has no Logz.io metrics account, unless the account has a metrics connection on another platform. A scope chip with nothing to pick is disabled, and its tooltip says why, for example "This account has no Logz.io metrics accounts."

When you create an alert-linked AI analysis agent, it starts with the accounts named in the alert, and you can edit them here. If the alert queries all accounts, the agent follows the alert instead and picks up new sub-accounts. Later changes to the alert don't overwrite the accounts you saved. If you remove every account, the agent falls back to the alert's accounts.

**Allow Logz.io Platform API access** lets the agent read from your Logz.io accounts through the Logz.io Platform API, using a token OrionIQ provisions. It is off by default, for new agents and for templates that don't turn it on. The checkbox appears for agents that read logs and stays disabled until at least one selected Logz.io account has API Read enabled in **Integrations > Management**. If your connections fail to load, it is disabled with a note asking you to refresh. A Scheduled agent uses this access only on its own accounts, so the checkbox stays disabled until you select at least one account. An agent without a logs data source always saves with API access off. When you build or edit an agent with the Agent Builder, it can turn this access on for you, for example for an agent that creates security rules, changes alerts, or reads dashboards, and it keeps the access an agent already has. For the scopes, see [Logz.io API access](/docs/user-guide/orioniq/integrations/#logzio-api-access).

### Integrations

Connect third-party tools — Slack, Jira, Confluence, and the rest — that this agent can use as context. Only integrations your account has already connected are available here; connect new ones from the [Integrations](/docs/user-guide/orioniq/integrations/) page.

An integration you add to an agent must be connected before you can save. If its connection needs reauthentication or has expired, the save is blocked until you reconnect it or remove it. An integration that is only unreachable shows a warning and doesn't block the save. Integrations the agent already had never block it. **Select all** adds every available integration to your current selection instead of replacing it.

### Notification recipients

Configure where agent results are sent after each invocation. You can select from:

- **Email addresses** of team members.
- **Pre-configured notification endpoints** such as Slack channels, Microsoft Teams webhooks, or custom API endpoints.

By default, recipients get the agent's full answer. To send only the first part of a long answer, tell the agent in its **Guidelines** to write this line after that part, with a blank line before it:

```markdown
[//]: # (more)
```

Recipients then get the text above the line and an **Open this run** link, and the invocation keeps the full answer. This works for Markdown answers only. It doesn't apply to agents with a **Structured output** schema or to AI Agent Analysis on alerts and Cloud SIEM rules.

### Learning

Agents can learn from the feedback you leave on their invocations (see [Provide feedback](/docs/user-guide/orioniq/agents-hub/#provide-feedback)) — a written note that teaches the agent something becomes a lesson, applied to its future runs. Lessons are advisory: they never override the agent's runbook or your account instructions.

**Learn from feedback** is on by default for every agent. Use the toggle to pause it: the agent keeps the lessons it already has, but stops accepting new ones and stops applying any of them to its runs until you turn learning back on. Nothing is deleted.

An agent can hold up to 20 active lessons at a time. As that limit gets close, a warning appears here; once it's reached, new feedback is acknowledged but produces no further lessons until you disable an existing one to make room.

Each lesson has its own **On/Off** switch. Turning a lesson off removes it from future runs without deleting it, and turning it back on restores it, so you can roll back what the agent has learned one lesson at a time.

:::note
Writing a note is free. Each accepted note is still recorded as an invocation, at no cost, and it does not count against your AI budget.
:::

## Finalize and create

Once you've reviewed the agent definition and configured the settings, click **Create Agent**. The agent becomes available in the [Agents Hub](/docs/user-guide/orioniq/agents-hub/) where you can monitor its invocations and manage its settings.

:::note
You can edit an agent's instructions, trigger, and notification settings at any time from the Agents Hub. Users with the Read-only role can't create or edit agents.
:::
