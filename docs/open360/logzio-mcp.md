---
sidebar_position: 8
title: Logz.io MCP Server
description: Use Logz.io MCP to quickly and easily query your logs, metrics, dashboards, and alerts, manage notification endpoints and Cloud SIEM security rules, and run OrionIQ AI agents.
image: https://dytvr9ot2sszz.cloudfront.net/logz-docs/social-assets/docs-social.jpg
keywords: [logz.io, mcp, model context protocol, llm tools, observability, logs, metrics, prometheus, promql, dashboards, opensearch dashboards, alerts, notification endpoints, elasticsearch, siem, security rules, security events, ai agents, orioniq, root cause analysis, integrations]
---

The Logz.io Public API MCP (Model Context Protocol) server allows LLM clients (Claude, Cursor, ChatGPT, etc.) to access observability data - logs, metrics, dashboards, and alerts, to manage notification endpoints and Cloud SIEM security rules, and to run OrionIQ AI agents, in a standardized way. With MCP, AI agents can fetch context and trigger actions without custom integrations.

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
* **Logs**: the log search tools accept an optional `account_id` to search another account your token may search, such as a sub account. Use `get_associated_accounts` to list them: the token's own account, its searchable sub accounts, timeless accounts and restored archives. It works with any API token, including read-only tokens. Without `account_id`, the token's own account is searched. `scroll_logs` always reads the token's own account.
* **Cloud SIEM**: the security tools act on the connected account only, and only when it is a Cloud SIEM account. Use an API token of the SIEM account, or pick **Cloud SIEM** on the approval page when you [sign in](#sign-in-with-logzio).
* **OrionIQ agents**: `list_ai_agents` lists only the agents of the token's own account. A run reads the accounts given in `log_account_ids` and `metric_account_ids`. Without them, it reads the data the agent is set up to read in OrionIQ; if the agent has none set up, the run fails and the result asks for account IDs. An agent that reads only logs or only metrics accepts only that kind of account.

With a sign-in, the account you picked stays for the whole connection. To work with another account, sign in again from your client.

## Available tools

The MCP server exposes tools grouped by domain. Each tool follows the MCP request/response schema.

Each tool also has a display title, such as **Search Logs**, that clients show in their UI, and hints that tell the client what the tool does to your data:

* **Read-only:** tools that only read your data. Most clients run them without asking you first.
* **Changes data:** `create_alert`, `update_alert`, `enable_alert`, `disable_alert`, `create_dashboard`, `update_dashboard`, `move_dashboard`, `create_dashboard_folder`, `create_notification_endpoint`, `update_notification_endpoint`, `create_security_rule`, `update_security_rule`, `enable_security_rule` and `disable_security_rule`. Of these, `update_alert`, `update_dashboard` and `update_security_rule` replace the whole alert, dashboard or rule, `update_notification_endpoint` overwrites settings such as a webhook URL or an API key, and `disable_alert` and `disable_security_rule` stop notifications, so they are marked destructive.
* **Billed:** `invoke_ai_agent` and `send_ai_agent_followup` start an agent run that counts against the account's AI usage. They are not marked read-only, so clients treat them like tools that change data.

Most clients ask you to confirm before they run a tool that changes data or is billed.

### Account management

Tools for managing and retrieving account information:

| Tool                      | Description                         | Parameters | API Link |
| ------------------------- | ----------------------------------- | ---------- | ---------- |
| `get_account_info` | Retrieve account name and ID for the current token. | None | [Link](https://api-docs.logz.io/docs/logz/who-am-i/) |
| `get_associated_accounts` | List the log accounts the current token can search (ID, name and type), for the `account_id` of the log search tools: the token's own account, its searchable sub accounts, timeless accounts and restored archives. Works with read-only tokens. | None |  |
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
| `search_logs` | Search logs with Elasticsearch DSL. Returns up to 1,000 aggregated or 10,000 non-aggregated results. | `query` (object, required), `size` (int, optional, max 10000), `from` (int, optional), `sort` (array, optional), `_source` (object, optional), `post_filter` (object, optional), `docvalue_fields` (array, optional), `version` (boolean, optional), `stored_fields` (array, optional), `highlight` (object, optional), `aggregations` (object, optional), `day_offset` (int, optional), `account_id` (int, optional) | [Link](https://api-docs.logz.io/docs/logz/search) |
| `scroll_logs` | Scroll through large sets of log data in the token's own account. Send a `query` to get the first page and a scroll ID, then the `scroll_id` to get each next page. A scroll expires after 20 minutes. | `query` (object, optional), `scroll_id` (string, optional), `size` (int, optional, max 1000), `from` (int, optional), `sort` (array, optional), `_source` (object, optional), `post_filter` (object, optional), `aggregations` (object, optional), `scroll` (string, optional, max `5m`) | [Link](https://api-docs.logz.io/docs/logz/scroll) |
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
| `create_dashboard` | Create a dashboard from configuration: a Perses dashboard document. `get_dashboard_schema_example` returns a configuration you can start from. For metrics panels, see [Metrics data sources](#metrics-data-sources). | `folder_id` (string, required), `dashboard_config` (object, required) | [Perses dashboard spec](https://perses.dev/docs/perses/latest/api/dashboard/) |
| `update_dashboard` | Replace a dashboard with a new configuration. Parts left out are lost, so start from the dashboard that `get_dashboard_by_id` returns. For metrics panels, see [Metrics data sources](#metrics-data-sources). | `folder_id` (string, required), `uid` (string, required), `dashboard_config` (object, required) | [Perses dashboard spec](https://perses.dev/docs/perses/latest/api/dashboard/) |
| `move_dashboard` | Move a dashboard to a different folder. | `uid` (string, required), `folder_id` (string, required), `target_folder_id` (string, required) | [Link](https://api-docs.logz.io/docs/logz/move-a-dashboard-to-a-different-folder) |
| `get_all_dashboard_folders` | List all dashboard folders. | `with_dashboards` (string, optional) | [Link](https://api-docs.logz.io/docs/logz/get-all-dashboards-folders) |
| `get_dashboard_folder_by_name` | Retrieve a dashboard folder by its display name. The folder ID it returns is the `folder_id` other tools take. | `name` (string, required) |  |
| `search_dashboards` | Search dashboards by title, by creator, or both. Returns each match with its UID and folder. | `query` (string, optional), `created_by` (int, optional), `limit` (int, optional), `page` (int, optional) |  |
| `create_dashboard_folder` | Create a new dashboard folder. | `name` (string, required) | [Link](https://api-docs.logz.io/docs/logz/create-dashboards-folder) |
| `get_dashboard_schema_example` | Retrieve an example dashboard configuration for `create_dashboard`, with one log-count panel. Replace its placeholder account ID with your log account ID. | None |  |

#### Metrics data sources

You don't need to create or look up a data source for a metrics panel. Every metrics account your token can query is already a Prometheus data source, named `prom-<metricsAccountId>`. A Prometheus query references it as:

```json
"datasource": { "kind": "PrometheusDatasource", "name": "prom-<metricsAccountId>" }
```

Use `get_metrics_accounts` to get the metrics account IDs.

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


### OpenSearch Dashboards

Tools for reading the account's OpenSearch Dashboards (OSD) dashboards, the Kibana-style log dashboards. They are separate from the dashboards in [Dashboards & folders](#dashboards--folders) and [Metrics dashboards & alerts](#metrics-dashboards--alerts). These tools only read: OSD dashboards can't be created or changed through the MCP server. `create_dashboard` creates a dashboard in [Dashboards & folders](#dashboards--folders), not an OSD dashboard.

| Tool | Description | Parameters | API Link |
| ---- | ----------- | ---------- | ---------- |
| `search_osd_dashboards` | Search OSD dashboards. Returns each match with its ID, title and description, newest first, or best match first when you set `search`. `total` counts every match, but only the first 10,000 can be paged through. | `search` (string, optional, every word must appear in the title or description; the last word can be a prefix), `page_number` (int, optional), `page_size` (int, optional, 1–100, default 25) |  |
| `get_osd_dashboard_by_id` | Retrieve an OSD dashboard as it is stored: its title, description, time range, panels and saved search, and the visualizations and saved searches its panels show. Index names appear as `logzioCustomerIndex` placeholders. | `id` (string, required, from `search_osd_dashboards`) |  |

Only dashboards saved in the token's own account are covered: dashboards that another account shares into its OSD can't be listed or read. Any API token can use these tools, including read-only tokens.

### Alerts & insights

Tools for [alerts](/docs/open360/alerts/intro-alerts/) and insights. The alert tools cover log alerts and metric alerts together. Each alert has a type, `logs` or `metrics`, and an ID, which the tools take as `get_all_alerts` returns it. In search results the type is in `alertConfiguration.type`: `LOG_ALERT` is `logs` and `METRIC_ALERT` is `metrics`.

| Tool | Description | Parameters | API Link |
| ---- | ----------- | ---------- | ---------- |
| `get_all_alerts` | Search log and metric alerts. Returns one page of alerts (25 by default) and the `total` number of matches. | `search_term` (string, optional), `source` (`logs` or `metrics`, optional), `severities` (array, optional), `tags` (array, optional), `enabled` (boolean, optional), `sort_by` (`title`, `severity`, `tags`, `updatedAt`, `createdBy`, `updatedBy` or `enabled`, optional), `sort_direction` (`ASC` or `DESC`, optional), `page_number` (int, optional), `page_size` (int, optional) |  |
| `get_triggered_alerts` | Search alert events: which alerts triggered, resolved, are pending or have no data. Covers the last 60 minutes by default, newest first. | `from` (int, optional, UNIX seconds), `to` (int, optional, UNIX seconds, needs `from`), `states` (`TRIGGERED`, `RESOLVED`, `PENDING` or `NO_DATA`, array, optional), `search_term` (string, optional), `source` (`logs` or `metrics`, optional), `alert_ids` (array, optional), `severities` (array, optional), `tags` (array, optional), `is_muted` (boolean, optional), `sort_by` (`lastTriggeredAt`, `name`, `groups`, `severity`, `state`, `tags`, `reason` or `isMuted`, optional), `sort_direction` (`ASC` or `DESC`, optional), `page_number` (int, optional), `page_size` (int, optional) |  |
| `get_alert_by_id` | Retrieve an alert by type and ID. | `type` (`logs` or `metrics`, required), `id` (int or string, required) |  |
| `create_alert` | Create a log or metric alert. Its `alertConfiguration.type`, `LOG_ALERT` or `METRIC_ALERT`, selects the type. `get_alert_schema_example` returns an alert you can start from. | `alert` (object, required) | [Link](https://api-docs.logz.io/docs/logz/create-unified-alert) |
| `update_alert` | Replace an alert. Fields left out return to their defaults, so start from the alert that `get_alert_by_id` returns and change only what you need. | `id` (int or string, required), `alert` (object, required) | [Link](https://api-docs.logz.io/docs/logz/update-unified-alert) |
| `enable_alert` | Enable an alert. | `type` (`logs` or `metrics`, required), `id` (int or string, required) |  |
| `disable_alert` | Disable an alert. It stops triggering and sending notifications until you enable it again. | `type` (`logs` or `metrics`, required), `id` (int or string, required) |  |
| `get_alert_schema_example` | Retrieve an example alert for `create_alert`, one log alert and one metric alert, with notes on the allowed values. Replace their placeholder account ID with your own. | None |  |
| `get_insights` | Get insights matching criteria. Covers the last 15 minutes by default. Needs Insights permissions. | `startDate` (int, optional, UNIX milliseconds), `endDate` (int, optional, UNIX milliseconds), `from` (int, optional), `size` (int, optional, 1–100), `insightTypes` (array, optional, such as `PUBLIC_CI` or `LOGCEPTION`), `tagNames` (array, optional), `logTypes` (array, optional), `onlyNew` (boolean, optional, only insights that first occurred in the time range), `sortBy` (`FIRST_OCCURRENCE`, `LAST_OCCURRENCE` or `COUNT`, optional), `asc` (boolean, optional), `search` (string, optional, part of the insight title) | [Link](https://api-docs.logz.io/docs/logz/get-public-insights) |

Severities are `INFO`, `LOW`, `MEDIUM`, `HIGH` and `SEVERE`. An alert sends notifications to the endpoints in `recipients.notificationEndpointIds`: use `get_all_notification_endpoints` to find their IDs, or `create_notification_endpoint` to add one (see [Notification endpoints](#notification-endpoints)).

:::note
Any API token can read alerts, including read-only tokens, and so can any signed-in user. Creating, updating, enabling and disabling alerts needs a token that can manage alerts, or a signed-in user who can. An alert changed by a signed-in user shows that user in its audit fields. These tools change your account's alerts, so your AI assistant can ask you to confirm before it runs one. The MCP server can't delete alerts: delete them in Logz.io.
:::

### Notification endpoints

Tools for the account's [notification endpoints](/docs/user-guide/integrations/notification-endpoints/endpoints), where alerts send their notifications. Endpoint types: `slack`, `custom`, `pager-duty`, `big-panda`, `data-dog`, `victorops`, `ops-genie`, `service-now`, `microsoft-teams` and `microsoft-teams-workflow`.

| Tool | Description | Parameters | API Link |
| ---- | ----------- | ---------- | ---------- |
| `get_all_notification_endpoints` | List the account's notification endpoints: the ID, title, type and description of each. Alerts take these IDs in `recipients.notificationEndpointIds`. | None | [Link](https://api-docs.logz.io/docs/logz/get-all-endpoints) |
| `get_notification_endpoint_by_id` | Retrieve one endpoint and its settings. Secrets are returned as `********`: API keys, service keys, passwords, and a Slack or Microsoft Teams webhook URL past its host (for example, `https://hooks.slack.com/********`). A custom webhook is returned as it is stored. | `id` (int, required) | [Link](https://api-docs.logz.io/docs/logz/get-endpoint-by-id) |
| `create_notification_endpoint` | Create an endpoint. Pass the type and the settings it takes. Returns the new endpoint ID. | `type` (string, required), `title` (string, required, unique in the account), `description` (string, optional), and the settings of the type, below | [Link](https://api-docs.logz.io/docs/logz/create-slack) |
| `update_notification_endpoint` | Change an endpoint's title, description or settings. Pass only what changes: the endpoint keeps its type and every other setting, secrets included. A secret passed back as `********` is kept too. | `id` (int, required), `title` (string, optional), `description` (string, optional), and the settings of the endpoint's type, below | [Link](https://api-docs.logz.io/docs/logz/update-slack) |

Settings of each type:

| Type | Settings |
| ---- | -------- |
| `slack`, `microsoft-teams`, `microsoft-teams-workflow` | `url` (the incoming webhook URL) |
| `custom` | `url`, `method` (`GET`, `POST` or `PUT`), `headers` (optional, comma-separated `key=value` pairs), `bodyTemplate` (optional, JSON object) |
| `pager-duty` | `serviceKey` |
| `big-panda` | `apiToken`, `appKey` |
| `data-dog`, `ops-genie` | `apiKey` |
| `victorops` | `routingKey`, `messageType`, `serviceApiKey` |
| `service-now` | `username`, `password`, `url` (the instance URL) |

`create_notification_endpoint` needs every setting of the type except the optional ones. Both tools refuse a setting the type doesn't take. OrionIQ Agent endpoints are listed and can be read (their URL and the account IDs they cover), but they can't be created or changed through the MCP server.

:::note
Any API token can list and read notification endpoints, including read-only tokens, and so can any signed-in user. Creating and updating endpoints needs a token that can manage notification endpoints, or a signed-in user who can. The MCP server can't delete notification endpoints: delete them in Logz.io.
:::

### Cloud SIEM security rules

Tools for [Cloud SIEM](/docs/user-guide/cloud-siem/) [security rules](/docs/user-guide/cloud-siem/security-rules/manage-security-rules/), the security events they trigger, and [lookup lists](/docs/user-guide/cloud-siem/lookup-lists/lookups). They work only when the MCP server is connected to a Cloud SIEM account: with an API token of that account, or with a sign-in where you picked **Cloud SIEM** on the approval page. Connected to any other account, they return an error that says so.

| Tool | Description | Parameters | API Link |
| ---- | ----------- | ---------- | ---------- |
| `search_security_rules` | Search the account's security rules. Returns a summary of each rule: ID, title, description, severities, whether it is enabled, tags, MITRE tags, and `isProtected` (a rule preconfigured by Logz.io). | `search_term` (string, optional, part of the rule name), `severities` (array, optional), `tags` (array, optional), `enabled` (boolean, optional), `sort_by` (`NAME`, `SEVERITY`, `CREATED_AT` or `UPDATED_AT`, optional), `sort_direction` (`ASC` or `DESC`, optional; default: name, A to Z), `page_number` (int, optional), `page_size` (int, optional, 1–100, default 25) |  |
| `get_security_rule_by_id` | Retrieve the full definition of a rule: its queries, thresholds per severity, notifications, schedule, MITRE tags and runbook. | `id` (int, required) |  |
| `search_security_events` | Search security events: which rules triggered, newest first. Each event has the rule ID, name, severity, hits, group-by values, MITRE tags and an `alertEventId`. | `from` (int, optional, UNIX seconds), `to` (int, optional, UNIX seconds, needs `from`, default now), `rule_ids` (array, optional), `severities` (array, optional), `search_term` (string, optional, part of the rule name), `include_muted` (boolean, optional), `sort_by` (`DATE` or `SEVERITY`, optional), `sort_direction` (`ASC` or `DESC`, optional), `page_number` (int, optional), `page_size` (int, optional, 1–100, default 25) |  |
| `get_security_event_logs` | Retrieve the logs that triggered one security event. | `event_id` (string, required, the `alertEventId` from `search_security_events`), `page_number` (int, optional), `page_size` (int, optional, 1–100, default 25) |  |
| `search_lookup_lists` | Search the account's lookup lists, or, with `list_id`, the elements of one list. | `list_id` (string, optional), `search_term` (string, optional, part of a list name, or with `list_id` part of an element's value or comment), `values` (array, optional, with `list_id`: exact element values), `include_expired` (boolean, optional, with `list_id`), `page_number` (int, optional), `page_size` (int, optional, 1–100, default 25) |  |
| `create_security_rule` | Create a security rule. `get_security_rule_schema_example` returns a rule you can start from. | `rule` (object, required) | [Link](https://api-docs.logz.io/docs/logz/create-security-rule) |
| `update_security_rule` | Replace a rule. Fields left out return to their defaults, so start from the rule that `get_security_rule_by_id` returns and change only what you need. In a rule preconfigured by Logz.io, the title, queries, filters, group-by, aggregation, trigger operator, correlations and MITRE tags can't change; thresholds, notifications, tags and the schedule can. | `id` (int, required), `rule` (object, required) | [Link](https://api-docs.logz.io/docs/logz/update-security-rule) |
| `enable_security_rule` | Enable a rule. | `id` (int, required) |  |
| `disable_security_rule` | Disable a rule. It stops triggering and sending notifications until you enable it again. | `id` (int, required) |  |
| `get_security_rule_schema_example` | Retrieve an example rule for `create_security_rule`, with notes on the allowed values. | None |  |

Severities are `INFO`, `LOW`, `MEDIUM`, `HIGH` and `SEVERE`. The search tools return `total` and one page of results; ask for the next `page_number` until you have read `total`.

:::note
Your plan limits how many security rules can be enabled at once, and the rules preconfigured by Logz.io count toward the limit. At the limit, `enable_security_rule` is refused, `create_security_rule` saves the new rule disabled, and `update_security_rule` can't enable a disabled rule; the tools say so in their result. A rule you disable can't be enabled again until the account is back under the limit. The MCP server can't delete security rules or change lookup lists: do that in Logz.io.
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
       |── POST /mcp (no token) ─────────>|                           |
       |<─ 401 + resource_metadata URL ───|                           |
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

1. The agent calls `/mcp` without a token. The server answers `401` with a `WWW-Authenticate` header that points to the protected resource metadata at `/.well-known/oauth-protected-resource/mcp`.
2. The protected resource metadata names the MCP server URL (for example `https://api.logz.io/mcp`) and its authorization server. The agent reads the authorization server's metadata at `/.well-known/oauth-authorization-server`.
3. The agent registers as a client via `POST /register`.
4. The user is redirected to `/authorize`, where they sign in with Google, SSO, or their email and password, or enter a Logz.io API token.
5. After a sign-in, an approval page shows which client asked for access and where the result goes. A user with several accounts, or with Cloud SIEM, picks the account to work with. Only **Approve** grants access.
6. The server issues an authorization code and redirects back to the agent.
7. The agent exchanges the code for an access token and a refresh token via `POST /token`.
8. The agent attaches `Authorization: Bearer <token>` to every MCP request.
9. The server decrypts the token and uses the API token or the Logz.io session upstream.

The API token or the Logz.io session is **never sent to the agent** — it is encrypted inside the JWT and only the MCP server can read it.

### Sign in with Logz.io

A sign-in uses the same login as the Logz.io app: Google, SSO, or email and password (with Logz.io's MFA when your account requires it; Google and SSO bring their own second factor). Use the MCP server of your account's region; if your account lives in another region, the sign-in page names the server to use. The MCP server then works as your user, in the account you picked on the approval page:

* Every tool acts with your role in that account, as in the Logz.io app. A read-only user cannot create or change dashboards and alerts.
* Changes you make, such as a new alert, show your user name in the audit fields.
* `get_account_info` returns your user next to the account.

The approval page lists the accounts of the workspace you signed in to, Open 360 or SIEM. If you also have Cloud SIEM, the list ends with **Cloud SIEM (your security account)**: pick it to connect the MCP server to your SIEM account, the account the [Cloud SIEM tools](#cloud-siem-security-rules) work with. It opens the same SIEM account as switching to Cloud SIEM in the Logz.io app. If Logz.io can't open it, for example because your SIEM account has different sign-in settings such as MFA or SSO, the page says so and no access is granted. To work with another account, sign in again from your client.

### Token lifetime and refresh

The access token expires after 24 hours for an API token and after 1 hour for a sign-in. The client renews it with the refresh token (`grant_type=refresh_token`) without asking you again, for up to 30 days after the login. After 30 days, or when the Logz.io session ends, the refresh is refused and the client asks you to sign in again.

---

For additional help, contact [Logz.io's Support](mailto:help@logz.io).

---

**Any use of Logz.io's MCP is subject to our [Terms of Use](https://logz.io/about-us/terms-of-use/).**
