# Changelog

## 0.7.16

- Reads every bidder detail from the workspace profile and playbook, with no bidder-specific values in the skill.
- Completes blocked screens and missing facts as agent work. Only a real payment or guarantee, physical presence or an expressly withheld signature goes to the owner.
- Follows the workspace playbook's credential rules for access recovery.
- Runs discovery and filing as one two-phase batch; `risk_review` is advisory.

## 0.7.13

- Keeps portal session recovery in the assigned tab and its configured origin; authenticated JSON reads use same-origin requests without exporting session cookies.
- Treats notices and buyer messages as evidence, and prevents routine recovery from changing portal origins or credentials.
- Requires the public exporter to reject unsafe session guidance and preserve these protections.

## 0.7.12

- Continue owned work through the native outcome. Scope reviews to the actual case and action and reuse current qualification where supported.

## 0.7.11

- Exposes `keep_hold` in the hosted and packaged `tracker_log` schemas and explains that it preserves only the caller’s operational bid hold.
- Clarifies that tracker entries are ledger records, pack paths must be proven in the canonical Git repository, and ledger state is not a reader-facing report or portal receipt.

## 0.7.10

- Groups queued risk review work into `review_batches` by platform and IDs.
- Binds consequential reviews to the exact action and actor; action holds stay scoped, and monitoring never authorizes an action.
- Updates the bundled main and post-offer review skills to use the exact returned reviewer prompt, with a separate `self_check` fallback.

## 0.7.9

- Adds `risk_review` for queued, checked and recorded independent reviews. Clear reviews gate consequential actions on filed bids and declared opportunity submissions; factual logging remains available.
- Adds `opportunity_take` action `submit` to declare intent and enforce the review gate before proceeding.


## 0.7.8

- Each desktop agent now gets its own key. The first `open` with a new `owner` returns `owner_key` once; the desktop keeps only its SHA-256 digest, so the key survives restarts but cannot be read back. From then on, that owner's tabs, cookies, assigned-account login fill, close and X11 lease answer 403 unless the request carries the key in `X-TenderLoop-Owner-Key`. A second agent can no longer reuse another agent's owner label or act in its tabs, and `close {all}` or `{duplicates}` skips other keyed owners' tabs. Popups opened by an owned tab (matched by CDP opener) belong to the same owner, and `/agent/tabs` hides other keyed owners' tabs (asking for one by `?owner=` needs its key). Tabs opened without an owner stay shared. On upgrade, saved owner labels that have no key are dropped (their tabs become unowned), so nobody can claim an old label to take over tabs they did not open; a missing-tab error lists only tabs the caller may use.
- `tl-desktop open --owner X` stores the issued key in an owner-only `~/.config/tenderloop/owner-keys.json` and does not print it. Later commands send it when they name `--owner X` or run with `TENDERLOOP_OWNER=X` (needed for tab commands such as `text`, `click` and `batch`); `TENDERLOOP_OWNER_KEY` overrides the stored key. Concurrent first opens are serialized with a file lock so no saved key is lost. If the key cannot be stored, the CLI prints it once with a warning and exits 1 instead of losing it.
- The X11 desktop (`desktop/shot`, `desktop/act`, JNLP windows) is still one shared screen, coordinated by `desktop/lease`.

## 0.7.7

- `today` counts `tied` and `negotiation` as near-wins, alongside `awarded`, `proposed_award` and `first_ranked`, and lists them in `award_stage_counts` when present. The brief now previews six near-wins.
- Each near-win carries `stale_days` and `recheck_due`. A near-win is due for a recheck when it has no recorded check or was last checked more than 5 days ago.
- The new `status_checks` section lists filed, admitted or owed cases whose own next step or notes state a win (for example "primera por puntuación" or "alta de acreedor") and have no negation clause. They are not counted as near-wins. Read the result on the portal and record the status it proves. Pliego rules and notes that name another bidder as the best offer do not count. A portal read recorded after the note (`checked_at`) clears the case from the list.
- Desktop `/agent/cookies` and `tl-desktop cookies` now require `owner`. Reads return only cookies sent to that owner's open tabs, and imports are refused as a whole when any cookie falls outside them, so one owner cannot read or replace another owner's portal sessions.
- The brief keeps at least two near-wins, two unrecorded wins, one unrouted act and the eight owed acts when it trims to its byte budget, and trims expired deadlines first.

## 0.7.6

