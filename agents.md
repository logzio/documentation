# agents.md

Operational memory for the OrionIQ API documentation sync bot. Maintained by the bot; read it before a run and update it after.

## Purpose

Scan the default branches of `logzio/Artemis`, `logzio/OIQ-AI-service`, `logzio/gaia-hermes-ws`, and `logzio/oiq-resources` for changes that affect OrionIQ's public-facing surface, audit this repo against them, and open a PR with the doc updates.

## Where the code lives

| Repo | Default branch | What's relevant |
|---|---|---|
| `gaia-hermes-ws` | `master` | **`app-ai/` is deprecated as of 2026-09-14 (ORIONIQ-1633, #17039)** — it's now a pure 307-redirect shim to `Artemis`'s `orioniq-be`, with its route table, Prisma schema, retention crons, and Kafka consumer all deleted. Its route authority moved to `Artemis` (see that row) — scan `app-ai` for CI/deploy plumbing only going forward. `app-ui/` still matters on its own: Alert and SIEM-rule AI Analysis live in `app-ui/src/pages/Alerts/AlertForm/.../AIAgentRCA/` — the SIEM rule form reuses the same stepper (`modelName="rule"`), so a change there hits both products. |
| `Artemis` | `main` | `apps/orioniq/` — the OrionIQ standalone UI. **The single best source of user-facing copy**: `constants.ts` files next to each page carry the exact labels, tooltips, and guidance text the product shows. `columns.tsx` files give the real table columns. As of 2026-12-05 (#1262) the standalone app redirects to Open 360, so the authoritative nav is `gaia-hermes-ws` `app-ui/src/components/ApplicationLayout/SideNav/orion-iq.data.ts`, not `ORIONIQ_NAV_ITEMS`. **`apps/orioniq-be/` is now the canonical OrionIQ backend** (ORIONIQ-1633, 2026-09-14) — its `ai.routes.ts` is the real customer-callable route table (`gaia-hermes-ws`'s `app-ai` just redirects here now); a 2026-09-14 legacy-chat route deletion and a cap-exceeded `429` fix both landed here. |
| `OIQ-AI-service` | `main` | `ai_service/`, `ai_backend/` — the AI/agent runtime. Mostly internal, but features surface through app-ai (for example, lessons in `ai_backend/knowledgebase/lessons/`). Pair its commits with the gaia commit that exposes them. |
| `oiq-resources` | `main` | **The catalog data, and the only correct source for it.** `integrations/*.json` — one file per integration (646 as of 2026-08), each with `name`, `categories`, `auth`, `popularityRank`; `integrations/skills/` holds their query skills. `marketplace/templates/*.json` — the live agent templates (5 shipping, plus a `future/` folder that is NOT live), each with `agentType` and `display.category`. Never hand-write a category list or an integration name — derive it from these files. |

## Canonical source for the public API

`Artemis` → `apps/orioniq/src/pages/Agents/Components/AgentEdit/api-endpoints.ts` is the in-app API reference shown to users on the agent's **API** section, rendered by `AgentApiDocs.tsx`. Mirror it — it is product-approved wording with request and response examples.

Caveat: it lags. As of 2026-08-27 it did not list the `lessons` endpoints that had already shipped in `public.routes.ts`. Always cross-check it against `public.routes.ts` and treat the routes file as the authority on what exists.

Base URL and auth: `X-API-TOKEN` header; `AgentApiDocs.tsx` hardcodes `https://api.logz.io`, but this repo's convention is `<<API-URL>>` with a link to Account region, which is more correct across regions.

**As of 2026-09-14 (ORIONIQ-1633), the route table moved.** `gaia-hermes-ws`'s `app-ai` no longer holds real routing logic — it's a blanket 307-redirect shim to `Artemis`'s `orioniq-be`. Cross-check new endpoint claims against `Artemis` `apps/orioniq-be`'s `ai.routes.ts` going forward, not `app-ai`'s old `public.routes.ts`.

## This repo's conventions

* **Two parallel doc trees.** `docs/open360/*` (current nav) and `docs/user-guide/*` (legacy nav) hold near-duplicate pages that differ only in app URLs and screenshots. When editing a page, check whether a twin exists — `find docs -name "<file>"` — and update both.
* **OrionIQ lives only under `docs/user-guide/orioniq/`.** There is no `docs/open360` OrionIQ section. Don't create one; that's a nav decision, not a doc fix.
* **Frontmatter** on every page: `sidebar_position`, `title`, `image` (the shared `docs-social.jpg`), `description`, `keywords` (array). Check for `sidebar_position` collisions inside a directory before adding a page.
* **`_category_.json`** sets a directory's label and position.
* **Admonitions:** `:::note`, `:::tip`, `:::info note`, closed with `:::`.
* **Internal links** are absolute doc paths with a trailing slash: `/docs/user-guide/orioniq/agents-hub/`.
* **Includes:** `{@include: <relative-path>}` works and is used ~276 times. But `docs/_include/api-cookbook/replace-vars.html` and `read-more-api-doc.html` are **dead legacy Jekyll** — they contain raw Liquid and no page uses them. Inline the "replace `<<API-TOKEN>>` / `<<API-URL>>`" bullets instead, as `docs/user-guide/integrations/api-cookbook/who-am-i.md` does.
* **API doc style:** endpoint heading, a fenced block with method and path, a `curl` sample with `X-API-TOKEN`, then a field table and a JSON response block.
* Tables are the house style for field, column, and option lists. Prose stays short.

## Product vocabulary

Match the product's own words, not an older doc's:

| Say | Not |
|---|---|
| Integrations | Utilities |
| Build an Agent (the button) | + Create New Agent |
| Agents / Invocations (the Agents Hub tabs) | — |
| Alert AI Analysis (the alert and rule step) | — |

## Agreed follow-up: the AI docs refactor

`docs/open360/observability/` and `docs/user-guide/observability/` are the SAME three pages twice — the "Observability IQ" category at both `/docs/category/observability-iq/` and `/docs/category/observability-iq-1/`, holding `assistantiq.md` (AI Agent), `ai-agent-analysis.md`, and `faq.md`. Their content also overlaps the OrionIQ pages.

**The direction is decided** (ralongit, PR #960): AI documentation should sit where it sits in the product.

* Open 360 and Cloud SIEM inner pages keep only what belongs to them: a reference to the **OrionIQ chat drawer** from the relevant nested doc (Explore, Dashboards, App 360, K8s 360, …), and the **Alert AI Analysis** agents.
* Everything else AI-related lives in the **OrionIQ** section only.
* The **FAQ** gets split per platform — one for Open 360, one for OrionIQ — rather than one page covering both.

This is a **migration, not a cleanup**, and it's a separate PR: 20 inbound links across 14+ pages point into those pages, `onBrokenLinks: 'throw'` means every one has to be repointed, and each removed public URL needs a `static/_redirects` entry. Don't attempt it as a side effect of a sync run.

## Recurring documentation patterns

* A change to an Agents Hub or Usage & Performance column lands in an Artemis `columns.tsx`; the doc's column table needs the same row. These drift often.
* New filters land in `AgentHubFilters.tsx` plus a `*-static-options.util.ts`. The wire values are strings, never booleans.
* Capping and budget copy lives in `apps/orioniq/src/pages/Settings/components/CappingSettings/constants.ts`. Quote it rather than paraphrasing — the wording is deliberate (for example, the trial/free budget is never described as "monthly", because it doesn't reset).
* Don't document Consul-configured dollar amounts or thresholds. They're per-environment and change without a code change.
* Code comments can be stale even when the code isn't. `orion-iq-memory-docs.routes.ts` still says user docs come from an in-memory mock, months after that was replaced. Verify against the commit that changed the behavior.
* **Renaming a page needs a redirect.** Add it to `static/_redirects` **above** the trailing `/:splat` catch-all — Netlify matches in order, so a rule after it never fires.
* A page's twin can have drifted. The two `configure-alerts-explore.md` copies had different sections before this run, not just different URLs — diff them rather than assuming they match.
* Auth methods, categories, and integration names are catalog data. As of 2026-08 the catalog has **no OAuth integrations at all** (580 `apiKey`, 56 `basicAuth`, 6 keyless) — so don't document an auth method just because the UI has a code path for it.
* **A count column can become a navigation surface.** The Integrations Management table's "Used by" cell went from a plain hover tooltip to a real button opening a modal with links onward (ORIONIQ-1585). The invocation drawer got the reverse links the same week (ORIONIQ-1613: Agent definition / Agent invocations from a run, View invocations from the agent form). When either the Integrations or Agents Hub surface changes, check whether it added or removed a cross-link to the other — these two features shipped independently but both close the same kind of "you can get there but not back" gap.
* **A per-connector secret's required/optional-ness is catalog depth, not something this repo documents** — same bucket as per-connector operation coverage (2026-09-02 PagerDuty) and credential-field renames (2026-09-05 Salesforce). `oiq-resources`#94 made the Slack `slack_user_token` optional, then a same-day follow-up commit reverted just that part (connection saves broke — `type_to_required_secrets` in `ai_backend`'s loader isn't wired to `optional_secrets` yet, so a provided-but-optional secret is rejected as unexpected). Neither direction touched this repo: it doesn't document per-integration required-secret lists, only the top-level `auth` bucket shape, which never changed.
* **`alert-digest` (and now `alert-tuning-report`) keep landing on `oiq-resources` `main` and getting reverted same-day.** 2026-08-13→09-08: `alert-digest` alone, added then reverted. 2026-09-17: both templates added together (PR #97) and both reverted ~5 minutes after merge, no stated reason either time. As of 2026-09-17 neither has stayed merged, so `marketplace.md`'s 5-template list is still accurate — don't treat a same-day merge of either as live without checking `marketplace/templates/` on `main` afterward. `Artemis` has already pre-wired billing config for both agent types ahead of either shipping for real (`orioniq-be`'s `AlertDigest`/`AlertTuningReport` pricing, PR #290, 2026-09-17) — that config is inert, not evidence the templates are live.

## Shipped in code but NOT in the product — do not document

An endpoint existing in `public.routes.ts` is not proof a feature is available to customers. Check for a UI before documenting it, and when in doubt ask the feature's owner.

* ~~**Agent lessons**~~ — **closed 2026-09-22.** `Artemis`#333 (ORIONIQ-1670) shipped the Learning section in the agent edit form and flipped `learn_from_feedback` to on-by-default. Documented in `create-agent.md` (new "Learning" section) and cross-linked from `agents-hub.md`'s feedback paragraph. Left here as the worked example of the rule: an endpoint existing in `public.routes.ts`/`ai.routes.ts` is not proof of a customer-visible feature — check for a UI before documenting, and revisit once one lands, as happened here after ~4 weeks (first flagged 2026-08-27).
* The in-app API reference (`Artemis` `apps/orioniq/.../AgentEdit/api-endpoints.ts`) is a good signal here: it lists what the product actually exposes.
* **Public ad hoc agent runs: deferred, do not document.** `Artemis`#1307 is live on `orioniq-be` (`POST /v1/orioniq-be/agent-runs`, `GET /v1/orioniq-be/agent-runs/:runId`, `POST /v1/orioniq-be/marketplace-templates/search`), but yotamloe and galangel agreed in Slack on 2026-12-16 to hold its public docs. The three `api.md` sections were taken out of PR #991 the same day. Don't add them back, and don't add the Invocations **Ad hoc** rows to `agents-hub.md` either, until the team says to publish. The removed `api.md` text is in commit `624ccdfb` if it's needed later.

## Known gaps not yet documented

* **OrionIQ chat** has no page in this repo. Chat renaming, the server-owned chat-mode registry (Fast / Advanced), conversation history, stopping an in-flight run, and legacy AI Assistant history all shipped in the 3 months to 2026-08-27. The blocker is scope, not evidence: the chat renders in two surfaces (the Open 360 drawer and the OrionIQ standalone app) and it isn't clear which nav path the docs should describe. Confirm with the team before writing it.
  ⚠️ **This got more urgent on 2026-09-09/10.** `gaia-hermes-ws`#17045 (ORIONIQ-1625, A7) deleted the legacy pre-OrionIQ "AI Copilot" bedrock chat from `app-ui` entirely — not superseded, gone. `docs/open360/observability/assistantiq.md` ("AI Agent") describes exactly that deleted UI: a History button, a pencil icon to start a new conversation, pre-built questions, chat history review. The entry points it documents (Explore / Kubernetes 360 / APM) still open a chat, but it's now unconditionally the OrionIQ chat drawer (`OrionIqButton` → `Open360OrionChat`, per `gaia-hermes-ws`#17041), whose actual UI/copy this repo has never described. This is no longer "a gap in what's covered" — it's a live page whose walkthrough no longer matches any UI a customer can reach. Still not fixed here: it's the exact page the AI docs refactor above is scoped to move/rewrite, and a narrow patch risks reintroducing the "invented content" class of error PR #960's reviewers already flagged (this bot doesn't have verified copy for the new drawer's History/new-conversation equivalents). Flagged in the PR description for a human to prioritize the refactor; do not patch piecemeal in a daily sync.
  ⚠️ **A second feature landed on the same undocumented surface, 2026-09-10.** `Artemis`#278 (ORIONIQ-1393/1480) shipped the composer's "next question" ghost-text suggestion — the UI/BFF half of the chain the 2026-09-10 run log entry said to recheck once it merged (`OIQ-AI-service`#476 backend → `gaia-hermes-ws`#17048 analytics registration → this). It's a real, user-visible chat-composer behavior (ghost text, a `Tab`-to-accept hint, four analytics events) and it still has nowhere to live: same blocker as the line above, not a new one. Not documented for the same reason — writing it up means either inventing a new OrionIQ-chat page ahead of the team's nav decision or patching `assistantiq.md`, which is the exact piecemeal mistake already flagged. Two shipped features now stacked on this one blocker; worth someone prioritizing the scope call soon.
  ⚠️ **Escalated again, 2026-09-22→23.** `Artemis`#336 (ORIONIQ-1393: a shared `Pulse` DS primitive, a `⇥` Tab-hint on the suggestion, and the suggestion becoming persisted conversation data so it survives a remount) and `Artemis`#351 (ORIONIQ-1480 follow-up: the suggestion now takes up to two lines instead of one) shipped on the standalone chat. Then `gaia-hermes-ws`#17095 (same ticket) offered the SAME suggestion in the **Open 360 drawer** for the first time — previously standalone-chat only — bumping `app-ui` to `@logzio/artemis-orion-chat@3.0.0`. That drawer is exactly the surface `assistantiq.md` already (mis)describes, so the page is no longer just stale on deleted UI — it's now also silent about a real, shipped affordance on the one surface it claims to cover. Three shipped iterations now stacked on this single blocker, spanning two surfaces; still not patched piecemeal here for the same reason as the two entries above, but the scope call gets more overdue each cycle this stacks.
* **Mobile push notifications** for finished agent runs (ORIONIQ-1463/1464) are undocumented.
* **OrionIQ for SIEM** (ORIONIQ-622) is undocumented.
* **Agent audit log** provenance columns (ORIONIQ-1531) are undocumented; unclear whether the audit log is customer-visible.
* **User journeys** (in-product tours, ORIONIQ-1432) are undocumented and probably don't need docs.

## Slack notification mechanics

The bot's instructions say to post the PR link immediately, then **edit that same message** in place once Netlify comments its Deploy Preview link on the PR (never post the preview link as a second message or thread reply). As of 2026-09-04, the Slack MCP tools available to this bot (`slack_send_message`, `slack_send_message_draft`, `slack_schedule_message`, reactions, canvas, search/read) include **no message-edit / `chat.update` equivalent**. There is no way to satisfy that instruction literally with current tooling.

Until an edit-capable tool is added, the practical fallback is a threaded reply on the original notification with the preview link once it lands (clearly worse than an edit, but better than leaving the team without the link at all) — note this deviation explicitly when it happens rather than silently substituting it. Confirmed still the case on 2026-09-10 — same tool list, no edit method.

**Refinement, 2026-09-22:** this bot doesn't post a notification just because a PR exists — only when the PR carries a real doc-content change or a genuinely new blocker. #968 sat open five days (2026-09-17 through 2026-09-21) with zero Slack activity for exactly this reason; the first post went out only once real content landed. When the preview link is already live by the time that first post is due (as it was here — Netlify had commented days earlier), post it inline immediately; the "edit vs. reply" problem above only bites when the link lands *after* the first post.

## Run log

### 2026-08-27 — initial run, 3 months of history (since 2026-05-27)

Scanned 110 commits in `OIQ-AI-service`, ~90 OrionIQ-related in `gaia-hermes-ws`, ~60 in `Artemis`.

Public API changes found in the window:

* `GET /v2/ai-agent/:agentId/feedback/:sessionId` — new (ORIONIQ-1011)
* `POST /v2/ai-agent/:agentId/feedback` — `comment` field added (ORIONIQ-1011)
* `GET /v2/ai-agent/:agentId/lessons` — new (ORIONIQ-1491 + ORIONIQ-1144)
* `PUT /v2/ai-agent/:agentId/lessons/:lessonId/status` — new (same)

The rest of the `/v2` surface predates the window and had never been documented here at all, so the new `api.md` covers it whole — an endpoint delta alone couldn't stand as a page.

Also documented: Memory (new page), Agents Hub columns/filters/capping/run outcomes/read-only role, Utilities auth methods and Logz.io API scopes, Usage & Performance tabs and cost columns.

Corrected: `docs/open360/settings/ai-settings.md` described monthly limit inputs that no longer exist — ORIONIQ-1561 (2026-08-26) replaced that page with a card linking to the OrionIQ Platform.

Notes for next time:

* Clones arrive shallow (50 commits). Deepen with `git fetch --shallow-since=<date> origin <branch>` before scanning.
* Filtering by commit message alone over-reports. Most `feat(ai-service)` commits are internal; the ones that matter touch `public.routes.ts`, a `columns.tsx`, or a `constants.ts` with user-facing copy.
* Resolve GitHub usernames for PR assignment from a commit's `author.login` — several authors commit with a `logz.io` email that isn't their username.

### 2026-08-27 — review round on PR #960

13 review comments. What they were actually about, so the next run doesn't repeat them:

* **Invented content.** The pre-existing Integrations category list was wrong in every row — the real 16 categories are in `oiq-resources`. Same class of error for auth methods. Lesson: never carry forward an existing doc's factual list without checking it against source; the bot inherited these and left them.
* **Wrong vocabulary.** "Utilities" is not a product word. Read `ORIONIQ_NAV_ITEMS` first.
* **Documenting the unreleased.** See the lessons section above.
* **Missing surfaces.** The Triggers menu, the Management tab, the Settings page, and most of the agent editor were all shipped and undocumented. A commit-history scan will not find these — they predate the window. Walk the product's nav and tabs against the doc tree once per run, not just the diff.
* **Two pages the scan missed entirely** because they live outside `docs/user-guide/orioniq/`: the alert AI Analysis section (whose Slack-endpoint requirement ORIONIQ-1298 had made obsolete) and the SIEM security rules page, which never documented Alert AI Analysis at all. Grep the whole `docs/` tree for AI surfaces, not just the OrionIQ directory.

Second round, same PR:

* **Deleting a stale field is not the same as documenting what replaced it.** The agent editor's "Payload (JSON)" is now the **Agent Definition** section — five friendly fields (Runbook, Guidelines, **Agent tools**, Output detail, Structured output, from `AgentEdit/agent-definition-fields.constants.ts`) with the raw JSON behind an **Advanced · Agent Definition** accordion. Dropping the old row without naming those read as a deletion. `SPEC_FRIENDLY_FIELDS` and `AGENT_KIND_OPTIONS` carry the labels and help text verbatim.
* **`spec.agents` (Agent tools) drives the Data Sources picker**, and the form refuses to save until every declared lane has a source. Two sections that look independent in the doc are coupled in the product.
* **Alert / rule AI Analysis creates a real agent**, editable in the Agents Hub like any other — so Integrations, Agent tools and its own daily cap are all configurable, none of which the alert form itself shows. The copy is in `AIAgentRCA/RcaNotes.tsx` ("Configure agent after saving", "Agent configuration is managed in the Agent Hub").
* **AI Agent Analysis output is stored in the agent's invocation history, NOT in "AI Agent chat history."** That phrasing was inherited from the existing page and is wrong; the analysis never lands in a chat.

### 2026-08-31 — daily scan (since 2026-08-30), no doc changes

Scanned commits merged to each repo's default branch in the last ~24h.

* `gaia-hermes-ws` (`master`) — zero commits in the window.
* `Artemis` (`main`) — one commit, PR #208 "the Integrations Management table is a `DataTable`" (ORIONIQ-1573). A pure `DataTable` migration of the existing table: the same nine data columns plus actions (checked against `Management/columns.tsx` — labels match `docs/user-guide/orioniq/integrations.md` exactly), and the PR states no auth or persistence change. It adds resizing, virtualization, a sticky header, a split empty state, and re-indents nested Logz.io sub-accounts — all polish on an existing capability, not a new, changed, or removed one. No doc change.
* `OIQ-AI-service` (`main`) — six commits. One is customer-surface-adjacent: PR #452, "role-specific dashboard blocks for `/ai-agent`" (ORIONIQ-1209/1559) — adds dashboard-investigation context handling to the internal `/ai-agent` endpoint. Per the "shipped in code but not in the product" rule above: `gaia-hermes-ws` had zero merges this window, so nothing in `app-ai`/`app-ui` exposes it yet. Treat it as not-yet-shippable and re-check on a future run rather than documenting it now. The other five (#456, #458, #459, #460, #461) are internal RCA-pipeline/reasoning work (OIHV slices) with no stated route, schema, or auth change.
* `oiq-resources` (`main`) — PR #89 added a guardrail to `integrations/skills/logzio_api.md`: agents must not set the Logz.io alert `rca` flag (it bills OrionIQ analysis) unless explicitly asked. Checked whether this repo documents that field — it doesn't. The Alerts REST API (`rca`, `rcaNotificationEndpointIds`, `useAlertNotificationEndpointsForRca`) lives at `api-docs.logz.io`; this repo only redirects to it (`static/_redirects`). The closest local content is the UI-facing "Activate AI Agent Analysis" step in both `configure-alerts-explore.md` copies and `manage-security-rules.md`, which describes the toggle in product terms, not the raw field, and needed no change. Cross-repo note: PR #89's own description flags that `ai_backend/knowledgebase/base_skills/integrations/logzio_api.txt` in `OIQ-AI-service` is a stale copy of the same skill missing this guardrail — that fix belongs in that repo, not here.

No PR opened this run — nothing OrionIQ-facing needed a documentation change.

### 2026-09-01 — daily scan (since 2026-08-31), no doc changes

Ran in a session assigned a different branch (`claude/dreamy-turing-l19cyr`) than this PR's head (`claude/dreamy-turing-zq08bt`), so its findings were recorded in the PR description instead of here. Folded in now:

* `Artemis` #216, #210, #207 — UI/UX only (tour backdrop fix, shared drag-resize primitive, design-sync chore). No API/schema surface touched.
* `Artemis` #211 — the in-app "Ask about this run" chat handoff now carries the run's input and agent id. Verified against `api-endpoints.ts` — internal system-reminder construction for the OrionIQ chat UI, not a documented endpoint or schema.
* `OIQ-AI-service` #462 — image tag bump plus internal RCA operational-memory/skill config. Nothing under `ai_service/api/v1/**`.
* `gaia-hermes-ws` — 4 commits; 3 outside OrionIQ scope. The 4th, #16999 ("OrionIQ chat drawer on the Classic app's Explore page"), is a UI rollout reusing the existing app-ai run contract — no new or changed public endpoint/schema.
* `oiq-resources` — no commits in the window.

**Habit to design around, going forward:** each scheduled run gets a fresh session with its own assigned branch, which won't generally match this PR's head ref. Check out and push to the existing PR's head ref explicitly (`git fetch origin <pr-head-branch>:<pr-head-branch>`) rather than assuming session-branch continuity — that's what let this cycle's commit land in the right place instead of stranding another cycle's worth of findings in a PR description.

### 2026-09-02 — daily scan (since 2026-09-01), doc changes made

Scanned commits merged to each repo's default branch in the last ~24h. Two OrionIQ-facing features shipped, fully across their repo chains, and one catalog-only change:

* **ORIONIQ-1179 — Agent write-consent for integrations.** Shipped across all four repos: `oiq-resources` #80 (catalog write clearance for 48 connectors, `enableWrite`/`allow_write`) → `OIQ-AI-service` #434 (storage, credential-resolution gating, consent endpoints) → `gaia-hermes-ws` #16930 (BFF proxy routes + analytics allow-list) → `Artemis` #130 (the UI: an account-wide **Agent permissions** switch in Settings, admin-only, plus a per-connection **Agent permissions** choice in the connect/Configure form). Read the actual UI copy from `AccountSettings.tsx`, `IntegrationAuthModalContent.tsx`, and `write-consent.ts` rather than inferring it from the backend PRs — the two levels AND together (both must be Read & Write for a connection to actually get write access). Documented in `integrations.md` (new "Agent permissions" section) and `settings.md` (new Account-settings row). Not a public `/v2` API change — the write-permission routes are BFF-only, called by the OrionIQ UI — so `api.md` was untouched.
* **ORIONIQ-1504 — Stop a running invocation.** `Artemis` #212 (UI: Stop invocation button, replacing Re-invoke in that slot while a run is Running, in both the table row and the invocation details panel) + `gaia-hermes-ws` #17011 (BFF proxy to app-ai → AI Service `/ai-agent/stop`). Also BFF-only, no `/v2` surface. Corrected a pre-existing inaccuracy in `agents-hub.md`: the **Stopped** outcome row already said "any steps it completed are kept" from an earlier cycle, written before any UI could actually trigger a stop — the real behavior (confirmed against `AgentOutputTab.tsx` and the PR's own `apps/orioniq/CLAUDE.md` notes) is that a stopped run usually has **no** output, since most stops land mid-reasoning. Added a "Stop a running invocation" section describing the async confirm-then-finalize behavior and the same-account restriction (`cross-account.util.ts`), and added "stop a running invocation" to what the Read-only role can't do (it shares the `canModify` gate with Re-invoke).
* `Artemis` #215 (ORIONIQ-1590, sidenav scroll-fade fix) — pure visual polish, no doc change. `Artemis` #178 and `gaia-hermes-ws` #16998 (ORIONIQ-1222) — extracting OrionIQ's backend into its own `orioniq-be` service behind the `oiq-artemis-be` flag. Internal architecture, staging-only for now (see `Artemis/CLAUDE.md`), no customer-visible surface — no doc change.
* `oiq-resources` — PagerDuty catalog update: read surface expanded from 8 to 65 operations, plus a new required region select (US/EU) that existing connections must re-save once. Catalog-depth change only (which ops a connector's skill can call) — this repo has never documented per-connector operation coverage or config fields (not even region selects on the AWS integrations, which have had them for a while), so no doc change, consistent with that existing precedent. The remaining `oiq-resources` commits (auth-scope documentation corrections for Datadog, Intercom, FireHydrant, incident.io, Rootly, StatusCake, Statuspage; the write-skill-type test pin) back the ORIONIQ-1179 catalog work above rather than being a separate change.
* `gaia-hermes-ws` #16982 (APPZ-3175, SIEM risk score) — not OrionIQ, out of scope.

**Habit confirmed working:** checked out and pushed to this PR's actual head ref (`claude/dreamy-turing-zq08bt`) via `git fetch origin <branch>:<branch>` before committing, per last cycle's note. Also worth stating precisely: a UI feature can be fully shipped (proxied end-to-end, BFF included) without ever touching `public.routes.ts` — grep that file, but don't treat a miss there as "not real yet" if the BFF route and UI are both merged. The 2026-08-31 cycle's dashboard-investigation call was the opposite case (UI/BFF absent, correctly deferred); this cycle's two features are the case where BFF-only is the final state, not a waypoint.

### 2026-09-04 — daily scan (since 2026-09-03), doc changes made

Scanned commits merged to each repo's default branch in the last ~24h.

* `Artemis` (`main`) — 13 commits. Two are OrionIQ-facing and both are Artemis-only (no gaia/BFF change at all — extends the 2026-09-02 note that a feature can ship without touching `public.routes.ts`: these ship without touching gaia in any way):
  * **ORIONIQ-1585** (#253) — Integrations page UI fixes. The Management tab's **Used by** count is now a clickable button opening a modal that lists the agents using a connection, each with links to its invocations and its definition. The connect/configure dialogs show an integration's full description (previously ellipsized, hover-only). A Logz.io account with sub-accounts now counts, and rolls up its **Needs attention** status, as a single connection instead of one row per sub-account. (The configure dialog's scope table also got a sticky-header `DataTable` migration and a design-system tooltip z-index fix — both layout/internal, no doc wording change.) Updated `integrations.md`.
  * **ORIONIQ-1613** (#242) — invocation feedback moves from inside the Output tab's scrolling body to a footer rail visible on every tab (a rating is about the run, not one tab). A thumb now registers immediately (optimistic UI) and opens a note composer; dismiss is **Skip**, not Cancel, since the rating already posted. Fixed a dead end where a rated-but-uncommented run showed no way to add a note at all. Rating a still-running invocation is now blocked. New navigation: **Agent definition** and **Agent invocations** links from a run (both new — the reverse links from the agent list already existed, these two didn't), and **View invocations** from the agent's own configuration form. Updated `agents-hub.md`.
  * Not documented: #17027/#17024-style analytics-event registration commits, `#245` (retiring the already-dead `oiq-hermes` feature flag — nothing read it), `#252`/`#247` (`orioniq-be` vendor syncs, internal), `#251`/`#140`/`#213` (design-system component polish, not OrionIQ-specific product behavior), and two `chore: version packages` commits.
* `gaia-hermes-ws` (`master`) — 5 commits. `ORIONIQ-1626` (#17031) changes only internal billing/consumption attribution (which `triggerSource` an alert-driven RCA 2.0 invocation reports for usage accounting) — no customer-visible surface. `ORIONIQ-1618`/`ORIONIQ-1609` (#17027/#17024) register PostHog analytics events only, no UI/API change. The other two (`APPZ-3300`, `APPZ-3261`) are AI Observability / Explore Traces — out of OrionIQ scope per the filter rule.
* `OIQ-AI-service` (`main`) — zero commits in the window.
* `oiq-resources` (`main`) — zero commits in the window.

Both merged PRs were authored by Gavriel-M — assigned as the PR's author. PR: [#967](https://github.com/logzio/documentation/pull/967). Slack notification posted in `#orion-iq-team` before the Netlify preview link existed — see "Slack notification mechanics" above for why it won't get edited when the link lands.

### 2026-09-05 — daily scan (since 2026-09-04), no additional doc changes

Checked #967 first for unresolved reviewer feedback per the "address comments first" rule — none; its only comment is the Netlify bot's deploy-preview notice, and the Slack thread already carries the preview link (see the 2026-09-04 entry).

Scanned commits merged to each repo's default branch since the last run:

* `Artemis` (`main`), `gaia-hermes-ws` (`master`), `OIQ-AI-service` (`main`) — zero commits in the window.
* `oiq-resources` (`main`) — one PR, #93 (ralongit): both Salesforce integrations (`salesforce.json`, `salesforce-service-cloud.json`) switch from a pasted, 2h-expiring access token to a Connected App's OAuth2 client-credentials flow (`salesforce_access_token` → `salesforce_client_id` + `salesforce_client_secret`; `healthCheck` becomes a token-exchange probe). Explicitly **BREAKING for already-connected tenants** — they must re-enter credentials as a key/secret pair.
  Checked whether that needed a doc update: the projected field this repo actually documents is the top-level `auth` bucket, and it's unchanged — both integrations stay `"auth": { "apiKey": { ... } }` before and after, only the secrets/configs *inside* that bucket were renamed. `integrations.md`'s Connect table (API Key / Basic Auth / None) and the "no OAuth integrations in the catalog" note above are both still accurate. This is the same class of change as the 2026-09-02 PagerDuty entry — a per-connector credential-field change, not a change to the auth-method bucket — so, consistent with that precedent, **no doc change**.

No PR opened this run; folded into the still-open #967, which needed no updates as a result.

### 2026-09-06 — daily scan (since 2026-09-05), no additional doc changes

Checked #967 first for unresolved reviewer feedback per the "address comments first" rule — still none; CI (`PR validation`, Netlify deploy preview) is green on the current head, `mergeable_state` is `blocked` (pending required review/approval, not a check failure or a merge conflict — nothing for this bot to fix).

Scanned commits merged to each repo's default branch since the last run:

* `Artemis` (`main`) — zero commits since 2026-09-03 (last merge: #253).
* `OIQ-AI-service` (`main`) — zero commits since 2026-09-01 (last merge: #465).
* `gaia-hermes-ws` (`master`) — zero commits since 2026-09-03 (last merge: #17031).
* `oiq-resources` (`main`) — zero commits since 2026-09-04 (last merge: #93, already reviewed and found not doc-worthy on 2026-09-05).

All four repos: nothing merged in the last ~24h window. No PR opened this run; folded into the still-open #967, which needed no updates as a result. No new Slack notification sent — the 2026-09-04 post and its preview-link reply already cover #967, and nothing changed that the team needs to hear about again.

### 2026-09-07 — daily scan (since 2026-09-06), no additional doc changes

Checked #967 first for unresolved reviewer feedback per the "address comments first" rule — still none (only the Netlify bot comment, zero reviews); all 13 check runs on the current head are green/neutral, `mergeable_state` is still `blocked` on pending review, not on anything this bot can act on.

Scanned commits merged to each repo's default branch since the last run:

* `Artemis` (`main`) — one commit, #255: `orioniq-be` vendor-syncs `app-ai` up to gaia `6d0a66b88d`, i.e. **`ORIONIQ-1626`** landing in the vendored backend copy. This is the same change already assessed as internal-only when it first appeared in `gaia-hermes-ws` on 2026-09-04 (billing/consumption `triggerSource` attribution, no customer-visible surface) — the sync doesn't change that verdict, it's the same code arriving in the second place it's vendored.
* `OIQ-AI-service` (`main`) — one commit, #467, **`ORIONIQ-1623`**: classifies a step-budget (`GraphRecursionError`) ending as its own `run_incomplete.reason` (`recursion_limit`, was misreported as `internal_error`), adds a guard that forces a real final answer one round before the limit instead of discarding the run, and marks a forced answer with a new `step_budget_reached` flag on the `ai` event. Bumps the `/ai-agent` + `/oiq-bot` SSE contract 3.6.0 → 3.7.0 (`contracts/CHANGELOG.md`, both `output.schema.json`s). Checked whether this reaches a customer surface: `gaia-hermes-ws` had zero commits in the window (the contract's own consumer, App-AI, hasn't regenerated against it yet), and Artemis's chat UI reason-to-banner maps (`apps/orioniq/.../run-handoff/run-output.util.ts`'s `REASON` banners, `RunHistoryTable/tabs/ChatContentTab.constants.ts`'s truncation-flag list) still only know `timeout` / `context_overflow` / `internal_error` and `token_cost_limit_reached` — no `recursion_limit` or `step_budget_reached` anywhere in either. Same shape as the 2026-08-31 dashboard-investigation call: shipped in `OIQ-AI-service`, not yet wired to anything a customer sees. Per the "shipped in code but not in the product" rule, **not documented** — recheck once gaia/Artemis pick it up (at that point, `agents-hub.md`'s Incomplete row, which currently says "it timed out, ran out of context, or hit an internal error," will need a fourth clause for the step-budget case).
* `gaia-hermes-ws` (`master`) — zero commits since 2026-09-03 (last merge: #17031, `ORIONIQ-1626` — see the Artemis line above).
* `oiq-resources` (`main`) — one merge missed by the 2026-09-06 scan window: PR #92 (ralongit), **Azure Operator Nexus** integration — new `integrations/azure-operator-nexus.json` (Entra ID app-registration client-credentials auth, `apiKey` bucket with `client_id`/`client_secret` secrets and `tenant_id`/`subscription_id` configs, categories `Cloud & Infrastructure` + `Observability`, `popularityRank: 643` of ~647) plus its `integrations/skills/` query skill and `index.json`/`rank-order.txt` entries. Checked whether a new integration needs a doc update: `integrations.md`'s category table is a curated set of *examples* per category (not an exhaustive list, no integration count anywhere in this repo), both of this integration's categories are already represented by other examples, its auth shape is the same `apiKey` bucket as everything else in the catalog (no new auth-method bucket, so the "no OAuth integrations in the catalog" note stays accurate — same reasoning as the 2026-09-05 Salesforce entry), and at `643` it's one of the least popular entries in the entire catalog, i.e. not a candidate to displace a current example in a list the doc itself says is "ordered by popularity." **No doc change**, consistent with the catalog-depth-change precedent.

No PR opened this run; folded into the still-open #967, which needed no updates as a result. No new Slack notification sent — nothing here is new information for the team beyond what #967's thread already carries.

### 2026-09-09 — daily scan (since 2026-09-07), no additional doc changes

Checked #967 first for unresolved reviewer feedback per the "address comments first" rule — still none (only the Netlify bot comment, zero reviews); all 13 check runs on the current head are green/neutral, `mergeable_state` is still `blocked` on pending review, not on anything this bot can act on.

No 2026-09-08 entry exists in this log — that cycle appears not to have run or logged. This scan used `since=2026-09-08T00:00:00Z` on every repo to cover the gap along with the normal ~24h window, so nothing was lost.

Scanned commits merged to each repo's default branch in that window:

* `Artemis` (`main`) — 6 commits, none needing a doc change:
  * #268 (`chore(orioniq-be): sync app-ai to gaia 6f627d7023`) vendors **ORIONIQ-1543** (owner-tree AI spend caps, see the `gaia-hermes-ws` line below) into `orioniq-be`. Same verdict as the source change — enforcement-only, no documented behavior contradicted.
  * #270, #271 — internal tooling only (`check:hermes-tars` fetch-before-diff fix; letting GitHub's Revert button name its own branch/PR).
  * #273 — reverts #263 (a `Button` icon-centering layout change) design-system-wide; only the marketplace preview modal keeps a local fix. Component-level styling, not OrionIQ product copy.
  * #269, #266, #265, #261 (`chore: version packages`) — no code.
* `gaia-hermes-ws` (`master`) — 7 commits, 4 out of OrionIQ scope (`APPZ-3220`, `APPZ-3318`, `APPZ-1431`, `APPZ-3205` — Fabric/OSD, report navigation, multi-select filters, Explore auto-refresh). Three in scope:
  * **ORIONIQ-1543** (#16990) — AI spend caps now sum token spend across the whole owner tree instead of reading the owner account alone (a family's sub-account chat spend previously never counted against the owner's budget); the separate `chatMonthlyBudget` column is retired in favor of one combined ceiling (`invocationsMonthlyBudget`) covering chat + invocations. Checked `settings.md`'s Monthly Budget description ("Your configurable AI budget for the calendar month") against this — it describes the budget itself, not its calculation scope, and stays accurate; the change corrects enforcement, it doesn't add a field or a UI element. Consistent with "don't document Consul-configured dollar amounts or thresholds" and the general rule that a calculation-correctness fix isn't new documented behavior. **No doc change.**
  * **ORIONIQ-1625** (#17037, D1a+D1b) — deletes the legacy pre-OrionIQ "AI Copilot" bedrock chat CTAs on SIEM Event Management (`Analyze event` button) and Alerts (`Investigate with AI` row action), plus their `<AiChatDrawer/>` mounts. Both were live defects, not features working as intended (the header trigger was permanently disabled on both pages per `useShouldShowChat`'s allowlist, and on an OrionIQ account the CTA opened the OrionIQ drawer while silently sending the prompt to legacy bedrock). Grepped this repo for "Investigate with AI" and "Analyze event" — zero hits; this legacy surface was never documented here, so there's nothing to prune. **No doc change.**
  * **ORIONIQ-1625** (#17034, D2) — bug fix to the "Recommended for you" suggestion-card generator (it fed on a stale cross-page singleton after in-app navigation; now reads the calling page's own context contributor). Fixes existing behavior to work as already advertised rather than changing what the card does from a user's perspective, and the underlying OrionIQ-chat surface remains an undocumented known gap per the section above. **No doc change.**
* `OIQ-AI-service` (`main`) — one commit, **ORIONIQ-1480** (#476): the OrionIQ chat gets a new `follow_up_suggestion` SSE event proposing the user's likely next question as composer ghost text after each answer. Backend/contract-only (SSE contract 3.7.0 → 3.8.0) — searched `gaia-hermes-ws` for `follow_up_suggestion` and found zero references, so no chat UI reads the event yet. Same shape as the 2026-08-31 dashboard-investigation call and the 2026-09-07 step-budget call: shipped, not yet wired to anything a customer sees. **Not documented — recheck once a gaia/Artemis PR consumes the event.**
* `oiq-resources` (`main`) — 8 commits, net no catalog change: an **Alert Digest** marketplace agent template was added (PR #81) and reverted (both same day, same file `marketplace/templates/alert-digest.json`) — the catalog's live template count is unchanged from what `marketplace.md` already reflects. The remaining commits are prep/rework for that same revert cycle (`Update alert-digest.json`, `chore(marketplace): align alert-digest guidelines with staging`, `Update index.json`) and two single-line edits to `integrations/skills/logzio_api.md` (a description tweak, a heading rename from "Log Analytics API Guide" to "Observability API Guide") — an internal agent-skill file this repo doesn't mirror into customer docs. **No doc change.**

No PR opened this run; folded into the still-open #967, which needed no updates as a result. No new Slack notification sent — nothing here is new information the team needs beyond what #967's thread already carries.

### 2026-09-10 — daily scan (since 2026-09-09), doc changes made

Checked #967 first for unresolved reviewer feedback per the "address comments first" rule — still none (only the Netlify bot comment, zero reviews); all check runs green/neutral, `mergeable_state` still `blocked` on pending review.

The previous entry's own scan window overlapped this one (its session ran early on 2026-09-09 and covered commits merged up to roughly that morning), so this run treated anything already named in the 2026-09-09 entry as covered and focused on what merged after it — mainly the rest of 2026-09-09 through the morning of 2026-09-10.

* **`gaia-hermes-ws` (`master`) — the ORIONIQ-1625 sequence completes its one-gate collapse (#17041, #17043, #17045, #17047), all merged 2026-09-09 09:19–14:18, all Gavriel-M:**
  * **#17041 (A5a)** — `aiPromptsEnabled` / `aiInvocationsEnabled` collapse into one OR'd `useAiEnabled()` / `isAiEnabled()` gate (shared `resolveAiEnabled` in `@logz-pkg/utils`) across `app-ui` and `app-frontend`. Additive: an invocations-only account now also gets chat, where before it didn't. 15 now-dead feature flags removed from `FeatureFlags`.
  * **#17043 (A5b)** — the admin panel's two AI checkboxes become one **"Enable AI usage"** checkbox (`AiSettingsForm`), backed by the same `resolveAiEnabled`; saving normalizes both DB columns to the same value. Wire/DB shape unchanged (`updateAiSettings` still sends both booleans) — reversible, no migration.
  * **#17045 (A7+A6)** — deletes the legacy pre-OrionIQ "AI Copilot" bedrock chat from `app-ui` outright (132 files, −8,064 lines): the component tree, its services/hooks, and the per-page context publishers. The drawer is now unconditionally `Open360OrionChat`. See the escalated "Known gaps" entry above — this is what makes `assistantiq.md` describe dead UI, not just superseded UI.
  * **#17047 (A8a)** — the backend half: `app-ai`'s `requireAiPromptsEnabled`/`requireAiInvocationsEnabled`/`aiSettingsGate.enforce` collapse into one `requireAiEnabled` (verified in `ai-settings-middlewares.ts`: returns `403` with `errorCode: AI_DISABLED` when the account's AI setting is off). **Newly applied to the public `/v2` API** on the invoking endpoints only — `POST /v2/investigation`, `POST /v2/ai-agent/:agentId`, `POST /v2/ai-agent/:agentId/:sessionId` (confirmed in `public.routes.ts`'s `authWithAiGate` array). Polling, enable/disable, and feedback are deliberately left ungated so a caller can still retrieve a run it already paid for and turn an agent off.
  * Doc changes made:
    * `docs/open360/settings/ai-settings.md` — the "If AI is disabled" section said "Your account has separate entitlements for AI chat and for agent invocations," which #17041/#17043/#17047 make flatly false. Replaced with the one-setting description. (This line predates ORIONIQ-1625 — it was accurate when written; today's PRs are what broke it.)
    * `docs/user-guide/orioniq/api.md` — added a note that **Run an agent** and **Send a follow-up** return `403` when AI is disabled for the account, since that's new behavior on a documented public endpoint (previously nothing in `public.routes.ts` gated these on the AI setting at all).
    * `/v2/investigation` itself stays undocumented — it predates this diff, isn't in `api.md` today, and adding a whole new endpoint's documentation is out of scope for a gate-behavior fix; noted here in case a future run is asked to fill that gap.
  * `gaia-hermes-ws` also carried **#17055** (`ORIONIQ-1648`, gate `app-ai`'s deploy on its own contract instead of a manual click) — pure CI/deploy, no customer surface, **no doc change** — and 4 out-of-scope commits (`APPZ-3307` filters-bucket dashboards, `APPZ-3276` SIEM Data Hub visibility, `APPZ-3323` admin dashboard-convertor removal — none are OrionIQ).
* **`OIQ-AI-service` (`main`)** — zero commits in the window.
* **`oiq-resources` (`main`)** — one commit, `ralongit`, reverting *only* the `slack_user_token` optionality from #94 (2026-09-07): connection saves were rejecting a request that supplied both tokens, because `ai_backend`'s loader indexes `required_secrets` alone for its accept/reject check, so an `optional_secrets` entry that's actually present is treated as an unexpected extra. Every other correction from #94 (27 vs. 13 read operations, rate-limit tiers, scopes, workflow recipes) stays. Per the "per-connector secret requirement is catalog depth" precedent (now written into "Recurring documentation patterns" above), **no doc change** — this repo doesn't document per-integration secret lists, and #94 itself never touched anything this repo does document.
* **`ORIONIQ-1480` follow-up (`gaia-hermes-ws` #17048)** — registers four "next step suggestion" analytics event names (composer ghost-text suggestion) ahead of the feature that fires them; the PR says so explicitly ("registration-only... ahead of the feature that fires them"). Same "shipped in code but not in the product" shape as the 2026-09-07/09 entries — the feature itself (Artemis#278, ORIONIQ-1393) hadn't merged as of this scan. **Not documented — recheck once the composer feature ships.**
* **`Artemis` (`main`)** — the rest of 2026-09-09's commits not already covered by the previous entry, none doc-worthy:
  * #267 — marketplace preview modal footer rework (button layout, byline/price placement). Checked `marketplace.md` — it only says "click Install," no footer/button-layout description to correct. No doc change.
  * #276 (`ORIONIQ-1637`) — sidenav footer account-selector polish. This repo doesn't document the sidenav account selector at all (no hits for "sidenav" or "account selector"). No doc change.
  * #275 — porting existing e2e coverage to the smoke suite; #283 — smoke-test robustness fix; #280 — local dev-script env var fix. All test/tooling, no product surface.
  * #274, #281 — `chore: version packages`, no code.

One doc-review PR updated (not opened new): [#967](https://github.com/logzio/documentation/pull/967) — description rewritten to cover the full current scope (ORIONIQ-1585, ORIONIQ-1613, ORIONIQ-1625). Assignee unchanged (Gavriel-M — author of all four ORIONIQ-1625 PRs this cycle documents). Slack thread from 2026-09-04 updated with a reply noting the new push (see "Slack notification mechanics" above for why it's a reply, not an edit).

### 2026-09-11 — daily scan (since 2026-09-10), no additional doc changes

Checked #967 first for unresolved reviewer feedback per the "address comments first" rule — still none (only the Netlify bot's deploy-preview comment, zero reviews); both check runs (`PR validation`, Netlify deploy preview) are green on the current head, `mergeable_state` still `blocked` on pending review, not on anything this bot can act on.

Scanned commits merged to each repo's default branch since the last run:

* `Artemis` (`main`) — 4 commits:
  * **ORIONIQ-1393/1480** (#278) — the recheck this log has been carrying since 2026-09-09: the composer's "next question" ghost-text suggestion is now fully shipped end to end (`OIQ-AI-service`#476 backend → `gaia-hermes-ws`#17048 analytics registration → this PR's UI/BFF half). `GET /orioniq-be/agent-runs/session/:sessionId` gains a top-level `nextStepSuggestion`; the chat composer shows it as ghost text with a `Tab`-to-accept hint, never auto-sends, and withdraws on the first keystroke or once the draft is dirty. Checked whether this needs documenting: it's a real, user-visible chat behavior, but OrionIQ chat still has no page in this repo — same standing blocker as `assistantiq.md` above, not a new one. Writing it up now means either inventing a chat page ahead of the team's own nav decision, or patching `assistantiq.md`, which is the exact "piecemeal patch" mistake already flagged twice in "Known gaps." **Not documented** — escalated in the "Known gaps" section above instead, since this is now the second shipped chat feature stacked on the same blocker.
  * #287 (`ORIONIQ-1647`) — smoke-test fix only (`ChatPage.sendMessage` now waits through the onboarding-survey poll instead of a bare assertion, closing a flaky race in the e2e suite). No product behavior change. No doc change.
  * #286 — CI script change (staging auto-deploy announcements move to `#staging-deployments`). Not doc-facing. No doc change.
  * #282 — `chore: version packages`, no code.
* `gaia-hermes-ws` (`master`) — 8 commits, 7 out of OrionIQ scope (`APPZ-3339` impersonation cache invalidation, `APPZ-3341`/`APPZ-3299`/`APPZ-3335` AI Observability trace-waterfall work, `APPZ-3314` unidash percentiles fix, `APPZ-3326` legacy redirect fix, `APPZ-3338` pie chart border setting — AI Observability is the Jaeger/OpenSearch trace viewer for AI spans, out of OrionIQ scope per the standing filter rule, consistent with the 2026-09-04 and prior verdicts). The 8th, **`ORIONIQ-1648`** (#17055), was already scanned and logged as no-doc-change in the 2026-09-10 entry (merged 05:19 that morning, inside that run's window) — not new information.
* `OIQ-AI-service` (`main`) — zero commits since 2026-09-08 (last merge: #476, already logged).
* `oiq-resources` (`main`) — zero commits since 2026-09-09 (last merge: the `slack_user_token` revert, already logged in the 2026-09-10 entry).

No PR opened this run; folded into the still-open #967, which needed no content updates as a result — only this log entry and the "Known gaps" escalation above. Assignees unchanged. No new Slack notification sent — nothing here is new information for the team beyond what #967's thread already carries, and the composer feature shipping doesn't change what's in the PR itself.

### 2026-09-13 — daily scan (since 2026-09-11), no additional doc changes

Checked #967 first for unresolved reviewer feedback per the "address comments first" rule — still none (only the Netlify bot's deploy-preview comment, zero reviews); both check runs (`PR validation`, Netlify deploy preview) are green on the current head, `mergeable_state` still `blocked` on pending review, not on anything this bot can act on.

No 2026-09-12 entry exists in this log — that cycle appears not to have run or logged. This scan used `since=2026-09-11T00:00:00Z` on every repo to cover the gap along with the normal window, so nothing was lost.

Scanned commits merged to each repo's default branch in that window:

* `Artemis` (`main`) — zero commits since 2026-09-10 (last merge: #278, already logged).
* `gaia-hermes-ws` (`master`) — 2 commits, both out of OrionIQ scope: `APPZ-3322` (#17050, account-switcher crash fix on the dashboard import-preview route — a general Open 360/SIEM navigation bug, not OrionIQ) and `APPZ-3332` (#17064, AI Observability trace-waterfall — drops the default Service column from the AI run detail drawer). AI Observability is the Jaeger/OpenSearch trace viewer for AI spans, out of OrionIQ scope per the standing filter rule, consistent with the 2026-09-04/07/11 verdicts on the same product.
* `OIQ-AI-service` (`main`) — zero commits since 2026-09-08 (last merge: #476, already logged).
* `oiq-resources` (`main`) — zero commits since 2026-09-09 (last merge: the `slack_user_token` revert, already logged in the 2026-09-10 entry).

No PR opened this run; folded into the still-open #967, which needed no content updates as a result — only this log entry. Assignees unchanged. No new Slack notification sent — nothing here is new information for the team beyond what #967's thread already carries.

### 2026-09-14 — daily scan (since 2026-09-13), no additional doc changes

Checked #967 first for unresolved reviewer feedback per the "address comments first" rule — still none (only the Netlify bot's deploy-preview comment, zero reviews); both check runs (`PR validation`, Netlify deploy preview) are green on the current head, `mergeable_state` are green on the current head, `mergeable_state` is still `blocked` on pending review, not on anything this bot can act on.

Scanned commits merged to each repo's default branch since the last run:

* `Artemis` (`main`) — zero commits since 2026-09-10 (last merge: #278, already logged).
* `gaia-hermes-ws` (`master`) — one commit, #17063 (`ORIONIQ-1650`): repoints `app-ai`'s post-deploy smoke gate from a browser wait on `/app-ai/chat-modes` (which never fires — `request.provider.ts` rewrites `/app-ai/*` to `/orioniq-be/*` at the transport, so the browser never issues that request) to a direct node-side `GET /app-ai/chat-modes` call authenticated with the smoke user's session token. Follow-up to `ORIONIQ-1648` (#17055, logged 2026-09-10), which fixed a different blocker on the same gate. Pure CI/deploy-smoke plumbing — same public `/v2`-adjacent contract, same response shape, nothing UI- or API-facing changed. **No doc change.**
* `OIQ-AI-service` (`main`) — zero commits since 2026-09-08 (last merge: #476, already logged).
* `oiq-resources` (`main`) — zero commits since 2026-09-09 (last merge: the `slack_user_token` revert, already logged in the 2026-09-10 entry).

No PR opened this run; folded into the still-open #967, which needed no content updates as a result — only this log entry. Assignees unchanged. No new Slack notification sent — nothing here is new information for the team beyond what #967's thread already carries.

### 2026-09-15 — daily scan (since 2026-09-13), doc changes made

Checked #967 first for unresolved reviewer feedback per the "address comments first" rule — still none (only the Netlify bot's deploy-preview comment, zero reviews); `mergeable_state` still `blocked` on pending review, not on anything this bot can act on.

Scanned commits merged to each repo's default branch since the last run:

* **`gaia-hermes-ws` (`master`) — the biggest architectural change logged here to date.** **ORIONIQ-1633** (#17039, RoyiSitbon, merged 2026-09-14T12:53) reduces `app-ai` to a pure 307-redirect shim: every `/app-ai/*` and `/v2/*` request now redirects to the equivalent `/orioniq-be/*` path on `Artemis`. All of app-ai's business logic, Prisma schema/migrations, retention crons, and its Kafka account-deletion consumer are deleted (538 files, +599/−71,912). **`app-ai` is no longer the OrionIQ backend — `Artemis`'s `orioniq-be` is** — the "Where the code lives" table and the "Canonical source for the public API" section above are updated to say so. No direct doc change: base URLs in this repo were already the generic `<<API-URL>>` placeholder, never `app-ai`-specific, and the public surface itself (`/v2/ai-agent/...`) is unchanged by the redirect.
  Two more PRs land the same ORIONIQ-1625 route-deletion pass already tracked here since 2026-09-09/10, this time inside `app-ai` itself: **#17054** (Gavriel-M, 08:37) deletes the same legacy Bedrock-chat routes/services from `app-ai` that #17045 deleted from `app-ui`'s UI layer on 2026-09-09 — internal/BFF routes (`ai.routes.ts`, not `public.routes.ts`), never documented here, so no removal to reflect. Its own cap-exceeded handling still threw a plain `Error` → `500` on app-ai's investigation path (flagged, left unfixed by the author) — moot as of #17039 landing hours later, since app-ai no longer runs that code at all; the live behavior is whatever `orioniq-be` does (see the `Artemis` line below). **#17058** (Gavriel-M, 10:55) narrows `AgentRequestBody.agentType`/the `AIDataSource` enum (drops `CurrentPageSearch`, `KnowledgeBaseShipping`, `KnowledgeBaseUserGuide`). Checked `api.md`'s "Run an agent" request-body table — it documents `context.message`/`additionalContext`/`timerange`/`security`, never an `agentType` or data-source field, so this narrowing touches nothing documented here.
  **#17063** (Gavriel-M, 05:18) — CI/deploy-smoke-plumbing only (gates app-ai's deploy smoke on a direct `/app-ai/chat-modes` request). Confirms `GET /app-ai/chat-modes` is still called directly by the mobile app and its response contract (a `modes` array, each entry with `value`+`label`, exactly one `isDefault: true`). No doc change — this repo doesn't document the mobile chat-modes endpoint.
* **`Artemis` (`main`)** — the same ORIONIQ-1625 pass landing in `orioniq-be` (the now-canonical backend per #17039 above), both Gavriel-M, both 2026-09-14:
  * **#285** ("delete the legacy AI chat and reject a hit cap with 429") shrinks `ai.routes.ts` from 17 to 5 routes — the same legacy-chat removal as gaia's #17054, still BFF-only, no doc change for the removal itself. The customer-visible half: **hitting the usage cap now returns `429` with `errorCode: "CAP_EXCEEDED"`, replacing a bare `500`.** This is genuinely new, correct, public-API behavior on a documented endpoint (the old `500` was a bug, never something to have documented as intended). **Added to `api.md`**, as a second note alongside the existing AI-disabled `403` note from 2026-09-10.
  * **#284** ("collapse AI entitlement to one gate") is `orioniq-be`'s side of the single-gate collapse `ai-settings.md`/`api.md` already describe (gaia's #17041/#17043/#17047 from 2026-09-09/10) — confirms the same `requireAiEnabled` OR-gate now gates exactly `POST /investigation`, `POST /ai-agent/:agentId`, `POST /ai-agent/:agentId/:sessionId`, matching what's already written. **No further doc change** — this is implementation catching up to already-documented behavior, not new behavior.
    **Flagged, not documented:** the PR itself calls out that `POST /v2/orioniq-be/incoming-webhooks/:vendor/:agentId` is NOT gated by the AI-entitlement check (an account with AI disabled can still trigger a run through its webhook URL) — tracked internally as "Q10," explicitly left unfixed. This is an open bug, not settled behavior, so per the "shipped in code but not in the product" caution it stays out of customer docs. Noted here so a future run doesn't mistake the gap for documented, intended behavior.
  * `#297`, `#301`, `#303`, `#296` — vendor-package sync, smoke-test fixes for the app-ai→orioniq-be redirect, and a test-logging change. No product-surface impact beyond confirming the redirect-shim architecture above.
* **`OIQ-AI-service` (`main`)** — one commit, #479 (yotamloe): raises the background lesson-reflection job's hardcoded LangGraph recursion cap to the shared, configurable `AI_AGENT_RECURSION_LIMIT`. Internal agent-orchestration config for a background job, not a route/schema/capability change. No doc change.
* **`oiq-resources` (`main`)** — zero commits since the last run.

Doc changes made: `docs/user-guide/orioniq/api.md` gets a `429`/`CAP_EXCEEDED` cap-exceeded note.

One doc-review PR updated (not opened new): [#967](https://github.com/logzio/documentation/pull/967) — description rewritten to add today's cap-exceeded note under ORIONIQ-1625, alongside the existing ORIONIQ-1585/1613/1625 scope. Assignees updated to add RoyiSitbon (author of the app-ai→orioniq-be redirect-shim architecture change this cycle documents in the tables above) and yotamloe (author of the one OIQ-AI-service commit in this window), alongside Gavriel-M (author of #285/#284, and of every prior ORIONIQ-1625 PR this PR already covers).

### 2026-09-16 — daily scan (since 2026-09-15), no doc changes

Checked #967 first for unresolved reviewer feedback per the "address comments first" rule — both review threads (the ticket-reference question and the redirect-usability question) are resolved, no new comments since 2026-09-15T06:40. The Netlify deploy preview is live: https://deploy-preview-967--deluxe-empanada-3ebf3b.netlify.app. `mergeable_state` is `clean`.

Scanned commits merged to each repo's default branch since the last run:

* `Artemis` (`main`) — 5 commits:
  * **#304** (galangel, "let agent-runs/search return only the fields a caller needs") — a payload/query-cost optimization on `POST /orioniq-be/agent-runs/search`. Checked `orion-iq.routes.ts`: this route is registered in the BFF route table, not `ai.routes.ts` (the customer-callable table `api.md` tracks) — confirmed by the PR's own "Not in this PR" section, which names Artemis web (unchanged, sends no `fields`) and OrionIQ Mobile (a separate repo, outside this scan) as the only callers. Additive `fields` allow-list, no response-shape change for an existing caller, no route added or removed. **No doc change.**
  * **#288** (RoyiSitbon) — consolidates the three mesh services' vendored `@logz-pkg` tarballs into one shared, version-named root `vendor/` plus a weekly gaia-sync job. Build/deploy infra only, no product-surface change. RoyiSitbon is already an assignee from the 2026-09-15 entry above.
  * **#279** (amir-noyman) — replaces `MenuItem`'s inheritance from `Button` with a shared, unstyled `Pressable` primitive, so a future `Button` layout change can't re-centre every menu row again. A design-system component fix (no route, schema, or copy change, and no OrionIQ-specific behavior) — this repo doesn't document Artemis's internal component library. No doc change, no assignee action.
  * `#306`, `#305` — `chore: version packages`, no code.
* `OIQ-AI-service` (`main`) — zero commits since 2026-09-15.
* `gaia-hermes-ws` (`master`) — 2 commits, both out of OrionIQ scope: **APPZ-3333** (#17076) shapes HTTP span names in the AI Observability trace waterfall, and **APPZ-3151** (#17075) adds a global metrics series-limit setting to Perses unified dashboards. AI Observability (the Jaeger/OpenSearch trace viewer) and Perses dashboards are both separate products from OrionIQ, consistent with the standing filter rule applied on every prior cycle.
* `oiq-resources` (`main`) — zero commits since 2026-09-09.

Doc changes made: none — the one in-scope commit (#304) is an internal BFF optimization with no customer-visible surface change.

PR #967 updated (not opened new): body left as-is — no content to add. Assignees updated to add galangel (author of #304, the one Artemis commit this cycle that touches `orioniq-be` and was reviewed for scope), alongside the existing RoyiSitbon, yotamloe, Gavriel-M. No new Slack notification sent — nothing here is new information for the team beyond what #967's thread already carries.

### 2026-09-17 — daily scan (since 2026-09-16), no doc changes

No agent PR was open at scan time — #967 merged 2026-09-16T08:45:50Z (merge commit `3b821d8`). This is a memory-only PR: nothing here needed a doc content change, so there is nothing to fold in and nothing new to open a content PR for. Recorded anyway per the "maintain agents.md every run" rule, so the recheck flags below survive to the next cycle.

Scanned commits merged to each repo's default branch since the last run:

* `Artemis` (`main`) — 18 commits, none needing a doc change:
  * **#307** (galangel, ORIONIQ-1656) — moves the new-chat "For you" suggestion cards from a client-driven Bedrock call to a server-owned `POST /orioniq-be/generate/chat-suggestions`. Confirmed via `orion-iq-generate.routes.ts` and `ROUTES.md`: registered alongside `orion-iq-analytics/identify-*`, not in `ai.routes.ts` (the customer-callable table `api.md` tracks) — internal/BFF, same class as prior analytics-registration commits this log has already skipped. Also deprecates (does not remove) `POST /services/bedrock-ai`; removal is tracked on ORIONIQ-1657 — recheck then. **No doc change.**
  * **#328** (Gavriel-M, ORIONIQ-1660) — the rail logo now opens a workspace flyout (Open 360 AI / Cloud SIEM / OrionIQ), fixing a one-way door out of OrionIQ, plus a dark-theme contrast fix and a drag-floor bump. Real, fully-shipped UI, but it's cross-product nav chrome — same category as the 2026-09-11 sidenav account-selector (#276) and 2026-09-09 sidenav scroll-fade (#215) calls, both "no doc change." Applied the same standard here.
  * The rest: vendor-sync / weekly-job CI fixes (#319, #316, #314, #288), `chore: version packages` ×6, test-only changes (#325, #323), a `serve:mesh` script fix (#310), and a deploy gate on the onboarding survey (#308) — infra/tooling, no product surface.
* `OIQ-AI-service` (`main`) — 2 commits, both backend-only, neither reachable by a customer:
  * **#472** (kevkle, ORIONIQ-1500) — adds the OIHV hypothesize stage; `spec.profile` enum gains `"oihv"` (contract 3.9.0 → 3.10.0, additive). Confirmed flag-gated (`RCA_OIHV_SUPERGRAPH_ENABLED`) and set only by this repo's own `oihv-escalation-snapshot` tooling (`request_models.py`: "'oihv' selects the OIHV supergraph (flag-gated)"). No caller in `Artemis` or `gaia-hermes-ws` sets it. **Not documented** — same "shipped in code, not in the product" shape as the 2026-08-31/09-07/09-09 entries.
  * **#478** (augment770-dev, ORIONIQ-1620) — new `spec.knowledgeBase.accountDocs` field lets a request grant per-file read/read-write access to the account's knowledge-base documents (contract 3.8.0 → 3.9.0, additive). The PR's own "Agent builder" section says the grant is meant to be authored by the Agent Builder, but no `Artemis` commit in this or any prior scanned window adds a UI for it, and `api.md`'s documented `context.*` request fields don't include a `spec` object at all. **Not documented — recheck once an Artemis Agent Builder PR surfaces it.**
* `gaia-hermes-ws` (`master`) — 8 commits, 7 out of OrionIQ scope (APPZ-3369/3367/3368/3326/3361/3004/3356 — SIEM Summary, Data Hub Metrics, OSD deep links, Pendo removal). The 8th, **ORIONIQ-1625** (#17070, Gavriel-M), is further cleanup of already-dead legacy-chat leftovers (dead locals, stale e2e assertions) that the 2026-09-09/10 entries already logged as removed; it also fixes an unrelated pre-existing bug in the Explore exceptions-search dictionary join, which is not an OrionIQ surface. **No doc change.**
* `oiq-resources` (`main`) — zero commits since 2026-09-09.

No PR opened for doc content — nothing here needs one. No new Slack notification sent — nothing here is new information for the team.

### 2026-09-18 — daily scan (since 2026-09-17 06:15), no doc changes

Checked #968 first for unresolved reviewer feedback per the "address comments first" rule — none (only the Netlify bot's deploy-preview comment, zero reviews); `mergeable_state` is `blocked` (pending required review/approval, not a check failure — nothing for this bot to fix).

Scanned commits merged to each repo's default branch since the last run:

* `Artemis` (`main`) — 7 commits:
  * **#290** (ralongit, ORIONIQ-1304/1377) — `feat(orioniq-be): price the Alert Digest and Alert Tuning Report agents`. Adds billing/cap pricing (`AlertDigest`: $2, `AlertTuningReport`: $8, product id 100) to `apps/orioniq-be/src/config.js`. Backend-only pricing table — see the `oiq-resources` line below: both agent types' marketplace templates were merged *and* reverted the same morning, so there is nothing customer-visible to price yet. The config is now pre-wired for whenever (if) either template lands and stays merged. **No doc change.**
  * **#334** (RoyiSitbon) — `fix(orioniq): the schedule dropdowns open where they can be seen` — a positioning/overflow fix on the scheduling UI. This repo doesn't describe dropdown placement at that level of detail. **No doc change.**
  * **#327** (amir-noyman) — `fix(orioniq): the settings tabs read as one surface` — visual grouping fix on the Settings page tabs. **No doc change.**
  * **#331** (RoyiSitbon) — `test(orioniq): live within the tenant's secret-version write budget` — test-only. **No doc change.**
  * **#332** (amir-noyman) and **#326** (amir-noyman) — Artemis design-system fixes (`MenuItem` control-scale alignment; a progress-bar surface token). Not OrionIQ-scoped at all — this repo doesn't document Artemis's internal component library, same standard as the 2026-09-16 `#279`/MenuItem-Pressable entry. **No doc change, no assignee action.**
  * `chore: version packages` — no code.
* `OIQ-AI-service` (`main`) — 1 commit, **#483** (kevkle) — `docs(skills): rewrite the oihv reasoning audit, resync the RCA status surfaces`. Rewrites this repo's own internal Claude-skill and RCA-operational-memory files (`.claude/`, `docs/design_decisions/`) — no route, schema, or runtime behavior change reachable by a customer. **No doc change.**
* `gaia-hermes-ws` (`master`) — 3 commits, all out of OrionIQ scope: `APPZ-3376` (Unified Dashboards / Perses router navigation bug), `APPZ-3363` (service worker reload behavior), `APPZ-3331` (AI Observability trace-waterfall summary header — AI Observability is the separate Jaeger/OpenSearch trace viewer, out of scope per the standing filter rule applied every prior cycle it's come up).
* `oiq-resources` (`main`) — 3 commits, net **zero** catalog change, but a pattern worth flagging:
  * PR #97 (ralongit) merged both `alert-digest.json` and `alert-tuning-report.json` marketplace templates onto `main` at 09:06, then `ralongit` reverted the merge at 09:08 — five minutes later, no stated reason in either commit. Live catalog is unchanged from what `marketplace.md` already reflects (5 templates; confirmed against `marketplace/templates/` at the post-revert head — neither file is present).
  * This is the **second** time `alert-digest` specifically has been merged to `main` and reverted same-day (first: PR #81 on 2026-09-08, already logged in the 2026-09-09 entry). `alert-tuning-report`'s own dedicated main-track PR (#83) has been open, unmerged, since 2026-08-13, separate from today's combined add/revert.
  * **No doc change** (nothing live to document) — but see the new "Recurring documentation patterns" bullet below; this is now a repeating shape, not a one-off, and it's what produced the orphaned Artemis pricing config noted above.

No PR opened for doc content — nothing here needs one. Assignee added to #968: **ralongit** (author of the one in-scope Artemis commit, #290, and of the oiq-resources add/revert audited above), joining no prior assignees (#968 had none). No new Slack notification sent, consistent with this bot's standing practice of only notifying the team when a doc-content change lands or a genuinely new blocker needs their attention — neither is true this cycle.

### 2026-09-19 — daily scan (since 2026-09-18 06:21), no doc changes

Checked #968 first for unresolved reviewer feedback per the "address comments first" rule — still none (only the Netlify bot's deploy-preview comment, zero reviews). The Netlify deploy preview is live: https://deploy-preview-968--deluxe-empanada-3ebf3b.netlify.app.

Scanned commits merged to each repo's default branch since the last run:

* `Artemis` (`main`) — zero commits. Confirmed by checking the latest commit on `main` directly (`chore: version packages` #329, 2026-09-17T12:35), not just an empty windowed query.
* `OIQ-AI-service` (`main`) — zero commits.
* `oiq-resources` (`main`) — zero commits. Latest commit on `main` is still the 2026-09-17 09:08 revert of PR #97 (the alert-digest/alert-tuning-report add-and-revert already logged in the 2026-09-18 entry) — nothing new.
* `gaia-hermes-ws` (`master`) — 5 commits, all out of OrionIQ scope: **APPZ-2883** (restores OSD asset uploads to NetStorage on master deploys — CDN/deploy plumbing for Unified Dashboards, not OrionIQ), **APPZ-3336** and **APPZ-3334** (AI Observability: export conversation to markdown, and alias-name translation in filters/smart search — AI Observability is the separate Jaeger/OpenSearch trace-tracing product, out of scope per the standing filter rule applied every prior cycle it's come up), **APPZ-3346** (SPIKE: cursor-movement stutter fix on Unified Dashboards/Perses panels), **APPZ-3374** (import-preview panel sizing on Unified Dashboards). None touch `app-ai` or any OrionIQ-facing surface.

Doc changes made: none — nothing in scope merged anywhere in the window.

No PR opened for doc content — nothing here needs one. No assignee change to #968 — no new in-scope commit, so no new author to add. No new Slack notification sent, consistent with this bot's standing practice of only notifying the team when a doc-content change lands or a genuinely new blocker needs their attention — neither is true this cycle.

### 2026-09-20 — daily scan (since 2026-09-19), no doc changes

Checked #968 first for unresolved reviewer feedback per the "address comments first" rule — still none (only the Netlify bot's deploy-preview comment, zero reviews); the Netlify deploy preview is still live: https://deploy-preview-968--deluxe-empanada-3ebf3b.netlify.app.

Scanned commits merged to each repo's default branch since the last run:

* `Artemis` (`main`) — zero commits. Latest commit on `main` is still `chore: version packages` #329, 2026-09-17T12:35 (unchanged since the 2026-09-19 entry).
* `OIQ-AI-service` (`main`) — zero commits. Latest commit on `main` is still #483 (kevkle), 2026-09-17T08:21 (already logged in the 2026-09-18 entry).
* `oiq-resources` (`main`) — zero commits. Latest commit on `main` is still the 2026-09-17 09:08 revert of PR #97 (already logged in the 2026-09-18 entry).
* `gaia-hermes-ws` (`master`) — zero commits. Latest commit on `master` is still `c80fa52` (APPZ-2883), 2026-09-18T13:26 — the same 5-commit batch already logged and dismissed as out-of-scope in the 2026-09-19 entry.

Checked directly against each repo's raw (unwindowed) commit history, not just the windowed query, so an empty result here isn't a scan-window bug — three of the four repos simply haven't merged anything since 2026-09-17, and `gaia-hermes-ws` hasn't since 2026-09-18T13:26.

Doc changes made: none — nothing merged anywhere in the window.

No PR opened for doc content — nothing here needs one. No assignee change to #968 — no new in-scope commit, so no new author to add. No new Slack notification sent, consistent with this bot's standing practice of only notifying the team when a doc-content change lands or a genuinely new blocker needs their attention — neither is true this cycle.

This is now a third straight quiet cycle across the whole scan surface (2026-09-18's flurry, then 2026-09-19 and 2026-09-20 both fully empty) — worth a human glance in case it reflects a real slowdown rather than coincidence, but nothing here indicates a bot/tooling problem.

### 2026-09-21 — daily scan (since 2026-09-20), no doc changes

Checked #968 first for unresolved reviewer feedback per the "address comments first" rule — still none (only the Netlify bot's deploy-preview comment, zero reviews); the Netlify deploy preview is still live: https://deploy-preview-968--deluxe-empanada-3ebf3b.netlify.app.

Scanned commits merged to each repo's default branch since the last run:

* `Artemis` (`main`), `OIQ-AI-service` (`main`), `gaia-hermes-ws` (`master`) — zero commits.
* `oiq-resources` (`main`) — one commit, PR #95 (ralongit, ORIONIQ-1584): adds a "Linking to the UI" section to both `integrations/skills/logzio_api.md` and `integrations/skills/logzio_security_api.md` — the api-host→app-host mapping per region and the `https://<app_host>/360<path>?switchToAccountId=<accountId>` link shape for alerts, dashboards, SIEM rules, lookup lists, and more, so the agent stops inventing broken UI links (the triggering bug: a customer was handed SIEM-rule links that resolved to Alerts instead). Companion to `OIQ-AI-service`#477 (still open, unmerged — the account-visibility-gating half of the same ticket; #95's own description confirms it ships independently). Checked whether this needs a doc update: it's an edit to an `integrations/skills/*.md` file, which this repo has never mirrored into customer docs — the same class of change as the 2026-08-31 `rca`-flag guardrail (PR #89) and the 2026-09-09 `logzio_api.md` description/heading edits, both logged here as "internal agent-skill file this repo doesn't mirror into customer docs." It's not a public API route, request/response field, or catalog entry either — it's prompt content that shapes how OrionIQ formats a URL in its own chat/tool output, not something `api.md`'s documented endpoints or `integrations.md`'s catalog fields describe. Grepped this repo for `app.logz.io` deep-link documentation and any existing "invented link" caveat — none exists to correct. **No doc change**, consistent with the skill-file precedent.

Doc changes made: none — the one in-scope commit is a skill-file edit this repo doesn't mirror.

No PR opened for doc content — nothing here needs one. No assignee change to #968 — ralongit (the commit's author) is already an assignee from the 2026-09-18 cycle. No new Slack notification sent, consistent with this bot's standing practice of only notifying the team when a doc-content change lands or a genuinely new blocker needs their attention — neither is true this cycle.

Fourth straight quiet cycle for doc *content* (2026-09-18's flurry was the last content-relevant activity), though today's `oiq-resources` commit is the first non-empty scan result since 2026-09-17 — the slowdown flagged in the 2026-09-20 entry looks like normal cadence, not a stall.

### 2026-09-22 — daily scan (since 2026-09-21), doc changes made

Checked #968 first for unresolved reviewer feedback per the "address comments first" rule — still none (only the Netlify bot's deploy-preview comment, zero reviews); the Netlify deploy preview is still live: https://deploy-preview-968--deluxe-empanada-3ebf3b.netlify.app.

Scanned commits merged to each repo's default branch since the last run:

* **`Artemis` (`main`) — #333 (yotamloe, ORIONIQ-1670): "learn from feedback is on by default."** `learn_from_feedback` flips from opt-in to opt-out — absence of the stored field now means enabled, both in the injection gate and in the agent edit form, so no backfill was needed and no agent silently lost lessons it already had. This is the UI-landing half of the gap flagged as "shipped in code but NOT in the product" since this bot's very first run (2026-08-27: `Artemis`#201 added a Learning toggle to the edit form on 2026-09-02, but the feature stayed opt-in and this repo never had cause to write it up as a customer-facing capability worth a section). With today's default flip making it something every agent now does unless explicitly turned off, it crossed the line into "needs documenting."
  * Added a new **Learning** section to `create-agent.md`: on-by-default framing, the opt-out toggle's effect (pauses new lessons and stops applying existing ones; nothing is deleted), the 20-active-lesson cap and what happens as it's approached/reached, and the reflection billing note (20 free per account all-time, then $1 each — sourced from `gaia-hermes-ws`#16993's billing description, still accurate).
  * Cross-linked from `agents-hub.md`'s feedback-note paragraph ("a note that teaches the agent something becomes a lesson").
  * Updated the "Shipped in code but NOT in the product" entry above to record the closure rather than deleting it — it's the clearest worked example in this file of that rule actually paying off.
  * `chore: version packages` (#339) — no code.
* `OIQ-AI-service` (`main`) — zero commits.
* `gaia-hermes-ws` (`master`) — 5 commits, all out of OrionIQ scope: `APPZ-3379` (AI Observability error handling instead of a bare "no results"), `APPZ-1767` (Unified Dashboards keyboard-shortcut legend), `APPZ-3256` (public-API DAST scan tooling under `tools/`), `APPZ-3380` (stat-panel tooltip stutter fix), `APPZ-3330` (BETA badge on the AI Observability tab). AI Observability and Unified Dashboards are both out of OrionIQ scope per the standing filter rule applied every prior cycle; the DAST tooling scans the public API broadly but isn't OrionIQ-specific either.
* `oiq-resources` (`main`) — zero commits.

PR #968 updated: title and description rewritten to lead with today's real doc content instead of the stale "no doc changes" framing from when the PR was first opened. Assignees updated to add **yotamloe** (author of #333), alongside the existing **ralongit**.

**First Slack notification for this PR sent this cycle** — none had gone out before, since every prior cycle back to 2026-09-17 had nothing customer-facing to tell the team about (per the standing "only notify when a doc-content change lands or a genuinely new blocker needs attention" practice recorded in the 2026-09-18 through 2026-09-21 entries). Today's Learning-section addition is the first thing in this PR's life actually worth surfacing. Posted with the PR link, the (already-live) Netlify preview link, and the two assignees. No edit-in-place needed this time since the preview link was already available before the post went out — see "Slack notification mechanics" above for why an edit isn't possible with current tooling regardless.

### 2026-09-23 — daily scan (since 2026-09-22 06:20), no doc changes

Checked #968 first for unresolved reviewer feedback per the "address comments first" rule — still none (only the Netlify bot's deploy-preview comment, zero reviews); the Netlify deploy preview is still live: https://deploy-preview-968--deluxe-empanada-3ebf3b.netlify.app. `mergeable_state` still `blocked` on pending review, not on anything this bot can act on.

Scanned commits merged to each repo's default branch since the last run:

* `Artemis` (`main`) — 10 commits since 06:20:
  * **#336 (Gavriel-M, ORIONIQ-1393)** — three changesets: a shared `Pulse` DS primitive (replacing four hand-rolled box-shadow pulses; `Badge`'s own pulse now correctly halos just the badge in wrapper mode, not whatever it wraps), a `⇥` Tab-hint riding that pulse on the next-step suggestion, and the suggestion becoming persisted conversation data whose visibility derives from the draft rather than being stored — which is what lets it survive a remount. Same undocumented chat surface as the 2026-09-09/11 entries. Escalated in "Known gaps" above, not documented here.
  * **#351 (Gavriel-M, ORIONIQ-1480 follow-up)** — the suggestion now takes up to two lines (was clipped to one with an ellipsis) and the composer grows to hold it, only when the text actually wrapped. Same blocker, same treatment.
  * **#349 (amir-noyman)** — every kebab menu (Agents hub, memory table, agent panel header, builder rail, chat history) now opens from the same horizontal glyph; two glyphs for one gesture, down to one. Pure icon-consistency fix, no behavior or copy change. No doc change.
  * **#346 (amir-noyman)** — an uncontrolled `Input` now offers its clear button. Design-system component fix, not OrionIQ-scoped — same standard as the 2026-09-16 `MenuItem`/`Pressable` entry. No doc change, no assignee action.
  * **#300 (Gavriel-M, ORIONIQ-1652)** — `orioniq-be` reads the consolidated `aiEnabled`, falling back to the two legacy flags. Internal plumbing behind the single AI gate this repo already documents (ORIONIQ-1625, `ai-settings.md`) — no customer-observable behavior change. No doc change.
  * **#340, #344, #345** — a smoke-test failure-reporting fix and two agent-builder test hardenings. Test/CI-only. No doc change.
  * `chore: version packages` ×2 (#348, #353) — no code.
* `gaia-hermes-ws` (`master`) — 3 commits:
  * **#17095 (Gavriel-M, ORIONIQ-1393)** — offers the same next-step suggestion in the **Open 360 drawer** for the first time (previously standalone-chat only), persisted the same way, and bumps `app-ui` to the four Artemis packages this needs (`@logzio/artemis-orion-chat@3.0.0` among them). This is the escalation logged in "Known gaps" above.
  * **#17098 (APPZ-3360)** — Span Compare adds AI-span-adapter field-label translations and excludes prompt/entity blobs from compare ranking. Span Compare / AI Observability is the separate Jaeger trace-tracing product, out of OrionIQ scope per the standing filter rule applied on every prior cycle it's come up.
  * **#17072 (Gavriel-M, ORIONIQ-1652)** — the gaia-hermes-ws half of `Artemis`#300 above (same fallback logic, same internal-only scope). No doc change.
* `OIQ-AI-service` (`main`) — 1 commit, **#498 (augment770-dev, ORIONIQ-1684)** — publishes `oiq-service`/`oiq-backend` as multi-arch (amd64+arm64) images, and pins `pymysql<1.2` (a transitive `aiomysql` dependency was silently breaking the LangGraph MySQL checkpointer's write path on any fresh build — `escape_bytes_prefixed` had been replaced with a string). Build/deploy reliability fix, no route/schema/contract change reachable by a customer. No doc change.
* `oiq-resources` (`main`) — zero commits.

Doc changes made: none. Updated the "Known gaps" OrionIQ-chat entry above — the next-step suggestion is now a third shipped iteration on the same blocker, and as of this cycle it also reaches the Open 360 drawer, the exact surface `assistantiq.md` already documents (badly). No PR content follows from that update, same reasoning as the 2026-09-11 entry.

PR #968: description updated to record this cycle under "Audited, no doc change needed." Assignees unchanged — per the 2026-09-10/11 precedent, this bot doesn't add assignees for commits blocked on the standing chat-page gap, and no other in-scope commit this cycle needed scope review beyond what's logged above. No new Slack notification — nothing here is new information beyond what the thread and this file's "Known gaps" entry already carry.

### 2026-09-24 — daily scan (since 2026-09-23 06:20), no doc changes

Checked #968 first for unresolved reviewer feedback per the "address comments first" rule — still none (only the Netlify bot's deploy-preview comment, zero reviews); the Netlify deploy preview is still live: https://deploy-preview-968--deluxe-empanada-3ebf3b.netlify.app. `mergeable_state` still `blocked` on pending review, not on anything this bot can act on.

Scanned commits merged to each repo's default branch since the last run:

* `Artemis` (`main`) — 5 commits:
  * **#359 (Gavriel-M, ORIONIQ-1480 follow-up)** — two bug fixes on the shipped next-step suggestion: the mode pill no longer resizes on the first keystroke (it was absorbing space `Send`'s mount claims instead of the text field doing so), and a conversation reloaded over the network now restores its newest run's suggestion instead of silently losing it — the endpoint reports `nextStepSuggestion` per run now, with a `restored` flag so a restored offer doesn't double-count as a fresh impression. Plus composer alignment polish (Tab-hint/Send centering, expand-button placement) found while reviewing the above. Same undocumented chat surface as the 2026-09-09/11/22/23 entries — this is a bug fix on already-shipped, already-escalated behavior, not a new capability, so it doesn't add anything to the "Known gaps" escalation. No doc change. No new assignee: this bot doesn't add assignees for commits blocked on the standing chat-page gap (2026-09-10/11 precedent), which is why Gavriel-M still isn't an assignee despite authoring #336/#351/#359, three cycles running.
  * **#361 (RoyiSitbon, ORIONIQ-1693)** — test-only: adds a fifth `orioniq-be` smoke probe that hits `/v2/orioniq-be/incoming-webhooks/*` on the **PUBLIC_API** gateway listener specifically (a separate listener with a separate label matcher from the one the other four probes cover), proving the persisted webhook-notification path is actually routed rather than silently dead until an alert fires. Companion to `gaia-hermes-ws`#17106 below — same ticket, same underlying surface. No doc change (deploy gate, not a route/schema change) — but see #17106 below for why the ticket itself is in-scope.
  * `#357` (already logged 2026-09-23), `chore: version packages` (#360), and a CI change removing the non-gating AI smoke pass from the deploy gate — infra-only. No doc change.
* `gaia-hermes-ws` (`master`) — 5 commits:
  * **#17106 (RoyiSitbon, ORIONIQ-1693)** — fixes `app-ui`'s copy of `orioniq-agent-endpoint.service.ts` to build the OrionIQ agent notification webhook URL from `orioniqPublicApiBasePath()` instead of a hardcoded `/v2/incoming-webhooks/` prefix, which nothing has served since app-ai became a redirect shim. Confirmed against `Artemis`'s own copy of this service, which already did this correctly — gaia's had drifted. This is a real, in-scope fix to a customer-facing surface (the URL a flagged account pastes into Datadog/New Relic as an incoming-webhook target), reviewed for scope even though it produces no doc change: grepped this repo for any page documenting a literal webhook URL pattern and found none — `create-agent.md`'s Notification Endpoints section only says "custom API endpoints" generically (already checked, see the create-agent.md excerpt in prior cycles) — same as the already-flagged Q10 note in this file about the same endpoint's AI-entitlement gating. Nothing here for docs to be stale about, because docs never printed the literal path. **RoyiSitbon added as a new #968 assignee** — author of both halves of this fix (here and `Artemis`#361 above), matching the 2026-09-18 `ralongit`/#290 precedent: an in-scope OrionIQ backend/public-API fix gets an assignee even when it nets no doc change, as long as it isn't blocked on the standing chat-page gap.
  * **#17100 (APPZ-3381, sergiimeleshko)** — account-scopes the internal Logz.io MCP server's metrics and logs tools to the caller's own authorized accounts via `account_id`. This is the general-purpose Logz.io MCP server (external AI-agent access to logs/metrics), a separate product from OrionIQ's own agent/tool system — no `Artemis` or `OIQ-AI-service` code path consumes it. Out of OrionIQ scope, same standard applied to other MCP-server-adjacent commits.
  * **#17108, #17068, #17103** (APPZ-3396, APPZ-3239, APPZ-3385) — AI Observability span tagging, Restored-accounts filtering, and an internal `app-ui` README rewrite. AI Observability is the separate trace-tracing product (out of scope, standing rule); Restored accounts and the README are unrelated to OrionIQ. No doc change.
  * **#17099** (APPZ-3382, drag-to-zoom fix) — Perses/Unified Dashboards, not OrionIQ. No doc change.
* `OIQ-AI-service` (`main`) — 1 commit, **#499 (augment770-dev)** — `ai_backend`'s scheduler was 500ing on every tick since 2026-09-14 because `AppAIClient`'s httpx client didn't follow the 307 App-AI now serves on its old `/app-ai/*` route prefix (renamed to `/orioniq-be`), so `raise_for_status()` turned the redirect into a hard failure before a single cron fired. Fixes `follow_redirects=True` and moves the client's default paths to `/orioniq-be`. This is `ai_backend` calling `app-ai` internally to trigger scheduled agent runs — an internal service-to-service path, not a customer-callable route or contract — same "build/deploy reliability fix, no route/schema/contract change reachable by a customer" bucket as `OIQ-AI-service`#498 (2026-09-23 entry) and #483 (2026-09-18 entry). No doc change, no new assignee, consistent with those two precedents.
* `oiq-resources` (`main`) — 5 commits (PRs #102 and #103/#104, ralongit): expands both Salesforce agent-skill guides. `salesforce` read ops go 4 → 15 (queryAll, pagination, SOSL, describe, org limits, Knowledge articles, and more) and write ops 4 → 9 (adds Case comments, Chatter posts, upsert-by-external-ID, close/transition, owner reassignment). `salesforce-service-cloud` goes from read-only to a gated 6-op Case write surface (`allow_write` + manifest `enableWrite`) for the first time — previously this integration only ever showed **Read** in the product's Agent-permissions picker (per `integrations.md`'s "Not every integration supports write actions — those show Read only, with no choice to make"). Also fixes a reversed fact in both guides (Salesforce's `Sforce-Auto-Assign` default: assignment rules fire on API-created/updated Cases unless explicitly turned off, not the other way around) and adds a "finding the right field" retry strategy to reduce false-negative INVALID_FIELD failures. Checked whether Service Cloud's read-only→write flip needs a doc update: `integrations.md` doesn't enumerate which specific integrations support write (only the general two-level toggle mechanism), so the sentence quoted above stays accurate as written — same "per-connector operation coverage is catalog depth" bucket as the 2026-09-02 PagerDuty and 2026-09-05 Salesforce credential-field entries already in this file. **No doc change.** `ralongit` is already a #968 assignee (since 2026-09-18) — no change needed.

Doc changes made: none. PR #968: description rewritten to record this cycle under "Audited, no doc change needed." Assignees updated to add **RoyiSitbon** (see #17106 above) alongside the existing ralongit, yotamloe. No new Slack notification — nothing here is new information for the team beyond what the thread and this file's "Known gaps" / "Recurring documentation patterns" entries already carry, consistent with this bot's standing practice of only notifying when a doc-content change lands or a genuinely new blocker needs attention.

### 2026-09-25 — daily scan (since 2026-09-24 06:09), no doc changes

Checked #968 first for unresolved reviewer feedback per the "address comments first" rule — still none (one APPROVED review from RoyiSitbon, submitted 2026-09-24T06:16, zero comment threads); both checks (`PR validation`, Netlify deploy preview) are green on the current head, `mergeable_state` is `clean`.

Scanned commits merged to each repo's default branch since the last run (`since=2026-09-24T06:09:55Z`):

* `Artemis` (`main`) — 3 commits:
  * **#367 (RoyiSitbon)** — "serve the invocations total cost from self-service (`budget-consumed`, product 100) instead of summing per-agent count × list price, matching how chat tokens already work." The derived figure had been pricing `started` and `failed` invocations and ignoring each agent type's `freeUsage` quota. `orioniq-be`'s `UsagePerformanceResponse` gains a new `totalInvocationCost` field (the old improvised `totals.totalCost` client math is gone); the dashboard header's "Total cost" line now reads it directly. Checked `usage-performance.md`'s "Total Cost ($)" description ("The total cost of the agent's invocations during the selected period") against this — it describes the figure, not its computation source, and stays accurate. Same "calculation-correctness fix isn't new documented behavior" bucket as the 2026-09-09 `ORIONIQ-1543` spend-cap entry. **No doc change.**
  * **#338 (ralongit, co-authored Gavriel-M)** — two independent Agents Hub/Marketplace polish items in one PR: (1) `getAgentTypeDisplayLabel` now humanizes any unmapped PascalCase agent type instead of returning it raw, and the Usage & Performance table's Type column switches from plain text to the same colored `<Tag>` the Agents Hub and Run History already use — closing a three-way inconsistency where the same agent type rendered differently on each page. `AlertDigest`/`AlertTuningReport` join the alert family's cyan tag hue. (2) Marketplace tiles drop the "Then $X per invocation" struck-through-price line, keeping only the free-invocations line (the preview modal still shows full pricing). Checked both `agents-hub.md` ("The agent type (for example, Custom)") and `marketplace.md` (no pricing/tile-layout description at all) — neither enumerates specific type labels or tile pricing copy, so nothing is stale. **No doc change**, but a real in-scope Agents Hub/Marketplace fix — assigned per the 2026-09-18 `ralongit`/#290 precedent (ralongit already assigned; added Gavriel-M as co-author of this one).
  * **#363 (Gavriel-M, ORIONIQ-1480 follow-up)** — a further designer's pass on the composer's next-step-suggestion hint: it's now a real `tertiary` button (was a decorative `Tag`), reachable by touch as well as `Tab`, with an opaque backing behind its attention ring and a fixed (non-looping) 3-cycle pulse; the composer's bottom-row occupants (mode pill / hint / Send) now hold one edge instead of re-centering on wrap. Same undocumented OrionIQ-chat surface as every prior cycle on this ticket (2026-09-09/10/11/23/24) — an accessibility/polish fix, not a new capability, still blocked on the standing "OrionIQ chat has no page in this repo" gap. **Not documented.**
* `OIQ-AI-service` (`main`) — 2 commits:
  * **#485 (ralongit, ORIONIQ-1692)** — every credentialed base-skill guide (`ai_backend/api/v1/kb/base_skills.py`) is now prefixed with an explicit note naming the account's connection(s) and an unconditional instruction to pass `connection`; `execute_api_read`/`execute_api_write`'s own docstrings (`ai_service/agents/shared/api/api_tools.py`) change from "pass `connection` when the tenant has multiple connections of the same integration type" to "pass it on every credentialed call, exactly as listed." This is prompt content injected into the agent's own context and its own tool docstrings — internal agent orchestration, not a customer-callable route, schema, or UI. Same "internal prompt content this repo has never mirrored into customer docs" bucket as the 2026-09-21 `oiq-resources`#95 skill-file entry. **No doc change, no new assignee** (ralongit already assigned from other work).
  * **#445 (augment770-dev, ORIONIQ-1523)** — raises the DOD-eval judge's Bedrock output-token cap (1024 → 16384) so its `GRADE:` verdict isn't truncated away, which had been silently mis-scoring up to 14/64 graded eval samples as incorrect. Internal eval/research tooling (`research/`), explicitly out of this repo's scope — no route, schema, or customer-visible change. **Out of scope, no doc change.**
* `gaia-hermes-ws` (`master`) — 7 commits, all out of OrionIQ scope: `APPZ-3415`/`APPZ-3392`/`APPZ-3394`/`APPZ-3395` (AI Observability trace-waterfall "More fields", initial-detail-selection, color, and service-legend changes) and `APPZ-3255`/`APPZ-3408`/`APPZ-3353` (SIEM/Unified-Dashboards time-interval parsing, browser-tab title, and series-limit notice). AI Observability is the separate Jaeger/OpenSearch trace-tracing product; SIEM/Unified Dashboards is Open 360/SIEM — both out of OrionIQ scope per the standing filter rule applied on every prior cycle.
* `oiq-resources` (`main`) — 1 commit, **#83 (ralongit)**: merges `feat/ORIONIQ-1377-alert-tuning-report-main` — adds the **Alert Tuning Report** marketplace template (`marketplace/templates/alert-tuning-report.json`, `agentType: AlertTuningReport`, category `alerting`) plus its `index.json` entry. Checked `marketplace.md`'s category table — it lists categories with example descriptions only, never enumerates specific templates by name, and "Alerting" is already listed with a description a hygiene-recommendation report still fits. Same "marketplace.md doesn't enumerate templates by name" precedent as the 2026-09-18 Alert Digest/Alert Tuning Report add-then-revert entry — except this time the template stays merged, no revert observed in the window. **No doc change.** ralongit already assigned.

Doc changes made: none. PR #968: description rewritten to record this cycle under "Audited, no doc change needed." Assignees updated to add **Gavriel-M** (co-author of #338, an in-scope Agents Hub/Marketplace fix, not the blocked chat-only work) alongside the existing RoyiSitbon, ralongit, yotamloe. No new Slack notification — nothing here is new information for the team beyond what the thread and this file's existing entries already carry, consistent with this bot's standing practice of only notifying when a doc-content change lands or a genuinely new blocker needs attention.

### 2026-09-26 — daily scan (since 2026-09-25 06:24), no doc changes

Checked #968 first for unresolved reviewer feedback per the "address comments first" rule — still none (one APPROVED review from RoyiSitbon, submitted 2026-09-24T06:16, zero comment/review threads); all 13 checks are green (success/neutral) on the current head, `mergeable_state` is `clean`. Netlify deploy preview is still live: https://deploy-preview-968--deluxe-empanada-3ebf3b.netlify.app.

Scanned commits merged to each repo's default branch since the last run:

* `Artemis` (`main`) — 1 commit: **#366, `chore: version packages`** (github-actions[bot], 2026-09-25T08:01:15Z) — the changesets bot consuming five changeset files (`invocations-cost-from-self-service`, `olive-otters-listen`, `orioniq-be-public-api-listener-smoke`, `smoke-drop-reported-ai-pass`, `suggestion-hint-button`) into version bumps and `CHANGELOG.md` entries for `apps/orioniq`, `apps/orioniq-be`, `apps/storybook`, `packages/app-core`, `packages/frontend-services`, `packages/opfs-client`, `packages/orion-chat`. Every one of these changesets traces back to a PR (#367, #363, and earlier work) already audited in the 2026-09-25 entry above — this commit carries no new source change, only version/changelog bookkeeping. **No doc change, no new assignee** (author is a bot).
* `OIQ-AI-service` (`main`) — zero commits. Latest commit on `main` is still #485 (ralongit), 2026-09-24T15:12:39Z (already logged in the 2026-09-25 entry).
* `gaia-hermes-ws` (`master`) — zero commits. Latest commit on `master` is still `e2aef69` (APPZ-3415), 2026-09-24T13:57:52Z — part of the 7-commit batch already logged and dismissed as out-of-scope in the 2026-09-25 entry.
* `oiq-resources` (`main`) — zero commits. Latest commit on `main` is still #83 (ralongit), 2026-09-24T15:17:20Z (already logged in the 2026-09-25 entry).

Doc changes made: none. PR #968: description rewritten to record this cycle under "Audited, no doc change needed." No assignee change — the one new commit is bot-authored, no human author to add. No new Slack notification sent — nothing here is new information for the team beyond what the thread and this file's existing entries already carry, consistent with this bot's standing practice of only notifying when a doc-content change lands or a genuinely new blocker needs attention.

### 2026-09-27 — daily scan (since 2026-09-26 06:15), no doc changes

Checked #968 first for unresolved reviewer feedback per the "address comments first" rule — still none (one APPROVED review from RoyiSitbon, submitted 2026-09-24T06:16, zero comment/review threads); all 13 checks are green (success/neutral) on the current head, `mergeable_state` is `clean`. Netlify deploy preview is still live: https://deploy-preview-968--deluxe-empanada-3ebf3b.netlify.app.

Scanned commits merged to each repo's default branch since the last run:

* `Artemis` (`main`) — zero commits. Latest commit on `main` is still #366 (`chore: version packages`, github-actions[bot]), 2026-09-25T08:01:15Z (already logged in the 2026-09-26 entry).
* `OIQ-AI-service` (`main`) — zero commits. Latest commit on `main` is still #485 (ralongit), 2026-09-24T15:12:39Z (already logged in the 2026-09-25 entry).
* `gaia-hermes-ws` (`master`) — zero commits. Latest commit on `master` is still `e2aef69` (APPZ-3415), 2026-09-24T13:57:52Z — part of the 7-commit batch already logged and dismissed as out-of-scope in the 2026-09-25 entry.
* `oiq-resources` (`main`) — zero commits. Latest commit on `main` is still #83 (ralongit), 2026-09-24T15:17:20Z (already logged in the 2026-09-25 entry).

Doc changes made: none. PR #968: description rewritten to record this cycle under "Audited, no doc change needed." No assignee change — no new commits, no new authors. No new Slack notification — nothing here is new information for the team beyond what the thread and this file's existing entries already carry, consistent with this bot's standing practice of only notifying when a doc-content change lands or a genuinely new blocker needs attention.

### 2026-09-28 — daily scan (since 2026-09-27), no doc changes

Checked #968 first for unresolved reviewer feedback per the "address comments first" rule — still none (one APPROVED review from RoyiSitbon, submitted 2026-09-24T06:16, zero comment/review threads); `mergeable_state` is `clean`. Netlify deploy preview is still live: https://deploy-preview-968--deluxe-empanada-3ebf3b.netlify.app.

This cycle ran in a session assigned a different branch (`claude/gracious-thompson-asfc75`) than this PR's head — same situation the 2026-09-01 entry first flagged. Per the "habit to design around" note on that entry, this commit was pushed directly to `claude/gracious-thompson-11rvmo` (this PR's actual head ref) rather than stranded on the session's own branch.

Scanned commits merged to each repo's default branch since the last run:

* `oiq-resources` (`main`) — 11 commits:
  * **Alert Digest recreated again** (`795ff31`, "Create alert-digest.json", ralongit, 06:12) — the same template this log has tracked being added then reverted same-day since 2026-08-13/09-08/09-18 (see "Recurring documentation patterns"). This time it stayed merged through the whole run window, alongside repeated edits to `alert-tuning-report.json` and `alert-digest.json` and the usual bot-generated `index.json` regenerations — none of which change the verdict. Per the standing precedent (`marketplace.md` is category-level only, "Alerting" already covers it, and no per-template page exists for `alert-tuning-report` either, per #83's 2026-09-25 entry above), **no doc change** — noted here in case it reverts again like its predecessors, or in case a future run is asked to break from the no-per-template-page convention now that it has stuck for a full day.
  * **`filter.timeframe.from/.to` changed from Unix epoch milliseconds to seconds** (`08c3282`, "Change timeframe filter to Unix epoch seconds", ralongit, 16:31), on the `POST /v2/unified-alerts/events/search` request body documented in `integrations/skills/logzio_api.md`. Same file, same "internal agent-skill file this repo doesn't mirror into customer docs" verdict as the 2026-09-09 entry — `docs/user-guide/orioniq/api.md`'s own `context.timerange` field uses ISO 8601 strings, not epoch, and is unrelated to this internal skill. **No doc change.**
* `OIQ-AI-service` (`main`) — one commit, **ORIONIQ-1685** (#497, ralongit): the agent-builder validator is now shown the `execute_api_read`/`execute_api_write` integration tools whenever `spec.enableInternalIntegrations` and write-consent apply, instead of reasoning from a static per-agent-type list that omitted them entirely — unblocks installing Exception Analysis, Alert Digest, and Alert Tuning Report, which the validator was previously refusing outright as a `capability_gap`. Internal agent-builder reasoning, not a documented route/schema/UI surface — this repo has no page describing agent-builder validator behavior or "capability gap," consistent with the "Known gaps not yet documented" entry on agent-builder-authored grants not yet surfaced in the UI. **No doc change** — worth revisiting only if a future run is asked to document marketplace-agent install troubleshooting.
* `gaia-hermes-ws` (`master`) — 2 commits, both Gavriel-M:
  * **ORIONIQ-1480** (#17104) — restores the chat composer's next-step suggestion when a conversation reloads from the network instead of the IndexedDB cache, and bumps `orion-chat`/`components`. Bug fix to the composer-suggestion feature, which this log has tracked as **not documented** since 2026-09-11 (OrionIQ chat still has no page in this repo). Fixing existing behavior doesn't change that verdict. **No doc change.**
  * **ORIONIQ-1716** (#17125) — registers 7 marketplace-agent free-trial analytics event names to the allow-list (trial started/ended/converted, deleted-after-trial, notice-seen, keep-running, paid-activation) so they stop being silently dropped. Same "registers analytics events around a feature" shape as prior entries — internal telemetry, no customer-visible surface. **No doc change.**
* `Artemis` (`main`) — one commit, **ORIONIQ-1717** (#373, Gavriel-M): a selected link-menu-row border/token fix on the OrionIQ sidenav (a 1px content shift on selection). Design-system component styling, not OrionIQ product copy — same verdict as the 2026-09-16 entry on #279 (`MenuItem`/`Pressable`). **No doc change.**

No screenshots found on any of today's PRs marked for documentation use.

Doc changes made: none. PR #968: description rewritten to record this cycle under "Audited, no doc change needed." No assignee change — ralongit and Gavriel-M, today's two authors, are both already assignees. No new Slack notification sent — nothing here is new information for the team beyond what the thread and this file's existing entries already carry, consistent with this bot's standing practice of only notifying when a doc-content change lands or a genuinely new blocker needs attention.

### 2026-09-29 — daily scan (since 2026-09-28 06:10), no doc changes

* `Artemis` (`main`) — two commits, both Gavriel-M:
  * **ORIONIQ-1713** (#371) — marketplace agents switch themselves off when their free runs are used up; `/marketplace/templates` returns `freeRuns`. Gated behind the `oiq-marketplace-free-trial` account flag, and `/marketplace/templates` is a BFF route, not the customer-callable `/v2` surface. `marketplace.md` has never described pricing or free runs. Not yet a general behavior, so **no doc change**. Recheck once the flag is removed or a trial UI lands (gaia-hermes-ws #17125 already registered its analytics events).
  * **ORIONIQ-1717** (#374) — rail row leading-slot and collapsed-row shape in the OrionIQ sidenav. Design-system styling, same verdict as #373. **No doc change.**
* `OIQ-AI-service` (`main`) — two commits, both yotamloe:
  * **#455 / ORIONIQ-1433** — agent persistent memory phase 1: new `spec.knowledgeBase.agentDocs` grant (single `scratchpad` document, `read`/`readWrite`), `/kb/agent-docs/...` routes on the internal AI Backend, contract 3.11.0. `AGENT_MEMORY_ENABLED` is a kill switch and App-AI does not send the grant yet, so no customer path exists. Same class as `accountDocs` (2026-09-17): flagged to recheck once an Agent Builder UI or App-AI setting exposes it. **No doc change.**
  * **#501** — Traceloop hook unwrapping and an instrumentation allowlist. Internal observability plumbing. **No doc change.**
* `gaia-hermes-ws` — 11 commits, all AI Observability (trace waterfall, run status, monitoring dashboard), Span Explorer, K8s 360 dashboards, Finance console, Perses submodule or an ArgoCD URL. Out of OrionIQ scope, same standing filter rule.
* `oiq-resources` — zero commits.

No screenshots found on any of today's PRs marked for documentation use.

Doc changes made: none. PR #968: description rewritten to record this cycle. No assignee change: today's authors, Gavriel-M and yotamloe, are already assignees. No new Slack notification sent, per the standing practice of notifying only when a doc-content change lands or a new blocker appears.

### 2026-10-01 — daily scan (since 2026-09-30 06:00), no doc changes

PR #968 has no unresolved reviewer threads (one approval, zero review threads). Master merged into the branch to clear the `behind` state.

* `Artemis` (`main`):
  * **ORIONIQ-1700** (#368, ralongit) — Custom API integration (`custom-api`) gets its own connect form (host, No auth / Bearer / API key in header or query / Basic auth, health-check path). Shown only to accounts with the `oiq-custom-api` flag. **No doc change** while flag-gated. Recheck when the flag is removed: `integrations.md` auth methods table and catalog categories would need Custom API, its auth choices and the host rules.
  * **ORIONIQ-1716** (#385) and **ORIONIQ-1714** (#377) — free-trial analytics events and trial notices in channel deliveries. Same `oiq-marketplace-free-trial` flag as #371 and #372. **No doc change.**
  * #384 (list row animation), #389 (tables separator fix, amir-noyman), #386 (vendor refresh bot). Design system or internal. **No doc change.**
* `OIQ-AI-service` (`main`) — **#453** (ralongit, ORIONIQ-1700, ORIONIQ-1219, ORIONIQ-1547): customer hosts per account (`CUSTOMER_HOSTS_ACCOUNT_IDS`), configurable auth type, response caps, per-account connection test rate limit from the manifest (`rateLimit`), `none` auth. Account-gated backend work behind the same Custom API switch. **No doc change**, same recheck condition as #368.
* `oiq-resources` (`main`) — **#107** (ralongit): `custom-api` integration manifest and skill. Non-GET calls go through `execute_api_write`. Same flag. **No doc change.**
* `gaia-hermes-ws` (`master`) — 3 commits (restore UI, SIEM summary dashboard, Firefox chart performance). Out of OrionIQ scope.

No screenshots marked for documentation use. No new assignees (ralongit and Gavriel-M are already assigned; amir-noyman's commit is out of scope). No Slack message: no doc content change landed.

Pattern: an account-gated feature (flag or account list) is logged and rechecked, not documented, until it is generally available. Custom API now joins the free-trial and `agentDocs` recheck list.

### 2026-10-02 — daily scan (since 2026-10-01 06:00)

PR #968 has no unresolved reviewer threads (one approval, zero review threads).

* `Artemis` (`main`):
  * **ORIONIQ-436, ORIONIQ-1691** (#365, ralongit) — Data sources now shows for API, Alert and Deployment agents (optional there, still required for scheduled). v2 alert AI-analysis agents are seeded with the alert's accounts, editable, and fall back to the alert's own when cleared. **Documented** in `create-agent.md` > Data Sources.
  * #392, #394, #399 (Gavriel-M, ORIONIQ-1737, 1740, 1744): rail animation, animated OrionIQ mark, relative times in chat. Visual polish. **No doc change.**
  * #390 (Gavriel-M, ORIONIQ-1716): free-trial UI events. Behind `oiq-marketplace-free-trial`. **No doc change.**
* `OIQ-AI-service`, `oiq-resources` — no commits.
* `gaia-hermes-ws` — 2 commits (APPZ-3345, APPZ-3433, AI Observability run hydration and conversation parsing). Out of OrionIQ scope.

No screenshots marked for documentation use. Assignees already include ralongit and Gavriel-M.

### 2026-10-03 — daily scan (since 2026-10-02 06:00), no doc changes

* `Artemis`, `OIQ-AI-service` — no commits.
* `oiq-resources` — #110 and #111 (ralongit): PostHog integration gets a gated write surface (`enableWrite`), more read operations, a new icon, and guide fixes for the insight query format. Catalog depth only, and PostHog is not named anywhere in this repo. **No doc change.**
* `gaia-hermes-ws` — #17152 (APPZ-3451): Unified Dashboards use the legacy searchable-accounts endpoint. Dashboards are not OrionIQ. Out of scope.

No screenshots marked for documentation use. Assignees unchanged.

### 2026-10-04 — daily scan (since 2026-10-03 06:00), no doc changes

* `Artemis` — #397, #398, #400, #401 (Gavriel-M), plus the automated version PR #403.
  * #397 (ORIONIQ-1742): marketplace free trial is stored on the agent (`freeTrialState`, `freeRunsLeftAfter`) instead of reading `oiq-marketplace-free-trial` per run. Still behind the flag, internal testing only. **No doc change.** Recheck the free-trial and run-history API fields when the flag is generally available.
  * #398, #400, #401 (ORIONIQ-1745, 1746, 1747): greeting removed from the first chat message, new user message pinned to the top, `TravellingLayer` design system component. Visual polish. **No doc change.**
* `OIQ-AI-service`, `gaia-hermes-ws`, `oiq-resources` — no commits.

No screenshots marked for documentation use. Assignees unchanged.

### 2026-10-05 — daily scan (since 2026-10-04 06:00), no doc changes

* `gaia-hermes-ws` — #17159 (RoyiSitbon, ORIONIQ-1756) deletes the `app-ai` service. gaia callers move to `/orioniq-be/*` directly and the rewrite shim is removed. The customer API (`/v2/ai-agent/...`) is unchanged and `api.md` uses `<<API-URL>>`, so **no doc change now.** The PR's own checklist says the `AI/LEGACY_REDIRECT` drain and the config repoints must finish first. **Recheck the 307 redirect note in `api.md` once the deletion is deployed**, and remove it if redirects no longer occur.
  * #17140 (APPZ-3432) and #17139 (APPZ-3434): Unified Dashboards and K8s 360. Out of OrionIQ scope.
* `Artemis` — #412 (RoyiSitbon, ORIONIQ-1756) makes `orioniq-be` serve the legacy `/v2/incoming-webhooks/*` path used by existing Datadog and New Relic webhook URLs, and drops the `oiq-artemis-be` branching. Compatibility for existing URLs. Webhook triggers are not documented here. **No doc change.**
  * #409 (RoyiSitbon): alerts list filter moves to the URL. UI behavior only.
  * #404, #402 (Gavriel-M, ORIONIQ-1749, 1752): chat fade-in and thinking card fixes. Visual polish.
  * #410 (CI smoke), #370 (tests), version PRs #417, #418, #423: internal.
* `OIQ-AI-service` — #509 (yotamloe, ORIONIQ-1741): Agent Builder prompt now allows read grants on `ACCOUNT.md`. Prompt wording fix. **No doc change.**
* `oiq-resources` — no commits.

No screenshots marked for documentation use. Assignees unchanged (RoyiSitbon, yotamloe, Gavriel-M already assigned).

### 2026-10-06 - daily scan (since 2026-10-05 06:00), no doc changes

* `Artemis` - #388 (Gavriel-M, ORIONIQ-1730) moves public API auth to the gateway. Only API tokens are accepted on the public routes, and anything else returns `401` "Missing or invalid API token". This matches the `401` note already in `api.md`. **No doc change.**
  * #421, #422 (galangel, ORIONIQ-1657): the server builds the run handoff, and the UI continues a run in chat from it. Internal UI and BFF flow, not a public route. No doc change.
  * #356, #437 (RoyiSitbon, ORIONIQ-1687): the alert-triggered run names the group that tripped a group-by alert. Run input wording only. No doc change.
  * #330 (galangel): models stop shipping the investigation strategy to clients. Internal. #408, #420, #391, #393, #352, #424, #425, #192: UI and design system polish. Version PRs: internal.
* `OIQ-AI-service` - #480, #486 (kevkle, ORIONIQ-1628, 1671, 1581): RCA/OIHV profile internals (log catalog, incident report in the hypothesize bundle, onset ladder removal) and Bedrock pricing rows. No customer-facing route or schema. No doc change.
* `gaia-hermes-ws` - #17085 (Gavriel-M, ORIONIQ-1661): admin AI settings write sends the consolidated `aiEnabled`. Already described in `ai-settings.md`. #17138, #17157: gateway fake and analytics event. Internal. #17149, #17150, #17161, #17162: out of OrionIQ scope.
* `oiq-resources` - no commits.

No screenshots marked for documentation use. Assignees updated to add galangel and kevkle.

### 2026-10-07 - daily scan (since 2026-10-06 06:09), doc changes made

* `Artemis` - #335 (ralongit): **Allow Logz.io API access** now defaults to off for new agents and templates, is saved only when the checkbox was offered, and shows a notice when connections fail to load. A template's `spec.enableInternalIntegrations` reaches the agent form. Added to `create-agent.md` Data Sources. The checkbox was not documented before.
  * #411 (Gavriel-M, ORIONIQ-1759): an integration added in the current edit must be connected before the agent saves. `unreachable` only warns, saved references never block, and Select all appends. Added to `create-agent.md` Integrations. The server does not enforce this yet (ORIONIQ-1762).
  * #442 (RoyiSitbon, ORIONIQ-1687): group-by alert samples left out of the run message. Run input wording. No doc change.
  * #413 (ralongit, ORIONIQ-1763): markdown links open in a new tab, empty runbook no longer shows "null". Polish. #450, #444, #415, #414, #405, #419, #434 and version PR #441: UI polish and tests. No doc change.
* `gaia-hermes-ws` - #17171 (Gavriel-M, ORIONIQ-1750): Open 360 drawer adopts the living mark. Visual only. Other commits (APPZ-3486, 3435, 3464, 3452, 3437) are out of OrionIQ scope.
* `OIQ-AI-service`, `oiq-resources` - no commits.

No screenshots marked for documentation use. Assignees unchanged.

### 2026-10-08 - daily scan (since 2026-10-07 06:09), no doc changes

* `Artemis` - #451, #453 (RoyiSitbon, ORIONIQ-1782): `orioniq-be` serves a Swagger UI for every endpoint, and Swagger calls public routes with `X-API-TOKEN`. Developer tooling on the service, no route or schema change. No doc change. Recheck `api.md` if the Swagger UI is announced to customers.
  * #447, #448 (galangel, ORIONIQ-1776): welcome survey served as typed questions from the memory feature and rendered by question type. Not covered in `memory.md` today. No doc change until the survey is described as a customer feature.
  * #446 (Gavriel-M, ORIONIQ-1753): live thinking card starts collapsed. #455 (galangel, ORIONIQ-1791): RCA finding prefixes shown as chips. UI polish. No doc change.
* `OIQ-AI-service` - #514 (yotamloe, ORIONIQ-1772): `agentDocs` can grant `lessons` (contract 3.12.0, additive, App-AI facing) and Agent Builder keeps the grant across edit turns. Internal contract. #519 (kevkle, ORIONIQ-1785): runtime agents move to Sonnet 5.5. Model internals. No doc change.
* `oiq-resources` - #113 (Gavriel-M, ORIONIQ-1786): `spec.knowledgeBase.accountDocs.files` is now configurable on every active marketplace template, so account docs a user attaches are kept on save. Account docs are not documented in `create-agent.md` or `marketplace.md`. No doc change until the feature is described there.
* `gaia-hermes-ws` - APPZ-3375, 3313, 3457, 3397, 3472: consumption, load performance, internal dashboards and AI Observability. Out of OrionIQ scope.

No unresolved reviewer comments on the PR. No screenshots marked for documentation use. Assignees unchanged.

### 2026-10-09 - daily scan (since 2026-10-08 06:09), doc changes made

* `Artemis` - #416 (Gavriel-M, ORIONIQ-1419): Marketplace agents are activated from a setup dialog in the template preview, replacing the chat builder path. The agent is created switched on with learning off, the card and preview show an active agent count linking to the Agents Hub, and `orioniq-be` skips free-trial enrollment for agents created off. Rewrote the install section of `marketplace.md` as **Activate an agent template**. The old text still said **Install**, which no longer exists. Source of wording: `Marketplace/constants.ts` (`ACTIVATION_MESSAGES`).
  * #457 (Gavriel-M, ORIONIQ-1796): **Open in Agents Hub** after activation filters the hub by the agent type. Covered in the same section.
  * #462 (ralongit, ORIONIQ-1798): saving an RCA system agent now keeps nested configurable paths such as the account docs file. Account docs are still not documented. No doc change.
  * Version PRs #459, #445 and vendor refresh #443: internal.
* `gaia-hermes-ws` - ORIONIQ-1794 (Gavriel-M): analytics event registration. Internal. #17182, #17164, #17172, #17178: out of OrionIQ scope.
* `OIQ-AI-service`, `oiq-resources` - no commits.

Open question for the owner: `marketplace.md` still says **+ Create New Agent**, while the vocabulary table says **Build an Agent**. Not changed, since the Marketplace page copy was not verified this run.

No unresolved reviewer comments on the PR. No screenshots marked for documentation use. Assignees unchanged.

### 2026-10-12 - daily scan (since 2026-10-11 06:09), no doc changes

* `Artemis` - #460, #461 (Gavriel-M, ORIONIQ-1794): a **Keep running after the free runs** checkbox on marketplace agents, so an agent moves from its free trial to paid instead of switching off. Gated by the `oiqMarketplaceFreeTrial` flag and visible only to users who can see pricing. The free-trial feature is not documented anywhere in `docs/user-guide/orioniq/`, so there is nothing to extend. Add it with the free-trial feature when that is described.
  * #466 (Gavriel-M, ORIONIQ-1809): the Agents Hub opens every agent on its **Agent details** form instead of the chat builder. `agents-hub.md` says "open the agent's details" and "configuration", which already matches. No doc change.
  * #458 (Gavriel-M, ORIONIQ-1795): a partial agent update keeps the marketplace agent's spec. Bug fix. #467: page-header layout fix.
* `gaia-hermes-ws` - #17195, #17185, #17192: finance console, SIEM Lucene editor, date picker colors. Out of OrionIQ scope.
* `OIQ-AI-service`, `oiq-resources` - no commits.

No unresolved reviewer comments on the PR. No screenshots marked for documentation use. Assignees unchanged.

### 2026-10-14 - daily scan (since 2026-10-13 06:09), doc changes made

* `Artemis` - #476 (Gavriel-M, ORIONIQ-1823): the `oiq-marketplace-free-trial` flag is removed, so the free trial is on for every account. Closes the open item from 2026-10-12. Added a **Free trial** section to `marketplace.md`. Source of wording: `AgentCommon/constants.ts` (`FREE_TRIAL_MESSAGES`) and `free-trial.util.ts`. The free run count and per-run price are template and Consul data, so the section does not quote them.
  * #438 (yotamloe, ORIONIQ-1433, ORIONIQ-1772): agent memory, with a Memory **Agent docs** tab and a "Remember between runs" toggle in the agent editor. Not documented. Real memory still needs the per-account `oiq-agent-docs` flag and ai-service 3.12.0 in the region, so it is a staged rollout. Revisit when the flag is removed. `memory.md` stays accurate for account and user documents.
  * #473 and #475 (Gavriel-M, ORIONIQ-1811): `GET /orioniq-be/integrations/connection-options` and an `agentConfig` body on `PUT /agents/alert/:alertId/rca`. Session routes for the Open 360 alert form. No gaia UI has merged yet, so nothing is customer-visible. Not part of the public `/v2` API, so `api.md` is unchanged. Revisit when the alert form change lands in `gaia-hermes-ws`.
  * #464, #465 (galangel, ORIONIQ-1793): chat turn context as `turnContext` data. Internal. #478 and its revert #485: filter chip focus, net zero. #481, #479, #480, #482, #463: vendor and release chores.
* `OIQ-AI-service` - #520 (augment770-dev, ORIONIQ-1799): one default date and time format in answers. Prompt behavior, no route or schema change. #523: ECR image build workflow. No doc change.
* `gaia-hermes-ws` - #17196 and #17179 (Unified Dashboards, APPZ-3423 and APPZ-1937), #17191 (fake gateway for local dev). Out of OrionIQ scope.
* `oiq-resources` - no commits.

### 2026-10-15 - daily scan (since 2026-10-14), doc changes made

* `Artemis` - #369 (Gavriel-M, ORIONIQ-1683): new public `POST /v1/orioniq-be/agents/search`, gateway-authenticated with an API token, scoped to the token's own account, `pageSize` capped at 50. It is the first route of the **v1 public URL convention** (`/v1/orioniq-be/<collection>[/:id][/<action>]`); the 12 existing `/v2` endpoints are frozen. Added **List agents** to `api.md`. Source of the field list: the PR body and `public.routes.ts`. Known gap in the endpoint: security-rule agents also show "Logz.io Alert" in `displayName`.
  * #474, #488, #489 (RoyiSitbon): the structured RCA answer renders as a report in the invocation drawer, with stats, a pie chart and named investigators on the Analysis tab. Not documented: no verified copy for the report, and `agents-hub.md` describes the Output tab only in general terms. Revisit with the RCA v2 flag rollout.
  * #487, #486: filter chip focus fix, RUM listener leak. Internal.
* `gaia-hermes-ws` - #17199, #17200 (Gavriel-M, ORIONIQ-1811): the alert and SIEM rule AI Analysis step gets a **Configure your agent** dialog (instructions, output detail, recipients) saved with the alert or rule. It retires the **Configure agent after saving** checkbox, and the hub link is now **Manage in Agents Hub**. Updated the three pages that described the old checkbox: both `configure-alerts-explore.md` twins and `manage-security-rules.md`. The dialog is behind the RCA v2 flag per the PR test plan, and the PR has no screenshots.
  * #17207 (typed swagger, TypeScript bump), #17203 (Span Explorer), #17204 (Unified Dashboards legend): out of OrionIQ scope.
* `OIQ-AI-service` - #528, #522 (kevkle): RCA OIHV loop and deepagent telemetry domain. Internal runtime, no public route or schema change.
* `oiq-resources` - no commits.

Existing PR #975 had no unresolved reviewer comments. No screenshots marked for documentation use. Assignees extended with the authors of the triggering commits.

### 2026-10-16 - daily scan (since 2026-10-15 06:00), doc changes made

* `Artemis` - #501 (Gavriel-M, ORIONIQ-1683): `POST /v1/orioniq-be/agents/search` now honors `sort` (first entry only; fields `name`, `type`, `active`, `createdAt`, `updatedAt`, `lastRun`; bad entry falls back to `createdAt` desc). Added the `sort` rows and example to **List agents** in `api.md`. Source: `agent-search-filters.ts` and the swagger constants.
  * #492 (yotamloe, ORIONIQ-1841): agent builder takes its account from the session. Internal fix. #493 (RoyiSitbon): RCA report moved into `orion-chat`, still no verified copy. #498, #483: version packages.
* `gaia-hermes-ws` - #17217 (RoyiSitbon, ORIONIQ-1833): Open 360 drawer renders the RCA report and the onboarding survey is served by orioniq-be (`/orioniq-be/user-docs/survey`, session route). #17202, #17205, #17206, #17216 (Gavriel-M, ORIONIQ-1811, ORIONIQ-1830, ORIONIQ-1621): integrations picker and form-agnostic RCA agent setup modal, analytics events. Same RCA v2 flag as #17199 and #17200, no screenshots, not documented yet. #17211, #17212, #17214 (APPZ-3491): Swagger for other services, out of scope.
* `OIQ-AI-service` - #525, #521 (galangel): CI image tags and dev-namespace overrides. Internal.
* `oiq-resources` - #115 (Gavriel-M, ORIONIQ-1621): agent memory made configurable in marketplace templates. Still behind the `oiq-agent-docs` flag, not documented. Revisit when the flag is removed.

Existing PR #975 had no unresolved reviewer comments. Appended to its branch. Gavriel-M, RoyiSitbon and galangel are the authors of triggering commits; vicmiletsky's commits were out of scope.

### 2026-10-19 - daily scan (since 2026-10-18 06:00), no doc changes

* `Artemis` - #494 (Gavriel-M, ORIONIQ-1621): agent memory now covers every agent except chat and Alert AI Analysis v1, on by default per run. Still shown only when `memoryAvailable` answers true, which needs the pod-mounted `oiq-agent-docs` flag. Not documented. Revisit when the flag is removed.
* `OIQ-AI-service` - #526 (augment770-dev, ORIONIQ-1827): Haiku 5.5 and named invocation profiles. #529 (yotamloe, ORIONIQ-1486): `@timestamp` rejected in aggregation tools. #532 (ralongit): agents may use the integration writes they hold. Internal runtime and prompt behavior, no public route or schema change.
* `oiq-resources` - #116 to #119 (ralongit, ORIONIQ-1377): fixes to the Alert Digest and Alert Tuning Report templates and the `logzio_api.md` skill (unified alert events filters, log-alert grouping by title, alert links by name). The six tuning patterns and the alert links already match the `marketplace.md` descriptions. No doc change.
* `gaia-hermes-ws` - no commits.

Existing PR #975 had no unresolved reviewer comments and is approved. No screenshots marked for documentation use. Appended the log entry only. Assignees unchanged.

### 2026-10-20 - daily scan (since 2026-10-19 06:00), doc changes made

* `Artemis` - #512 (yotamloe, ORIONIQ-1858): feedback reflections are free. Price $0, no free-usage count, no AI budget check, still recorded as a $0 invocation. Removed the "$1 after 20 free" note in `create-agent.md`.
  * #507 (ralongit, ORIONIQ-1850): Connect modal shows Agent permissions above How to connect and hides the auth-method tile for single-method integrations. `integrations.md` stays accurate. #495, #496 (Gavriel-M, ORIONIQ-1621): shared Memory files on an agent, still behind the memory flag, not documented. #508 (RoyiSitbon): RCA report tidy-up, still no verified copy. #503, #513, #514: internal.
* `oiq-resources` - 9a7ff36 (ralongit): `alert-tuning-report` and `scheduled-error-logs-report` moved from Summary to Detailed. Every template now ships Detailed, so `marketplace.md` says so instead of "Summary by default".
* `gaia-hermes-ws` (`master`) - #17208, #17221 (Gavriel-M, ORIONIQ-1830, 1849): the alerts list AI Analysis cell opens the RCA agent setup dialog directly. Not documented: `triggered-alerts.md` covers the triggered list, and no verified copy exists for the alert configuration list. #17209 (APPZ-3497): AI Observability drilldown, out of scope.
* `OIQ-AI-service` - #536, #527, #533 (kevkle, RoyiSitbon), #535, #534 (augment770-dev): RCA OIHV internals, model construction, smoke-test fake LLM. Internal.

Existing PR #975 had no unresolved reviewer comments. Merged `master` into its branch (it was behind). No screenshots marked for documentation use. Assignees extended with yotamloe and ralongit.

### 2026-10-21 - daily scan (since 2026-10-20 06:09), doc changes made

* `gaia-hermes-ws` - #17224, #17227 (Gavriel-M, ORIONIQ-1849, ORIONIQ-1861): the **Configure your agent** dialog now has a **Data sources** section (alert accounts plus added log or metrics accounts), shows the agent's price per run with free runs left, and no longer has an output detail field. Updated the three pages that list the dialog settings: both `configure-alerts-explore.md` twins and `manage-security-rules.md`. The SIEM page does not mention data sources, since the section only renders when the form passes an alert scope. Source of truth: `RcaAgentSetupSections.tsx` and `rca-agent-setup-price.util.ts`.
  * #17229 (internal legacy dashboard endpoints for support tools), #17228, #17226, #17225, #17215, #17210, #17219: out of OrionIQ scope.
* `oiq-resources` - 8d07ead (ralongit, ORIONIQ-1434): the **Exception Analysis** template ships to `main` (category Incident, weekly by default, requires the Exceptions capability from Logz.io Support). Added a row to the Available templates table in `marketplace.md`. The 2026-10-20 revert and reapply of the same merge is net zero.
* `Artemis` - #504 (Gavriel-M, ORIONIQ-1849): the alert RCA session route accepts data sources. Session route, not part of the public `/v2` API. #497 (Gavriel-M) and #530: memory file usage, still behind the memory flag. #522 (RoyiSitbon): RCA report fixes, still no verified copy. #517, #510, #519, #499: UI colour, avatar, vendor and version chores.
* `OIQ-AI-service` - #544, #543 (kevkle, RoyiSitbon): the OIHV RCA answer contract moves to 5.0.0 with customer status wording, an App-AI contract and not a public OrionIQ route. #524 (yotamloe): memory doc audit events to the gaia audit indexer, off unless configured. #530: kb_delete guard. No doc change.

Existing PR #975 had no unresolved reviewer comments. Merged `master` into its branch. No screenshots marked for documentation use. Assignees already include the authors of the triggering commits.

### 2026-10-23 - daily scan (since 2026-10-22 06:00), doc changes made

* `oiq-resources` - #100 (ralongit, ORIONIQ-1450): the **Log Patterns Analysis** template ships to `main` (category Alerting, weekly by default, daily by editing the message's cadence line). Added a row to the Available templates table in `marketplace.md`. Follow-up commits (#147 and others) only tune the report shape.
  * ORIONIQ-1894 (ralongit): a SigmaHQ keyless integration and a CVE-to-Cloud-SIEM-rule procedure in the `logzio_security_api` skill, with `OIQ-AI-service` #591 adding the `convert_sigma_rule` tool. It is chat and agent behavior on Cloud SIEM tenants with no UI or public route, and OrionIQ for SIEM is still undocumented. Not documented. Revisit with the OrionIQ chat page.
* `Artemis` - #543 (ralongit): Log Patterns Analysis price, label and tag colour. Prices are per-environment config, not documented. #561 (RoyiSitbon): `Custom3` "POC" agent type, free per invocation, behind `oiq-hermes-agent-types`. Not documented while flagged. #556: service-to-service route without a session, internal. #557, #551, #549, #550: UI and body-limit chores.
* `OIQ-AI-service` - #464 (`get_log_patterns` tool, no route), #592 (kevkle, RCA OIHV eligibility), #569 (research sim). Internal.
* `gaia-hermes-ws` - #17235, #17218 (TypeScript and Node upgrades), #17197 (Unified Dashboards trace drilldown). Out of OrionIQ scope.

Existing PR #975 had no unresolved reviewer comments. Merged `master` into its branch. No screenshots marked for documentation use. Assignees already include the authors of the triggering commits.

### 2026-10-26

* `Artemis` - #559, #547, #565, #530, #529 (Gavriel-M, ORIONIQ-1876, 1869, 1877, 1868, 1870): marketplace card Data and Trigger tags, per-account template price, template-locked "All settings" form and required Triage runbook, Deployment trigger no longer offered, whole-hour schedules and local weekly day, 191-character name and description limit. Updated `marketplace.md` and `create-agent.md`. The create-agent and marketplace routes are not in the public `api.md`, so their new 400/404/503 shapes are not documented. #528, #552, #553, #571: design system and base image chores.
* `oiq-resources` - #143, #145 (ralongit): agent skill text for CVE research and SIEM rule guards. No UI or public route. Not documented.
* `OIQ-AI-service`, `gaia-hermes-ws` - no commits in the window.
* PR #975 had no unresolved comments. Commits for this run were pushed to its existing branch `claude/gracious-thompson-n77ck0`, not the session branch.

## Run notes

* 2026-10-27: The in-app API reference (`api-endpoints.ts`) now lists lessons and agents search. `api.md` mirrors both. Schedule validation and `schedule.tz` (ORIONIQ-1880) are documented in one line on the Schedule row of `create-agent.md`, since `POST` and `PUT /orioniq-be/agents` are not on the public API page.

## Run notes

* **2026-10-29:** Artemis #570 deleted the Marketplace preview and activation dialog ("All settings" included) and replaced it with the guided Review, Set up, and Done flow. Its notes live in `apps/orioniq/CLAUDE.md` under "Guided activation"; the file is about 250 KB, so fetch it to disk and read that section only. Artemis #575 made `POST /v2/orioniq-be/ai-agent/:agentId` return `404` for an agent the caller's account can't access.
* The existing agent PR is reused until it merges; its description is rewritten on every run.

### 2026-10-30

* `Artemis` - #610 (RoyiSitbon): the run Input tab is now sections (Request, This Run, Agent Configuration, Identifiers) with a Formatted and JSON switch. Updated `agents-hub.md`, using `InputDetailsTab.tsx` for the labels. #137 (ralongit, ORIONIQ-1385): contextual recommendations served by `orioniq-be`. UI surface with no verified copy and a `/recommendations` route used by the apps, not public. #628, #599, #579, #580: analytics and surface groundwork, no doc change.
* `OIQ-AI-service` - #437 and follow-ups: the `/recommendations` contract (5.3.0), an App-AI contract, not public. #631 registers gaia's chat drawer surfaces.
* `gaia-hermes-ws` - #17273 (APPZ-3650): agent-created SIEM events (`source` Agent) in Event Management, no "Investigate in Explore" for them. Not documented: no existing page names that action and the backend (gaia-full#17641) is unverified here. Revisit with OrionIQ for SIEM. #17292 analytics events, #17291 package bump, #17272 MCP metrics accounts (not OrionIQ).
* `oiq-resources` - #156 (augment770-dev, ORIONIQ-1943): a Create a Security Event section in the `logzio` SIEM skill, agent behavior with no UI. #152, #155: broadcast recommendations authored here, internal.
* PR #975 had no unresolved comments. Commits go to its existing branch `claude/gracious-thompson-n77ck0`.

### 2026-11-03

* `Artemis` - #646 (RoyiSitbon, ORIONIQ-1957) and `gaia-hermes-ws` #17313: turning RCA off now switches the alert's v2 agent off and keeps its settings and run history, and deleting an alert or rule removes its agents (new session route `DELETE /orioniq-be/agents/alert/:alertId/rca`). Replaced the "removes the agent and its settings" sentence on both `configure-alerts-explore.md` twins and `manage-security-rules.md`. Session route, not in `api.md`.
  * #643, #645, #649 (ralongit, ORIONIQ-1954, 1955, 1956): SecurityRulesManagement, SocTriage and CveAnalyzer agent types registered. Their templates are not on `oiq-resources` `main` yet, so not documented. Revisit when they ship to `main`.
  * #642 and `OIQ-AI-service` #641, `gaia-hermes-ws` #17312 (ORIONIQ-1385): new-chat recommendation card, integration categories, "For you" rejections. Internal contract, still no verified copy. #644: placeholder colour fix.
* `oiq-resources` - #181 (ralongit): keyless Tor exit list integration. Added it to the **None** auth examples in `integrations.md`. #175: Exception Analysis memory switch, behind the memory flag. #168, #170 and follow-ups: Alert Digest and Alert Tuning Report link and coverage fixes, already in line with `marketplace.md`. #172, #177, #180: skill guide fixes, agent behavior only.
* `gaia-hermes-ws` - #17315 (Gavriel-M, ORIONIQ-1963): chat drawer offered on AI sub-pages, no verified copy. #17314: package bump. Other commits (APM, tracing, React 19, Nx cache, dashboards) are out of scope.
* `OIQ-AI-service` - #629 scheduler docs, internal.

### 2026-11-04

* `oiq-resources` - Security Rules Management, CVE Analyzer and SOC Triage shipped to `main` (#187, #189, #192, #194 to #201, ralongit), along with the `workspaces` and `writes` template fields. Closes the open item from 2026-11-03. Added three rows and a **Cloud SIEM agents** section to `marketplace.md`. Source of wording: the `display` blocks and guidelines in the three template JSON files. The Shodan date filter note (#184) and the SOC Triage runbook copy are covered by the same section.
* `Artemis` - #648 (ralongit, ORIONIQ-1953): templates carry a workspace, and **Before you start** says "This agent needs a Cloud SIEM account. Switch to Cloud SIEM to set it up." in the other workspace. Documented in the same section. #662 (Gavriel-M, ORIONIQ-1989): the after-free-runs choice for RCA agents and a paused-agent guard, which the existing **After the free runs** text already covers. #663, #660, #661, #664, #657, #658, #656: UI, design system and release chores.
* `OIQ-AI-service` - #644 (augment770-dev, ORIONIQ-1980): the generic LMDA profile returns a markdown answer again, restoring the previous behavior, so no doc change. #647 (galangel): a mobile new-chat recommendation card, internal contract, not documented.
* `gaia-hermes-ws` - #17321, #17322 (Gavriel-M, ORIONIQ-1992): RCA banner billing note and shared save hook, no verified copy. Other commits are out of OrionIQ scope.
* PR #975 had no unresolved comments. Commits go to its existing branch `claude/gracious-thompson-n77ck0`.

### 2026-11-05

* `Artemis` - #674 (Gavriel-M, ORIONIQ-2012): a new agent from a template starts with **Keep running** selected, so the after-free-runs default flipped from Turn off. #671 (ORIONIQ-2011): the choice is offered only on Marketplace agents. #673 (ORIONIQ-2000) and `gaia-hermes-ws` #17344 (ORIONIQ-2002): the Integrations page is titled **Connectors** and sits under **AI Agents > AI Connectors** in Open 360 and Cloud SIEM. Updated `marketplace.md` and `integrations.md`.
* `oiq-resources` - #193 (ralongit): CVE Sweep template, Open 360, read-only. Added a row and a note to `marketplace.md`. The Open 360 keyless-lookup fix (`OIQ-AI-service` #653) means a run needs no connection to read those public hosts, but the template still lists the integrations as a prerequisite, so the page says they need no credentials and does not claim a connection is optional. #207 and the earlier SOC Triage, CVE Analyzer and Security Rules Management copy and guideline fixes: agent behavior only, no change.
* Not documented: `OIQ-AI-service` #646 (OIHV answer contract 7.0.0, RCA report sections), `Artemis` #681 (RCA report layout), #650 and `Artemis` #680 (`POST /recommendations/reset`, used by OrionIQ Mobile), `gaia-hermes-ws` #17347 (New tags on Home and AI Agents), #17343 (surfaces hidden when AI is off, already stated by the AI usage switch), and #642 (scheduler fetch). Internal contracts or no verified copy.
* PR #975 had no unresolved comments. Commits go to its existing branch `claude/gracious-thompson-n77ck0`.

### 2026-11-06

* `oiq-resources` - CVE Analyzer, Security Rules Management and CVE Sweep now default to a daily schedule (#215, #219, #230, ralongit). CVE Analyzer and CVE Sweep read the last 90 days of CVEs against the last day of logs and metrics. Updated the three rows in `marketplace.md`, checked against the `display.howItWorks` text in the template JSON. #217, #223, #227, #232, #234: report layout, next steps, noise bound and keyless lookups, agent behavior only.
* `Artemis` / `OIQ-AI-service` / `oiq-resources` - #692, #701, #704, `OIQ-AI-service` #654, `oiq-resources` #213: a Custom API connection test can POST with no body, and only a 2xx counts as connected. No page here documents per-connector health checks, so no change. #691 registers the AttackSimulator agent type, but no template is on `oiq-resources` `main`, so not documented. #688, #689, #704, #693 and the `gaia-hermes-ws` ORIONIQ-2027, 2041, 2046, 2047, 2050 commits: chat page, agent drawer, loader and entry-point gating, no verified copy. `OIQ-AI-service` #649: account names in agent prompts, internal.
* PR #975 had no unresolved comments. Commits go to its existing branch `claude/gracious-thompson-n77ck0`.

### 2026-11-09

* `oiq-resources` - CVE Sweep now defaults to weekly, Monday at 08:00 (#240, ralongit). Its logs and metrics window is the last 7 days, the CVE window stays 90 days. Changed the Schedule cell of the CVE Sweep row in `marketplace.md` from Daily to Weekly. The same PR's Shodan CVEDB 15-day slicing is agent internals, not documented.
* `OIQ-AI-service` #612 and #658 (augment770-dev, kevkle): `mode` (reactive, deliberate, analytical, thorough) on `/oiq-bot` and `/ai-agent` spec, with legacy fast/advanced ignored. These are the internal ai-service endpoints, not the public `/v2/ai-agent` routes in `api.md`, so no change.
* `Artemis` (#711, #713, #714, #715, #717, #718, #719, #721) and `gaia-hermes-ws` (ORIONIQ-1984, 2054, 2058, 2064, 2066): UI, sidenav and tooling changes with no verified copy or public API change. Not documented.
* PR #975 had no unresolved comments. Commits go to its existing branch `claude/gracious-thompson-n77ck0`.

### 2026-11-09 - review round on PR #975

* ralongit asked to drop the **Cloud SIEM agents** section from `marketplace.md`. It restated what the Available templates table and the in-product cards already say (Cloud SIEM only, Open 360 only, the runbook requirement). Removed it. Lesson: a per-template caveat goes in the table row, not in a separate section that repeats the row.

### 2026-11-10

* `oiq-resources` - #244 (ralongit, ORIONIQ-2075): Cloud SIEM removed Logz.io metrics, so CVE Analyzer, Security Rules Management and SOC Triage run as `log_agent` and read no metrics. Removed "and metrics" from the CVE Analyzer row in `marketplace.md`. CVE Sweep (Open 360) still reads metrics. The Security Rules Management and SOC Triage rows never mentioned metrics. `Artemis` #733 is the matching backend change.
* Not documented: CVE Analyzer, Security Rules Management and CVE Sweep 15-day Shodan slicing, run budgets and report layout (#250, #251, #252, agent internals); Attack Simulator marks (`oiq_simulation`) ignored by the Cloud SIEM agents (#248, no Attack Simulator page exists); the CVSS v4 score floor (#242, agent internals); `Artemis` #666 Security Rules Digest and Tuning reports (staging-only per the commit message); `Artemis` #654 and #737 RCA 2.0 top ARR campaign (account-targeted campaign, no general doc surface); `OIQ-AI-service` #651, #652, #660 (health probe, checkpoint pool, SSRF exempt hosts, internal ops); `gaia-hermes-ws` APPZ-3552 and APPZ-3715 (APM and public API tokens, not OrionIQ). The rest are `Artemis` design system and OrionIQ-in-Open-360 UI changes with no verified copy.
* PR #975 had no unresolved comments. Commits go to its existing branch `claude/gracious-thompson-n77ck0`.


### 2026-11-11

* `oiq-resources` - a34f578 (ralongit): **Security Rules Digest Report** and **Security Rules Tuning Report** reached `main` (Cloud SIEM, Detection, weekly, Monday 08:00, read-only), and `Artemis` #666 registered both agent types. Added two rows to `marketplace.md`, from the `display` blocks of the two template JSON files. Still on `main` at the end of the window, unlike the earlier same-day reverts. The other commits (CVE Analyzer v26 to v38, Security Rules Management v26 to v35, SOC Triage v18 to v24, CVE Sweep v10, report tables and Simplified Technical English) are agent behavior and report layout. No change.
* `Artemis` - #752 and #761 (RoyiSitbon, ORIONIQ-2082): the Agents Hub **Cost** column is now **Free/Billed** and names no price, and Usage & Performance dropped **Invocation Cost**. `agents-hub.md` still said **Invocation Cost**, so the row is replaced and the table follows the code's column order (Activation and Free/Billed after Created By). Removed the row from `usage-performance.md` and renamed the column in `marketplace.md`. The Capping modal now renders the Settings panel, which `agents-hub.md` already says. Source of wording: `FREE_OR_BILLED_LABEL` in `packages/orioniq/src/domain/agent-definitions/constants.ts`.
  * #749 (ralongit, ORIONIQ-2075): in Cloud SIEM the Logz.io card has no Metrics scope and a deep agent needs only logs. One sentence added to Data Sources in `create-agent.md`.
  * #758 (Gavriel-M, ORIONIQ-2067): `rootCauseStatus` on agent-run search. Session route, not in `api.md`. No change. #755, #756, #759 (chat Past conversations, agent drawer): chat UI, no page yet. #746 and the RCA campaign report: internal.
* `gaia-hermes-ws` - #17392 (RoyiSitbon, ORIONIQ-2082): **Configure your agent** shows free runs and a Marketplace link instead of a price per run. Updated both `configure-alerts-explore.md` twins and `manage-security-rules.md`. #17384 (Agents Hub in Open 360 behind `orioniq-agents-section`), #17385, #17389 (package bumps), #17387 (logger): no change. APPZ commits are out of scope.
* `OIQ-AI-service` - #661, #531 (yotamloe, augment770-dev): workload identity and agent scratchpad internals. No change.
* Pattern: pricing moved out of the product's tables and dialogs and into the Marketplace. When a doc page states a price per run, check whether the surface still shows one.
* PR #975 had no unresolved comments. Commits go to its existing branch `claude/gracious-thompson-n77ck0`.

### 2026-11-12

* `Artemis` - #774 (Gavriel-M, ORIONIQ-2093): Alert AI Analysis (auto-rca) gets **View details** like every card, and its dialog is Review alone: no Stepper, a **Close** button, and a **Runs on your alerts** notice with **Go to alerts** (or **Go to rules** in Cloud SIEM). The **Installed** card state is gone, and the active-agents badge caps at 99+. Added an exception paragraph under **Activate an agent template** in `marketplace.md`. Source of wording: `GUIDED_ACTIVATION_MESSAGES` in `Marketplace/GuidedActivation/constants.ts`.
  * #764 (ralongit, ORIONIQ-2075): the card's Data tag follows the workspace's data lanes, so a Cloud SIEM deep agent is tagged Logs, and the Review step shows the card's tags. One sentence added to the tags paragraph in `marketplace.md`.
  * #545 (ralongit, ORIONIQ-1857) and `OIQ-AI-service` #570: the `oiq-custom-api` flag is gone, so the **Custom API** integration shows for every account, and customer hosts are gated by `oiq-backend-customer-hosts` only. Added a **Connect your own API** subsection to `integrations.md` from the `custom-api.json` manifest's labels and help text. The backend flag is an operator switch and is not documented.
  * Not documented: #760 (recent invocations beside the embedded chat, no chat page yet), #773 (Feedback Coverage chip colour), #770 (campaign report to Slack, internal), #775 and the version PRs.
* `oiq-resources` - #285, #286, #287 (ralongit): CVE Analyzer v39, CVE Sweep v11, Alert Digest and Alert Tuning Report v4. Report shape and guidelines only, no `display` text changed. No change.
* `gaia-hermes-ws` - fa4e0e21 (Gavriel-M, ORIONIQ-2097): the disabled header AI button no longer says Coming soon, which no page mentions. 04125e2d (ORIONIQ-2096): internal admin menu. APPZ commits are out of scope.
* `OIQ-AI-service` - #666: account names in the agent prompt, internal.
* Pattern: a manifest's `label` and `helpText` are product-approved copy for a connect form. When an integration stops being flag-gated, document its fields from the manifest, not from the UI code.
* PR #975 had no unresolved comments. Commits go to its existing branch `claude/gracious-thompson-n77ck0`.

### 2026-11-13

* `Artemis` #782 and `oiq-resources` cbe706c, #289 to #293 (ralongit): **Vulnerability Threat Sweep** (`VulnerabilityThreatSweep`) replaces **CVE Sweep** (`CveSweep`). `cve-sweep.json` is deleted and `vulnerability-threat-sweep.json` (v19) is on `main`, Open 360 only, weekly, read-only. Replaced the CVE Sweep row in `marketplace.md` from the new template's `display` text. Agents installed as `CveSweep` keep the old type and must be activated again from the new template, so the row says so.
* `Artemis` #777 (Gavriel-M, ORIONIQ-2094): $ prices show only on the Marketplace. The Agents Hub tooltips, the keep-running label and the billing consents name no amount, and the consent links "See pricing in the Marketplace." Added one sentence to the Free trial section of `marketplace.md`. `agents-hub.md` already points to the Marketplace for prices.
* Not documented:
  * `Artemis` #725 (ralongit): Custom API **Expected response** fields (Expected status, Response field, Field equals). They appear only once `custom-api.json` declares the configs, and it does not yet on `oiq-resources` `main`; the probe change (`OIQ-AI-service` #657) is not merged. Add them to the **Connect your own API** subsection of `integrations.md` when both land. Wording: `CustomApiFields.tsx`.
  * `Artemis` #765: the "Before you start" notice shows only unmet checks. The notice is not described in `marketplace.md`.
  * `Artemis` #783, #784, #724, #750, #772, #779, #780, #554 and version PR #771: RCA campaign banner, billing, recommendation scores, staging host, chat and drawer UI. No customer doc surface.
  * `gaia-hermes-ws` #17401, #17412 (Gavriel-M, ORIONIQ-2088, 2100): RCA setup banner and Agent created toast in Open 360, behind the OrionIQ pages rollout. #17323, #17420: analytics and a package bump. APPZ commits are out of scope.
  * `OIQ-AI-service` #645 (recommendations), #672 (AgentCore release CI): internal.
* Pattern: a UI change gated on a manifest config ships before the config does. Check `oiq-resources` `main` for the config before documenting the fields.
* PR #975 had no unresolved comments. Commits go to its existing branch `claude/gracious-thompson-n77ck0`.

### 2026-11-14

* `Artemis`, `OIQ-AI-service`, `oiq-resources` - no commits since the 2026-11-13 run. The newest heads (#784, #672, #293) are already logged above.
* `gaia-hermes-ws` - 8 commits, all APPZ: MCP read-only metrics dashboard tools (APPZ-3429, the general Logz.io MCP server), API tokens resolving tracing and metrics accounts (APPZ-3750), APM services inventory and Kubernetes layers (APPZ-3615, 3559), K8s 360 log search (APPZ-3614), SIEM Explore new-tab menu (APPZ-3765) and AI Observability workflow fields (APPZ-3724). No file under an OrionIQ, `app-ai` or AI Analysis path. Out of scope.
* No doc change, no new assignee, no Slack message. PR #975 had no unresolved comments. Commits go to its existing branch `claude/gracious-thompson-n77ck0`.

### 2026-11-15

* `Artemis` #792 (galangel): OrionIQ Mobile push notifications reach Android through Firebase Cloud Messaging. `POST /orioniq-be/user/devices` accepts `platform: "android"`. It is a signed-in user route (`401` with no user), not an `X-API-TOKEN` public route, and the mobile app has no page here (see Known gaps). No doc change. Add Android next to iOS when mobile push notifications get a page.
* `OIQ-AI-service`, `gaia-hermes-ws`, `oiq-resources` - no commits since the 2026-11-14 run.
* No doc change, no new assignee (galangel already assigned), no Slack message. PR #975 had no unresolved comments. Commits go to its existing branch `claude/gracious-thompson-n77ck0`.

### 2026-11-16

* `oiq-resources` f8901c5, 176d030 and `Artemis` #797 (ralongit): **Security Rules Management** is removed from `main` (ba6ee93) and eight threat-category templates replace it: Identity Threat Hunter, Malicious Command Hunter, DDoS Detector, Data Exfiltration Hunter, Privilege Escalation Hunter, Security Control Tampering Detector, Malware and C2 Analyst, Cloud Sabotage and Cryptojacking Detector. All Cloud SIEM, Detection, daily, `writes: securityRules`. **CVE Analyzer** is relabelled **CVE Analyst** (type `CveAnalyzer` kept). Their rules carry `orioniq-ai-authored`. Replaced the SRM row with eight rows and added a short **Security rule agents** section in `marketplace.md` for what the nine rows share (write access, the tag). The names went through two renames and a revert on 2026-11-15 before settling; both halves (template + Artemis label/price) are on `main`.
* `oiq-resources` #312 (ralongit, ORIONIQ-2124): Cloud SIEM copies of RCA, Exception Analysis, Log Patterns Analysis, Log Distribution Monitor and Error Logs Analysis (`Security*` agent types), and the originals plus Incident Triage now `open360` only. **Not documented yet**: merged an hour before this run, and `Artemis` `main` has no `SecurityRCA` / `Security*` label or price yet (the half #797 supplied for the threat agents). Recheck next run: if both halves are on `main`, add the five rows and mark the six originals Open 360 only.
* `OIQ-AI-service` #657 (ralongit): the connection test honours an expected response. With `custom-api.json` declaring the configs (dff7fdd) and `Artemis` #725's fields, all halves are live. Added **Expected status**, **Response field**, **Field equals** to **Connect your own API** in `integrations.md` from the manifest `helpText`. Closes the 2026-11-13 follow-up.
* Not documented: `Artemis` #637 (template locked fields kept on agent update, backend fix), #793, #795 (Android push, no mobile page), version PRs; `OIQ-AI-service` #655 (RCA onset anchoring), #673 (CI); `gaia-hermes-ws` #17378 (no metrics accounts in a Security session's RCA data sources, `manage-security-rules.md` never described that picker); `oiq-resources` #309 (20 security integrations, catalog data, not listed per integration here).
* Pattern: when several templates share a requirement, put it once in a section and keep each row to what is unique. The 2026-11-09 review objected only to a section that repeated the rows.
* PR #975 was merged on 2026-11-15, so this run opened PR #991 on `claude/gracious-thompson-wgh1am`, assigned ralongit and galangel. Lesson: check the agent PR's state (open, not merged) before committing to its branch; a push to a merged PR's branch reaches nobody.

### 2026-11-17

* `Artemis` #801 (ralongit, ORIONIQ-2124): the Marketplace groups templates into **Open 360** and **Cloud SIEM** sections by each template's `workspaces`, the viewer's workspace first. The Coming Soon section, its placeholder cards, **Add to Wish List**, and the Deployment and Compliance category chips are gone (`CATEGORIES` in `marketplace.data.ts` is All, Incident, Detection, Alerting, Performance). Labels and prices for the `Security*` copy types landed in the same PR, which closes the 2026-11-16 recheck. Updated `marketplace.md`: categories table, a sections sentence, the wish-list paragraph removed, and **+ Create New Agent** corrected to **Build an Agent**.
* `oiq-resources` #312, #314 (ralongit, ORIONIQ-2124): every template now names exactly one workspace. Added rows for **Rule AI Analysis** (`security-auto-rca`, `RuleAIAnalysisv2`, the Cloud SIEM copy of Alert AI Analysis) and **Security Root Cause Analysis**, whose `howItWorks` differ from their originals (attack, misconfiguration, or broken log source). The four identical copies (Security Exception Analysis, Error Logs Analysis, Log Patterns Analysis, Log Distribution Monitor) get one sentence under the table instead of four duplicate rows. Marked every Open 360 template row "Open 360 only". The guided activation exception paragraph now names both RCA cards. `gaia-hermes-ws` #17437 is the matching rule-form half; `manage-security-rules.md` describes the agent generically, so no change there.
* `oiq-resources` #317, #318: card text rewritten in Simplified Technical English and trimmed to two lines. No behavior change, no doc change.
* Not documented: `Artemis` #802, #832 and `gaia-hermes-ws` #17434, #17447 (notification service and the app-admin Notification Center, internal admin tooling); `Artemis` #827 and `gaia-hermes-ws` #17443 (RCA campaign report and banner look); `Artemis` #836 (agent context docs); `OIQ-AI-service` #692 (Cloud SIEM RCA templates default to the deep agent), #693 (builder validator sample cap), #690 (memory reflection cost), #695 (OIHV alert features), all internal. APPZ commits are out of scope.
* Pattern: when a Cloud SIEM copy matches its original word for word, list it once in a sentence; give it a row only when its `howItWorks` differs.
* PR #991 had no unresolved comments. Commits go to its existing branch `claude/gracious-thompson-wgh1am`. Merged `master` into it (it was behind).

### 2026-11-18

* `oiq-resources` 380fa05 and `Artemis` #846 (ralongit): **Data Exfiltration Hunter** is renamed **Data Theft Coverage Check** (`DataTheftCoverageCheck`, template `data-theft-coverage-check`). Its rules carry the new tag, and the old tag is still recognised. Renamed the row in `marketplace.md` with a "Formerly" note, as for CVE Analyst.
* `oiq-resources` #322, #324 (ralongit): Vulnerability Threat Sweep finds the latest version of each product and groups its report by account and product after a summary. Updated the row's second half from the template's `howItWorks`. #325, #328 and the VTS v25 to v31 commits are report rules only.
* `oiq-resources` #323 and `OIQ-AI-service` #746 (ralongit): keyless **endoflife.date** integration, readable on Open 360 runs. Added it to the **None** auth examples in `integrations.md`.
* Not documented:
  * `oiq-resources` #333 and `gaia-hermes-ws` #17394 (ralongit, ORIONIQ-2080): the per-account OrionIQ **Shipping** switch, its `logzio-http-listener` internal integration, and the protected "OrionIQ Shipping Token (System generated)" with **Rotate** in Manage tokens. `Artemis` `main` has no Shipping switch UI yet. Recheck: when it lands, document the switch in `integrations.md` and the protected token on the shipping tokens page.
  * `Artemis` #856 (stopped run handed to chat as stopped), #851 and `gaia-hermes-ws` #17455 (mobile analytics batch), #844, #835, #838 (notification center), #831 (GitHub quota), #853, #852, and the design system commits. `OIQ-AI-service` #752 (mobile recommendation card), #689 (OIHV replay). `oiq-resources` #330 (Grafana `grafana_path` optional, per-connector config depth), #332 and b66ec47 (report shapes). APPZ commits are out of scope.
* PR #991 had no unresolved comments or reviews. Commits go to its existing branch `claude/gracious-thompson-wgh1am`.

### 2026-11-19

* `Artemis` #788 (Gavriel-M, ralongit, ORIONIQ-2110): the account-wide agent permission moved from **Settings > Account** to a **Permissions** select in the Integrations **Management** header ("Permissions: Read" / "Permissions: Read & Write", admins only, disabled with a tooltip for others). Rewrote step 1 of **Agent permissions** in `integrations.md` from `AgentPermissionsSelect.tsx` and removed the row from `settings.md`.
* `Artemis` #794 (ralongit, ORIONIQ-2080) with `gaia-hermes-ws` #17394 (logged 2026-11-18): the Logz.io access table has a **Shipping** column. Closes the 2026-11-18 recheck. Added a Shipping row and a **Shipping** subsection to `integrations.md` (copy from `LogzioScopeMatrix/constants.ts` and `ShippingConsentSection.tsx`), and an **OrionIQ shipping token** section to `docs/user-guide/admin/authentication-tokens/log-shipping-tokens.md` (copy from gaia's `ORIONIQ_SHIPPING_TOKEN_*` constants). Not flag-gated.
* `Artemis` #726 (ralongit) and `oiq-resources` #338: **Name** shows on the first install for every template that lists `name` in `configurableFields` (all but the two AI Analysis templates), prefilled with the template's name. **Runbook** also shows on a scheduled template that ships one. Updated both rows of the Set up table in `marketplace.md`.
* `Artemis` #875 (galangel), #880 (ralongit, ORIONIQ-2153): Set up warns "You already have an agent with this setup" when a same-template agent matches runbook, data sources, schedule, integrations and instructions. The first Activate points at the warning, the second creates. One paragraph added to `marketplace.md`.
* Not documented:
  * `Artemis` #863 (yotamloe, memory v2 Ledger and Notes), #874 and `oiq-resources` cb75657 (`memoryDoc`, a shared memory file per template): still behind `oiq-agent-docs`.
  * `oiq-resources` #209 reapplied and #346, #347 (Attack Simulator): behind `oiq-attack-simulator-agent` (template `featureFlag`, honoured by `Artemis` #847). Do not add a row while the flag is set.
  * `Artemis` #879 (ORIONIQ-2074): cap notifications need `oiq-cap-notifications` and never fire for chat. `settings.md` says a soft limit "sends a notification". Flag rollout, left as is; revisit if the flag is removed or a reviewer asks.
  * `Artemis` #847 (catalog `featureFlag`), #848 and `gaia-hermes-ws` #17449 (Vulnerability Threat Sweep campaign), #857, #868 (CI), design system commits, version PRs. `gaia-hermes-ws` #17465 (admin Notification Center, internal). `OIQ-AI-service` #757 (Grafana path prefix, per-connector config depth), #707, #711, #457 (internal). `oiq-resources` #339, #342 (report shape, skill text). APPZ commits are out of scope.
* Pattern: UI copy can lag a move. The Shipping notice still says "Agent write actions" after #788 renamed the setting to agent permissions. The doc uses the select's labels (**Read**, **Read & Write**).
* PR #991 had no unresolved comments or reviews. Commits go to its existing branch `claude/gracious-thompson-wgh1am`.
* Slack: posted a new message in #orion-iq-team for this run's content, with the preview link inline (Netlify had commented on #991 on 2026-11-16, so it was live), mentioning ralongit, galangel, Gavriel-M. The 2026-11-16 announcement still says the link was not available; there is still no Slack edit tool to fix it in place.

### 2026-11-20

* `Artemis` #887 (ralongit, ORIONIQ-2080): Shipping is off for Security accounts (the listener refuses their logs), and each Shipping account's **Log shipping** connection shows in Management (account name, **Shipping Token** in the Connection column) and in the agent's Integrations picker. Rewrote the Shipping requirements paragraph in `integrations.md` and added one on the Log shipping connection. Wording: `SHIPPING_CONNECTION_LABEL`, `SHIPPING_TOKEN_AUTH_LABEL`.
* `Artemis` #558 (ralongit, ORIONIQ-1542): Write and Admin now wait on agent permissions like Shipping does (`WRITE_ACTIONS_NOTICE` in `LogzioScopeMatrix/constants.ts`). Moved the "needs Read & Write" sentence above the Shipping subsection so it covers all three. The first-visit tour itself is a user journey, not documented (placeholder copy, see Known gaps).
* `Artemis` #889, #892 (ralongit, ORIONIQ-2162): a deleted agent's invocations are muted, the agent name's tooltip says "Agent deleted - <name>", no Re-invoke on the row, Re-invoke and Agent definition disabled in the drawer. Every row has one **Feedback** button, and a read-only user can open an existing note. Added a short subsection and two sentences to `agents-hub.md`.
* Not documented: `Artemis` #768 and #882 (conclusion report download and share links behind `oiq-results-as-report` / `oiq-report-share-links`; `?view=1` display model and the new session-route params, not public API), #893 (RCA notification wording follows the drawer; no page here quotes notification content), #830 (Rule AI Analysis naming in banners), #828 reverted by #896 (Expert chat mode, net zero), #897, #891, #785, VTS campaign commits (#885, #900, #902), #904 (CI), design system commits, version PR #883. `OIQ-AI-service` #764, #571, #738, #713: skill text, integration internals and recommendations. `gaia-hermes-ws` #17469 (package bump), #17477 (campaign banner); APPZ commits are out of scope. `oiq-resources`: no commits.
* Pattern: in MDX, a literal `<name>` inside bold parses as a tag. Describe placeholders in words ("followed by the agent's name") instead.
* PR #991 had no unresolved comments (ralongit approved at 038d055). Commits go to its existing branch `claude/gracious-thompson-wgh1am`. No new assignee: the doc-triggering commits are all ralongit's.
* Slack: posted a new message in #orion-iq-team with the PR and the preview link inline (live since 2026-11-16), mentioning ralongit, galangel, Gavriel-M. galangel's Slack ID is the bot's own user (`UJ44VJPF1`); a name search for "Gal Angel" finds nothing.

### 2026-11-21

* `Artemis` #915 (galangel, ralongit, ORIONIQ-2165): Set up fills in the account's metrics account when it has exactly one, so the first **Activate agent** goes through. When the account has no metrics account and no metrics connection, Set up shows no Metrics row and the hub form no longer requires a metrics source for an agent that reads logs. Extended the **Data sources** row of the Set up table in `marketplace.md` and the Cloud SIEM sentence under Data Sources in `create-agent.md`. Source: `activation-form.util.ts`, `data-lanes.util.ts` (`isMetricsLaneOptional`), `use-has-metric-sources.hook.ts`.
* `gaia-hermes-ws` #17476 (ralongit, ORIONIQ-2080): `app-ui` moves to `@artemis-ui/orioniq-surfaces` 8.0.1, which carries the Shipping fixes already documented on 2026-11-20. No change. APPZ commits (#17479, #17482, #17480, #17474) are out of scope.
* Not documented: `Artemis` #895 (PR rules), #918 (test date fix), version PR #901. `OIQ-AI-service`, `oiq-resources`: no commits since the 2026-11-20 run.
* Recheck: `Artemis` #919 (ralongit, ORIONIQ-2165 follow-up, open and unmerged at this run) would fill Metrics from another platform's connection (Grafana) when Logz.io has no metrics account, and with one provider per agent count only Logz.io metrics accounts. When it merges, widen the **Data sources** row in `marketplace.md` and the `create-agent.md` sentence from "metrics account" to cover a single metrics connection.
* Pattern: a bug fix can change a documented default. Read the fix's util diff for new defaults and newly optional fields, not only its title.
* PR #991 had no unresolved comments (ralongit approved at 038d055). Commits go to its existing branch `claude/gracious-thompson-wgh1am`. galangel is already assigned.
* Slack: posted a new message in #orion-iq-team with the PR and the preview link inline (live since 2026-11-16), mentioning ralongit, galangel, Gavriel-M.

### 2026-11-22

* `Artemis` #921 (galangel): the **Agent Invocation Details** panel reads the run as the server draws it (`GET /orioniq-be/agent-runs/:id?view=1`). The Input tab's **Formatted** / **JSON** switch is gone (`run-drawer-drops-raw` changeset, `INPUT_VIEW_OPTIONS` removed), so the toolbar keeps only **Copy**, **Download** and **Share report**. Rewrote that sentence in `agents-hub.md` and added the **Other Details** row the Input table had been missing (`build-run-input.ts` section titles). The new `GET /orioniq-be/agent-runs/:runId/steps` and the `?view=1` fields are app routes, not public API.
* Not documented: `Artemis` #929 (CI runner), version PR #925. `OIQ-AI-service`, `gaia-hermes-ws`, `oiq-resources`: no commits since the 2026-11-21 run.
* Recheck: `Artemis` #919 is still open. Same follow-up as 2026-11-21.
* Pattern: a changeset that removes an export (`run-drawer-drops-raw`, a major on `orioniq-surfaces`) is a quick signal that a visible control went away. Read the changesets of a large refactor PR before its diff.
* PR #991 had no unresolved comments. Commits go to its existing branch `claude/gracious-thompson-wgh1am`. galangel is already assigned.
* Slack: posted a new message in #orion-iq-team with the PR and the preview link inline (live since 2026-11-16), mentioning ralongit, galangel, Gavriel-M. Merged `master` into the branch (it was 12 commits behind).

### 2026-11-23

* `Artemis` #919 (ralongit, ORIONIQ-2165) merged, which closes the 2026-11-21 recheck. With no Logz.io metrics account, Set up selects the first connected metrics connection on another platform (Grafana, for example), but only under `oiqAgentMultiProvider`; with one provider per agent, another platform's metrics never make Metrics required. A scope chip with nothing to pick is disabled with a tooltip ("This account has no Logz.io metrics accounts."). Updated the **Data sources** row in `marketplace.md` and the Data Sources sentence in `create-agent.md`. Source: `use-has-metric-sources.hook.ts`, `activation-form.util.ts`, `ProviderSection.tsx`.
* `gaia-hermes-ws` #17499 (Gavriel-M, ORIONIQ-2113) with `Artemis` #789 (ORIONIQ-2111): Plan and usage's **AI Settings** tab is now **AI Capping**, rendering OrionIQ's capping panel with its own **Save** instead of linking out. Admins only (the plan-and-billing `isAdmin` guard), no flag. The old `/ai-settings` route redirects to `/ai-capping`, and the chat drawer's capping links point there. Rewrote `docs/open360/settings/ai-settings.md` (title **AI Capping**, URL kept so no redirect is needed, rollout note removed since no flag gates the tab) and added the path to the Capping intro in `orioniq/settings.md`.
* Not documented: `Artemis` #790 (Run History becomes the Agents section's view, standalone and embedded, same UI), #944, #946, #937, #936, #928 (run drawer and chat run-view polish: investigator naming, Expand all label, step search width, chart cue; no page here describes the Analysis tab at that depth), #525 (orioniq-be on AgentCore behind a flag, internal), #938, #941, #943, #940, #931 (CI), version PRs. `gaia-hermes-ws` #17498 (per-page "AI is off" states, behind the `open360-orion-merge` rollout), #17500 (`x-orioniq-client` header, internal), #17491, #17494, #17496, #17501 (package bumps). `OIQ-AI-service` #765 (memory reflector, internal). `oiq-resources` #349, #350 (Attack Simulator, still behind `oiq-attack-simulator-agent`), #348 (troubleshoot skill text).
* Pattern: a fix's default can hinge on a feature flag (`oiqAgentMultiProvider` here). Read the hook's flag reads before writing the default as unconditional.
* PR #991 had no unresolved comments (ralongit approved at 038d055). Commits go to its existing branch `claude/gracious-thompson-wgh1am`. ralongit and Gavriel-M are already assigned.
* Slack: posted a new message in #orion-iq-team with the PR and the preview link inline (live since 2026-11-16), mentioning ralongit, Gavriel-M, galangel.

### 2026-11-24

* `Artemis` #976 (galangel) and #945 (ralongit), with `OIQ-AI-service` #777: the agent editor's **Agent tools** select is now **Data sources** (Logs, Metrics, Logs + Metrics (Multi agent), Integrations, help "What the agent reads."). The Logs + Metrics (deep) agent is the **Multi agent** (`multi_agent`; `logs_metrics_deepagent` still reads). A scheduled Multi agent saves with any one source: logs, metrics or an integration ("Select at least one data source or integration for this agent to work with."). The Marketplace card's Data tag for logs and metrics reads **Multi agent**. Updated the Agent Definition table and Data Sources section in `create-agent.md`, the tags sentence in `marketplace.md`, and the "Agent tools" bullet on both `configure-alerts-explore.md` twins and `manage-security-rules.md`. Source: `agent-definition-fields.constants.ts`, `data-sources-editor.util.ts`, `agentEditValidation.ts`, `Marketplace/constants.ts` (`CARD_DATA_TAG_BY_LANES`).
* `gaia-hermes-ws` #17470 (ralongit, ORIONIQ-2124): Cloud SIEM's rule form step, column, toasts and banners say **Rule AI Analysis** and "rule". Renamed the step heading and its mentions in `manage-security-rules.md` (no inbound anchor links) and the link text on the Rule AI Analysis row of `marketplace.md`. Open 360 copy unchanged.
* `Artemis` #953, #957 (galangel): the run drawer has a copy-link button beside close ("Copy link", "Link copied") that opens the run in Run History. One sentence added to `agents-hub.md`. While there, removed "sub-agents" from the Input tab's **Agent Configuration** row: `build-run-input.ts` stopped listing them in #915 (2026-11-20), which the 2026-11-22 run missed.
* Not documented: `Artemis` #935 (RoyiSitbon, ORIONIQ-2160, **Send report** to Slack and email, behind `oiq-report-notifications`; the removed `POST /orioniq-be/ai-reports/:runId` was never public), #973 and `oiq-resources` #355 (Attack Simulator renamed **Detection Validator**, still behind the template flag), #650 (RCA type label "Root Cause Analysis" and hue; no page lists type labels), #950, #791 (Agents section runtime bundle, Run History through the Agents section, same UI), #958, #948, #949, #951, #960, Storybook and version PRs. `OIQ-AI-service` #776 (`/render-page`, internal), #743 (OIHV verdict). `gaia-hermes-ws` #17511 (AI-off empty state, behind `open360-orion-merge`), #17512, #17508, #17505, #17503 (gateway, CI, package bumps); APPZ commits are out of scope. `oiq-resources` #354, #352 (report rule and skill text).
* Pattern: when a form field is renamed, grep the whole `docs/` tree for the old bold label. The alert and rule pages each quoted **Agent tools** in a bullet that the OrionIQ-only search missed at first.
* PR #991 had no unresolved comments. Commits go to its existing branch `claude/gracious-thompson-wgh1am`. ralongit, galangel and Gavriel-M are already assigned.
* Slack: posted a new message in #orion-iq-team with the PR and the preview link inline (live since 2026-11-16), mentioning ralongit, galangel, Gavriel-M.

### 2026-11-25

* `Artemis` #959 (ralongit, ORIONIQ-2080) with `gaia-hermes-ws` #17504: the Logz.io API token follows the shipping-token model. One token per account, **OrionIQ API Token (System generated)**, at the role of the highest scope, shared by every account's OrionIQ that holds it (owner, Cloud SIEM). **Read** is on by default when OrionIQ first finds an account (if the user can manage API tokens and the plan has API access). Manage tokens hides Delete and role Edit on that row, reserves the name, and adds **Rotate** (`POST /orioniq-be/integrations/logzio/api-token/rotate`, a session route). Rewrote the API access paragraph in `integrations.md` (copy from `LogzioScopeMatrix/constants.ts` `CONSENT_NOTE`, `REVOKE_NOTE`, `COLUMN_HINTS`) and added an **OrionIQ API token** section to `admin/authentication-tokens/api-tokens.md` (copy from gaia's `ManageTokens/ApiTokens/constants.ts`). The same PR renamed the agent checkbox to **Allow Logz.io Platform API access**; renamed it in `create-agent.md`.
* `oiq-resources` #341 (ralongit): Vulnerability Threat Sweep v35+ defaults to daily at 08:00 (it was weekly, Monday). The commit dates from 2026-11-18 but reached `main` only with the memory-doc merge on 2026-11-24. Changed the Schedule cell in `marketplace.md` to Daily.
* Not documented:
  * `Artemis` #979, #986 (yotamloe, ORIONIQ-2180): the ledger moves to an **Agent memory** section in Agent details and the Memory page loses its Agent docs tab. Still gated by `oiq-agent-docs` (`memoryAvailable`), so no change. `oiq-resources` #341, #356, #358, #359, #360: per-template `memoryDoc` files, same flag.
  * `Artemis` #978, #989 (run view only, app routes), #954 (report agent internals), #975 (embedded contract), #992 (Notification Center, mobile), #965 (tables DS), #982, #983, #984 (CI), version PRs. `gaia-hermes-ws` #17520 (Classic OrionIQ drawer retired, chat has no page, see Known gaps), #17528, #17518, #17502, #17509, #17527, #17522, #17521 (package bumps, charts, CI). APPZ commits, including the mobile app account setting (#17529, #17533, behind `mobile-app-release`), are out of scope. `OIQ-AI-service` #800, #769, #793: token probe, keyless lookups and `/render-page`, internal. `oiq-resources` #351 (`multi_agent` kind, already documented as **Multi agent**), #353, #357 (skill text, memory formats).
* Pattern: a branch commit can wait a week before it reaches `main` inside an unrelated merge. Diff template `config.trigger` between the window's ends, not only the merge titles.
* PR #991 had no unresolved comments. Commits go to its existing branch `claude/gracious-thompson-wgh1am`. ralongit is already assigned.

* Slack: posted a new message in #orion-iq-team with the PR and the preview link inline (live since 2026-11-16), mentioning ralongit, galangel, Gavriel-M.

### 2026-11-26

* `Artemis` 5f39dbb, #971 (amir-noyman): the Agents and Invocations tables take a **Choose columns** picker at the end of the filter row. Headers drag, and a column menu on headers and picker rows sorts and pins. Name and Type (Agents) and Triggered Agent and Time (Invocations) always show, Actions stays pinned right, and the layout is kept in the browser. Added one paragraph to the Agents tab and one sentence to the Invocations tab in `agents-hub.md`. Source: the two changesets, `MANDATORY_*_COLUMNS`, `TableColumnPicker` `triggerLabel`.
* `Artemis` 8f073c1 (amir-noyman): the Integrations catalog's category chips are one **Categories** menu: several categories at once, a count per row, a search box from 10 categories, **My Integrations** as a row, **Select All**. Replaced the "click a category tab" sentence in `integrations.md`. Source: `CategoriesDropdown.tsx`.
* `Artemis` #1019 (galangel, ORIONIQ-2220): a blocked (inactive) account gets `403` `errorCode: "ACCOUNT_INACTIVE"` from `requireAiEnabled`, which guards the public run and follow-up routes (`public.routes.ts` `apiTokenAuthWithAiGate`). Added one sentence to the AI gate note in `api.md`.
* Not documented: `Artemis` #1008, #987 (RoyiSitbon, ORIONIQ-2209, 2196: report in the run drawer, report step, Send picture, per-user share links, all behind `oiq-results-as-report`, which now also gates share links and Send report); #1015 (chat tokens free-usage default, a config amount); #1016, #1018, #1021 (Notification Center web push, no page); #1020, #997, #995, #996 (run view contract); #1001, #1002, #999, #1012, #1013, #1024, #1017, #1014 (runtime bundle, CI, vendor); table design system commits; version PRs. `OIQ-AI-service` #775 (`run_outcome` SSE event, behind `oiq-service-run-outcome`), #797 (SSE event), #808 (lookup 404), internal. `gaia-hermes-ws` #17543, #17535 (surfaces bumps carrying the flagged report work), #17538, #17534, #17517, #17536 (runtime loader and contract ports behind flags), #17537 (CI); APPZ commits are out of scope. `oiq-resources`: no commits.
* Pattern: a design system change can land on a documented page. When `packages/tables` or `packages/components` adds a feature, check which OrionIQ tables adopt it in the same window.
* PR #991 had no unresolved comments (ralongit approved at 038d055). Commits go to its existing branch `claude/gracious-thompson-wgh1am`. Added amir-noyman as assignee.
* Slack: posted a new message in #orion-iq-team with the PR and the preview link inline (live since 2026-11-16), mentioning ralongit, Gavriel-M, galangel, amir-noyman (Slack `U08528FF9AA`).

### 2026-11-27

* `Artemis` #1044 (ralongit, ORIONIQ-2117): every route in `public.routes.ts` (not the vendor webhook) accepts a signed-in user's session (`USER` principal) as well as an API token. A session's runs name the user; a read-only user's session gets `403` on invoke, follow-up, enable, disable, feedback and lesson status, and `503` when the role can't be read. Polling with a different credential than the one that started the run reads another key and reports `canceled`. `api.md` said a session got `401`; replaced that line (share tokens still `401`), added one paragraph to Authentication, and dropped "the token's account" wording, following the in-app reference (`packages/orioniq/src/domain/triggers/api-endpoints.ts`). Source: `deny-read-only-session.middleware.ts`, Swagger `READ_ONLY_SESSION`.
* `Artemis` #854, `OIQ-AI-service` #758, `oiq-resources` #334 (ralongit, ORIONIQ-2145): a weekly schedule runs on several days (`daysOfWeek`), picked with Mon to Sun toggles in the agent editor and in Marketplace Set up; all seven days save as daily. All three halves are on `main`, no flag. Updated the Schedule rows in `create-agent.md` and `marketplace.md`.
* `Artemis` #1006 (ralongit, ORIONIQ-2080): Logz.io connections made before Read was the default are offered Read once; an Off sticks. #1032: the Management table's Connection cell names the system Logz.io connection by its highest access (Telemetry, Read, Write, Admin). Updated `integrations.md`.
* Not documented: `Artemis` #1028, #1036 (report step wording and frame, behind `oiq-results-as-report`), #1030 (alerts status page fix, restores documented behavior), #1004 and `OIQ-AI-service` #753, `gaia-hermes-ws` #17450, `oiq-resources` #327 (recommendation broadcast banners replace the RCA banner, no page), 66b3e63f (Categories filter chip styling and My Integrations scoping, the documented menu still holds), ae093c01 (tables fix), #1039, #1041, #1042, #1026, version PRs. `OIQ-AI-service` #614 (skill routing), #839, #843 (CI). `gaia-hermes-ws` #17565, #17557, #17556, #17554, #17555 (web push and announcements, behind `web-push-notifications`), #17551, #17546 (fixes), #17540, #17547, #17549, #17561 (runtime build and bumps); APPZ commits are out of scope. `oiq-resources` #362, #363 (skill split).
* Pattern: an auth change in `public.routes.ts` can invalidate a negative statement in `api.md` ("returns `401`"). Grep the page for status codes tied to the old credential rule, not only for the endpoint list.
* PR #991 had no unresolved comments (ralongit approved at 038d055). Commits go to its existing branch `claude/gracious-thompson-wgh1am`. ralongit is already assigned.
* Slack: posted a new message in #orion-iq-team with the PR and the preview link inline (live since 2026-11-16), mentioning ralongit (`UPN6RAUKA`), galangel (`UJ44VJPF1`), Gavriel-M (`U06GQ5F3NQ0`), amir-noyman (`U08528FF9AA`). Merged `master` into the branch.

### 2026-11-28

* `Artemis` #1045 (RoyiSitbon, ORIONIQ-2242): an alert's AI Analysis agent (v2 or legacy v1) gets a working **Activation** toggle in the Agents Hub and an **Active** toggle in the agent form that saves at once. Either one also writes the alert's own RCA flag, so the two stay in step, and needs permission to edit the alert ("You don't have permission to edit this alert"). A Cloud SIEM rule's agent keeps the locked toggle ("Managed from the alert definition"). Updated the Activation row in `agents-hub.md`, the Active row in `create-agent.md`, and the Configure the agent paragraph on both `configure-alerts-explore.md` twins. Source: `alert-rca-toggle.utils.ts`, `agent-definitions/constants.ts` `ALERT_RCA_TOGGLE_COPY`, the changeset.
* Not documented: `Artemis` #1060, #1070, #1071, #1058, #1059 and `OIQ-AI-service` #864 (chat modes **Quick**, **Balanced**, **Expert** in the picker and on each answer; chat has no page, see Known gaps). #1075, #1077, #1078, #1079 (usage ledger and self-service usage reporting, internal; the new route is service-to-service), #1047 (Send report picture, behind `oiq-results-as-report`), version PRs. `gaia-hermes-ws` #17571, #17572 (surfaces and orion-chat bumps carrying the above); APPZ commits (#17431 MCP user sessions, #17544, #17569, #17567, #17566, #17484) are out of scope. `oiq-resources`: no commits.
* Pattern: a lock reason string ("Managed from the alert definition") is a quick grep target in `docs/`. When a lock opens up, grep its old wording and the pages that said "managed from the alert".
* Known gap update: the chat now has three named modes (Quick, Balanced, Expert) shown on each answer. One more shipped feature on the chat page blocker.
* PR #991 had no unresolved comments (ralongit approved at 038d055). Commits go to its existing branch `claude/gracious-thompson-wgh1am`. Added RoyiSitbon as assignee.
* Slack: posted a new message in #orion-iq-team with the PR and the preview link inline (live since 2026-11-16), mentioning RoyiSitbon (`UKFU2N4MD`), ralongit, galangel, Gavriel-M, amir-noyman.

### 2026-11-29

* `Artemis` 34720fd (amir-noyman, pushed to `main` without a PR): the Marketplace details dialog of nine Open 360 templates (every Open 360 template except Incident Triage, per `TEMPLATE_VIDEOS`) has a play button beside the agent's name (**See preview**, tooltip "Preview available"). The video replaces the details, with **Back to details** and **Open in its own window** (shown over the whole dialog, **Close video**). No flag. Added one paragraph to the Review section of `marketplace.md`. Source: `GUIDED_ACTIVATION_MESSAGES`, `Marketplace/constants.ts` `TEMPLATE_VIDEOS`, the changeset.
* Not documented:
  * `Artemis` #1088, #1089 (galangel, ORIONIQ-2256, 2257): from 2026-12-01 00:00 UTC chat meters free tokens per account and mode, monthly (Quick, Balanced, Expert), and the mode picker shows what is left ("Billing" once used up) in the standalone app and the Open 360 drawer. The amounts are `config.js` values, and chat has no page (see Known gaps). The **Account Daily Token Limit** row in `settings.md` is unchanged by this.
  * `Artemis` #1090 (admin console AI Usage routes, system admins only), #1080 and `OIQ-AI-service` #865 (follow-up work's usage on the ledger, internal routes), #1086, #1087 (RCA v1 ledger pricing), c1623c4 (form fields at 14px), b1690ed (toggle alignment), 72cdc00 (muted dash in every empty OrionIQ table cell; no page describes empty cells). `gaia-hermes-ws`, `oiq-resources`: no commits since the 2026-11-28 run.
* Known gap update: chat modes now carry a monthly free allowance and a per-mode meter in the picker. One more shipped feature on the chat page blocker, and the first one with billing impact.
* Pattern: amir-noyman (`Volcano-Snail` as the git author name) pushes UI commits straight to `main` with no PR number. Scan `git log` on `main`, not only merged PR titles, or these are missed.
* PR #991 had no unresolved comments (ralongit approved at 038d055). Commits go to its existing branch `claude/gracious-thompson-wgh1am`. galangel and amir-noyman are already assigned.
* Slack: posted a new message in #orion-iq-team with the PR and the preview link inline (live since 2026-11-16), mentioning galangel, amir-noyman, ralongit, Gavriel-M, RoyiSitbon.

### 2026-11-30

* `Artemis` (amir-noyman, `Volcano-Snail`), all in `agents-hub.md`:
  * #1073: the **Free/Billed** cell says each state in words. Free runs show as **N free runs left** (a custom grant stays a bare count), used-up runs show **Billed per run** (was **Billed**), and a type that costs nothing shows a **Free** tag (was empty). The header tooltip explains all three. Source: `FREE_OR_BILLED_LABEL`, `FreeOrBilledCell.tsx`, `FreeRunsTag.tsx`.
  * ffe14c6: Created At, Updated At, Last Run and the Invocations Time column show relative time ("2h ago", "Yesterday"), with the exact date and time in a tooltip. One sentence under each table.
  * #1074: **Clear all** ends the filter row of both tabs while any filter is applied. Source: `CLEAR_ALL_FILTERS_LABEL`.
  * #1067: the Agents tab label carries the filtered total. Only the Agents tab, despite the commit title naming Invocations too (`AgentsSectionHeader.tsx`).
  * 51cf419: a failed Activation toggle shows a toast saying why, with **Try again**. Source: `ACTIVATION_FAILED_COPY`.
* Not documented: `Artemis` #1114, #1111, #1107 (chat mode free tokens and staff overrides; chat has no page, admin routes), #1104, #1098, #1093, #1091 and `gaia-hermes-ws` #17576, #17579 (admin console AI Usage, staff only), #1105 and `oiq-resources` #367 (`artifactTemplate` field for the report agent's page layout, report internals), #1109, #1095, #1108, `OIQ-AI-service` #875, #857 (render-page internals), #1092 (AgentCore fallback), #1097 and `gaia-hermes-ws` #17577 (product tours in Open 360, see Known gaps), table and design system layout commits (#1100, #1083, #1056, #1055, #1054, #1053, #1052, 2c939c9, 4527a55, 381c0c0, #1099, #1101), CI, tests and version PRs. `OIQ-AI-service` #862 (CI). `gaia-hermes-ws` #17559 (smoke login), APPZ-3802 (out of scope).
* Pattern: a commit title can claim more than the diff ships (#1067 "Agents and Invocations tabs show their totals", only Agents does). Check the changeset and the component before writing the doc.
* PR #991 had no unresolved comments (ralongit approved at 038d055). Commits go to its existing branch `claude/gracious-thompson-wgh1am`. amir-noyman is already assigned.
* Slack: posted a new message in #orion-iq-team with the PR and the preview link inline (live since 2026-11-16), mentioning amir-noyman, galangel, ralongit, Gavriel-M, RoyiSitbon.

### 2026-12-01

* `Artemis` (amir-noyman, `Volcano-Snail`), in `agents-hub.md`:
  * e369f43 (no PR): Agent Type, Triggered By, Agent Name and Created By (and Invocations' Output) pick several values; Activation stays one. Invocations gets a **Time range** filter (Last hour, Last 24 hours, Last 7 days, Last 30 days, All time). The public `agents/search` still takes one value per field (`public-agents.controller.ts` wraps it in a list), so `api.md` is unchanged. Source: the changesets, `AgentHubFilters.tsx`, `TIME_RANGE_LABELS`.
  * 004caa3 (no PR): the header column menu offers **Hide column** for picker-managed columns, never the last visible one.
  * #1143: free-runs tags show only the number beside an icon (hourglass for a trial, gift for a grant); the tooltip keeps the wording. Replaced the "**3 free runs left**" example.
* `Artemis` #1115, #1144 (amir-noyman) and `oiq-resources` #375 (ralongit): previews play `display.outputURL`, a hosted video, instead of bundled files, so Cloud SIEM templates have them too. On `main`, every live template except Incident Triage (and the unlisted Detection Validator) has one. The button is now a labeled **Preview**. Updated `marketplace.md` Review, worded as "most templates" so a template without a video doesn't make it wrong.
* `Artemis` #1043, #1123 and `OIQ-AI-service` #858 (ralongit, ORIONIQ-1883): the Agent Builder can turn on **Allow Logz.io Platform API access** and keeps it on edit; a Scheduled agent with no account has the checkbox disabled ("Select at least one account first"). Updated the paragraph in `create-agent.md`.
* `Artemis` #1124 (ralongit, ORIONIQ-2261): a deactivated account's agents, and a main account's sub-accounts' and security accounts' agents, are switched off and stay off after reactivation. Added one paragraph under the Agents table in `agents-hub.md`.
* Not documented: `Artemis` #1113, #1118, #1119, #1112 and `gaia-hermes-ws` #17584, #17586, #17589, #17588 (chat modes, Quick never billed, refusal copy, drawer waiting card; chat has no page, see Known gaps), #1133, #1148, #1149, #1150, #1129, #1130, #1142 and `gaia-hermes-ws` #17591, #17600, #17590 and `OIQ-AI-service` #883, #884 (admin AI Usage and ledger, staff only), #1131, #1117, #1128 and `oiq-resources` #369, #370 (report page internals, behind `oiq-results-as-report`), #1127, #1126, #1120 (truncation and toast styling), #1061, #1062, #1025, #1134, #1135, version PRs (CI and vendor). `gaia-hermes-ws` #17581, #17570 (session and runtime fallback fixes), Artemis set bumps; APPZ-3849 out of scope. `oiq-resources` #374 (Detection Validator lists other rules its test logs fired; the template is not on the Marketplace page), #371 (CI).
* Pattern: when a per-template asset moves into catalog data (`outputURL`), recount coverage from `oiq-resources` `main` instead of trusting the app's old constant (`TEMPLATE_VIDEOS` is gone).
* PR #991 had no unresolved comments (ralongit approved at 038d055). Commits go to its existing branch `claude/gracious-thompson-wgh1am`. amir-noyman, ralongit and galangel are already assigned.
* Slack: posted a new message in #orion-iq-team (`C09UU6NMV1T`) with the PR and the preview link inline (live since 2026-11-16), mentioning amir-noyman, ralongit, galangel, Gavriel-M, RoyiSitbon.

### 2026-12-02

* `Artemis` #1167 (amir-noyman, `Volcano-Snail`): the Agents Hub and Invocations open on every account the user can search. The Account menu lists the logged-in account first under **Select all**, and unticking every account lets one be picked out of many. The clear button is now **Clear filters** and widens Account back to every account. #1152 (earlier the same day) had made the logged-in account the default; #1167 superseded it, so only #1167 is documented. Updated the Account row and the clear paragraph in `agents-hub.md`. Source: the changesets, `CLEAR_ALL_FILTERS_LABEL`.
* `Artemis` #1147 (amir-noyman): the Agents tab header's **Capping** button is a **Capping moved to Settings** note for admins, its **Capping** a link to Capping settings. Rewrote the Capping section of `agents-hub.md` and the reach-it sentence in `settings.md`. Source: `AgentsSectionHeader.tsx`.
* `Artemis` #1168 (amir-noyman): the Marketplace Review step shows a preview thumbnail (**Play preview**) at the top of the price column; the header **Preview** button stays only where the column is hidden. Updated the Review paragraph in `marketplace.md`.
* Not documented: `Artemis` #1136 (select-all means no filter; same visible result), #1137 (`agent-runs/search` date validation, a session route, not the public API), #1151 and `gaia-hermes-ws` #17601 (`siem-open-360` flag removed; no page mentions it), #1156, #1159, #1175 and `gaia-hermes-ws` #17602, #17605 (admin AI Usage, staff only), #1157, #1162, #1178 (report internals), #1163, #1153 (layout), #1165, #1145 (docs, tests), version PRs. `gaia-hermes-ws` #17592 (admin console catalog PRs, staff only), #17596 (runtime telemetry), Artemis set bumps; APPZ commits are out of scope. `OIQ-AI-service` #687 (AgentCore runtime, internal). `oiq-resources` #387 (asset URLs), #378 to #384 (RCA report page, behind `oiq-results-as-report`), #379 (Vulnerability Threat Sweep (Preview), behind `oiq-vulnerability-threat-sweep-preview-agent`), #366 (Logz.io API skill text).
* Pattern: two commits on the same control can land hours apart and contradict each other (#1152 then #1167 on the Account default). Read the final code on `main`, not each changeset in turn.
* PR #991 had no unresolved comments (ralongit approved at 038d055). Commits go to its existing branch `claude/gracious-thompson-wgh1am`. amir-noyman is already assigned.
* Slack: posted a new message in #orion-iq-team (`C09UU6NMV1T`) with the PR and the preview link inline (Netlify was rebuilding it for the new commit), mentioning amir-noyman, ralongit, galangel, Gavriel-M, RoyiSitbon.

### 2026-12-03

* `Artemis` #548 (ralongit, ORIONIQ-1884): the `oiq-agent-multi-provider` flag is gone, so every agent can mix observability platforms. **Add data source** shows in the agent form and in Test Manually, with no locked provider tiles, and Marketplace Set up counts another platform's metrics connection. Updated Data Sources in `create-agent.md`: platforms in the plural, one sentence on **Add data source**, and dropped the "unless the agent can read more than one platform" condition. Source: the changeset, `AccountSelectionFields.tsx`, `ManualTriggerModal.tsx`, `use-has-metric-sources.hook.ts`.
* Not documented: `Artemis` #1200, #1197, #1170, #1186, #1188, #1189 and `oiq-resources` #388, #389 (report page layout, theme and default report template, behind `oiq-results-as-report`), #1174 (video host allowlist, no visible change), #1195, #1191, #1190, #1180 and `gaia-hermes-ws` #17622, #17626 (code moves into packages, analytics, version set), #1177, #1179 (CI, tests), #1181, #1182, #1184, #1185, #1192, #1194 and `gaia-hermes-ws` #17607 (repo `CLAUDE.md` splits), version PRs. `OIQ-AI-service` #915 (logging, internal). `gaia-hermes-ws` APPZ-3588 (APM, out of scope).
* Pattern: a flag-removal commit titled `chore` can still change what the docs say. When a flag is removed, grep the docs for the condition it guarded ("more than one platform"), not only for the flag name.
* PR #991 had no unresolved comments (ralongit approved at 038d055). Merged `master` into its branch. Commits go to its existing branch `claude/gracious-thompson-wgh1am`. ralongit is already assigned.
* Slack: posted a new message in #orion-iq-team (`C09UU6NMV1T`) with the PR and the preview link inline (Netlify was rebuilding it for the new commit), mentioning ralongit, galangel, Gavriel-M, amir-noyman, RoyiSitbon.

### 2026-12-04

* `Artemis` #1226 (Gavriel-M, ORIONIQ-2339): an Agents Hub or Invocations filter menu with no filter opens with nothing ticked, the Account chip included. One tick filters by that value, **Select All** ticks every row without changing the table, and ticks apply after a short pause. The Account menu is the same chip, so the "untick every account, then tick the one you want" step from #1167 is gone; unticking the last account widens it back to every account. Updated the intro and the Account row of Filter the list in `agents-hub.md`, and fixed the label case to **Select All** (`MultiSelectFilterChip` `selectAllLabel`). Source: the changeset, `apps/orioniq/docs/agents/agents-hub-filters.md`.
* Checked, no change needed: `Artemis` #1218 (only an agent's name opens its definition; the Name row already says "Click to open"), #1203 (the Marketplace thumbnail is a frame of the template's video; the doc never described the picture).
* Not documented: `Artemis` #1229 and `oiq-resources` #395 (artifact links to allowlisted hosts, report internals behind `oiq-results-as-report`), `oiq-resources` #391 (Vulnerability Threat Sweep (Preview) page, behind its preview flag), #1205 (AI gate reads the consolidated `aiEnabled`; same visible gate), #1201 (bundle crash fix), #1202 (artifact layout), #1034 (pod shutdown waits for runs), #1213, #1206, #1207, #1204 (tests), version PRs. `OIQ-AI-service` #909 (CI). `gaia-hermes-ws` #17597 (Explore account switch fix), #17630, #17631, #17632, #17608 (tests, docs), #17633 (Artemis set); APPZ commits are out of scope.
* Pattern: a fix to a shared filter chip can retire a workaround the docs spelled out (#1167's "untick every account" step). When a chip's default changes, reread every row that describes how to pick one value.
* PR #991 had no unresolved comments (ralongit approved at 038d055). Merged `master` into its branch. Commits go to its existing branch `claude/gracious-thompson-wgh1am`. Gavriel-M is already assigned.
* Slack: posted a new message in #orion-iq-team (`C09UU6NMV1T`) with the PR and the preview link inline (Netlify was rebuilding it for the new commit), mentioning Gavriel-M, ralongit, galangel, amir-noyman, RoyiSitbon.

### 2026-12-05

* `Artemis` #1262 (Gavriel-M, ORIONIQ-2389, after #1232 and its revert #1258) and #1230 with `gaia-hermes-ws` #17636 (ORIONIQ-2284): orioniq-ui no longer serves the standalone app. Every `/orioniq/...` page answers a 302 to its Open 360 page (`apps/orioniq/server/src/standalone-redirect.js`), and `/orioniq/settings` goes to **Settings > Plan and usage > AI Capping**. Every link the backend sends opens `/360/ai/...` or `/360/siem/ai/...`. Replaced every "navigate to **OrionIQ > ...**" line with the Open 360 path from `gaia-hermes-ws` `app-ui/.../SideNav/orion-iq.data.ts`: **OrionIQ** section, **Chat** and the **AI Agents** menu (Agents Hub, Marketplace, Memory, AI Connectors, Usage). `create-agent.md` now starts from **Build an Agent** on the Agents Hub. Added one paragraph to `index.md` and a note to `settings.md`.
  * Open question for the owner, in the PR description: the User and Account sections of `settings.md` (Theme, OrionIQ name, Regions) were standalone Settings content. The redirect sends that address to AI Capping, so those sections may no longer be reachable. Not removed without confirmation.
* `Artemis` #1242 (amir-noyman, `Volcano-Snail`): the free-runs tag reads **Free** with the runs left as a count, a used-up agent shows a **Billed** tag ($ icon, was **Billed per run** text), the $0 **Free** tag is gone, and a trial's tooltip says the agent turns off after its free runs. Updated the Free/Billed row in `agents-hub.md`. Source: `FREE_OR_BILLED_LABEL`, `FreeOrBilledCell.tsx`, `FreeRunsTag.tsx`.
* Checked, no change needed: `Artemis` #1246 (`oiq-user-memory` flag removed; `memory.md` already describes `USER.md` with no flag condition). #1261 (galangel: run `conclusion`, live Incomplete on list rows, `/cap-budget` `resetLine`/`billedLine`) is on session routes, not `api.md`.
* Not documented: `Artemis` #1271, #1270 (chat allowance for internal companies, backfill script), #1250 and `gaia-hermes-ws` #17635 (agents runtime delivery removed, internal), #1249, #1239, #1238 (chat runtime shell and page context, chat has no page), #1254, #1241 (sort and scroll fixes), #1255, #1222, #1219 (design system), CI, test, docs and version PRs. `gaia-hermes-ws` APPZ-3640, APPZ-3673 (Logz.io MCP server, out of scope), APPZ-3973. `OIQ-AI-service`, `oiq-resources`: no commits in the window.
* Pattern: a surface move (standalone app to Open 360) changes the first "navigate to" line of every page at once. When a redirect map lands, check each page's nav line against the target app's sidenav data, not the old app's `ORIONIQ_NAV_ITEMS`.
* PR #991 had no unresolved comments (ralongit approved at 038d055). Commits go to its existing branch `claude/gracious-thompson-wgh1am`. Gavriel-M, amir-noyman and galangel are already assigned.
* Slack: posted a new message in #orion-iq-team (`C09UU6NMV1T`) with the PR, mentioning Gavriel-M, amir-noyman, galangel, ralongit, RoyiSitbon (`UKFU2N4MD`). The preview was still building, so the message says so. There is still no Slack edit tool, so the link cannot be added to the message later.

### 2026-12-07

* `Artemis` #1277 (Gavriel-M, ORIONIQ-2406): a failed agents search shows **Couldn't load the agents.** with **Retry** in the Agents tab table, instead of an empty list. Added one paragraph under the Agents tab table in `agents-hub.md`. Source: `AGENTS_LOAD_FAILED_MESSAGE` in `apps/orioniq/src/pages/Agents/section/hub/constants.ts`, `AgentsHubLoadError.tsx`.
* Fixed a leftover from the 2026-12-05 surface move: the Capping subsection of `agents-hub.md` still said **OrionIQ > Settings > Capping**. It now says **Settings > Plan and usage > AI Capping**, matching `settings.md`.
* Not documented: `Artemis` #1221 (RoyiSitbon, Share dialog says when a link expires, links follow account retention) and #1234 (RoyiSitbon, artifact PDF for the mobile app's Download): both sit behind `oiq-results-as-report`, and the Share dialog and mobile app have no page. #1275, #1268, #1269 and `gaia-hermes-ws` #17653, #17647, #17643 (chat drawer engine, IndexedDB store, logout clears it, runtime preload and manifest pin; chat has no page). #1243, #1264, #1265, #1266, #1251 (dev servers, docs, CI, tests, version PR; the `orioniq-surfaces` 13.0.0 major only removes the internal `./agents` export). `gaia-hermes-ws` #17661 (Artemis set), #17639 (docs). `OIQ-AI-service` #916 (CI). `oiq-resources`: no commits in the window.
* Pattern: a surface move leaves stragglers in lines that aren't "navigate to" lines. After a nav change, grep the whole tree for the old menu path (`OrionIQ > `), not only each page's opening line.
* PR #991 had no unresolved comments and no new reviews. Commits go to its existing branch `claude/gracious-thompson-wgh1am`. Gavriel-M, amir-noyman, galangel, RoyiSitbon and ralongit are already assigned.
* Slack: posted a new message in #orion-iq-team (`C09UU6NMV1T`) with the PR, mentioning Gavriel-M (`U06GQ5F3NQ0`), RoyiSitbon (`UKFU2N4MD`), amir-noyman (`U08528FF9AA`), galangel (`UJ44VJPF1`), ralongit (`UPN6RAUKA`). The preview was still building, so the message gives the PR's stable preview address (`deploy-preview-991--deluxe-empanada-3ebf3b.netlify.app`) and says it updates when the build finishes. There is still no Slack edit tool.

### 2026-12-08

* `Artemis` #1176, `OIQ-AI-service` #900, `oiq-resources` #410 (ralongit, ORIONIQ-1319): one **AWS** integration (`aws.json`) replaces the 18 per-product AWS manifests (`aws-ec2`, `awscloudwatch`, `aws-cost-explorer` and the rest are deleted on `main`). Its connect dialog picks **IAM role** (IAM Role ARN plus a read-only **External ID** to copy into the trust policy) or **Access keys**, with one Region. **View permissions** lists access per AWS product, a test that finds a missing permission reads **Missing Permissions**, and the Management **Connection** column shows **IAM Role** or **Access & Secret Keys**. Shipped to Open 360 in `orioniq-surfaces` 13.1.0 (`gaia-hermes-ws` 811b92a8). Added a **Connect AWS** subsection to `integrations.md` and replaced the per-product AWS names in the category table with **AWS**, re-picking examples by `popularityRank`. Source: the changesets, `aws.json` labels and `howToConnect`, `AwsExternalIdRow.tsx`, `AwsPermissions/constants.ts`, `AWS_AUTH_LABEL`. No customer migration: the commit says the only per-service AWS connection in prod was internal. `GET /orioniq-be/integrations/aws-external-id` is a session route, not in `api.md`.
* Not documented: `Artemis` #1278 (toasts with Retry when the Agents Hub filter options or the Marketplace's agents fail to read; edge-case toasts), #1291, #1289, #1285, #1280, #1294, #1292 and `gaia-hermes-ws` #17675 (runtime chat drawer, behind `orioniq-runtime-chat`, off; chat has no page), #1273, #1297, #1298 and `oiq-resources` #404, #408 (artifacts and report pages, behind `oiq-results-as-report`), #1290 (narrow drawer layout), #1293, #1283, #1288 (design system and link fixes), #1276, #1281, #1286, #1279, #1282, #1284, #1267, #1295, #1300 (sandbox, dev servers, tests, CI), version PRs. `gaia-hermes-ws` #17670, #17669, #17668 (dev gateway and k8s-dev flags), #17641 (tests), #17678 (Artemis set); APPZ commits are out of scope. `OIQ-AI-service` #947 (internal alert), #916 (CI).
* Pattern: when a catalog consolidates manifests (many per-product files into one), the category examples table goes stale with no doc grep hit on the commit. Re-derive the table from `oiq-resources` `main` whenever `integrations/` loses files.
* PR #991 had no unresolved comments and no new reviews. Commits go to its existing branch `claude/gracious-thompson-wgh1am`. ralongit is already assigned.
* Slack: posted a new message in #orion-iq-team (`C09UU6NMV1T`) with the PR, mentioning ralongit, galangel, Gavriel-M, amir-noyman, RoyiSitbon. The preview was still building, so the message gives the stable preview address and says so. There is still no Slack edit tool.

### 2026-12-09

* `OIQ-AI-service` #955 and `oiq-resources` #412 (ralongit, ORIONIQ-1319): a customer's AWS role now trusts Logz.io's AWS account (`arn:aws:iam::406095609952:root`) plus the External ID, not the `orioniq-customer-access` role. OrionIQ assumes the role with its own identity. Added the trust principal to the **IAM role** row of **Connect AWS** in `integrations.md`. Source: `aws.json` `howToConnect` on `main`. #951 (same ticket): AWS endpoints that resolve to a VPC endpoint's private IP pass the SSRF gates, so the health check runs and saves no longer return 503. A fix with no doc surface.
* Not documented: `OIQ-AI-service` #952 (augment770-dev, `rigorous` mode on the internal `/ai-agent` and `/oiq-bot` contract 9.6.0, not the public `api.md` routes, same as #612), #954, #923 (agent docs). `Artemis` #1319 (yotamloe, `X-API-TOKEN` masked in the backend's own call log, no API change), #1323, #1318, #1311, #1303 (chat runtime, Recent Chats; chat has no page), #1315, #1320, #1321, #1322, #1310, #1301, #1296 (CI, sandbox), #1302, #1287 (tests), #1304, #1312 (repo docs). `gaia-hermes-ws` ORIONIQ-2441, 2440, 2439, 2427 (runtime chat ports, behind `orioniq-runtime-chat`), 2442, 2437, 1904 (dev tooling, docs); APPZ commits are out of scope. `oiq-resources` #414 (report-page layouts for 26 templates, behind `oiq-results-as-report`).
* Pattern: an integration's `howToConnect` can change who the customer must trust without any field or label changing. Diff the manifest's `howToConnect` too, not only `fields`, when an auth commit lands.
* PR #991 had no unresolved comments and no new reviews. Merged `master` into its branch. Commits go to its existing branch `claude/gracious-thompson-wgh1am`. ralongit is already assigned.
* Slack: posted a new message in #orion-iq-team (`C09UU6NMV1T`) with the PR, mentioning ralongit, Gavriel-M, RoyiSitbon, amir-noyman, galangel. The preview was still building, so the message gives the stable preview address and says so. There is still no Slack edit tool.

### 2026-12-10

* `Artemis` #1328 (amir-noyman, `Volcano-Snail`): run feedback asks **Did the agent get it right?** with **Yes** and **No** and says the agent learns from it. **Yes** folds the question into a small tab and clears any note; **No** opens a note (**What was actually going on?**, **Send** or **Skip**). The Invocations rows lose their **Feedback** button, and **Score Last Run** reads Yes or No. Shipped to Open 360 in `orioniq` 13.3.0 (`gaia-hermes-ws` #17706). Rewrote Provide feedback and the row-actions paragraph in `agents-hub.md`. Source: the changesets, `RUN_FEEDBACK_QUESTION`, `RunFeedbackRail.tsx`, `use-run-feedback.hook.ts`, `getScoreLastRunDisplay`.
* Checked, no change needed: `oiq-resources` #420 (Systems Manager skill on `main`; `integrations.md` already lists Systems Manager), #413 and `OIQ-AI-service` #965 (RDAP Lookup, a keyless integration at `popularityRank` 652; the None row names examples only).
* Not documented: `Artemis` #1333, #1327 (drawer stays open across tabs, one drawer at a time; layout), #1324, #1350, #1347, #1346, #1355, #1354 (chat runtime, retention notice, For-you; chat has no page), #1313 (artifact error, behind `oiq-results-as-report`), #1353 (admin AI Usage, staff only), #1329 (Roboto typeface), #1352, #1351, #1344, #1336, #1334, #1335, #1325, #1330, #1326, #1331, #1348, #1343, #1339, #1338, 3741e7c (design system, sandbox, CI, tests), version PRs. `OIQ-AI-service` #956 (alert noise), #948 (ship pipeline). `gaia-hermes-ws` ORIONIQ-1904 runtime loader and chat ports (#17710, #17708, #17707, #17703, #17702, #17700), Artemis sets; APPZ commits are out of scope. `oiq-resources` #424, #425 (admin broadcasts), #416, #418 (report pages, behind `oiq-results-as-report`), #417 (template preflight script).
* Pattern: a commit's own changeset can describe a branch the code doesn't take. #1328's composer has an "Anything it should always check?" prompt for **Yes**, but clicking **Yes** closes the composer and clears the note, so it shows only on old runs. Read the hook's state transitions before documenting a prompt.
* PR #991 had no unresolved comments and no new reviews. Commits go to its existing branch `claude/gracious-thompson-wgh1am`. amir-noyman is already assigned.

* Slack: posted a new message in #orion-iq-team (`C09UU6NMV1T`) with the PR, mentioning amir-noyman, galangel, ralongit, Gavriel-M, RoyiSitbon. The preview was still building, so the message gives the stable preview address and says so. There is still no Slack edit tool.

### 2026-12-11

* `Artemis` #1362 (amir-noyman, `Volcano-Snail`): Marketplace tiles show their free runs under the name instead of the provider, and the search box moved into the category row. Search no longer matches the provider. Updated the search sentence in `marketplace.md`. Source: the changeset, `Marketplace.tsx`.
* `Artemis` #1366 (kevkle, oiq-project#847): the Memory files table groups files named `<folder>/<file>` (such as `alerts/1837.md`) under a folder row per scope, closed by default, with a file count; a search opens every folder. Added one paragraph under The documents table in `memory.md`. Source: the changeset, `apps/orioniq/src/pages/Agents/Memory/CLAUDE.md`.
* `Artemis` #1314, #1316 and `OIQ-AI-service` #957 (RoyiSitbon, oiq-project#378): USER.md is one file per user per main account and follows the user across its sub accounts; a data migration copied each USER.md to the main account. The PR titles say WIP, but all three are merged on `main` with no flag, and the User scope popover (`SCOPE_TOOLTIPS.personal`) now says so. Updated the User row in `memory.md`.
* Not documented: `oiq-resources` #433 (AI Security Monitor template, behind `featureFlag` `oiq-ai-obs-marketplace`), `Artemis` #1364 (AlertFacts price, no template on `oiq-resources` `main`), #1368 (`oiq-agent-builder-disabled` kill switch, off), #1341 (Back reopens a closed run), #1375, #1360, #1361, #1358 (layout, tooltip delay, icon), galangel's usage ledger and AI Usage fixes (#1367, #1371, #1373, #1378, #1380, #1383, #1381, #1382, `OIQ-AI-service` #973, #974, `gaia-hermes-ws` #17715; internal or staff only), #1356, #1363 and `gaia-hermes-ws` ORIONIQ-1904 commits (chat page context and runtime; chat has no page), vendor and version PRs. `OIQ-AI-service` #963 (log search retry), #961 (ship pipeline), #926, #977 (approval config). `oiq-resources` #426, #427 (EKS and observability apps skills, agent behavior). APPZ commits are out of scope.
* Pattern: a PR titled WIP can still be merged and live. Judge by what is on `main` and whether a flag gates it, not by the title.
* PR #991 had no unresolved comments and no new reviews. Commits go to its existing branch `claude/gracious-thompson-wgh1am`. amir-noyman, RoyiSitbon and galangel are already assigned; kevkle added.
* Slack: posted a new message in #orion-iq-team (`C09UU6NMV1T`) with the PR, mentioning amir-noyman, RoyiSitbon, kevkle (`U0AL3HBAB70`), galangel, ralongit, Gavriel-M. The preview was still building, so the message gives the stable preview address and says so. There is still no Slack edit tool.

### 2026-12-12

* `oiq-resources` - #432 (ralongit): **AI Evaluation** template (`ai-evaluation.json`, `AiEvaluation`, Open 360) reached `main`, but it carries `featureFlag` `oiq-ai-obs-marketplace`, the same gate as AI Security Monitor. Not documented while flagged. #434 (GitHub skill text) is agent behavior; #435 to #442 are admin broadcasts and the recommendations index, internal.
* `Artemis` - #1388, #1389 (amir-noyman, `Volcano-Snail`): the Memory upload dialog's layout and intro ("Upload runbooks, architecture docs or onboarding notes. Agents learn from them."), the **MD** tag removed, the file count moved beside the **Memory files** heading, outline folder icons. `memory.md` names **Add to memory**, the `.md` and 1 MB limits and the folder count, all still true. No change.
* Not documented: `Artemis` #1384, #1369, #1385 and `OIQ-AI-service` #972, `gaia-hermes-ws` #17734 (galangel: AI Usage cost views and internal usage on the ledger, staff-only admin and internal contract 9.10.0), #1379 (embedded host feature flags, internal), #1256, #1260 (row menus and popovers stay open or close correctly), #1252, #1387 (icons), #1392 to #1401, #1410 (text styles, design system). `gaia-hermes-ws` #17729 (Artemis set); APPZ commits are out of scope.
* No doc change, no new assignee, no Slack message. PR #991 had no unresolved comments and no new reviews, and is level with `master`. Commits go to its existing branch `claude/gracious-thompson-wgh1am`.

### 2026-12-13

* `Artemis` #1391 (amir-noyman, `Volcano-Snail`): the Marketplace activation dialog's **Before you start** notice is the design-system info banner below the agent's title and no longer names the needed account twice ("... Switch to Open 360 to set it up."). `marketplace.md` doesn't quote the Review step's notices, so no change.
* Not documented: `Artemis` #1412, `gaia-hermes-ws` #17743, #17744 (galangel: usage ledger origin, AI Usage revenue by platform, origin and trigger, one Web platform row; staff-only admin), #1390, #1397, #1402 to #1409, #1411 (text styles, design system, Storybook). `OIQ-AI-service` #976 and `oiq-resources` #429, #443 (ralongit: EKS Cluster Insights and POST reads in the AWS EKS skill; agent behavior, `integrations.md` already lists EKS under **AWS**).
* No doc change, no new assignee, no Slack message. PR #991 had no unresolved comments and no new reviews, and is level with `master`. Commits go to its existing branch `claude/gracious-thompson-wgh1am`.

### 2026-12-14

* `oiq-resources` #444 (ralongit): the **AWS** integration can read live EKS cluster state (pods, container logs, events, workloads, nodes) through read-only `kubectl` on one EC2 instance the customer prepares per cluster, run over Systems Manager Run Command. No backend change; only `aws.json` `howToConnect` and the EKS and SSM skills. Added a **Read live EKS cluster state** subsection under **Connect AWS** in `integrations.md`: the five setup items, the two tags (`OrionIQ`, `OrionIQKubectlCluster`), and that the connection needs **Read & Write** agent permissions because Run Command counts as a write. Source: `aws.json` `howToConnect` on `main`.
* Not documented: `oiq-resources` #452 (Apache Superset (self-hosted), Logz.io's internal Superset, behind `featureFlag` `oiq-superset-self-hosted`), #445 (template price CI). `Artemis` #1434 (galangel: $10 per invocation for AI Evaluation and AI Security Monitor; both templates still behind `oiq-ai-obs-marketplace`), #1438 (a chat turn never runs the report agent; chat has no page, reports behind `oiq-results-as-report`), #1420, #1439, #1440 and `gaia-hermes-ws` #17746, #17750, #17753 (AI Usage admin, staff only), #1421, #1423 (text styles), version PR. `OIQ-AI-service` #630 (RoyiSitbon, `get_trace_dependencies` agent tool, flag-gated), #994 (sub-agent token counting, internal).
* Pattern: a capability can ship as setup text alone (`howToConnect`) with no field, label or backend change. When an integration's `howToConnect` gains a section, check whether it opens a new data surface for agents, not only whether the connect form changed.
* PR #991 had no unresolved comments and no new reviews, and is level with `master`. Commits go to its existing branch `claude/gracious-thompson-wgh1am`. ralongit is already assigned.
* Slack: posted a new message in #orion-iq-team (`C09UU6NMV1T`) with the PR, mentioning ralongit, galangel, Gavriel-M, amir-noyman, RoyiSitbon, kevkle. The preview was still building, so the message gives the stable preview address and says so. There is still no Slack edit tool.

### 2026-12-15

* Waiting on release, document when `gaia-hermes-ws` `app-ui` bumps `@artemis-ui/orioniq-surfaces` past 13.6.0 (both are pending changesets on `Artemis` `main`, not in 13.7.0, and Open 360 pins 13.6.0):
  * `Artemis` #1365 (amir-noyman, Gavriel-M): Agents Hub rows get a star (**Add <agent> to favorites** / **Remove <agent> from favorites**) and the Agents tab's filter row a **Favorites** toggle chip. Stars are per user and per account; an agent from another account can't be starred here ("This agent can only be added to favorites in the account where it was created: <account>"). Source: `FAVORITE_COPY` in `apps/orioniq/src/pages/Agents/section/hub/constants.ts`, `FAVORITES_FILTER_LABEL`. Goes in the Agents filters table and row description of `agents-hub.md`.
  * `Artemis` #1444 (amir-noyman): **Yes** no longer folds the feedback question; it opens the note too (**Anything it should always check?**). Switching an answer to **Yes** still clears a note left with **No**. Rewrite the **Yes** bullet under Provide feedback in `agents-hub.md` (line "saves the rating and folds the question into a small tab"). Source: `use-run-feedback.hook.ts`.
* Not documented: `Artemis` #1448 (galangel, oiq-project#931: the Invocations search `filter.q` on the session route `POST /orioniq-be/agent-runs/search` also matches a run's summary and its conclusion or RCA verdict label, and skips titles when one agent is named; `agents-hub.md` doesn't describe what the search matches and the route isn't in `api.md`), #1447 (yotamloe: feedback from impersonated sessions now teaches the agent; internal), #1446 and `gaia-hermes-ws` #17757 (galangel: AskNicely survey removed; no page mentions it), #1445, #1183, #1425, #1426 (design system), #1413 (CI). `gaia-hermes-ws` #17754, #17755 (AI Usage admin, staff only), #17756 (runtime pin); APPZ commits are out of scope. `OIQ-AI-service` #1001 (config docs), #789 (tests), #784 (`env_sample`). `oiq-resources`: no commits.
* Pattern: a merged UI change is not live until the host bumps the package. Check `.changeset/` on `Artemis` `main` and the version `gaia-hermes-ws` `app-ui/package.json` pins before documenting an `orioniq-surfaces` change. `orioniq-be` is a deployed app, so its changes are live on merge.
* No doc change, no new assignee, no Slack message. PR #991 had no unresolved comments and no new reviews, and is level with `master`. Commits go to its existing branch `claude/gracious-thompson-wgh1am`.

### 2026-12-16

* `Artemis` #1307 (yotamloe): public ad hoc agent runs on `orioniq-be`, live on merge with no flag (only the global `oiqKillSwitch`, a `503`). `POST /v1/orioniq-be/agent-runs` runs a template (`agent: { templateId, runbook? }`) or a custom agent (`runbook`, `guidelines`, `outputDetailLevel`, `dataSources`, billed as Custom1) once, `201` with `Location`; `GET /v1/orioniq-be/agent-runs/:runId` answers `{ id, status, createdAt, summary, reportUrl }` for ad hoc runs only (a saved agent's run is a `404`); `POST /v1/orioniq-be/marketplace-templates/search` lists what `templateId` takes, with `requiredFields` and `pricePerRun`. Added **List Marketplace templates**, **Run an agent once** and **Get an ad hoc run** to `api.md`, and named the new run in the intro, the read-only sentence and the `403`/`429` notes. Source: `apps/orioniq-be/docs/agents/public-api.md` ("Ad hoc agent runs"), `swagger/constants.ts`, `swagger/schemas.ts`, `ad-hoc-agent-run.middleware.ts`. The in-app API reference (`packages/orioniq/src/domain/triggers/api-endpoints.ts`, moved from `AgentEdit/`) does not list them, since it is per saved agent. Also removed the two em dashes left in `api.md`.
  * Waiting on release: the same PR's Invocations UI (an **Ad hoc** tag beside the name, the template id or "Custom" as the name, **API** as Triggered By, no Re-invoke) is in `orioniq-surfaces` and Open 360 still pins 13.6.0. Add it to `agents-hub.md` > Invocations tab with the 2026-12-15 favorites and **Yes** feedback items once `gaia-hermes-ws` `app-ui` moves the pin. Source: `AD_HOC_RUN_TAG`, `AD_HOC_RUN_TITLE` in `packages/orioniq/src/domain/agent-runs/constants.ts`.
* Not documented: `Artemis` #1463, #1460, #1470, #1462, #1458 (galangel: a free run whose pod died is given back, reports never billed, AI Usage reconciliation, web origin header, artifact `304`; billing correctness and internal), #727, #1454, #1429, #1430, #1422, #1428 (design system), version PR #1431. `OIQ-AI-service` #1006 (augment770-dev: session and agent id in the internal `/ai-agent` context), #1008 (sub-agent token reporting). `gaia-hermes-ws` #17764 (APPZ-4051: Agent Invocation link on agent-created SIEM events; OrionIQ for SIEM has no page, same as #17273), other APPZ commits out of scope. `oiq-resources`: no commits.
* Pattern: the canonical public API notes now live in `apps/orioniq-be/docs/agents/public-api.md`, not `CLAUDE.md`. Read it first for a new `/v1` route; it states the status codes and limits the Swagger page repeats.
* PR #991 had no unresolved comments and no new reviews, and is level with `master`. Commits go to its existing branch `claude/gracious-thompson-wgh1am`. Added yotamloe as an assignee.
* Slack: posted a new message in #orion-iq-team (`C09UU6NMV1T`) with the PR, mentioning yotamloe (`UM1KMC685`), galangel, ralongit, Gavriel-M, amir-noyman, RoyiSitbon, kevkle. The preview was rebuilding, so the message gives the stable preview address and says so. There is still no Slack edit tool.

### 2026-12-16 — ad hoc API docs deferred

* On request (yotamloe, agreed by galangel in the #orion-iq-team thread on the PR #991 post): removed **List Marketplace templates**, **Run an agent once** and **Get an ad hoc run** from `api.md`, along with the intro, read-only, `403` and `429` mentions, and put the description and keywords back as they were. The two em-dash fixes from the same commit stay. Added the feature to "Shipped in code but NOT in the product — do not document". The "Waiting on release" note above for the Invocations **Ad hoc** rows is on hold too.

### 2026-12-17

* `gaia-hermes-ws` 3aeec8ca (#17763) moved Open 360 to `orioniq-surfaces` 13.8.0, so the 2026-12-15 waiting items are live:
  * `Artemis` #1365 (amir-noyman, Gavriel-M): added a star column and a **Favorites** toggle filter (Agents tab only) to `agents-hub.md`. Source: `FAVORITE_COPY` in `apps/orioniq/src/pages/Agents/section/hub/constants.ts`, `FAVORITES_FILTER_LABEL`, `columns.tsx` (the column header is visually hidden).
  * `Artemis` #1444 (amir-noyman): **Yes** opens a note (**Anything it should always check?**) with **Send** and **Skip**. The fold is now a separate arrow button. Rewrote the bullets under Provide feedback, and the clear-note sentence now says it clears only a note left with **No**. Source: `RunFeedbackRail.tsx`, `use-run-feedback.hook.ts`.
  * The ad hoc **Ad hoc** Invocations rows (fa86d47) are in 13.8.0 too, but stay undocumented per the 2026-12-16 deferral.
* `oiq-resources` 8ebaaa8 (#470, ralongit, oiq-project#1001): the 10 Cloud SIEM security agents took their previews' investigation-first design and the `-preview` templates are deleted. Rewrote the eight threat-category rows and the CVE Analyst row in `marketplace.md` from each template's `display.description` and `howItWorks`, and the shared behavior (7-day per-entity baseline, a verdict per finding, a rule only for a finding no rule caught) in **Security rule agents**. Detection Validator is still behind `oiq-detection-validator-agent`, so not documented. #459 stamped `popularityRank` into every template.
* `Artemis` #1337 (ralongit, oiq-project#798, `orioniq-be`, live on merge): an installed Marketplace agent runs its template's current guidelines, so a template update reaches it on the next run. One sentence added under Set up in `marketplace.md`. The new refusal lines (`template-gone`, `template-unread`) and the drawer changes are pending changesets for `agent-run-view` and `orioniq-surfaces`, not released.
* Waiting on release: `Artemis` #1464 (ralongit, oiq-project#964): each workspace's Marketplace lists only its own templates, ordered by `popularityRank`, and the Open 360 and Cloud SIEM sections are gone. Pending changeset on `orioniq-surfaces` (after 13.8.0). When Open 360 moves past 13.8.0, replace the "groups its templates into an **Open 360** section and a **Cloud SIEM** section" paragraph and the "in both the Open 360 and Cloud SIEM sections" phrase in `marketplace.md`.
* Not documented: `Artemis` #1479 (reinvoke checks agent access, `404`; session route, not in `api.md`), #1486 (a notification endpoint id from another account is refused with `400` on agent and alert saves; session routes), #1485 (a chat is its user's alone; chat has no page), #1483, #1482 (account scoping fixes), #1491 (internal scheduler route), #1475, #1478, #1484, #1471, #1476, #1490, #1469, #1495, #1498 (galangel: billing correctness, AI Usage reconciliation; staff-only or internal), #1424 (design system), #1496 and its revert #1497 (CI). `OIQ-AI-service` #1016, #1012 (usage reporting, internal docs), #1013 and its revert #1015 (CI). `gaia-hermes-ws` f36f1a24, 36997969, a707343b (AI Usage admin, staff only); APPZ commits are out of scope. `oiq-resources` #463, #466, #468 (preview templates behind `oiq-security-agents-preview`, now folded into the originals).
* Pattern: preview copies of templates behind a flag get promoted by overwriting the originals' `display` text. When a `-preview` template is deleted, diff the original's `display` block, not only the file list.
* PR #991 had no unresolved comments and no new reviews. Merged `master` into its branch. Commits go to its existing branch `claude/gracious-thompson-wgh1am`. ralongit and amir-noyman are already assigned.
* Slack: posted a new message in #orion-iq-team (`C09UU6NMV1T`, ts `1797488027.039209`) with the PR, mentioning ralongit, amir-noyman, Gavriel-M, galangel, RoyiSitbon, kevkle, yotamloe. The preview was rebuilding, so the message gives the stable preview address and says so. There is still no Slack edit tool.

### 2026-12-18

* `gaia-hermes-ws` 428447f7 (#17819) moved Open 360 to `orioniq-surfaces` 13.10.0 and `agent-run-view` 3.5.0, so the 2026-12-17 waiting items are live:
  * `Artemis` #1464 (ralongit, oiq-project#964): each workspace's Marketplace lists only its own templates, ordered by `popularityRank`; the Open 360 and Cloud SIEM sections are gone. A link to a template of the other workspace still opens Review, with `NEEDS_WORKSPACE_NOTICE` ("Switch to Cloud SIEM to set it up."). Replaced the sections paragraph and the "in both the Open 360 and Cloud SIEM sections" phrase in `marketplace.md`. The table keeps its "Open 360 only" and "Cloud SIEM only" marks, since the page lists both workspaces. Source: `apps/orioniq/docs/agents/marketplace.md`.
  * `Artemis` #1337 drawer half (ralongit, oiq-project#798): a run refused because its template is gone has no **Re-invoke**, **Ask about this run** or feedback question. One paragraph in `agents-hub.md` > Invocations tab. Source: `RUN_FAILURE_MESSAGES` in `packages/agent-run-view/src/view/run-failure.util.ts`, `use-run-drawer.hook.ts`.
  * `Artemis` 373e494 (oiq-project#943): an Incomplete run can name its step limit. Added "reached its step limit" to the **Incomplete** outcome row. Source: `INCOMPLETE_HINTS` in `AgentOutputTab.tsx`.
* Not documented: `Artemis` #1504, #1514 (Gavriel-M: host contract 1.5 and 1.6), #1508, #1511 (Home surface shell and feed core; no runtime manifest entry, not reachable), #1505 (`aiRecommendationsOptIn` user preference on a session route, no UI yet), #1502 (RoyiSitbon: artifacts rename, behind `oiq-results-as-report`), #1499, #1500, #1501 (galangel: admin AI Usage and ledger, staff only or internal), #1506, #1507, #1509 (design system). `OIQ-AI-service` #1010 (internal scheduler route). `gaia-hermes-ws` #17800, #17803, #17811 (AI Usage admin, staff only), #17804, #17805, #17806 (Explore tabs, recents app-state schema, dashboard bookmarks: Home plumbing, no OrionIQ page); APPZ commits are out of scope. `oiq-resources` #471 (kevkle: **Alert Facts** template, behind `oiq-alert-facts`), #472, #473, #474 (ralongit: Security Log Distribution Monitor report layout, one reverted).
* Watch: the Home surface (contract 1.5 and 1.6, `packages/home-feed`) is being built in `Artemis`. Document it when a `home` entry reaches the runtime manifest and Open 360 routes to it.
* Pattern: `git fetch origin <branch>` then `git checkout FETCH_HEAD` is only safe right after that fetch. A plain `git fetch origin` rewrites `FETCH_HEAD` to another branch, and `oiq-resources` then showed a months-old tree. Check out `origin/<default>` or the commit hash.
* PR #991 had no unresolved comments and no new reviews, and is level with `master`. Commits go to its existing branch `claude/gracious-thompson-wgh1am`. ralongit is already assigned.
* Slack: posted a new message in #orion-iq-team (`C09UU6NMV1T`, ts `1797574535.939159`) with the PR, mentioning ralongit, amir-noyman, Gavriel-M, galangel, RoyiSitbon, kevkle, yotamloe. The preview was rebuilding, so the message gives the stable preview address and says so. There is still no Slack edit tool.

### 2026-12-19

* No doc changes this run. Nothing in the window changed a public route, a schema, a template or a released surface.
* Not documented: `Artemis` #1538 (galangel, oiq-project#1108, `orioniq-be`): a v1 Alert AI Analysis run gets its report again, laid out from its conclusion because `/render-page` can't read the legacy session. A restore of existing behavior on an internal route. #1523 (Gavriel-M) is a contributor note. The design-system commits (#1527 to #1533) and the 0.51.1 / 5.0.1 release carry no OrionIQ copy change; `orioniq-surfaces` stays at 13.10.0.
* Watch, still not documented: `gaia-hermes-ws` #17823 (Gavriel-M, ORIONIQ-1032) mounts the Home runtime surface on `/home`, and the runtime pin #17828 now carries a `home` entry. Both 2026-12-18 conditions are met, but the route sits behind the `app360-home-dashboard` rollout flag, so customers can't reach it yet. #17813, #17817, #17818, #17824, #17840 (Gavriel-M) build the same Home page. Document Home when that flag is on for customers, and check with Gavriel-M whether it belongs in the OrionIQ section at all.
* `OIQ-AI-service`, `oiq-resources`: no commits in the window.
* PR #991 had no unresolved comments and no new reviews (ralongit approved 2026-11-18). Merged `master` (#1000, MCP docs) into its branch. No Slack post: the PR scope did not change.

### 2026-12-20

* No doc changes this run. Every commit in the window builds Home or the chat contract, and nothing reached Open 360 (no `gaia-hermes-ws` commits, so `orioniq-surfaces` stays at 13.10.0).
* Not documented: `Artemis` #1525, #1526, #1535, #1536 (Gavriel-M, oiq-project#1101, #1102, #1105, #1104): Home feed, setup empty state, AI states, composer with slash commands, sources and recents. Still behind `app360-home-dashboard`, per the 2026-12-19 watch. #1524 (Gavriel-M, oiq-project#1100, `orioniq-be`): PUT `/user/preferences` takes `starAgentIds` and `unstarAgentIds`. A session route, not in `api.md`, and the Agents Hub **Favorites** behavior is unchanged. #1520 (Gavriel-M, oiq-project#1087): chat contract 1.7 (`mode`, open-session request, optional `askAboutRun`). Host plumbing; chat has no page. #1540, #1545: version packages (`orioniq-surfaces` 13.11.0 and up, not yet pinned by Open 360).
* `OIQ-AI-service`, `gaia-hermes-ws`, `oiq-resources`: no commits in the window.
* PR #991 had no unresolved comments and no new reviews, and is level with `master`. No Slack post: the PR scope did not change.

### 2026-12-21

* No doc changes this run. `gaia-hermes-ws` #17853 moved Open 360 to `orioniq-surfaces` 13.13.0, but 13.11.0 to 13.13.0 hold only Home work (feed, composer, recents, AI states, Continue section removed) and a fix to how the Agents Hub star is saved. Home is still behind `app360-home-dashboard` (`app-ui` route, sidenav and runtime manifest entry), including after #17845 merged its host side to `master`.
* Not documented: `Artemis` #1492 (ralongit, oiq-project#971): routes with no verified account answer `401`; the public API already documents `401` for a missing or invalid token. #1554 (ralongit): a run reads its template through the save cache, which restores the "template update reaches the next run" behavior `marketplace.md` already states. #1436 (ralongit, oiq-project#902) and `oiq-resources` #409, #449: artifact pages may link to the run's integration hosts (`artifactLinkHosts`), behind `oiq-results-as-report`. #1546 to #1550, #1557, #1558 (Gavriel-M): Home. #1548: star delta write, same **Favorites** behavior. #1560, #1553: CI and version packages. `OIQ-AI-service` #1003 (augment770-dev, #924): `spec.routing` lets the agent decide where a result is forwarded (contract 9.12.0), not yet sent by App-AI or shown in any UI; #1020 (ralongit, oiq-project#133): cross-account audit log, internal; #968 (kevkle): alert facts, behind `oiq-alert-facts`; #1024, #1021: CI. `gaia-hermes-ws` #17852, #17836, #17847, #17850 (Gavriel-M and bot): Home and chat host plumbing. `oiq-resources` #480 to #483: admin broadcasts; #476, #475: CI.
* Watch: `spec.routing` (agent-decided result forwarding). Document it when an Agents Hub or agent editor control sends it.
* PR #991 had no unresolved comments and no new reviews, and is level with `master`. No Slack post: the PR scope did not change. No new assignees: no commit in the window produced a doc change.

### 2026-12-23

* Window: since the 2026-12-21 06:12 run. No 2026-12-22 run is logged, so this run covered both days.
* Doc change, `api.md`: `Artemis` #1559 (RoyiSitbon, oiq-project#61): Run an agent and Send a follow-up answer `403` with `parameters.unauthorizedAccountIds`, and start no run, when the request's own `context.security` names a Logz.io account the caller can't search. Those accounts used to be dropped. Accounts saved on the agent keep the old filtering. Source: `apps/orioniq-be/src/routes/public-run-account-scope.middleware.ts`. The same check on `POST /v1/orioniq-be/agent-runs` stays out, since the ad hoc API docs are deferred.
* Not documented: `Artemis` #1503 (ralongit): report of a run in another account, behind `oiq-results-as-report`. #1589 (kevkle, oiq-project#1217): internal job that moves idle v1 alert agents to v2, not run yet. #1590 (ralongit): internal token rotation for many accounts. #1593 and `OIQ-AI-service` #1026 (ralongit, oiq-project#323): read oiq-resources from S3, off by default. #1571 (ralongit): campaign audience. #1565, #1566, #1567, #1591, #1601 (Gavriel-M): Home, still behind `app360-home-dashboard`. #1441, #1449, #1532, #1551, #1552, #1562, #1569, #1573, #1575, #1576, #1588, #1595 (amir-noyman): design system and icons. #1568, #1572, #1605: dependencies and tests. `OIQ-AI-service` #1022 (account id check inside the chat's sub-agent tool), #1030 (dead key removed). `oiq-resources` #484 (the two RCA templates drop "v2" from their names; `marketplace.md` already says **Alert AI Analysis** and **Rule AI Analysis**), #485, #486, #491 (CVE Analyst: no 10-CVE cap, cheaper listings; the table row still holds), #492 (CI). `gaia-hermes-ws`: APPZ work, a Vite patch, and #17869 (Deleted tokens tab, behind `deleted-api-tokens`, not OrionIQ).
* Watch: Open 360 still pins `orioniq-surfaces` 13.13.0, so UI merged to `Artemis` in this window isn't in the product yet. Inline agent rename (#1441) and a Daily Cap column hidden by default (#1576, #1577) are meant for the Agents Hub. Document them when the pin moves and the Agents Hub uses them.
* PR #991 had no unresolved comments and no new reviews, and is level with `master`. RoyiSitbon is already assigned.
* Pattern: there is still no Slack edit tool. Push first, wait for the Netlify build of the new commit (a few minutes), then post once with the live preview link.

### 2026-12-24

* No doc changes this run. Two OrionIQ UI changes merged to `Artemis`, but neither is released: both wait in the open version PR #1555 (`orioniq-surfaces` 14.0.0), and Open 360 still pins 13.13.0.
* Watch, document when `gaia-hermes-ws` `app-ui/package.json` pins `orioniq-surfaces` 14.0.0 or later:
  * `Artemis` #1577 (amir-noyman, oiq-project#1208), `agents-hub.md`: the star column gets a **Favorites** header, sits right after **Name**, and can be hidden from **Choose columns**. **Free/Billed** moves to right after **Updated By**. **Daily Cap** is hidden by default. A saved column layout is kept.
  * `Artemis` #1468 (amir-noyman, oiq-project#1154), `marketplace.md`: cards show only the name, a two-line description and **View details**. The **Data** and **Trigger** tags and the free runs leave the card, so fix "Each card shows two tags" and "The template card, ... show how many free runs" (Free trial section). **Build an Agent** moves from the top right corner to the search row, and the categories sit in a row under the search. New **Recommended for you** card above the list and **Top trending** tag on **Alert AI Analysis**. The Marketplace screenshot needs a retake. The changeset names CVE Analyst as the recommended agent, but the code picks agent type `Triage`, which is **Incident Triage** (Open 360 only). Trust the code and check it again at release.
* Not documented: `Artemis` #1602, #1608 (Gavriel-M): Home, still behind `app360-home-dashboard`. #1587, #1611, #1583, #1450, #1451 (amir-noyman): caching and design system. `OIQ-AI-service` #1031, #1033 (yotamloe): internal config and CI. `gaia-hermes-ws` #17884, #17885, #17886, #17889, #17890: gateway, toolbox and deployment internals, no OrionIQ surface. `oiq-resources`: no commits in the window.
* PR #991 had no unresolved comments and no new reviews, and is level with `master`. No Slack post: the PR scope did not change. No new assignees: no commit in the window produced a doc change.
* Pattern: to tell whether an `Artemis` UI change is released, look for its changeset in the open "chore: version packages" PR. If it is listed there, it is not out yet.

### 2026-12-25

* No doc changes this run. Open 360 still pins `orioniq-surfaces` 13.13.0, and the version PR `Artemis` #1555 (14.0.0) is still open, so the 2026-12-24 watch items stay as they are.
* Watch, added to the 14.0.0 list:
  * `Artemis` #1579 (amir-noyman, oiq-project#1210), `marketplace.md`: in the dialog of **Alert AI Analysis** and **Rule AI Analysis**, **Go to alerts** (**Go to rules** in Cloud SIEM) moves from the **Runs on your alerts** notice to a footer button beside **Close**. Rewrite the "are the exception" paragraph under Activate an agent template. The implementation team button leaves the dialog and sits beside **Build an Agent** in the search row as **Connect with our implementation team**. Source: `ReviewFooter.tsx`, `AlertsTriggerNotice.tsx`, `Marketplace.tsx`.
* Not documented: `Artemis` #1616, #1154 (amir-noyman): banner button and table corner styling, also in 14.0.0. #1607, #1622: CI and vendor. The other `orioniq-be` commits add no OrionIQ feature and no route that belongs in `api.md`. `OIQ-AI-service` #1025, #1035, #1036: internal services only. `gaia-hermes-ws`: general platform, gateway and MCP server work, outside OrionIQ. `oiq-resources`: no commits in the window.
* PR #991 had no unresolved comments and no new reviews, and is level with `master`. No Slack post: no doc page changed. No new assignees: no commit in the window produced a doc change.
* Pattern: this repo is public. Keep internal, security and unannounced work out of `agents.md`, commit messages and the PR description. Say only that it was reviewed and is not an OrionIQ docs change.

### 2026-12-26

* No doc changes this run. The version PR `Artemis` #1555 merged, so `orioniq-surfaces` 14.0.0 is released, and #1641 followed it. Open 360 still pins 13.13.0: `gaia-hermes-ws` #17916 moves the pin to 14.1.0 and is still open.
* Watch: when `gaia-hermes-ws` #17916 (or a later pin) merges, document the 2026-12-24 and 2026-12-25 watch items (`Artemis` #1577, #1468, #1579) in `agents-hub.md` and `marketplace.md`.
* Not documented: `Artemis` #1603 (Gavriel-M): Home feed styling, Home is not reachable yet. #1629, #1638 (Gavriel-M): host contract 1.8 and 1.9, host plumbing. #1633, #1637 (Gavriel-M): design system, drawer resize fix and a screen reader label. The other `Artemis` and `gaia-hermes-ws` commits are general platform work, not an OrionIQ docs change. `OIQ-AI-service`, `oiq-resources`: no commits in the window.
* PR #991 had no unresolved comments and no new reviews, and is level with `master`. No Slack post: no doc page changed. No new assignees: no commit in the window produced a doc change.

### 2026-12-27

* `Artemis`, `OIQ-AI-service`, `gaia-hermes-ws`, `oiq-resources`: no commits since the 2026-12-26 run. No doc changes.
* Watch: Open 360 still pins `orioniq-surfaces` 13.13.0, and `gaia-hermes-ws` #17916 (14.1.0) is still open. The 2026-12-26 watch item stays as it is.
* PR #991 had no unresolved comments and no new reviews, and is level with `master`. No Slack post and no new assignees.

### 2026-12-28

* Doc change, `api.md`: `Artemis` #1619 (galangel, `orioniq-be`, live with the 2026-12-27 deploy). Submit feedback takes at most 100 items (`400` above that), saves a session rated twice in one array once with the later values, and gives an item that can't be saved its own error entry. A run or follow-up turn ends after 60 minutes: the poll answers `done` with the last output, and the invocation is **Incomplete**. Source: `PUBLIC_ROUTE_DOCS` in `apps/orioniq-be/src/swagger/constants.ts`, `oiq-feedback.service.ts`, `RUN_MAX_DURATION_MS` in `services/bedrock/constants.ts`.
* Watch, still waiting on the pin: Open 360 pins `orioniq-surfaces` 13.13.0, and `gaia-hermes-ws` #17916 (14.1.0) is still open. The 2026-12-24 and 2026-12-25 items stay as they are.
* Watch, later than 14.1.0: `Artemis` #1582 (amir-noyman, oiq-project#1213) is in the open version PR #1649. It redesigns the Marketplace tiles again: **Enable** on the tile, **Add instance** and **Turn off agent** (with **Undo**) once an agent runs, a running counter, **Set up in alerts** / **Set up in rules** for alert agents, **Top trending** on Alert AI Analysis and Log Patterns Analysis, and short descriptions in `MARKETPLACE_TILE_DESCRIPTIONS`. It replaces parts of the #1468 tile, so read the released code before writing `marketplace.md`. Its `constants.ts` also holds strings that may not be used yet, such as **Recommended for your environment**.
* Not documented: `Artemis` #1639, #1645, #1646 (Gavriel-M): Home, still behind `app360-home-dashboard`. #1652 (galangel) and `gaia-hermes-ws` #17919, #17920, `oiq-resources` #495, #496 (galangel): chat free token defaults and their banner; chat has no page, and amounts are config. `Artemis` #1606, #1651, `gaia-hermes-ws` #17879, #17918, `OIQ-AI-service` #1032, #1039, #1042: internal services, no OrionIQ docs change.
* Pattern: `PUBLIC_ROUTE_DOCS` in `apps/orioniq-be/src/swagger/constants.ts` describes every public route with its status codes. Diff it first when an `orioniq-be` commit touches `public.routes.ts`.
* PR #991 had no unresolved comments and no new reviews, and is level with `master`. galangel is already assigned.

### 2026-12-29

* Doc change, `create-agent.md` (Notification recipients): `Artemis` #1678 (kevkle, `orioniq-be`): an agent whose Markdown answer has a line holding only `[//]: # (more)` sends Slack, email and the other endpoints the text above it and an **Open this run** link. The invocation keeps the full answer. Structured answers and alert or rule AI Analysis are not affected. Source: `toNotificationText` in `services/agent-answer/agent-answer-text.ts` and `docs/agents/notifications.md`.
* Watch, still waiting on the pin: Open 360 pins `orioniq-surfaces` 13.13.0, and `gaia-hermes-ws` #17916 (14.1.0) is still open. The 2026-12-24 and 2026-12-25 items stay as they are.
* Watch, later than 14.1.0: `Artemis` #1584 (amir-noyman, oiq-project#1215) joins #1582 in the open version PR #1649. The Marketplace gets a category rail (chips on narrow screens) with **All agents** and **My agents**, a search that also matches categories and tags, `/` to focus it and Esc to clear it, filters kept in the URL, and new empty states. Document it in `marketplace.md` together with #1582.
* Not documented: `Artemis` #1657, #1661, #1692, #1695 (Gavriel-M): Home, still behind `app360-home-dashboard`, as is `gaia-hermes-ws` #17854. #1457, #1612, #1620, #1662, #1691 (design system), #1696 (tests), #1683 (a pod shutting down waits for notifications, no change to describe). The other `Artemis`, `OIQ-AI-service` and `gaia-hermes-ws` commits are internal or outside OrionIQ, not a docs change. `oiq-resources`: no commits in the window.
* PR #991 had no unresolved comments and no new reviews, and is level with `master`. kevkle is already assigned.

### 2026-12-30

* `gaia-hermes-ws` #17916 merged and moved Open 360 to `orioniq-surfaces` 14.1.0, so the 2026-12-24 and 2026-12-25 watch items are live. Read from the `Artemis` tree of the 14.1.0 release (023e5d66), not from `main`:
  * `Artemis` #1577 (amir-noyman), `agents-hub.md`: **Favorites** column after **Name**, **Free/Billed** after **Updated By**, **Daily Cap** hidden by default. Source: `columns.tsx`, `HIDDEN_BY_DEFAULT_AGENT_COLUMNS`.
  * `Artemis` #1468 (amir-noyman), `marketplace.md`: cards show only the name and description, so the **Data** and **Trigger** tags moved to the Review section, and the free runs and price left the card. **Recommended for you** is **Incident Triage** (agent type `Triage`, Open 360 only). **Top trending** is **Alert AI Analysis**.
  * `Artemis` #1579 (amir-noyman), `marketplace.md`: **Go to alerts** / **Go to rules** is a footer button. New closing section with **Build an Agent** and **Connect with our implementation team**.
* Screenshots: `orioniq-marketplace.png` and `orioniq-agents-hub.png` show the old layout. No PR image was marked for docs, so they need a retake by a person.
* Watch, later than 14.1.0 (open version PR `Artemis` #1649). These change `marketplace.md` again, so read the released code first: #1582, #1584 (tiles, category rail), #1585, #1705 (the dialog becomes one page with no stepper, **Configure agent** and **Enable** replace **Set up agent** and **Activate**), #1586, #1714 (the featured card reads **Featured agent**, with a reason and a button that shows another agent), #1596 (one-click **Enable** with **Undo**), #1597 (**Enable** pauses while the agent list can't load). Also #1720 (kevkle): a builder chat reply keeps the agent's sub-agents.
* Not documented: `gaia-hermes-ws` #17962 (yotamloe): editing an OrionIQ Agent endpoint asks for the API token again when the agent changes. This repo has no page for that endpoint type. `Artemis` #1700, #1703, #1704, #1694 (design system), #1706, #1712, #1731, `gaia-hermes-ws` #17913, #17937 (Home, still behind its rollout flag), #1713 (tests). The other `Artemis`, `OIQ-AI-service` and `gaia-hermes-ws` commits are internal, not available to customers yet, or outside OrionIQ. `oiq-resources`: no commits in the window.
* Pattern: to document a released UI, check out the commit of the "chore: version packages" PR that cut the pinned version. `main` is usually ahead of it.
* PR #991 had no unresolved comments and no new reviews, and is level with `master`. amir-noyman is already assigned.

### 2026-12-31

* No doc changes this run. Open 360 still pins `orioniq-surfaces` 14.1.0, and the next version PR (`Artemis` #1649, 14.2.0) is still open, so the 2026-12-28 to 2026-12-30 watch items stay as they are.
* Watch, all by amir-noyman, waiting for a release after 14.1.0 and the pin move:
  * `Artemis` #1599, #1738, `agents-hub.md`: a **Search agents** box and a **Search invocations** box lead the filters. Each matches every column the table shows and the words of every filter. **Clear filters** clears the term too, and the term carries between the tabs.
  * `Artemis` #1734, `agents-hub.md`: dates read **Yesterday at 17:42**, then a date and 24-hour time (**Dec 26, 08:41**) from two days back. The tooltip on an older date says how long ago it was. Rewrite the "show relative time" sentence.
  * `Artemis` #1613, #1740, `agents-hub.md`: the Recipients column with its multi-select editor (own agents only). It shows "N channels from another account" or "N channels can't be shown" for channels it can't name. The page doesn't describe this column yet, so check that it is in the released `columns.tsx`.
  * `Artemis` #1745, `marketplace.md`: the dialog says when you already have an identical agent and offers **Turn on** or **Open agent**, plus **Add instance**. **Activate** stays unavailable in Set up until a setting differs. This replaces the "You already have an agent with this setup" warning and the second Activate.
  * `Artemis` #1746 (close button in the dialog's headline) and #1598 (launcher button removed from page headers) need no text, only care when screenshots are retaken.
* Not documented: `gaia-hermes-ws` #17963 (kevkle): sub-agent parameters on the MCP agent management tools. Those tools are not enabled for most accounts, and `docs/open360/logzio-mcp.md` leaves them out. Document them together once agent management is generally available. `Artemis` #1737 (kevkle): run view groups steps by sub-agent, no page describes the steps at that level. #1731, #1751, #1752, #1753 (Gavriel-M): Home, still behind its rollout flag. #1621: Storybook. The other `Artemis`, `OIQ-AI-service` and `gaia-hermes-ws` commits are internal or outside OrionIQ, not a docs change. `oiq-resources`: no commits in the window.
* PR #991 had no unresolved comments and no new reviews. Merged `master` (#1001, AWS SSO guide) into its branch. No Slack post: no doc page changed. No new assignees: no commit in the window produced a doc change.

### 2027-01-01

* Doc change: `Artemis` #1676 (augment770-dev, `orioniq-be`, in the 2026-12-31 prod auto-deploys). A deactivated account, or one whose main account is deactivated, stops its runs in progress without billing them, and the agents the deactivation switched off come back on with the account. This replaces the #1124 text that said they stay off. Updated `agents-hub.md` (Agents tab, **Stopped** outcome) and `api.md` (`ACCOUNT_INACTIVE`). Source: `services/account-suspension/` and `docs/agents/running-and-deploying.md`.
  * Left out on purpose: agents of accounts deactivated before this shipped don't come back by themselves, and RCA v1 runs already in progress finish and are billed. Both only matter for a short time.
  * The same PR closes public report links and report pictures while an account is deactivated. This repo has no page on sharing a report, so there is nothing to update. Add it if that page is written.
* Watch, **next up**: version PR `Artemis` #1649 merged and published `orioniq-surfaces` 14.2.0 (release commit 5295362b6), but Open 360 still pins 14.1.0. The pin PR is `gaia-hermes-ws` #18013. Once it merges, document every 2026-12-28 to 2026-12-31 watch item in `marketplace.md` and `agents-hub.md`, reading the code at 5295362b6. Its `apps/orioniq/CHANGELOG.md` section 0.57.0 lists them all.
* Not documented: `Artemis` #1735 (galangel): the old mobile push sender and its device routes are gone from `orioniq-be`. `notification-center` still sends mobile pushes, and mobile push has no page. #1764, #1770, `gaia-hermes-ws` #17970, #17972, #17998 (Gavriel-M): Home and its greeting, still behind its rollout flag. `Artemis` #1755 (Gavriel-M): logo and page loader. `OIQ-AI-service` #1055 (augment770-dev): no connection checks for deactivated accounts, with no screen that describes them. `Artemis` #1771, #1774, `OIQ-AI-service` #1085, #1089, `gaia-hermes-ws` #17993 to #17996, #18008, #18012 (RoyiSitbon): service-to-service identity. `gaia-hermes-ws` #17957 (galangel): script check on metric alert rules, not an OrionIQ page. The other commits are CI, vendor refreshes or outside OrionIQ. `oiq-resources`: no commits in the window.
* PR #991 had no unresolved comments and no new reviews, and is level with `master`. Added augment770-dev as an assignee.


### 2027-01-02

* No doc changes this run. Open 360 still pins `orioniq-surfaces` 14.1.0, and the pin PR `gaia-hermes-ws` #18013 (14.2.0) is still open, so the 2027-01-01 **next up** item stays as it is.
* Not documented: `Artemis` #1754, #1775, #1784 (Gavriel-M): Home (load analytics, setup and copy, alert favorites), still behind its rollout flag. #1775 also makes the run, agent, memory and chat drawers open at one width, and the run and memory drawers close on Escape. No page describes either, so there is nothing to update when it ships. The `OIQ-AI-service` commits (#1027, #1084, #1088) are internal, not an OrionIQ docs change. `gaia-hermes-ws`, `oiq-resources`: no commits in the window.
* PR #991 had no unresolved comments and no new reviews, and is level with `master`. No Slack post: no doc page changed. No new assignees.
