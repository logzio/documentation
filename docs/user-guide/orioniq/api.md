---
sidebar_position: 9
title: OrionIQ API
image: https://dytvr9ot2sszz.cloudfront.net/logz-docs/social-assets/docs-social.jpg
description: List agents, trigger OrionIQ agents, run a template or custom agent once, poll for results, send follow-ups, and submit feedback using the OrionIQ API.
keywords: [OrionIQ, API, agents, list agents, agent ID, trigger agent, agent run, ad hoc run, marketplace templates, feedback, api token, automation]
---

Agents configured with the **API** trigger run on demand when you call the OrionIQ API. Use it to start a run from a CI pipeline, an incident workflow, or any external system, then poll for the result. To run a Marketplace template or a custom agent once without saving an agent, see [Run an agent once](#run-an-agent-once).

To get an agent's ID and a ready-to-copy request for each endpoint, open the agent's actions menu in the [Agents Hub](/docs/user-guide/orioniq/agents-hub/) and select **API References**. To look agents up with the API instead, use [List agents](#list-agents).

## Authentication

Authenticate each request with an API token in the `x-api-token` header.

In the code blocks below:

* Replace `<<API-TOKEN>>` with an [API token](https://app.logz.io/#/dashboard/settings/manage-tokens/api) from the account that owns the agent
* Replace `<<API-URL>>` with your region's base API URL. For more information, see [Account region](/docs/user-guide/admin/hosting-regions/account-region).
* Replace `<<AGENT-ID>>` with the agent's ID

A request with a missing or invalid token returns `401`.

The endpoints also accept a signed-in Logz.io user's session instead of an API token. A run or follow-up started with a session is recorded under that user. A read-only user's session can list agents and read results, feedback, and lessons, but gets `403` on everything that changes something: running an agent (including [Run an agent once](#run-an-agent-once)), sending a follow-up, enabling or disabling an agent, sending feedback, and setting a lesson's status. If the user's role can't be checked, those requests return `503`; try again later. API tokens are not affected. Poll a run with the same credential that started it, or it's reported as `canceled`.

:::note
Requests may receive a `307 Temporary Redirect` to an equivalent path, as part of an ongoing backend migration. The redirect preserves the request method and body, so make sure your HTTP client follows redirects. `curl` needs `-L`; most other HTTP clients and libraries follow by default.
:::

:::note
If AI features are disabled for the account, [Run an agent](#run-an-agent), [Run an agent once](#run-an-agent-once), and [Send a follow-up](#send-a-follow-up) return `403`. A blocked (inactive) account, such as one whose trial expired, gets the same `403` with `errorCode: "ACCOUNT_INACTIVE"`, even if AI is turned on for it. Polling for a result, enabling or disabling an agent, and feedback stay available either way, so you can still retrieve a run you already started and turn an agent off. See [AI Settings](/docs/open360/settings/ai-settings/) for enabling AI on an account.
:::

:::note
If the account has reached its configured AI usage cap, [Run an agent](#run-an-agent), [Run an agent once](#run-an-agent-once), and [Send a follow-up](#send-a-follow-up) return `429` (`errorCode: "CAP_EXCEEDED"`). See [OrionIQ Settings → Capping](/docs/user-guide/orioniq/settings/#capping) for usage and budget limits.
:::

## List agents

```
POST /v1/orioniq-be/agents/search
```

Returns the agents in your account, so you can find an agent ID without opening the Agents Hub. Sub-account agents are not included. Listing starts no AI work, so it also works when AI features are disabled.

### Sample request

```shell
curl -X POST -L \
  https://<<API-URL>>/v1/orioniq-be/agents/search \
  -H 'Content-Type: application/json' \
  -H 'X-API-TOKEN: <<API-TOKEN>>' \
  -d '{
    "filter": {
      "searchTerm": "checkout",
      "active": true
    },
    "sort": [
      {
        "field": "lastRun",
        "descending": true
      }
    ],
    "pagination": {
      "pageNumber": 1,
      "pageSize": 20
    }
  }'
```

All fields are optional. A filter value the API cannot use is ignored.

| Field | Description |
|---|---|
| `filter.searchTerm` | Returns agents whose title contains this text. |
| `filter.type` | Filters by agent type. |
| `filter.trigger` | Filters by trigger. An unknown value returns no results. |
| `filter.active` | `true` for enabled agents, `false` for disabled ones. |
| `filter.createdBy` | Filters by creator. |
| `sort` | A list where only the first entry is used. Each entry takes a `field` and an optional `descending` flag (default `false`). |
| `sort[].field` | One of `name`, `type`, `active`, `createdAt`, `updatedAt`, or `lastRun`. |
| `pagination.pageNumber` | The page to return. |
| `pagination.pageSize` | Results per page. Defaults to 50 and is capped at 50. |

Results are ordered by creation time, newest first, unless you set `sort`. An unusable `sort` entry falls back to the default order. In ascending order, agents that never ran come first when sorting by `lastRun`.

### Response

```json
{
  "total": 1,
  "results": [
    {
      "id": "<agent-id>",
      "name": "<agent-name>",
      "displayName": "Checkout Latency Review",
      "description": "Reviews latency on the checkout service.",
      "type": "<agent-type>",
      "trigger": "<trigger>",
      "active": true,
      "isSystemAgent": false,
      "createdAt": "2026-10-01T08:00:00Z",
      "updatedAt": "2026-10-10T09:30:00Z",
      "lastRun": "2026-10-14T06:00:00Z"
    }
  ],
  "pagination": {
    "pageNumber": 1,
    "pageSize": 20
  }
}
```

`total` is the number of matching agents across all pages. A page past the end returns an empty `results` list. Use `displayName` as the agent's title. Each `id` works as `<<AGENT-ID>>` in the other endpoints.

A request authenticated with a share token returns `401`.

## Run an agent

```
POST /v2/ai-agent/<<AGENT-ID>>
```

Starts a new run and returns immediately with a session ID. The run itself is asynchronous, so poll for the result with [Get run status](#get-run-status).

### Sample request

```shell
curl -X POST -L \
  https://<<API-URL>>/v2/ai-agent/<<AGENT-ID>> \
  -H 'Content-Type: application/json' \
  -H 'X-API-TOKEN: <<API-TOKEN>>' \
  -d '{
    "context": {
      "message": "Summarize the errors in the checkout service",
      "additionalContext": "Deployment 4.12.0 rolled out at 09:00 UTC",
      "timerange": {
        "startTime": "2026-08-27T08:00:00Z",
        "endTime": "2026-08-27T10:00:00Z"
      }
    }
  }'
```

| Field | Description |
|---|---|
| `context.message` | The prompt for this run. |
| `context.additionalContext` | Optional free-text context to pass to the agent. |
| `context.timerange` | Optional `startTime` and `endTime` bounding the data the agent analyzes. |
| `context.security` | The accounts the run reads. Each entry takes a `requestedAccountId`, a `type` of `log` or `metric`, and an optional `filter` of `field` and `value`. Always send at least one entry. Without it, the run falls back to the accounts saved on the agent, and a Scheduled agent, or one with none saved, fails with `422`. An account you can't read is dropped, and a run with none left is rejected with `403`. |
| `integrations` | Optional list of integration connections the run may use. |

Fields you send override the matching fields in the agent's saved **Payload (JSON)**.

### Response

```json
{
  "status": "started",
  "sessionId": "<session-id>"
}
```

An agent that doesn't exist, or that your account can't access, returns `404`. A disabled agent also returns `404`, unless its trigger type is Alert. When OrionIQ is temporarily shut down for maintenance, the endpoint returns `503`.

## Get run status

```
GET /v2/ai-agent/<<AGENT-ID>>/<session-id>
```

Returns the current status of a run. Poll this endpoint until the status is terminal.

### Sample request

```shell
curl -X GET -L \
  https://<<API-URL>>/v2/ai-agent/<<AGENT-ID>>/<session-id> \
  -H 'Content-Type: application/json' \
  -H 'X-API-TOKEN: <<API-TOKEN>>'
```

### Response

```json
{
  "status": "done",
  "message": "<agent-response>",
  "totalSteps": 12
}
```

| Status | Meaning |
|---|---|
| `loading` | The run is still in progress. Keep polling. |
| `done` | The run finished. `message` holds the agent's output. |
| `error` | The run failed. `message` holds the reason. |
| `canceled` | The run was canceled. |
| `timeout` | The request timed out before the run produced new data. Poll again. |

`totalSteps` reports how many steps the agent has produced so far.

## Send a follow-up

```
POST /v2/ai-agent/<<AGENT-ID>>/<session-id>
```

Continues the same conversation. Allowed only after the previous turn reached a terminal status. The request body takes the same `context` object as [Run an agent](#run-an-agent), and the response returns the same session ID, which you poll with [Get run status](#get-run-status).

```json
{
  "status": "started",
  "sessionId": "<session-id>"
}
```

## List Marketplace templates

```
POST /v1/orioniq-be/marketplace-templates/search
```

Returns the [Marketplace](/docs/user-guide/orioniq/marketplace/) templates you can pass to [Run an agent once](#run-an-agent-once), with the account's price for one run. Templates that analyze an alert, and templates your account can't see, are not listed.

### Sample request

```shell
curl -X POST -L \
  https://<<API-URL>>/v1/orioniq-be/marketplace-templates/search \
  -H 'Content-Type: application/json' \
  -H 'X-API-TOKEN: <<API-TOKEN>>' \
  -d '{
    "pagination": {
      "pageNumber": 1,
      "pageSize": 50
    }
  }'
```

The body is optional. `pagination.pageSize` defaults to 50 and is capped at 50. There are no filters or sort yet: a `filter` or `sort` with a value returns `400`.

### Response

```json
{
  "total": 1,
  "results": [
    {
      "id": "<template-id>",
      "name": "<template-name>",
      "description": "<template-description>",
      "dataSources": ["logs"],
      "requiredFields": ["agent.runbook"],
      "pricePerRun": 2,
      "currency": "USD"
    }
  ],
  "pagination": {
    "pageNumber": 1,
    "pageSize": 50
  }
}
```

| Field | Description |
|---|---|
| `id` | The value to send as `agent.templateId`. |
| `dataSources` | What a run reads: `logs`, `metrics`, or both. `null` when it can't be read right now. |
| `requiredFields` | The [Run an agent once](#run-an-agent-once) fields a run of this template must send, such as `agent.runbook`. |
| `pricePerRun` | The account's price for one run. `null` when the account has no price for it or it couldn't be read. |

## Run an agent once

```
POST /v1/orioniq-be/agent-runs
```

Runs a Marketplace template, or a custom agent you describe in the request, once, without saving an agent. The endpoint answers `201` as soon as the run exists, with a `Location` header pointing to the run. Poll it with [Get an ad hoc run](#get-an-ad-hoc-run).

### Sample request

```shell
curl -X POST -L \
  https://<<API-URL>>/v1/orioniq-be/agent-runs \
  -H 'Content-Type: application/json' \
  -H 'X-API-TOKEN: <<API-TOKEN>>' \
  -d '{
    "agent": {
      "runbook": "Check the checkout service errors.",
      "dataSources": ["logs"]
    },
    "context": {
      "message": "Why did checkout fail in the last hour?",
      "security": [
        {
          "requestedAccountId": 12345,
          "type": "log"
        }
      ]
    }
  }'
```

To run a template instead, send `"agent": { "templateId": "<template-id>" }`, plus `runbook` if the template lists `agent.runbook` in `requiredFields`.

| Field | Description |
|---|---|
| `agent.templateId` | A template `id` from [List Marketplace templates](#list-marketplace-templates). With it, `agent` takes only `runbook`. Without it, the run is a custom agent. |
| `agent.runbook` | Optional. The steps the agent follows. |
| `agent.guidelines` | Optional, custom agent only. Extra instructions for the agent. |
| `agent.outputDetailLevel` | Optional, custom agent only. `summary` or `detailed`. |
| `agent.dataSources` | Optional, custom agent only. `logs`, `metrics`, or both. |
| `context.message` | The prompt for this run. |
| `context.security` | The Logz.io accounts the run reads, at least one. Each entry takes a `requestedAccountId`, an optional `type` of `log` (the default) or `metric`, and an optional `filter` of `field` and `value`. An account you can't read is dropped, and a run with none left is rejected with `403`. |
| `context.additionalContext` | Optional free-text context to pass to the agent. |
| `context.timerange` | Optional `startTime` and `endTime`, each an ISO 8601 date-time with a time zone offset. The start can't be after the end. |

`context.message`, `context.additionalContext`, `agent.runbook`, and `agent.guidelines` take up to 50,000 characters each, and `context.security` up to 50,000 characters as JSON. Any other field, or a value over a limit, returns `400` with `parameters.field` naming it. The run reads Logz.io data only, so it takes no `integrations`.

Each run is billed at the price per run of its type. A custom agent is billed as a Custom agent. The free runs a Marketplace agent gets when you activate it don't apply to these runs. There is no idempotency key: a retried request starts, and bills, another run. After a timeout, look for the run in the [Invocations tab](/docs/user-guide/orioniq/agents-hub/#invocations-tab) of the Agents Hub before sending it again. A `500` means nothing was started or billed, so it is safe to retry.

### Response

```json
{
  "id": "<run-id>",
  "status": "Running",
  "createdAt": "2026-12-15T10:00:00Z",
  "summary": null,
  "reportUrl": null
}
```

The response has the same shape as [Get an ad hoc run](#get-an-ad-hoc-run). A template that doesn't exist returns `404`, and a template that analyzes an alert returns `400`, since it runs only when its alert fires. When OrionIQ is temporarily shut down for maintenance, or the Marketplace is unavailable, the endpoint returns `503`.

## Get an ad hoc run

```
GET /v1/orioniq-be/agent-runs/<run-id>
```

Returns a run started with [Run an agent once](#run-an-agent-once). Poll it until `status` is no longer `Running`.

### Sample request

```shell
curl -X GET -L \
  https://<<API-URL>>/v1/orioniq-be/agent-runs/<run-id> \
  -H 'X-API-TOKEN: <<API-TOKEN>>'
```

### Response

```json
{
  "id": "<run-id>",
  "status": "Success",
  "createdAt": "2026-12-15T10:00:00Z",
  "summary": "<report-summary>",
  "reportUrl": "<link-to-the-run-report>"
}
```

| Field | Description |
|---|---|
| `status` | `Running` until the run ends, then `Success`, `Error`, `Stopped`, or `Incomplete`. A run that stops reporting progress reads `Incomplete`. |
| `summary` | The report's summary, up to 500 characters. Set once the run finished and its report is ready, so the first read after `Success` can still have none. |
| `reportUrl` | A link to the run's report in the Logz.io app. |

An API token from an owner account can read runs of its sub-accounts. A user session can read runs of the sub-accounts the user is granted. Runs of saved agents are not returned here: a run ID you can't read, or one that belongs to a saved agent, returns `404`. Reading a run starts no AI work.

## Enable or disable an agent

```
POST /v2/ai-agent/<<AGENT-ID>>/enable
POST /v2/ai-agent/<<AGENT-ID>>/disable
```

A disabled agent does not start new runs, whatever its trigger configuration.

### Response

```json
{
  "id": "<agent-id>",
  "active": true
}
```

## Submit feedback

```
POST /v2/ai-agent/<<AGENT-ID>>/feedback
```

Rates one or more runs. Feedback appears in the [Usage & Performance Dashboard](/docs/user-guide/orioniq/usage-performance/).

### Sample request

```shell
curl -X POST -L \
  https://<<API-URL>>/v2/ai-agent/<<AGENT-ID>>/feedback \
  -H 'Content-Type: application/json' \
  -H 'X-API-TOKEN: <<API-TOKEN>>' \
  -d '[
    {
      "sessionId": "<session-id>",
      "feedbackName": "run-quality",
      "score": 100,
      "comment": "Correctly identified the failing dependency."
    }
  ]'
```

| Field | Description |
|---|---|
| `sessionId` | The run to rate. |
| `feedbackName` | A name identifying the kind of feedback. |
| `score` | A number, or a boolean that is converted to `100` for `true` and `0` for `false`. |
| `comment` | Optional free-text note. Omitting it leaves an existing comment unchanged. |

A run holds one feedback record, so submitting again for the same session updates it.

### Response

```json
[
  {
    "id": "<feedback-id>",
    "createdAt": "<timestamp>",
    "agentId": "<agent-id>",
    "accountId": 12345,
    "sessionId": "<session-id>",
    "feedbackName": "run-quality",
    "score": 100,
    "comment": "Correctly identified the failing dependency."
  }
]
```

## Get feedback

```
GET /v2/ai-agent/<<AGENT-ID>>/feedback/<session-id>
```

Returns the feedback record for a run, in the same shape as a single entry in the Submit feedback response. Returns `404` when the run has no feedback.

:::note
Agents don't have to be reachable over the API to be rated. Runs started by a Scheduled, Deployment, or Alert trigger can be rated from the Agents Hub, and the same feedback endpoints apply to them.
:::

## List lessons

```
GET /v2/ai-agent/<<AGENT-ID>>/lessons
```

Returns what the agent has learned from feedback. Active lessons are applied to the agent's runs while its Learning setting is on.

### Sample request

```shell
curl -X GET -L \
  https://<<API-URL>>/v2/ai-agent/<<AGENT-ID>>/lessons \
  -H 'X-API-TOKEN: <<API-TOKEN>>'
```

### Response

```json
{
  "lessons": [
    {
      "lessonId": "<lesson-id>",
      "status": "active",
      "situation": "<when-it-applies>",
      "rule": "<what-the-agent-does>",
      "whyNote": "<why-it-was-learned>",
      "feedbackRef": "<agent-id>:<session-id>",
      "createdAt": "2026-10-14T06:00:00Z",
      "lastLoaded": "2026-10-15T06:00:00Z",
      "isUpdated": false
    }
  ]
}
```

`status` is `active` or `disabled`. Apart from `lessonId` and `isUpdated`, every field is optional and can be missing.

## Set lesson status

```
PUT /v2/ai-agent/<<AGENT-ID>>/lessons/<lesson-id>/status
```

Turns a lesson on or off. A disabled lesson is kept but no longer applied to the agent's runs.

### Sample request

```shell
curl -X PUT -L \
  https://<<API-URL>>/v2/ai-agent/<<AGENT-ID>>/lessons/<lesson-id>/status \
  -H 'Content-Type: application/json' \
  -H 'X-API-TOKEN: <<API-TOKEN>>' \
  -d '{
    "enabled": false
  }'
```

### Response

The updated lesson, in the same shape as an entry in the List lessons response, with `status` set to `disabled` or `active`.