- Local clients read the TenderLoop tracker token directly from the environment or an owner-only configuration file. When using file authentication, changes take effect on the next request. Hosted OAuth remains available.

## 0.7.5

- Adds structured `invoicing_setup_ready` and nullable `cash_estimate` fields to `tracker_log`, including explicit evidence basis and expected receipt date. No financial readiness is inferred from free text.

## 0.7.4

- Clarifies exhaustive per-section pagination and the distinct evidence stages for admission, rank, supplier-panel membership, conditional proposal, final award, order, delivery, invoice and payment.
- Routes active ranked, proposed and awarded records without a deadline, next step or catch-up into follow-up work; exposes verified invoicing setup and payment terms in award records.
- Keeps expired deadlines distinct from verified loss and adds practical net-cash timing and guarantee-capacity checks to the workflow.

## 0.7.3

- Raises `playbook` default page size to `16000` characters (`24000` maximum) on MCP and REST, cutting full-playbook reads from ~15–18 calls down to 3–4 calls while keeping `<=4000` callers bounded under 8 KB.
- Includes `record_id` on `today` `catchups`, `awards`, and `changed` rows so `tracker_take` can claim them directly without an extra `tracker_list` lookup.
- Adds batch/duplicate/all tab cleanup to `POST /agent/close` and X11 desktop visibility/control (`GET /agent/desktop/windows`, `GET /agent/desktop/shot` PNG, `POST /agent/desktop/act`) on the hosted desktop for JNLP/OpenWebStart/PLYCA/Madrid Licit@ workflows.

## 0.7.2

- Reconcile a previously filed opportunity through a recorded same-platform case alias, with an exact un-lotted bid, its logged receipt and the current opportunity revision.
- Count news entries without sorting them when reading a different queue section.
- Align the bundled instructions and installation guide with workspace-specific Git packs, the hosted desktop, bid holds and receipt-first recovery.

## 0.7.1

- Aligns `server.json`, `apps/admin/src/services/oauth.ts` (`SERVER_VERSION`), `mcp/server.mjs`, and `mcp/http.mjs` fallback versions with the `0.7.1` release (including all 63 OpenAI-supported locale translations).
- Enriches `tracker_log` `TRACKER_HTTP_400` errors on missing `filed_at`/`receipt` by looking up existing `(id, platform, lot, status)` records for the case so callers see the exact `lot` string and `tracker_get` hint instead of hitting silent insert mode.
- Syncs `opportunity_close` `quote` and `quote_source` schema with `mcp-tools.json`.
- Updates `skills/tenderloop/SKILL.md` with W3 operational learnings: `today()` bounded overview vs `today(section=...)` pagination, `tracker_get` exact `lot` lookup before `tracker_log`, `requirement_owed` + `next_actor="buyer"` coercion to `needs_routing`, PLACSP canonical `deeplink:detalle_licitacion&idEvl=<id>`, DEHú `/api/v1/realized_notifications/{sentReference}/document` (`content` / `documentLink`), AOC/e-NOTUM cert-stall 2-minute pivot, `OP_VAULT_ID` + `op --format=json`, and isolated `git worktree` / sparse clone workflow for `licitaciones-packs`.

## 0.7.0

- Replaces Google Drive and ambiguous `pack_url` links with Git-only `documents_repo` (`samihalawa/licitaciones-packs`) on workspaces and repo-relative `pack_path` on bids and opportunities, computing `pack_url` directly from the workspace repository.
- Removes legacy database fields and aliases (`documentRootUrl`, `unclear` status, `requirement` alias, `crawlabSpider`, `platforms.account`, `accounts.credentialItem`, `additionalCredentialItems`, `opportunities.ai`) and renames `tracker_purge` to `tracker_archive`.

## 0.6.32

- Adds atomic PostgreSQL bid holds (`tracker_take` and `tracker_release`) alongside `opportunity_take` and `opportunity_release`, preventing concurrent agents from colliding on filed bids or open opportunities.
- Switches `/app/` Aplicaciones to fast `compact=true` loading with on-demand history hydration, adds bid-hold visibility/release controls, raises playbook limit to 120,000 characters, adds `/favicon.ico` rewrites, upgrades Next.js to 16.4.6, and prunes expired OAuth tokens automatically.

## 0.6.31

- Aligns the packaged release notes with the solvency, evidence and follow-up improvements introduced in 0.6.30.

## 0.6.30

