# Research trail for "The Room and the Gate"

What was read on 2026-12-02 and what each reading found. The sketch is
`2026-12-02-the-room-and-the-gate.md` in this folder. Every fact here was read once, on the date given,
and none was tested by us unless it says so. Three of the readings (Cloudflare OS) were made by reader
agents that skimmed the largest files. This copy is public, so the first engagement and its people are
not named.

## 1. celld is being folded into workerd

- **Trigger.** A post by Ryan Dahl: "workerd 🤝 celld, first release tomorrow." The post itself was not
  found indexed; its meaning is inferred from the sources below.
- **celld** (github.com/denoland/celld): an Apache-2.0 daemon from Deno that runs Workers and Durable
  Objects on your own machines. Each cell is a single-threaded object with its own SQLite database, and
  ownership is settled by conditional writes to an S3-compatible bucket.
- **Secondary sources** report that Cloudflare acquired Deno on 2026-10-09, with the plan of folding
  celld's distributed Durable Objects into workerd. No primary announcement was read.
- **workerd pull requests by `ry`** (30 listed, 2026-10-16 to 2026-11-29):
  - #7994 cluster workerd processes over a shared bucket
  - #8090 alarms in a cluster, #8113 facets in a cluster
  - #8051 accept `wrangler.json` as a config, #8082 exports from it
  - #8172 KV, #8486 D1, #8507 R2, #8328 queues, #8235 cron, #8331 Workflows
  - #8475 static assets in standalone workerd, #8508 a cache shared across a cluster
  - #8980 "Update README and CLI help for self-hosted Durable Objects", shipped in v1.20261201.1
- **What it means here.** Every fleet sandbox pins celld 0.5.0, and the TinyApp checker starts it. If celld
  is frozen, that pin is on a dead branch.
- **Our own earlier measurement** (2026-09-16, laptop, celld 0.5.0, n=20): a facet fork and seed took
  16 ms. The same reading found celld had no facet `clone()`, and that a facet could not carry a WebSocket
  through its root.
