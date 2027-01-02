---
sidebar_position: 3
title: Agents Hub
image: https://dytvr9ot2sszz.cloudfront.net/logz-docs/social-assets/docs-social.jpg
description: Manage and monitor your OrionIQ AI agents from the Agents Hub. View invocation history, review results, and control agent activation.
keywords: [OrionIQ, agents hub, manage agents, invocations, agent results, monitoring]
---

The Agents Hub is the central place to manage and monitor all of your OrionIQ agents. From here you can view agent details, track invocation history, review results, and control agent activation.

To open the Agents Hub, open **AI Agents > Agents Hub** under **OrionIQ** in the left navigation menu of Open 360 or Cloud SIEM.

![Agents Hub overview](https://dytvr9ot2sszz.cloudfront.net/logz-docs/orioniq/orioniq-agents-hub.png)

## Agents tab

The **Agents** tab displays a list of all agents in your account, with the number of agents that match your filters on the tab itself. Each agent row includes the following information:

| Column | Description |
|---|---|
| **Name** | The agent name. Click to open the agent's details. |
| **Favorites** | Click the star to add the agent to your favorites, or click it again to remove it. Favorites are yours alone and kept per account, so you can star only the agents of the account you are logged in to. |
| **Type** | The agent type (for example, Custom). |
| **Triggered By** | How the agent is triggered (Scheduled, API, Deployment, or Alert). |
| **Created By** | The user who created the agent. Agents provisioned by the platform, such as alert root cause analysis agents, are attributed to Logz.io. |
| **Activation** | Toggle to enable or disable the agent. A Marketplace agent whose free trial is over is marked **Trial ended**. For an alert's AI Analysis agent, the toggle also turns AI Agent Analysis on or off in the alert itself, so you need permission to edit the alert. A Cloud SIEM rule's agent is switched from the rule and shows **Managed from the alert definition**. If the change can't be saved, a message says why and offers **Try again**. |
| **Created At** | The date and time the agent was created. |
| **Updated At** | The date and time the agent was last modified. A run on its own doesn't change this. |
| **Updated By** | The user who last modified the agent. Empty when no edit has been recorded. |
| **Free/Billed** | Whether the agent's runs are billed. While the agent has free runs left, the cell shows a **Free** tag with the number left beside it: an hourglass for a free trial, or a gift for runs granted to your account. Hover the tag to see what the number means. A trial's tooltip also says the agent turns off once its free runs are used. Once they are used, the cell shows a **Billed** tag. Hover the column header for a summary of each state. For prices, see the [Marketplace](/docs/user-guide/orioniq/marketplace/). |
| **Last Run** | The date and time of the agent's most recent invocation. |
| **Daily Cap** | Per-agent daily invocation limit, configured in each agent's settings. Hidden by default. Turn it on in **Choose columns**. |
| **Actions** | The agent's **Triggers** menu and its actions menu. |

If the agent list can't be loaded, the table shows **Couldn't load the agents.** and a **Retry** button instead of an empty list.

When an account is deactivated, its agents are switched off and its runs in progress are stopped and not billed. For a main account, the same applies to its sub-accounts and security accounts. When the account is active again, the agents that the deactivation switched off come back on. Agents that were already off, that you turned off in the meantime, or whose free trial is over stay off. Stopped runs don't resume.

**Created At**, **Updated At**, and **Last Run** show relative time, such as **2h ago** or **Yesterday**. Hover a date to see the exact date and time.

To change which columns show, click **Choose columns** at the end of the filter row. You can also drag a header to reorder its column, and use the menu on a header or on a row of the column list to sort by that column, pin it, or hide it with **Hide column**. A hidden column comes back from **Choose columns**, and the last visible column can't be hidden. **Name** and **Type** always show, and **Actions** stays pinned on the right. Your layout is saved in your browser.

To create a new agent directly from this page, click **Build an Agent** in the top right corner.

### Triggers

Each row has a **Triggers** menu for running or wiring up the agent:

| Action | Description |
|---|---|
| **Test Manually** | Run the agent now with a context you supply, without waiting for its trigger. Use it to check an agent's instructions before relying on them. |
| **Connect Alert** | Wire the agent to a Logz.io alert, so a triggered alert invokes it. |

An action is unavailable when the agent's configuration doesn't allow it — for example, an agent that's disabled or capped. Hover the action to see why.

### Row actions

The actions menu (**⋯**) holds the rest:

| Action | Description |
|---|---|
| **Edit Agent** / **View Agent** | Open the agent's configuration. Alert-managed and read-only agents open in view mode. |
| **See Invocations** | Jump to the Invocations tab, filtered to this agent. |
| **API References** | Show ready-to-copy requests for invoking this agent over the [OrionIQ API](/docs/user-guide/orioniq/api/). |
| **Delete Agent** | Remove the agent. |

### Filter the list

Use the filters above the table to narrow the list. **Account**, **Agent Type**, **Triggered By**, **Agent Name**, and **Created By** each take several values, and show agents that match any of them. A menu with no filter applied opens with nothing ticked, so one tick filters by that value. **Select All** ticks every value without changing the list, so you can untick a few from there. Ticks show at once and apply after a short pause, so you can tick several values in a row:

| Filter | Description |
|---|---|
| **Account** | Show agents from specific accounts. The tab opens on every account you can search. The menu lists your logged-in account first, under **Select All**. Unticking the last account widens the filter back to every account. |
| **Favorites** | A toggle. Show only the agents you starred. Agents tab only. |
| **Agent Type** | Show agents of the selected types. |
| **Triggered By** | Show agents using the selected triggers. |
| **Agent Name** | Show the selected agents. |
| **Created By** | Show agents created by the selected users, or by Logz.io. |
| **Activation** | Show only agents that are **On** or only those that are **Off**. |

The **Invocations** tab offers an **Output** filter instead of **Activation**, so you can narrow the run history to Success, Failed, or Running, and a **Time range** filter that shows runs from the **Last hour**, **Last 24 hours**, **Last 7 days**, **Last 30 days**, or **All time**.

While any filter is applied, the filter row ends with **Clear filters**, which resets every filter on the tab at once and widens **Account** back to every account.

### Capping

Capping lives in **Settings > Plan and usage > AI Capping**, where admins manage AI spend and invocation limits across the account. The Agents tab header shows admins a **Capping moved to Settings** note, and its **Capping** link opens those settings. See [Capping](/docs/user-guide/orioniq/settings/#capping).

### Permissions

Users with the Read-only role have full read access to OrionIQ. They can:

* Browse agents, the Agents Hub, and invocation history.
* View the [Usage & Performance Dashboard](/docs/user-guide/orioniq/usage-performance/), connected [Integrations](/docs/user-guide/orioniq/integrations/), [Memory](/docs/user-guide/orioniq/memory/), and the [Marketplace](/docs/user-guide/orioniq/marketplace/) — including agent templates they may want to request.
* Use OrionIQ chat.

They can't create, edit, activate, delete, or manually trigger agents, stop a running invocation, install a marketplace agent, or connect an integration.

## Invocations tab

The **Invocations** tab displays the run history for all agents. Each row represents a single invocation and includes the agent name, type, trigger method, who created it, the execution time, and the outcome. The **Time** column shows relative time, with the exact date and time on hover. You can choose, reorder, sort, and pin the columns the same way as on the Agents tab. **Triggered Agent** and **Time** always show.

An invocation ends in one of the following outcomes:

| Outcome | Description |
|---|---|
| **Success** | The run completed and produced a result. |
| **Failed** | The run ended in an error. |
| **Running** | The run is still in progress. |
| **Stopped** | The run was stopped before it finished, by you or because the account was deactivated. |
| **Incomplete** | The run couldn't finish: it timed out, ran out of context, reached its step limit, or hit an internal error. The reason is shown with the output. |

![Invocations tab showing agent run history](https://dytvr9ot2sszz.cloudfront.net/logz-docs/orioniq/orioniq-invocations.png)

The **Score Last Run** column shows **Yes** with a green check or **No** with a cross once someone has rated the run. You rate a run in its details panel (see [Provide feedback](#provide-feedback)). Finished runs show **Re-invoke**, except runs of alert-triggered agents.

### Invocations of a deleted agent

A deleted agent's invocations stay in the table, with their text muted. Hovering the agent's name shows **Agent deleted -** followed by the agent's name. These rows have no **Re-invoke**, and in the **Agent Invocation Details** panel **Re-invoke** and **Agent definition** are disabled with the same reason.

An agent activated from the Marketplace doesn't run when its template is no longer available. The invocation fails with a message asking you to install the agent again from the Marketplace, and it has no **Re-invoke**, **Ask about this run**, or feedback question.

### Stop a running invocation

While an invocation is **Running**, its row shows a **Stop invocation** button in place of Re-invoke, and the same button is in the footer of the **Agent Invocation Details** panel. Stopping is asynchronous: the button confirms only that the request went through, and the run finishes on its own as **Stopped** a few seconds later.

A stopped run usually has no output, since most stops happen mid-reasoning — the **Output** tab notes that the invocation was stopped instead of showing a report. You can only stop an invocation from the account it ran in.

Click on any invocation to open the **Agent Invocation Details** panel, which contains three tabs plus a toolbar of run-level actions:

![Agent Invocation Details panel](https://dytvr9ot2sszz.cloudfront.net/logz-docs/orioniq/orioniq-invocation-details.png)

### Input

Shows what the agent received for this run, in sections:

| Section | What it shows |
|---|---|
| **Request** | The message that started the run and any additional context. |
| **This Run** | The time range, the accounts queried, and other run-specific values such as the alert trigger time. |
| **Agent Configuration** | Log and metric accounts, output detail, and the memory and shared files the agent could read. |
| **Other Details** | Any other values the run received, such as the alert's name. |
| **Identifiers** | The session ID and agent ID, each with a copy button. |

Long text, such as an alert body, scrolls inside its own box. Fields that come from the agent's template aren't shown. A note says so and offers **View template**.

The **Copy** and **Download** buttons in the toolbar act on the tab you are viewing. The link button beside the panel's close button copies a link that opens this invocation in Run History.

### Analysis

Displays the step-by-step reasoning the AI performed during the invocation. Each step is labeled as either an **AI** step (the agent's reasoning) or a **Tool** step (an action the agent took, such as querying logs). Click on any step to expand its details.

### Output

Shows the final analysis report generated by the agent. This may include findings such as detected PII, suspicious events, log anomalies, volume trends, and structured data tables. The output is formatted as a readable report that you can review and act on.

### Ask about this run

When a run finishes, click **Ask about this run** to open an OrionIQ chat that starts from that run's report, with a link back to the invocation and suggested follow-up questions. Every user on the account sees the same invocations, so anyone working the investigation can pick it up and continue questioning from the run's findings. Through the [OrionIQ API](/docs/user-guide/orioniq/api/), a follow-up sent to the same session continues the same conversation.

### Jump to the agent

The toolbar's **Agent definition** and **Agent invocations** links take you from a run to the agent behind it, from any tab: **Agent definition** opens the agent's configuration in a side panel, and **Agent invocations** switches to the Invocations tab filtered to that agent. The reverse path works too — from an agent's configuration form, click **View invocations** to see that agent's run history.

## Provide feedback

Once a run finishes, the panel's footer asks **Did the agent get it right?** on every tab, with **Yes** and **No**. Your answer rates the run as a whole, not one tab's content, and the agent learns from it. You can't rate a run that's still in progress.

* **Yes** saves the rating and opens a note: **Anything it should always check?** Tell the agent what it got right and click **Send**, or click **Skip** to keep just the rating.
* **No** saves the rating and opens a note: **What was actually going on?** Write the correction and click **Send**, or click **Skip** to keep just the rating.

To fold the question into a small tab, click the arrow on its right. Click the tab to open it again.

A rating alone doesn't teach the agent anything, only a written note does. You can return to a rated run at any time to view or edit its note. Changing an answer from **No** to **Yes** clears the note you left with **No**. Read-only users can't rate a run, but they can still read a note someone left on it.

Feedback helps improve AI performance over time and gives you a way to track agent reliability. A note that teaches the agent something becomes a lesson, applied to that agent's future runs. See [Learning](/docs/user-guide/orioniq/create-agent/#learning) in the agent's configuration for the on/off toggle and how lessons are billed.

You can monitor feedback scores and coverage across all your agents from the [Usage & Performance Dashboard](/docs/user-guide/orioniq/usage-performance/), and submit or read feedback programmatically with the [OrionIQ API](/docs/user-guide/orioniq/api/).

:::tip
Agents with low feedback coverage are harder to evaluate. Make it a habit to rate agent results regularly so you can identify which agents need their instructions refined.
:::