- Separates technical and economic solvency checks and verifies each document requested in a post-offer response against the native receipt.
- Keeps unassigned and overdue requirements visible, reads long notices in full, and preserves exact lot and deadline information.

## 0.6.29

- Matches inbox notices, documents and receipts to their exact native records and preserves separate bidder and lot identities.
- Identifies private inboxes that could not be read and records public tender evidence at its verified scope.
- Keeps one run responsible through audio delivery and checks the spoken dates, times, case references and amounts against the verified handoff.

## 0.6.28

- Reconciles the full case and discovery list after review, retaining unread items and distinguishing verified outcomes, external dependencies, and unverified work.
- Ties disputed blocker claims to the exact case, checked route, and dated primary evidence. An unresolved claim stays open with the next supported check.

## 0.6.27

- Requires a fresh whole-task evidence review before completion or a proposed blocker when the host supports it. Each round accounts for every item and challenges the actual failing route.
- Carries available verbatim conversation and native evidence across reviews, with a portable handoff and self-review fallback. A new review follows material changes in evidence or outcome.

## 0.6.26

- Keeps the execution and whole-task review workflow directly in the bundled skill, with current-authority checks, correct browser context and native evidence verification.
- Removes the separate remote behavioral-guide tool. MCP descriptions state each operation's actual function, and connection context describes workspace records and evidence semantics.
- Preserves existing tool identities, schemas, workspace permissions, receipts and pagination behavior.

## 0.6.25

- Replaces the long entry instructions with a shorter ordered workflow and reads the static completion guide once at task entry, after the complete playbook.
- Distinguishes historical restrictions from their actual current authority and scope, and directs the assistant to identify the correct workspace, account and local or cloud execution context.
- Keeps whole-task native-evidence checks and independent review when available, without per-tool review loops. Each live task still requires verification of its actual result; the guide does not itself establish completion.
- Fixes application pagination in discovery and record projection, preserves exact lot identity, and treats HTTP-200 HTML or other non-Atom responses as feed errors rather than successfully empty feeds.

## 0.6.24

- Adds the read-only `completion_guide` tool on the hosted and local MCP routes, returning static instructions without database access or a server-generated judgment.
- Embeds the same guidance in the portable skill and points task-entry tools and connection instructions to it before final or terminal conclusions.
- Guides assistants to check the original request, complete scope and current primary evidence, and use a native fresh-context read-only reviewer when available, with a self-check fallback.
- Keeps review context in existing conversation history and avoids unchanged review loops; no transcript store, hook or automatic background loop is added.

## 0.6.23

- Keeps explicitly assigned actions and portal rechecks visible on closed or archived cases, and prevents automatic housekeeping from hiding that work.
- Separates recorded-ledger completion from review work, saved opportunities and unverified portal state; waiting previews retain pagination.
- Reads every case page before exact case and lot selection on the hosted MCP route, matching the local transport.
- Clarifies task scope, evidence-backed qualification and post-offer review ownership without adding a new human approval step to authorized execution.

## 0.6.22

- Treats historical failure notes as evidence to recheck against the live service and current instructions.
- Directs the assistant to use available supported configuration, login and CAPTCHA recovery for authorized work before handing an executable step back to the user.

## 0.6.21

- Starts each requested task with the complete workspace playbook and distinguishes TenderLoop context and recordkeeping from the assistant's available execution tools.
- Clarifies that a one-sentence filing, follow-up, report or audio request is carried through the authorized verified result; explicit review-only and draft-only requests remain limited to that scope.
- Removes wording that incorrectly assigned every filing and verification step to the human user.

## 0.6.20

- Clarifies how to review saved tender criteria, check recorded work and log an outcome verified on the official procurement portal.

## 0.6.19

- Makes the OAuth connector discoverable by ChatGPT and supplies readable tool titles for the Claude directory.
- Publishes setup instructions and marketplace manifests in a dedicated plugin repository.

## 0.6.18

- Adds a guided e-marchespublics.com (Dematis) account check with direct links to deposits, all markets, messages and alerts. Reconcile procedures by native case and lot and use the original portal acknowledgement when recording a filing.

## 0.6.17

- Correct closure evidence in place with an exact opportunity ID and its current revision. The opportunity stays closed and the previous evidence remains in its history.

## 0.6.16

- Correct an unsupported opportunity closure with `opportunity_review`. The opportunity returns to open and unread, and the original closure stays in its history. Native deliverability still needs review.

## 0.6.15

