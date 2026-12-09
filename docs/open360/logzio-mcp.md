---
sidebar_position: 8
title: Logz.io MCP Server
description: Use Logz.io MCP to quickly and easily query your logs, metrics, dashboards, and alerts, and run OrionIQ AI agents.
image: https://dytvr9ot2sszz.cloudfront.net/logz-docs/social-assets/docs-social.jpg
keywords: [logz.io, mcp, model context protocol, llm tools, observability, logs, metrics, prometheus, promql, dashboards, alerts, elasticsearch, ai agents, orioniq, root cause analysis, integrations]
---

The Logz.io Public API MCP (Model Context Protocol) server allows LLM clients (Claude, Cursor, ChatGPT, etc.) to access observability data - logs, metrics, dashboards, and alerts, and to run OrionIQ AI agents, in a standardized way. With MCP, AI agents can fetch context and trigger actions without custom integrations.

### Prerequisites

* A Logz.io API token (create in your Logz.io account settings), or a Logz.io user account to [sign in with Logz.io](#sign-in-with-logzio). The same token or sign-in is used for logs, metrics, dashboards, and alerts. You don't need a separate metrics API token.
* A supported LLM client with MCP integration. Setup instructions vary per client.

## Setup

The steps for adding the Logz.io MCP server depend on your client. Refer to each client's instructions on how to attach the Logz.io MCP server to your LLM.

Below is a generic example configuration:

```json
{
  "logz.io public api": {
    "command": "npx",
    "args": [
      "mcp-remote",
      "https://api.logz.io/mcp",
      "--header",
      "X-API-TOKEN:<<YOUR-LOGZIO-API-TOKEN>>"
    ]
  }
}
```

Replace `<<YOUR-LOGZIO-API-TOKEN>>` with your actual token.

To connect with your Logz.io user instead of a token, leave out the `--header` line:

```json
{
  "logz.io public api": {
    "command": "npx",
    "args": [
      "mcp-remote",
      "https://api.logz.io/mcp"
    ]
  }
}
```

The client then opens the Logz.io authorize page in your browser. Sign in as you do in the Logz.io app, with Google, SSO, or your email and password, pick the account to work with, and approve the client. A client with built-in OAuth support, such as Claude, needs only the URL. See [Sign in with Logz.io](#sign-in-with-logzio) for how it works.

The domain prefix (`api`) is region-specific. Those are the regions available:

* `https://api.logz.io/mcp` (US) us-east-1
* `https://api-eu.logz.io/mcp` (EU) eu-central-1
* `https://api-uk.logz.io/mcp` (UK) eu-west-2
* `https://api-au.logz.io/mcp` (AP) ap-southeast-2
* `https://api-jp.logz.io/mcp` (AP) ap-northeast-1
* `https://api-ca.logz.io/mcp` (CA) ca-central-1





After setup is complete, you can query your Logz.io data. Ask questions about your logs, metrics, dashboards, or alerts - the MCP server will expose the right tools so your client can fetch results in context.

![Main dashboard](https://dytvr9ot2sszz.cloudfront.net/logz-docs/mcp/mcp-results.png)


## Choosing the account to query

The API token belongs to one Logz.io account, and a sign-in works with the account you picked on the approval page. In both cases, the MCP server can also query other accounts that account is allowed to read:

* **Metrics**: every metrics tool requires an `account_id`, the metrics account to query. Use `get_metrics_accounts` to list the metrics accounts that your token can query. A metrics account is on the list if your token's account is one of its authorized accounts. This tool also works with read-only tokens.
* **Logs**: the log search tools accept an optional `account_id` to search another account your token may search, such as a sub account. Use `get_associated_accounts` to list them; it needs an admin API token, so read-only and regular tokens can't use it. Without `account_id`, the token's own account is searched. `scroll_logs` always reads the token's own account.
* **OrionIQ agents**: `list_ai_agents` lists only the agents of the token's own account. A run reads the accounts given in `log_account_ids` and `metric_account_ids`. Without them, it reads the data the agent is set up to read in OrionIQ; if the agent has none set up, the run fails and the result asks for account IDs. An agent that reads only logs or only metrics accepts only that kind of account.

With a sign-in, the account you picked stays for the whole connection. To work with another account, sign in again from your client.

## Available tools

The MCP server exposes tools grouped by domain. Each tool follows the MCP request/response schema.

### Account management

Tools for managing and retrieving account information:

| Tool                      | Description                         | Parameters | API Link |
| ------------------------- | ----------------------------------- | ---------- | ---------- |
| `get_account_info` | Retrieve account name and ID for the current token. | None | [Link](https://api-docs.logz.io/docs/logz/who-am-i/) |
| `get_associated_accounts` | List all accounts associated with the current account (including sub-accounts for owners). Needs an admin API token. | None |  |
| `get_metrics_accounts` | List the metrics accounts the current token can query (ID and name), for the `account_id` of the metrics tools. Works with read-only tokens. | None |  |

### Metrics management 

Tools for querying metrics. All of them require `account_id` (int), the metrics account to query.

| Tool | Description | Parameters | API Link |
| ---- | ----------- | ---------- | ---------- |
| `query_prometheus_metrics` | Run a PromQL query at a single timestamp. | `account_id` (int, required), `query` (string, required), `time` (string, optional), `timeout` (string, optional) | [Link](https://api-docs.logz.io/docs/logz/post-instant-query-for-metrics-account) |
| `query_prometheus_metrics_range` | Run a PromQL query over a time range. | `account_id` (int, required), `query` (string, required), `start` (string, required), `end` (string, required), `step` (string, required), `timeout` (string, optional) | [Link](https://api-docs.logz.io/docs/logz/post-range-query-for-metrics-account) |
| `get_available_metrics` | List the metric names available in the metrics account. | `account_id` (int, required), `match` (string, optional), `start` (string, optional), `end` (string, optional), `limit` (int, optional) | [Link](https://api-docs.logz.io/docs/logz/get-label-values-for-metrics-account) |
| `get_metric_labels` | List the label names of a metric. | `account_id` (int, required), `metric_name` (string, required), `start` (string, optional), `end` (string, optional), `limit` (int, optional) | [Link](https://api-docs.logz.io/docs/logz/get-label-names-for-metrics-account) |
| `get_metric_series` | List the time series that match a selector, with their full label sets. | `account_id` (int, required), `match` (string, required), `start` (string, optional), `end` (string, optional), `limit` (int, optional) | [Link](https://api-docs.logz.io/docs/logz/get-series-by-labels-for-metrics-account) |
| `get_metric_metadata` | Get the type, help text, and unit of metrics. | `account_id` (int, required), `metric_name` (string, optional), `limit` (int, optional) | [Link](https://api-docs.logz.io/docs/logz/get-metric-metadata-for-metrics-account) |

### Logs management 

Tools for searching, filtering, and managing logs:

| Tool | Description | Parameters | API Link |
| ---- | ----------- | ---------- | ---------- |
| `search_logs` | Search logs with Elasticsearch DSL. | `query` (object, required), `size` (int, optional), `from` (int, optional), `sort` (array, optional), `day_offset` (int, optional), `account_id` (int, optional) | [Link](https://api-docs.logz.io/docs/logz/search) |
| `scroll_logs` | Scroll through large sets of log data in the token's own account. | `query` (object, optional), `scroll_id` (string, optional), `size` (int, optional), `scroll` (string, optional) | [Link](https://api-docs.logz.io/docs/logz/scroll) |
| `search_logs_simple` | Full-text search across all log fields. | `search_term` (string, required), `size` (int, optional), `from` (int, optional), `day_offset` (int, optional), `account_id` (int, optional) | [Link](https://api-docs.logz.io/docs/logz/search) |
| `search_logs_by_timestamp` | Search logs within a specific time range. | `start_time` (string, required), `end_time` (string, required), `search_term` (string, optional), `size` (int, optional), `from` (int, optional), `day_offset` (int, optional), `account_id` (int, optional) | [Link](https://api-docs.logz.io/docs/logz/search) |
| `get_all_log_types` | List all log types available. | None | [Link](https://api-docs.logz.io/docs/logz/get-log-types/) |
| `retrieve_drop_filters` | Retrieve all configured drop filters. | None | [Link](https://api-docs.logz.io/docs/logz/get-all-for-account) |

Log searches cover the last 2 calendar days by default. Use `day_offset` to search older data.

### Dashboards & folders

Tools for creating and managing dashboards and dashboard folders:

| Tool | Description | Parameters | API Link |
| ---  | ----------- | ---------- | ---------- |
| `get_all_dashboards` | List all dashboards with UIDs. | None | [Link](https://api-docs.logz.io/docs/logz/get-all-dashboards) |
| `get_dashboard_by_id` | Retrieve a dashboard by UID. | `folder_id` (string, required), `uid` (string, required) | [Link](https://api-docs.logz.io/docs/logz/get-dashboard-by-id) |
| `get_dashboard_creators` | List the account users who created dashboards, with their IDs and full names. Use an ID as the `created_by` of `search_dashboards`. | None |  |
| `create_dashboard` | Create a dashboard from configuration. `get_dashboard_schema_example` returns a configuration you can start from. | `folder_id` (string, required), `dashboard_config` (object, required) | [Link](https://api-docs.logz.io/docs/logz/create-a-new-dashboard) |
| `update_dashboard` | Update a dashboard. | `folder_id` (string, required), `uid` (string, required), `dashboard_config` (object, required) | [Link](https://api-docs.logz.io/docs/logz/update-an-existing-dashboard) |
| `move_dashboard` | Move a dashboard to a different folder. | `uid` (string, required), `folder_id` (string, required), `target_folder_id` (string, required) | [Link](https://api-docs.logz.io/docs/logz/move-a-dashboard-to-a-different-folder) |
| `get_all_dashboard_folders` | List all dashboard folders. | `with_dashboards` (string, optional) | [Link](https://api-docs.logz.io/docs/logz/get-all-dashboards-folders) |
| `get_dashboard_folder_by_name` | Retrieve a dashboard folder by its display name. The folder ID it returns is the `folder_id` other tools take. | `name` (string, required) |  |
| `search_dashboards` | Search dashboards by title, by creator, or both. Returns each match with its UID and folder. | `query` (string, optional), `created_by` (int, optional), `limit` (int, optional), `page` (int, optional) |  |
| `create_dashboard_folder` | Create a new dashboard folder. | `name` (string, required) | [Link](https://api-docs.logz.io/docs/logz/create-dashboards-folder) |
| `get_all_global_data_sources` | List all global data sources. | None |  |
| `get_dashboard_schema_example` | Retrieve an example dashboard configuration for `create_dashboard`, with one log-count panel. Replace its placeholder account ID with your log account ID. | None |  |
| `get_datasource_schema_example` | Retrieve an example data source schema. | None |  |

### Metrics dashboards & alerts

Tools for reading the dashboards and alert rules in Logz.io Metrics (see [Metrics Alert Manager](/docs/user-guide/infrastructure-monitoring/metrics-alert-manager/)). They are separate from the dashboards in [Dashboards & folders](#dashboards--folders) and the alerts in [Alerts & insights](#alerts--insights). These tools only read. To create a dashboard, use `create_dashboard`. To create an alert, use `create_alert`.

| Tool | Description | Parameters | API Link |
| ---- | ----------- | ---------- | ---------- |
| `search_metrics_dashboards` | Search metrics dashboards. Returns each match with its UID, title, folder, tags and URL; dashboards in the General folder show `General`. Results come in pages of `page_size`; when a page is full, the result includes `nextPageNumber`. | `query` (string, optional, part of the title), `tags` (array, optional, a dashboard must have all of them), `folder_uids` (array, optional, folder UIDs, not titles; `general` is the General folder), `page_number` (int, optional), `page_size` (int, optional, 1–1000, default 100) |  |
| `get_metrics_dashboard_by_uid` | Retrieve a metrics dashboard: its folder, tags, time range and variables, and its panels with their row, type, data source and queries. Layout and display options are left out. Panels come in pages of `limit`. Each data source shows the Logz.io account it reads as `accountId`, which the metrics tools take as `account_id`. Set `panel_id` to get one panel exactly as it is stored. | `uid` (string, required), `panel_id` (int or string, optional), `limit` (int, optional, 1–200, default 50), `offset` (int, optional) |  |
| `get_all_metrics_alerts` | List metrics alert rules, sorted by folder, rule group and title. Returns a summary of each rule: UID, title, folder, rule group, whether it is paused, pending period, labels, summary, description, runbook URL and the dashboard panel it was created from. Set `state` to list only the rules that are firing or pending now, with the time they entered that state. Long summaries (over 200 characters) and descriptions (over 500) are shortened; `get_metrics_alert_by_uid` returns them in full. | `search` (string, optional, part of the title), `folder` (string, optional, folder title or UID), `paused` (boolean, optional), `state` (`firing` or `pending`, optional), `limit` (int, optional, 1–200, default 50), `offset` (int, optional) |  |
| `get_metrics_alert_by_uid` | Retrieve a metrics alert rule as it is defined: its queries, condition, pending period, no-data and error handling, labels and annotations. | `uid` (string, required) |  |

A metrics alert rule that was created from a dashboard panel returns that panel's `dashboardUid` and `panelId`. Pass them to `get_metrics_dashboard_by_uid` as `uid` and `panel_id` to see the panel.

:::note
The metrics dashboard and alert tools need an API token with the **Admin** or **User** [role](/docs/open360/settings/api-tokens/), or a signed-in user with one of these roles. Read-only tokens and read-only users are refused.
:::


### Alerts & insights

Tools for [alerts](/docs/open360/alerts/intro-alerts/) and insights. The alert tools cover log alerts and metric alerts together. Each alert has a type, `logs` or `metrics`, and an ID, which the tools take as `get_all_alerts` returns it. In search results the type is in `alertConfiguration.type`: `LOG_ALERT` is `logs` and `METRIC_ALERT` is `metrics`.

| Tool | Description | Parameters | API Link |
| ---- | ----------- | ---------- | ---------- |
| `get_all_alerts` | Search log and metric alerts. Returns one page of alerts (25 by default) and the `total` number of matches. | `search_term` (string, optional), `source` (`logs` or `metrics`, optional), `severities` (array, optional), `tags` (array, optional), `enabled` (boolean, optional), `sort_by` (`title`, `severity`, `tags`, `updatedAt`, `createdBy`, `updatedBy` or `enabled`, optional), `sort_direction` (`ASC` or `DESC`, optional), `page_number` (int, optional), `page_size` (int, optional) |  |
| `get_triggered_alerts` | Search alert events: which alerts triggered, resolved, are pending or have no data. Covers the last 60 minutes by default, newest first. | `from` (int, optional, UNIX seconds), `to` (int, optional, UNIX seconds, needs `from`), `states` (`TRIGGERED`, `RESOLVED`, `PENDING` or `NO_DATA`, array, optional), `search_term` (string, optional), `source` (`logs` or `metrics`, optional), `alert_ids` (array, optional), `severities` (array, optional), `tags` (array, optional), `is_muted` (boolean, optional), `sort_by` (string, optional), `sort_direction` (`ASC` or `DESC`, optional), `page_number` (int, optional), `page_size` (int, optional) |  |
| `get_alert_by_id` | Retrieve an alert by type and ID. | `type` (`logs` or `metrics`, required), `id` (int or string, required) |  |
| `create_alert` | Create a log or metric alert. Its `alertConfiguration.type`, `LOG_ALERT` or `METRIC_ALERT`, selects the type. `get_alert_schema_example` returns an alert you can start from. | `alert` (object, required) |  |
| `update_alert` | Replace an alert. Fields left out return to their defaults, so start from the alert that `get_alert_by_id` returns and change only what you need. | `id` (int or string, required), `alert` (object, required) |  |
| `enable_alert` | Enable an alert. | `type` (`logs` or `metrics`, required), `id` (int or string, required) |  |
| `disable_alert` | Disable an alert. It stops triggering and sending notifications until you enable it again. | `type` (`logs` or `metrics`, required), `id` (int or string, required) |  |
| `get_alert_schema_example` | Retrieve an example alert for `create_alert`, one log alert and one metric alert, with notes on the allowed values. Replace their placeholder account ID with your own. | None |  |
| `get_insights`         | Get insights matching criteria. | `from` (int, optional), `size` (int, optional, 1–100), `asc` (boolean, optional), `search` (string, optional) | [Link](https://api-docs.logz.io/docs/logz/get-public-insights) |

Severities are `INFO`, `LOW`, `MEDIUM`, `HIGH` and `SEVERE`.

:::note
Any API token can read alerts, including read-only tokens, and so can any signed-in user. Creating, updating, enabling and disabling alerts needs a token that can manage alerts, or a signed-in user who can. An alert changed by a signed-in user shows that user in its audit fields. These tools change your account's alerts, so your AI assistant can ask you to confirm before it runs one. The MCP server can't delete alerts: delete them in Logz.io.
:::

### OrionIQ AI agents

Tools for running [OrionIQ](/docs/user-guide/orioniq/) agents, such as a root cause analysis:

| Tool | Description | Parameters | API Link |
| ---- | ----------- | ---------- | ---------- |
| `list_ai_agents` | List the account's agents with their IDs, newest first. By default, lists only active agents with the **Api** trigger. Agents with other triggers can be run too: set `trigger` to `any` to include them, and `state` to `any` to include inactive ones. | `search_term` (string, optional), `type` (string, optional), `trigger` (`Api`, `Alert`, `Scheduled`, `Deployment` or `any`, optional), `state` (`active`, `inactive` or `any`, optional), `page_number` (int, optional), `page_size` (int, optional, 1–50) |  |
| `invoke_ai_agent` | Start an agent run. Returns a `session_id` right away; the run itself takes a few minutes. | `agent_id` (string, required, the agent's ID from `list_ai_agents`), `message` (string, required), `additional_context` (string, optional), `start_time` (string, optional), `end_time` (string, optional), `log_account_ids` (array, optional), `metric_account_ids` (array, optional) | [Link](/docs/user-guide/orioniq/api/#run-an-agent) |
| `get_ai_agent_result` | Get the result of a run. Waits up to `wait_seconds` for the run to finish, then returns either the report or `loading`. On `loading`, the run is still in progress: call the tool again to keep waiting. | `agent_id` (string, required), `session_id` (string, required, as returned by `invoke_ai_agent`), `wait_seconds` (int, optional, 0–40, default 20) | [Link](/docs/user-guide/orioniq/api/#get-run-status) |
| `send_ai_agent_followup` | Ask a follow-up question in the same session, once the previous answer is ready. While the previous answer is still loading, or its status can't be read, the follow-up is not sent. The agent keeps the conversation so far, but not the parameters of earlier turns: pass the account IDs, time range and additional context again. Read the answer with `get_ai_agent_result`. | `agent_id` (string, required), `session_id` (string, required), `message` (string, required), plus the optional parameters of `invoke_ai_agent` | [Link](/docs/user-guide/orioniq/api/#send-a-follow-up) |

A run is asynchronous: start it with `invoke_ai_agent`, then call `get_ai_agent_result` until it returns the report. Through MCP, the result can be read until 15 minutes after the run started or 10 minutes after it finished, whichever comes first; after that it returns `canceled` or `timeout`. A report longer than 20 KB is shortened. The full run stays available in the **Invocations** tab of the [Agents Hub](/docs/user-guide/orioniq/agents-hub/#invocations-tab).

:::note
Each agent run (`invoke_ai_agent`) and follow-up (`send_ai_agent_followup`) counts against the account's AI usage. Your AI assistant therefore asks you to confirm before it starts one, unless you explicitly asked for it. Listing agents and reading results don't count. AI must be enabled for the account, and only active agents can run: `list_ai_agents` shows whether each agent is active.
:::

## Best practices

* Always confirm which client you are using and follow its MCP setup guide.
* Use ISO-8601/RFC3339 timestamps for metrics and log queries.
* Start with smaller query sizes to validate setup before scaling.
* Secure your tokens; do not hard-code in public repos.

## OAuth 2.0 Support for Logz.io MCP Server

The MCP server supports the OAuth 2.0 Authorization Code flow with PKCE, so clients such as Claude or **AWS Bedrock Agent** connect without a static API token in their configuration. On the authorize page you either sign in with your Logz.io user (Google, SSO, or email and password) or enter an API token.

Existing integrations that pass `X-API-TOKEN` directly continue to work unchanged.

---

### How it works

```
AWS Bedrock Agent 
or Similar Client         MCP Server                    User
       |                                  |                           |
       |── GET /.well-known/...  ────────>|                           |
       |<─ OAuth metadata ────────────────|                           |
       |                                  |                           |
       |── POST /register ───────────────>|                           |
       |<─ { client_id, client_secret } ──|                           |
       |                                  |                           |
       |── redirect user to /authorize ──────────────────────────────>|
       |                                  |<── signs in with Logz.io ─|
       |                                  |── approval page ─────────>|
       |                                  |<── Approve ───────────────|
       |<── redirect with ?code=... ──────────────────────────────────|
       |                                  |                           |
       |── POST /token (code + PKCE) ────>|                           |
       |<─ { access_token, refresh_token }|                           |
       |                                  |                           |
       |── POST /mcp  Authorization: Bearer <token>  ────────────────>|
       |                                  |                           |
       |── POST /token (refresh_token) ──>|   (when the access        |
       |<─ { access_token, refresh_token }|    token expires)         |
```

With an API token, the form on the authorize page replaces the sign-in and the approval page: the code is issued at once.

1. The agent discovers OAuth metadata at `/.well-known/oauth-authorization-server`.
2. The agent registers as a client via `POST /register`.
3. The user is redirected to `/authorize`, where they sign in with Google, SSO, or their email and password, or enter a Logz.io API token.
4. After a sign-in, an approval page shows which client asked for access and where the result goes. A user with several accounts picks the one to work with. Only **Approve** grants access.
5. The server issues an authorization code and redirects back to the agent.
6. The agent exchanges the code for an access token and a refresh token via `POST /token`.
7. The agent attaches `Authorization: Bearer <token>` to every MCP request.
8. The server decrypts the token and uses the API token or the Logz.io session upstream.

The API token or the Logz.io session is **never sent to the agent** — it is encrypted inside the JWT and only the MCP server can read it.

### Sign in with Logz.io

A sign-in uses the same login as the Logz.io app: Google, SSO, or email and password (with Logz.io's MFA when your account requires it; Google and SSO bring their own second factor). Use the MCP server of your account's region; if your account lives in another region, the sign-in page names the server to use. The MCP server then works as your user, in the account you picked on the approval page:

* Every tool acts with your role in that account, as in the Logz.io app. A read-only user cannot create or change dashboards and alerts.
* Changes you make, such as a new alert, show your user name in the audit fields.
* `get_account_info` returns your user next to the account.

The approval page lists the accounts of the workspace you signed in to, Open 360 or SIEM. To work with another account, sign in again from your client.

### Token lifetime and refresh

The access token expires after 24 hours for an API token and after 1 hour for a sign-in. The client renews it with the refresh token (`grant_type=refresh_token`) without asking you again, for up to 30 days after the login. After 30 days, or when the Logz.io session ends, the refresh is refused and the client asks you to sign in again.

---

For additional help, contact [Logz.io's Support](mailto:help@logz.io).

---

**Any use of Logz.io's MCP is subject to our [Terms of Use](https://logz.io/about-us/terms-of-use/).**