- **A trap to carry over.** A builder's ignored `server/.celld/dev/objects.sqlite3` was once merged as text
  and corrupted (#1608). workerd's data directory will have a different name, so ignore rules must change
  with any swap.

## 2. Pi Durable and pi-claude-code

- **Pi Durable** (github.com/earendil-works/pi, `packages/durable`): an agent harness marked experimental.
  - Every model turn, tool call and piece of state is committed before it is shown.
  - A process that dies mid-turn resumes where it stopped.
  - Storage backends include a Durable Object's SQLite.
  - A conversation can be forked at any entry.
  - Tasks can wait on other tasks or sleep until a signal.
  - File tools reach files only through a swappable "environment".
  - "Code mode" lets the model write one script that calls tools, replayed deterministically after a restart.
- **pi-durable-cloudflare**: a working example of the harness inside one Durable Object, with hibernating
  WebSockets and alarms.
- **pi-claude-code**: a Pi provider that routes model requests through the official Claude Code CLI, so
  usage draws on a subscription.
  - It launches `claude` as a child process, which a cell cannot do.
  - It points `ANTHROPIC_BASE_URL` at its own local relay and rejects inherited proxy and auth-token
    overrides. Our fleet authenticates through exactly such an override, so the two may collide. Untested.
  - It fails a turn that was charged to usage credits.
  - Its README warns that Anthropic paused, and did not cancel, a change that would bill this usage at API
    rates.
- **Cloudflare's changelog** (2026-10-02) lists Pi Durable as a supported harness in its Agents SDK, in beta.

## 3. Cloudflare Containers

- A container runs in its own microVM and is reached only through its Durable Object.
- Largest default instance: 4 vCPU, 12 GiB memory, 20 GB disk.
- Disk is ephemeral. Snapshots exist in beta and are kept 30 days.
- Cold starts are stated as often 1 to 3 seconds. No maximum lifetime was found.
- Outbound traffic can be intercepted by a Worker that injects credentials, so no secret enters the container.
- Pricing read: $0.000020 per vCPU-second of active CPU and $0.0000025 per GiB-second of memory, on the
  $5 Workers Paid plan.
- Nothing read says containers run on self-hosted workerd.
- The "inbound TCP" changelog entry (2026-11-19) is a beta for gRPC into containers and Spectrum routing
  into Workers.

## 4. A year of Cloudflare's changelog

1,080 entries from 2025-12-02 to 2026-12-02, about 485 on the developer platform. Read from the feed's
summaries. The changelog never mentions celld or self-hosting.

| Date | Entry | Bearing on the sketch |
|---|---|---|
| 2026-03-24 | Dynamic Workers in open beta | The appliance sandbox |
| 2026-04-13 | Credential injection on outbound traffic | The Broker's wall |
| 2026-04-16, 2026-10-01 | Artifacts: git-compatible storage, a repo per agent | Git as a photograph, factory side |
| 2026-05-01 | Workflows inside Dynamic Workers | Durable work for loaded code |
| 2026-05-26 | Flagship feature flags with audit history | A possible election switch |
| 2026-06-05 | Workflows gain per-step rollback handlers | Compensation |
| 2026-07-14 | Temporary accounts with a claim link | An owner taking custody of a room built for them |
| 2026-08-03 | `@cloudflare/computer`: a SQLite-backed filesystem in a cell, isolate or container per task | A builder's hands |
| 2026-08-03 | Python and JavaScript Workers call each other | The vendored merge kernel beside TypeScript |
| 2026-08-07 | AI Gateway unifies model access and billing | A billing fallback |
| 2026-09-02 | Python Workers run Flask and Django | Small appliance apps as they are |
| 2026-09-15 | Access granted per Worker to people and agents | Operator access |
| 2026-09-22 | Worker Previews with separately provisioned Durable Object storage | Candidates, though storage starts empty |
| 2026-09-30 | Container snapshots and restore | Forking a builder's machine |
| 2026-10-01 | Clef: an open-weights decision model | The risk router in the owner's zone |
| 2026-10-13 | Production issues pushed to an agent by webhook | The standing author's pager |
| 2026-11-13 | Spending limits for Workers and Durable Objects | Protecting the owner's bill |
| 2026-11-20 | Pi tools that wait while the cell sleeps | Builders that sleep |

K2 appears once, as a stream product with subscriptions. What it is was not learned.

## 5. Cloudflare OS

Blog post dated 2026-08-05 and the repository cloudflare/cloudflare-os (Apache-2.0, created 2026-04-15) at
its head on 2026-12-02.

**What it is.** An agent workspace a company installs into its own Cloudflare account, one instance per
company with many users. One supervisor Durable Object per workspace; each app and each connector is a
facet loaded as a Dynamic Worker with only its granted bindings. Self-hosting on workerd is labelled
"coming soon."

**Patterns worth taking.**

- A connector ("gatekeeper") holds credentials and queues every outside act for approval.
- Applying an act has three outcomes: done, known not done, and unknown. Unknown is never replayed.
- A pending act is pinned to the sign-in it was staged under.
- Approval text is typed fields shown as literal text, with a machine-set flag when part is hidden.
- Automatic approval needs two gates: the connector's author and the user's opt-in per kind.
- One read of restricted data permanently suspends automatic approval for that workspace.
- Pending acts are overlaid on later reads. The overlay never invents rows.
- Hooks an agent registers are created disabled.
- `ctx.facets.clone()` forks an app's database. It is used for view-only snapshots with no bindings and no
  network.
- An app remembers the release it last took, and an update arrives as a proposed merge, never automatically.
- Releases are content-addressed bundles with placeholders, promoted as a candidate before being applied.
- Admins see metadata only. Each inspection needs a reason and an expiry and is logged before data leaves.
- Each role opens a different capability object, so a new method must be decided per role to compile.
- Evals call the built app directly, run ten trials, and compare against a baseline with Fisher's exact test.

**Warnings its authors name.**

- They built a CRDT layer over git and deleted it before shipping, choosing one sequencer with conflict
  markers. Their words: "CRDT merge across divergent bases produces nonsense."
- Previewing a change runs it on production storage, so a data migration survives a discard. The fix is
  called a database-fork workstream, and no plan for it was found.
- Nothing checks that a generated change is correct. Accept is a human click.
- The finer observation rules against prompt injection are TODO comments.
- No garbage collection exists for the git object store.

**Two corrections to our August sketch.** A rejected act does not restart from a checkpoint: the kernel
discards that result. And isomorphic-git appears to have been replaced by the project's own codec (the
reader's inference from the package file).

**Decision reached.** Take its patterns and none of its code. It is a workspace for many users sharing
agent-written apps, and our essential pieces would mean patching a supervisor file of 17,267 lines.

## 6. Papers and essays

- **"A Programming Paradigm for Spatiotemporal Composability"** (arXiv 2608.25512v1, Peking University and
  DeepSeek). Effects carry their inverse and are reverted when a component is removed. Components declare
  what they depend on and are activated or deactivated as that changes. The system boundary separates
  acquisition, which stays inside and can be reverted, from emission, which crosses out and cannot. An
  emission is either withheld until certain or compensated. The runtime does not check that an inverse
  truly undoes its effect; that is the author's obligation.
- **Morrell, "Extensible software in the age of LLMs"** (2026-08-18; the author works at Cloudflare). A
  small accountable core that users extend with generated pieces, made safe by object capabilities: the
  extension receives narrow functions and nothing ambient.
- **Morrell, "Working with Dynamic Workers"** (2026-08-18). A trusted harness around user code, bindings
  passed through wrappers that enforce budgets, logs through a tail worker, storage in a size-capped facet.
- **Ink & Switch, "Malleable Software"**, read earlier in the year, for the gentle slope.

## 7. Positions reached during the sitting

1. Rooms run on the owner's account, always. The operator never hosts.
2. Ultrapowers' future is the gate, not swarm width. Readings behind this: one author beat three on a blind
   comparison (n=1 run per arm), and 26 of 27 publishes came at done.
3. Most malleability is data. Code is the last step of the slope.
4. The shared-text merge stays in the factory. A room has one author per change.
5. The room uses only what self-hosted workerd can run. The factory may use anything.
6. The room works with every agent switched off.
7. Build for the first engagement, not for a platform.

Ideas raised and set aside: the Flock itself as cells on a cluster; the weave as a room's filesystem;
building on Cloudflare OS; a user's own fork of an app merging back.

## 8. Not yet known

- What the workerd release contains.
- Whether facet cloning, the Worker Loader and Python Workers exist on self-hosted workerd.
- Whether a subscription can pay for a model call made on behalf of an agent whose mind is in a cell.
- Cold-start and memory figures on a machine an owner would hold.

## 9. Later readings, 2026-12-03 and 2026-12-04

Added after the sitting. Each was read once on the date given.

**The first self-hosted workerd release (2026-12-03).** Cloudflare's changelog entry and workerd.dev's
overview, guarantees, limitations, Cloudflare compatibility, Durable Objects, facets and Dynamic Workers
pages.

- workerd runs Workers and Durable Objects from a `wrangler.json` on your own machines. Several instances
  pointed at one bucket (S3 with conditional writes, R2, or `gs://`) form a cluster, behind
  `--experimental`, under Apache-2.0.
- Each object has one leader, chosen by a conditional write with a fencing epoch; leases last 20 s. A write
  is acknowledged only after the bucket holds it, about half a second per write in their test.
- The bucket holds Cap'n Proto frames of SQLite pages per object, compacted per epoch; older epochs are
  deleted after a takeover. One instance alone keeps plain SQLite files on disk.
- Facets are supported, in a cluster too. "A root transaction does not include the writes of a facet."
  Dynamic Workers and Python Workers run, experimentally; a Worker Loader class is configured only from
  `config.capnp`.
- Not supported: Workers AI, Vectorize, Browser Rendering, Containers, Workers for Platforms and others.
  Clusters are "meant to run a single application whose code you trust" and are not for production.
- No clone or fork of an object's storage exists on workerd, and none was found in Cloudflare's storage
  API. workerd has no point-in-time recovery.

**A correction (2026-12-04).** "No point-in-time recovery" is true of workerd, not of Cloudflare.
Cloudflare's SQLite-backed Durable Objects offer bookmarks within the last 30 days
(`getBookmarkForTime()`, `getCurrentBookmark()`), and `onNextSessionRestoreBookmark()` restores the
whole database of the same object on its next start. Nothing says a bookmark can be applied to another
object, so it rewinds a room but never copies one. It does not run in local development.

**What followed.** The operator made self-hosting no longer a design gate (2026-12-03). A spike ran
Doltlite 0.51.18 inside a Durable Object on local workerd (2026-12-04, n=1), and TinyBase 10.1's
authorized sync was checked against its source and a local test (2026-12-04, n=1). The sketch's §15
records what each changed.

## Sources

- https://github.com/cloudflare/workerd/releases
- https://github.com/cloudflare/workerd/pulls?q=is%3Apr+author%3Ary
- https://github.com/denoland/celld
- https://github.com/earendil-works/pi/tree/main/packages/durable
- https://github.com/earendil-works/pi-durable-cloudflare
- https://github.com/earendil-works/pi-claude-code
- https://developers.cloudflare.com/containers/
- https://developers.cloudflare.com/changelog/
- https://blog.cloudflare.com/cloudflare-os
- https://github.com/cloudflare/cloudflare-os
- https://jeremymorrell.dev/blog/extensible-software-in-the-age-of-llms/
- https://jeremymorrell.dev/blog/working-with-dynamic-workers/
- https://www.inkandswitch.com/essay/malleable-software/
- https://developers.cloudflare.com/changelog/post/2026-12-03-workerd-self-hosted-durable-objects/
- https://workerd.dev/docs/guarantees/
- https://workerd.dev/docs/limitations/
- https://workerd.dev/docs/cloudflare-compat/
- https://workerd.dev/docs/services/durable-objects/index.md
- https://workerd.dev/docs/services/durable-object-facets/index.md
- https://workerd.dev/docs/services/dynamic-workers/index.md
- https://developers.cloudflare.com/durable-objects/api/sqlite-storage-api/
- https://dolthub.com/blog/2026-08-31-doltlite-beta