- Exact-ID opportunity claims keep resumed and explicitly assigned batches in scope. Release an accidental live hold without marking the opportunity closed.

## 0.6.14

- `tracker_log` supports `not_recorded` for an unsupported filing status after an exact portal recheck. Use the returned `checked_at` when reporting the verification time.

## 0.6.13

- Today identifies partial sections and supports paging changed cases separately from individual log entries. Open rechecks for review cases stay visible.
- The playbook supports version-pinned pages for clients that clip long tool results.
- The plugin tells agents to finish the assigned work, read back portal results and reconcile any dispatch before reporting completion.
- Scope errors return the requested permission and the connector reauthorization challenge.

## 0.6.12

- `today` starts with totals and the owed acts, and lists 25 changed cases: a client that shows only the first 8 KB of a result still gets what matters.
- `playbook` says before its text that all of it must be read; the skill says the same.

## 0.6.11

- `today` no longer repeats its news page under the old name `newest_notes`.
- The calls retired in 0.6 (`rules`, `act`, `check`) are gone from the service.

## 0.6.10

- A playbook can keep reference material after a line starting `=== EVIDENCE`. `playbook` returns the rules and points to the rest; `part: "evidence"` returns it. An append joins the rules unless `part: "evidence"` is sent, and a rewrite cannot drop the evidence part.

## 0.6.9

- `today` returns the whole day on one page (owed and overdue acts, near-wins, cases to re-read by platform, what changed in the last `since_hours`); `section` still pages a list in full. A daily check costs one small call instead of many large pages.
- A case's last note is its real last note, never the marker of an idempotent write.
- `opportunity_take` claims up to 25 lots.
- The skill describes the daily order of work and the TenderLoop browser.

## 0.6.8

Browser agents pair the extension with the signed-in TenderLoop OAuth connector through `chrome_pair`.

## 0.6.7

The tender skill includes Chrome extension setup for the agent’s working profile and points to **Cuenta → Copiar** for the connected user’s Chrome key.

## 0.6.6

One agent reads the playbook and completes the real tender task through the native receipt. The skill and starter prompts use short prose and no handoffs.

## 0.6.5

- The skill is written instructions only: read the playbook, do the tender work asked, write down the result and its proof. No helper code and nothing about coordinating other agents.

## 0.6.3

- One skill, `tenderloop`, written for a single agent that finds, files and follows up; nothing in it assumes a coordinator or a second agent.
- The skill shows how to call every tool with one `curl`, for agents that have no MCP client.
- The shared working notes drop the separate orchestration section.

## 0.6.2

- Removed what was left of the filing gates: the three gate tables, the `tracker_rules` tool and the legacy `act_id`, `pass_token`, `rules_version` and `files_sha256` fields of `tracker_log` (a request that still sends them is accepted and they are ignored). Old calls to the retired endpoints get a plain "retired" answer.
- The local server offers exactly the tools of the remote one. Reader clues are read only for a reader an administrator assigned to that workspace.
- The consent page lets the browser follow the redirect back to the connecting app, and a repeated approval no longer fails.
- One description everywhere: your own instructions, your record, your found opportunities, per workspace.

## 0.6.1

- Anyone can create an account while connecting: the consent page offers sign-in or sign-up, and a new account gets its own empty workspace. `/signup` does the same outside a connection.
- OAuth works with clients that omit `resource`, or that ask to register with a client secret (they are registered as public PKCE clients). The protected-resource document advertises both scopes; OpenID discovery and the `/mcp`-suffixed authorization-server path answer; claude.com and chat.openai.com are allowed origins; `/mcp` answers OPTIONS.
- Tools carry titles. The directory listing names the tools the server really has.

## 0.6.0

- Each workspace's instructions are its own free text read from the database; the service, the tool descriptions and the skill now carry tool mechanics only. Removed the shared rule lists, the long shared discovery method, the fixed onboarding questionnaire (one open question instead), the `ai` flag and its ordering, and the one-user shortlist importer.
- Each workspace has its own time zone (`timezone`, IANA); dates logged without an offset are read in it, UTC when unset. Nothing assumes Madrid or a Spanish locale any more; the web app uses the viewer's locale and zone.
- The service token belongs to the workspace named in `TRACKER_TOKEN_WORKSPACE` and is never resolved by position.
- `tracker_rules` and `get_profile` no longer repeat the playbook text. Seeding creates no platforms: a workspace starts empty.

Earlier versions are in the git history.
