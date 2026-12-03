---
status: Accepted
date: 2026-10-04
deciders: [k@wetware.works]
history:
  - 2026-10-04: Accepted
  - 2026-11-29: Runtime, chat surface and hosting chosen for a trial (section "Runtime under trial")
  - 2026-11-29: Website build ported for the local node (pure TypeScript renderer, LiquidJS + marked, site.json); generate.py retired
  - 2026-11-29: Site visits under trial (git-only raw events, Cloudflare Worker + Durable Object buffer, read-time summaries)
  - 2026-11-30: Milestone 2: the node runs in one Cloudflare Durable Object on Pi Durable's own adapter (Agents SDK PiHarness dropped); owned Telegram webhook instead of the Chat SDK adapter; Telegram cut over from the local node
  - 2026-11-30: Cost: Cloudflare stays on Workers Free by Kevin's decision; the node fits Free's limits where it can and handles hits gracefully (gkc-node runbook §5)
---

# Decision Record 0005: One Pi Durable node runs Goalkeepers Corner; the Playbook is extensions and a client on it

## Context

The Playbook was built as a static site with progress in the browser. Its architecture
(`0000-three-tiers-runtime-capabilities-packs`, `0001-progress-is-an-append-only-event-log`) was
shaped deliberately towards a durable agent harness — [Pi Durable](https://earendil.com/posts/pi-durable/):
a harness over one storage that runs many long-lived conversations, with pluggable **extensions**
(system-prompt sections, tools, hooks, tasks), typed **documents** committed atomically with
transcripts, durable tasks and timers, live replacement of extensions, and **multiplayer** — many
authenticated humans and clients attached to the same conversations.

The deployment target is not a device and not a Playbook server. It is **a single Pi Durable
node that runs the whole Goalkeepers Corner operation** — strategy, administration, coaching and
keepers — with every person interacting as their authenticated self, through the website or a
chat surface. The Playbook is one part of that operation.

Several things are not yet decided and this record does not pretend they are: the chat surface,
the authentication mechanism, how the public site and the authenticated surfaces converge, and
the order in which this is built.

## Decision

- **Goalkeepers Corner runs as one Pi Durable node.** One harness, one storage, one identity
  model for the organisation. Keeper, coach, admin and strategy are roles within it, not separate
  systems.
- **The Playbook contributes extensions, not an application.** A pack compiles to an extension:
  its lessons, field-task prompts and `why`s become system-prompt sections; its check-ins, drill
  logs, simulator decisions and reviews become tools; its attention tasks ("at your next session,
  notice…") become durable tasks with timers. The versioned pack folder stays the authoring
  format; the node is what it is published *to*. Any GC conversation — a keeper's, a coach's, a
  strategy session's — may select a pack extension.
- **A keeper's progress is a document on the node**, scoped to the keeper's identity and committed
  with the conversation that produced it. The event schema in `0001` is that document's schema.
  Browser storage becomes an offline cache that syncs, never the truth. This closes the
  "progress is ephemeral" problem by construction rather than with a bolt-on.
- **The website is a client of the node.** The pitch, the simulator, the Call Sheet, the journey
  map are visual surfaces the agent can hand a person mid-conversation and that read committed
  state. The intelligence is in the conversation; it is **pack-guided** because the pack decides
  what the agent sees and can do.
- **Coach capabilities are multiplayer, not features.** Placement, review of a keeper's record,
  pack authoring — a coach attaches to the relevant conversation with role-scoped tools. These
  leave the roadmap as Playbook features.
- **Incremental.** The static site and its in-browser store stay in service until the node is
  ready; nothing built now may depend on browser-only globals in `runtime/journey.js`,
  `runtime/progress.js` or the pack loader, so the node can run the same code.

## Runtime under trial (2026-11-29)

**Status: trial. Not yet adopted.** Other work that touches the GC node should treat this
section as the current direction and check the trial outcome before building on it.

- **Harness:** Pi Durable (`@earendil-works/pi-durable`, MIT), versions pinned. Pi Durable is
  marked experimental and its API changes without notice; a thin GC-owned layer sits
  between it and GC tools.
- **Chat surface:** Telegram. A Telegram group for Kevin, Coach Brad and later one or two
  others, gated by an allowlist of Telegram user ids. Changed 2026-11-30: the Telegram layer
  is owned code in gkc-node (update parsing, the addressed rule, a fetch client, and on
  Cloudflare a webhook route checking a path secret and Telegram's secret-token header), not
  the Chat SDK Telegram adapter (`vercel/chat`, MIT). The adapter is webhook-only, so the local
  node could not use it, and on Cloudflare it would have been a dependency for parsing and
  rules that were already owned and tested.
- **Hosting:** one SQLite-backed Cloudflare Durable Object (Worker `gkc-node`) holding one Pi
  Durable Harness for every chat, on Pi Durable's own Durable Object adapter
  (`openDurableObjectSqliteStorage` / `DurableObjectSqliteDatabase` from
  `@earendil-works/pi-durable/storage/sqlite/cloudflare`) with the `onWake` alarm pattern from
  its README. Changed 2026-11-30: the Cloudflare Agents SDK `PiHarness` (`cloudflare/agents`,
  MIT, beta) is not used. `agents@0.34.1` pins the Pi packages to `~1.6.1` while the node runs
  Pi 1.7.0 (Pi 1.7 storage is not readable by 1.6), so the node's Pi version would follow the
  SDK's release cadence, and it adds a beta dependency between the node and Pi for what Pi now
  ships itself. Exit path: the same code on plain Node.js with Pi Durable's SQLite or JSONL
  storage on any host (gkc-node `npm run local`). The account is on Workers Free (10 ms CPU,
  50 subrequests per invocation) by Kevin's decision 2026-11-30: the node splits long work
  across invocations to fit, and when a limit stops a request it tells the chat once (nothing
  half-committed, pending edits kept, upgrade path) and logs the hit (gkc-node runbook §5
  "Free plan limits").
- **Model:** Gemini 4 through the Gemini API paid tier (Pi's `google` provider lists
  `gemini-4-hydrogen`, `-argon`, `-carbon`, `-neon` in pi-ai 1.7.0). Default
  `gemini-4-hydrogen`; the trial also tests Gemini 4 for this kind of work. The key comes
  from a dedicated GC project in Kevin's k@wetware.works GCP organisation, billing enabled
  (the free tier may train on prompts and is not used).
- **Account and costs:** a Cloudflare account for Goalkeepers Corner under `k@wetware.works`,
  with its own model key and billing, separate from Kevin's personal accounts, so GC costs
  are accounted separately and can later be sponsored or handed over.
- **Record:** `Goalkeepers-Corner/gkc-context` stays the single record for the site, plans,
  to-do list and a `timeline/` of conversation transcripts. The node keeps conversations and
  live state; it commits transcripts into the repo.
- **Boundary:** the node holds only GC credentials (bot token, model key, a GitHub credential
  scoped to the Goalkeepers-Corner repos). Kevin's personal agent reads GC state from the repo
  and contributes by commits or pull requests he approves. Nothing from Kevin's personal
  estate is reachable from the node.

- **Website build:** goalkeeperscorner.co.za is GitHub Pages serving committed HTML from
  `goalkeeperscorner-coza/docs/` (no build at GitHub). The node renders and commits the site
  itself on any host. Rejected: a GitHub Actions build (ties the build to GitHub) and
  Cloudflare Pages (ties it to Cloudflare, needs a DNS move). Publishing happens only when a
  person in the chat asks. Port done for the local node on 2026-11-29: the Python generator
  (`generate.py`, Jinja2) is retired because the model could edit it and the node ran it on
  the operator machine. The renderer is a pure TypeScript function in gkc-node
  (`src/core/site-render.ts`: LiquidJS templates configured for untrusted input, marked for
  Markdown, no filesystem or network access, runs unchanged on Workers). goalkeeperscorner-coza
  holds only data: `site.json` (contact details, nav, content map, page list), Liquid
  `templates/`, `static/`. The first build was byte-identical to the committed `docs/`.
  Milestone 2 (2026-11-30): the same renderer runs in the Durable Object over inputs read
  through the GitHub API and publishes `docs/` as one Git Data API commit; static files are
  copied by blob id.
- **Site visits:** git is the only record; there is no database. An inline beacon on
  goalkeeperscorner.co.za posts raw events (`view`, WhatsApp/call/email/outbound clicks) to a
  Cloudflare Worker (`gkc-visits`, gkc-node `workers/visits/`, MIT-licensed owned code, wrangler
  pinned) whose one Durable Object buffers them in its built-in storage and commits each
  completed Africa/Johannesburg day once a day to `gkc-context/site-visits/YYYY/MM/DD.jsonl`
  (append-only, idempotent by event id, deleted from the buffer only after the commit).
  Summaries are computed at read time and never stored; every answer (bot tool `site_visits`,
  `npm run visits` for any agent) combines the committed files with the not-yet-flushed
  buffer, deduplicated by id. Each event carries the site version
  (`<gkc-context sha>.<goalkeeperscorner-coza sha>.<date>` of the build, emitted by the renderer
  as `<meta name="gkc-site-version">`). Privacy: no cookies, storage, IP addresses, user agents,
  full URLs or phone numbers; referrers and link targets reduced to hostnames. Every visit is
  counted, Do Not Track / GPC included, because no event identifies anyone (Kevin, 2026-11-30). Rejected: a hosted analytics product (a second record outside git,
  proprietary) and Workers Analytics Engine or D1 (a database beside git, Cloudflare-only).
  Exit path: the buffer is a small owned class; the record is plain JSONL in git. Deployed
  2026-11-29; the `GKC_VISITS_GITHUB_TOKEN` Worker secret (fine-grained, gkc-context Contents)
  was put on 2026-11-30, so the daily commit is no longer blocked.

- **Costs (declared 2026-11-30, all on GC accounts under k@wetware.works):**
  - Gemini API (GCP project `gkc-node-wetware`): prepaid credit, US$5 loaded 2026-11-29;
    usage at US$1.50 / 7.50 per million input / output tokens (`gemini-4-hydrogen`).
    Budget alert US$20/month.
  - Cloudflare: Workers Free by Kevin's decision 2026-11-30; upgrade when limits are hit, see
    runbook (gkc-node runbook §5 "Free plan limits": `npm run cloud:limits` lists every hit;
    Workers Paid is US$5/month). The node exceeds Free's 10 ms CPU per invocation now and
    then and would exceed 50 subrequests in a preview-and-publish turn without splitting; that
    should have been found before the build (infra design choice standard rule 15).
  - GitHub (Goalkeepers-Corner org, public site repo, private repos), Telegram,
    GitHub Pages: no cost.
  - Domain goalkeeperscorner.co.za: existing registration, unchanged.

Alternatives considered on 2026-11-29: a Hermes Agent install on a dedicated VM or container
(rejected: Hermes profiles are not a sandbox, and a self-learning agent adds a second store of
memory and skills); Cloudflare's Think harness (Telegram built in, but written for Durable
Objects only, so less portable than Pi Durable); Claude Tag in Slack (proprietary, Slack for
Brad, memory held by Anthropic). Ranking follows the infra repo's
`specifications/information-infrastructure/standards/design-choice-standard.md`.

Trial passes when: the bot answers in the Telegram group for allowlisted users only; it
commits a change to `gkc-context` and a day's transcript to `timeline/`; and the same code
runs on Node.js with SQLite storage on omarchy-trek-001.

Progress on 2026-11-30 (status stays trial):

- Same code on Node.js + SQLite: met (milestone 1, `npm run local`; tests run the core on both
  hosts).
- Allowlisted users only: met on the local node (Kevin, private chat) and verified on the
  Cloudflare node with synthetic updates (a non-allowlisted id ignored and logged by id; an
  allowlisted private message answered, in dry run). Not yet seen in the Telegram group.
- A change committed to `gkc-context` and a transcript in `timeline/`: transcripts met on the
  local node (two transcript commits on 2026-11-29); a content commit from the chat is covered
  by tests (local bare repo; in-memory GitHub for the Cloudflare node), not yet by a real
  message.
- Telegram is served by the Cloudflare node since 2026-11-30 (webhook set, local node stopped).
  Open: Kevin's first real messages, the group (Brad), a publish from the chat, how often
  Workers Free's limits are hit (`npm run cloud:limits`).

## Alternatives considered

| Option | Why not |
|---|---|
| A Playbook-only backend with its own auth | A second identity system next to the organisation's; progress and coaching split across two stores; every GC surface rebuilds the same plumbing. |
| Per-keeper or per-household agents | Optimises for one keeper's privacy at the cost of the thing GC is: a community where coaches and keepers share a record. Identity-scoped documents on one node give the privacy without the fragmentation. |
| Keep the site standalone and bolt a chat on later | The architecture was pointed at the harness on purpose; delaying the alignment only grows the rework. |
| **Chosen: one organisational node; Playbook as extensions + client** | Matches what the operation is; makes coach involvement, durable progress and conversational interaction the same mechanism. |

## Consequences

- The UX will change materially: check-ins and reviews partly dissolve into dialogue; "Continue
  points outward" becomes the agent asking on the night of training; the site becomes the place
  the agent sends you to *see* something. Design for that incrementally; do not redesign the site
  around conversation before the node exists.
- `0001`'s localStorage-first consequence is superseded by this record: the store interface stays,
  the primary implementation becomes the node's storage.
- `ROADMAP.md` items "server-side progress behind auth" and "coach placement & authoring" are
  re-homed: they are node concerns, delivered by this architecture, not Playbook features.
- Pack authoring gains a compile target (extension) alongside the browser bundle; the authoring
  format must stay expressible as both. Field-task `prompt` and `why` fields are the agent's
  words — write them as such.
- A workstream boundary: Goalkeepers Corner's node, identities and surfaces are **GC's estate**;
  this repository contributes packs, capabilities and the client. Decisions about the node itself
  belong with the node, not here.

## Related

- `0000-three-tiers-runtime-capabilities-packs.md` (the tiers map onto extensions, documents and clients)
- `0001-progress-is-an-append-only-event-log.md` (the event schema is the document schema; storage primacy superseded here)
- `0004-progress-requires-real-world-evidence.md` (field tasks become durable tasks and conversational check-ins)
