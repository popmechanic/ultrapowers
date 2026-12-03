# The Room and the Gate — a sketch for the next generation

**Status: a sketch, unsigned. Read for disagreement.** Written 2026-12-02, evening Pacific, by the operator and
Claude, at the end of one long research sitting. It is the starting point for a clean-room rebuild of both
the first engagement's app and ultrapowers. It supersedes the framing of the August design sketch for the first engagement (2026-08-23, private)
where new evidence arrived, and keeps that sketch's invariants because they held. This copy is public, so
the engagement and its people are not named.

Nothing here is an implementation plan. No tool is chosen for good. Every fact read during the sitting carries
its date in §13, and every fact not yet tested is listed there as unverified.

---

## 1. The whole idea in five sentences

A small business owns a **room**: a small piece of software, on the owner's own account, that runs the
business and can be reshaped by asking. Almost every change the owner asks for is a dated value, a view, or a
small fenced extension, and none of them can reach the money. No change reaches production by being deployed.
It is built as a **candidate** in a copy of the room, judged by machines against the business's own history,
and then **elected** by the owner. The machinery that builds, judges and elects is **the gate**, and the gate
is what ultrapowers becomes.

Production is one candidate among many. Shipping is choosing.

---

## 2. The constitution

Ten rules. Everything later in the sketch is derived from them, and a design that breaks one is wrong however
clean it reads.

1. **The owner's account, the owner's data.** The room runs on an account or a machine the owner holds. Its
   data is ordinary SQL tables that any SQLite tool can open. The operator never hosts rooms.
2. **The room uses only what self-hosted workerd can run.** Durable Objects, facets, Dynamic Workers, SQLite,
   object storage, queues, cron. Anything that exists only on Cloudflare's network belongs to the factory
   (§7), never to the room.
3. **One person can read the whole kernel.** The kernel has a line budget, reported on every change. The first
   budget is two thousand lines (a target, not a measurement).
4. **The room works with every agent switched off.** Frozen but functional. Agents make the room malleable;
   they are never what makes it run.
5. **Money never moves on a model's discretion.** Money paths are code, deterministic, and replayable.
6. **Change is data before it is code.** A knob before a view, a view before an appliance, an appliance before
   the kernel.
7. **Nothing reaches production except by election, and the kernel is not on the ballot.**
8. **Agents never hold credentials.** Every outside act passes through the Broker and lands in one ledger.
9. **One author per change.** Concurrency is for throughput in the factory. A room is read as one thing, and
   one standing author owns how it reads.
10. **A judgment is a question, a fact is a computation, and a reading carries its size.** These three come
    unchanged from ultrapowers.

---

## 3. Who is who, and where things run

| Role | Who | What they do |
|---|---|---|
| Owner | The business owner | Asks, picks, approves. Never reads code or tests. |
| Second seat | The bookkeeper | Their own identity, their own lanes, their own rights. Never a view of the owner's seat. |
| Operator | The developer, later certified successors | Embeds, ships kernel releases, holds the maintenance relationship. |
| Standing author | An agent that lives in the room | Owns coherence. Writes every owner-scale change. Wakes when something breaks. |
| Builders | Agents in the factory | Build kernel releases and large first builds for the operator. |

Two custody zones, and one rule between them:

| | The room | The factory |
|---|---|---|
| Whose account | The owner's | The operator's |
| What it may use | Only what self-hosted workerd runs | Anything |
| Who pays for inference | The owner | The operator |
| What crosses the line | Releases come in as proposals. Nothing but metadata goes out. | |

The business is the operator's service, sold as labor returned. The software is open source, because a custody
promise is empty if the owner cannot run the thing without us. There is no platform today. The thesis rule
stands: no platform artifact until a second paying engagement demands it. This rebuild keeps that rule by
making the first engagement the first room and the gate the only shared artifact.

---

## 4. The room

### 4a. Shape

One supervisor Durable Object per room. That object is the kernel. Around it:

- **One facet per appliance**, each with its own SQLite database, deleted whole when the appliance is removed.
- **One Dynamic Worker per appliance**, loaded from source, handed only the capabilities it was granted, with
  no outbound network at all.
- **One capability object per seat.** The owner and the bookkeeper each receive a different object when they open the room.
  A new kernel method does not compile until someone decides which seats may call it.

This is the layout Cloudflare OS uses. We take the layout and none of its code (§9).

### 4b. What the kernel contains

Seven things, and nothing else.

1. **The ledger.** Append-only, actor-attributed events. The class of change that rewrites a ledger row is
   empty. The ledger is the audit trail, the observability surface, and the replay source for every judgment
   the gate makes.
2. **The knob store.** Every business rule is a triple: value, effective-from, set-by. The kernel ships the
   validators and the owner supplies the values. A validator may be narrowed by the operator and is never
   widened silently.
3. **The money spine.** Numbering, deduplication, totals, approvals above a threshold. Deterministic code that
   must reproduce every historical invoice exactly before any change to it is accepted.
4. **The Broker** (§4c).
5. **The registry and loader.** Which appliances exist, at which version, with which grants.
6. **The election table.** Which candidate is production, which came before, and what each election's inverse
   is.
7. **The seats.**

### 4c. The Broker

One gatekeeper per outside service: QuickBooks, mail, payments. A gatekeeper holds the credential, knows the
service, and is the only code that may speak to it. Every outside act follows one lifecycle:

1. **Propose.** The act is recorded, with a human-readable description made of typed fields, never free prose.
2. **Simulate.** The pending act is overlaid on later reads, so work continues as though it had happened. The
   overlay may hide or change what the service returns and never invents rows.
3. **Approve.** Two gates must both agree before anything is automatic: the gatekeeper's author marks the act
   kind safe, and the owner opts in for that kind. Deleting, spending, sending outside the bound resource and
   changing permissions are never automatic.
4. **Apply.** Three outcomes: done, known not done, and unknown. An unknown outcome is never retried. It holds
   its place until a person clears it.
5. **Compensate.** Each act kind declares what undoes it, or declares that nothing does. A refund compensates a
   charge. Nothing compensates a sent email, and the room says so before the act is approved.

Three standing protections, all taken from Cloudflare OS:

- **A credential fence.** A pending act is pinned to the sign-in it was staged under and cannot apply under a
  reconnected account.
- **A latch.** One read of restricted material suspends automatic approval for that session until a person
  lifts it.
- **Hooks are born disabled.** A schedule or a webhook an agent registers does nothing until the owner turns it
  on.

Prompt injection is treated as the existential threat. The structural defence is that an agent reading
attacker-controlled text can at most propose, and a proposal faces the two gates above.

### 4d. The slope

How an ask is routed. Each row is a larger step with a larger blast radius, and the owner climbs by asking for
more, never by learning more.

| The owner asks for | What it becomes | Who judges it | Worst case |
|---|---|---|---|
| A rule changed | A dated knob value | The validator | Wrong math from the cutoff forward, undone by re-dating |
| Something shown | A view generated from a fixed catalog of pieces, with no network | The owner's eye | A bad layout |
| A new tool | An appliance: a Dynamic Worker with its own facet and granted capabilities | The gate | Its own mess, which is removed whole |
| A new lane, stage or shape of data | A migration with a forward step and a backward step | The gate, including the undo check | A reshaped board, reversible within a window |
| A wall moved | Nothing. An issue for the operator, with a date. | The operator, in the factory | None |

Knobs and views skip the gate's slow judges entirely. If they did not, the slope would be a queue.

The first owner's own instinct, one small Flask app per concept, is honoured by the appliance row. Python Workers run
Flask on Cloudflare (read 2026-09-02); whether self-hosted workerd does is unverified.

### 4e. The router

The choice of row is a judgment, so it is a question put to a decision model, never a regex and never a
sentence in a prompt. Low confidence takes the heavier row. The questions live in one data file beside their
reader, as they do in ultrawrite today. An open-weights decision model now exists (Clef, read 2026-10-01), so
this judgment can run in the owner's zone.

A refusal is never "I can't." It names the wall, opens the issue, and gives the date of the operator's next
working session.

### 4f. The standing author

One agent lives in each room. Its memory, its unfinished work and its schedule are held in a cell, so a crash
or an expired sign-in costs it nothing: new hands attach and it continues mid-thought. It sleeps at no cost
and wakes on four things: an owner's ✎ note, a probe turning red, a release arriving from the operator, or a
schedule the owner enabled.

It carries the owner's agent package (identity, voice, restrictions, accumulated business knowledge), loaded
before the room describes itself. The package is a directory of plain files the owner can
walk away with.

It is the single author of every owner-scale change, which is how a room stays coherent across a year of
elections.

---

## 5. The gate

This is ultrapowers, next generation. Today it runs a plan and dies. Here it is a room's legislature: the plan
is the ballot, the probes are the eligibility rules, and the receipt is what the owner reads.

### 5a. A candidate

A candidate is a copy of the room: the changed code, plus a clone of the data, with the Broker set to withhold
every outside act. A candidate can read everything and say nothing.

### 5b. The claim

An owner's ✎ note is already a claim in their own words. The standing author restates it as one do-and-see
sentence and the owner confirms it in one touch. Their edit is the claim.

### 5c. Three judges

1. **The claim's own probes.** One command per behaviour, computing a fact.
2. **The standing probes.** Every probe from every earlier election in this room. The room accumulates its
   promises the way a court accumulates case law.
3. **The shadow run.** The candidate is fed the business's real events beside production, with its outside
   acts withheld. The report reads: "it would have sent the same 43 invoices and 2 different ones; here are
   the two." Nobody writes this test. The ledger is the test.

Money paths are deterministic, so the shadow run compares them exactly. Drafted text is not, so it is shown to
the owner and judged by eye.

### 5d. Two checks that forks make possible

- **The undo check.** Run the migration forward, run the probes, run it backward, and compare with the
  original. "This can be undone" becomes a computed fact.
- **The uninstall check.** Install the appliance, remove it, and compare. An appliance that leaves anything
  behind is not eligible.

### 5e. Election

The owner picks. The fork was the rehearsal: the elected change is then applied to live data, and the backward
step is held for a set window. Before the pick, the receipt states what un-electing would cost, including any
outside act that could only be compensated and any that could not be undone at all.

### 5f. Tournaments

For asks judged by taste, the gate may build several candidates, each by one author in its own copy of the
room, and let the owner choose blind or by living with each for a day. Each candidate costs tokens, and the
receipt says how many.

### 5g. The time slider

Every election is kept. The room can be served as it stood at any of them, which answers "what changed, when,
and who asked."

---

## 6. Operator releases, and a fleet of rooms

The operator never deploys to a room. A kernel release arrives as a **proposal**. In each room it becomes a
candidate, and that room's own week judges it. The owner elects it when they choose to.

For a fleet, the operator reads one agreement report per room. A release that changes two invoices in one room
and none in twenty-nine tells the operator exactly where to look. This is the mechanism behind "fleet update
rehearsal is a batch job."

The operator's access to a room is metadata only. Every inspection states a reason and an expiry, and is
written to the room's ledger before any answer is returned. If the write fails, nothing is returned.

---

## 7. The factory

Where the operator's own work is made: kernel releases, gatekeepers, and the large first build of a new room.

- **The Flock stays as it is.** It is the throughput tool for large, checkable work, and it is the rollback
  for everything in this sketch. No new effort goes into swarm width.
- **Builders become durable.** A builder's mind lives in a cell and its hands are borrowed: an isolate for
  most work and a container only when a real machine is needed.
- **Git is a photograph.** The factory keeps commits for GitHub and for the PR gate. Rooms keep elections.
- **The factory may use anything on the platform.** Previews, repository storage, containers with credentials
  injected at the edge, hosted browsers.

The factory's product is a release: a content-addressed bundle whose account-specific values are placeholders,
promoted as a candidate before any room is offered it.

---

## 8. The rebuild is the first election

The clean-room rebuild does not replace the running systems. It runs for office against them.

- **The first engagement.** The new room is built beside the current app and fed that app's real ledger. The
  measure is the count of historical invoices it reproduces exactly. When the count is all of them and the
  shadow run agrees for a period the owner chooses, the owner elects the new room. Until then the current app is
  production and remains the rollback.
- **Ultrapowers.** The gate is built by the current Flock, plan by plan. The first room the gate serves is
  the first engagement's. The current engine keeps running until the gate has carried one real election end to end.

No migration day exists in this plan. There is an election, and the incumbent stays available.

---

## 9. What we take, and what we refuse

| From | We take |
|---|---|
| The August sketch | Room and agent, dated knobs in the owner's hands, the Keeper and the Broker, the second seat, the falsification log |
| Ultrapowers | Probes as the only proof, claims confirmed in one touch, judgments as questions, readings with sizes, the plan as a submission |
| The Cordis paper | Acquisition and emission, effects that carry their inverse, extensions that declare what they need |
| Morrell | Object capabilities, no ambient authority, the harness around untrusted code |
| Cloudflare OS | The supervisor-and-facets layout, the lifecycle of an outside act, release lineage, role-shaped seats, metadata-only operator access |
| Pi Durable | An agent that commits before it shows, and resumes mid-turn |
| The platform | Facets, cloning, Dynamic Workers, interception of outbound traffic |

What we refuse, and why:

- **Cloudflare OS as a base.** It is a workspace for many users sharing agent-written apps, and our essential
  pieces would mean patching a kernel of seventeen thousand lines.
- **A shared-text merge inside the room.** A room has one author per change. The weave stays in the factory.
- **Operator-hosted rooms.** That is a hosted service with a pager and hostage data.
- **Free-form code as the default route.** It is the last row of the slope, never the first.
- **A preview that shares production's data.** That is the gap this whole design exists to close.

---

## 10. The order of proof

A sequence of things to prove, each with the result that would stop it. It is not a schedule.

1. **Read the ground.** On self-hosted workerd: a facet, a clone of a facet, a Dynamic Worker with no network,
   a Python Worker. On the inference route: one agent turn billed to a subscription from inside a cell's
   reach. *Stops if* cloning or loading does not exist off Cloudflare's network, because rule 2 then has no
   floor.
2. **The smallest room.** A supervisor, a ledger, one knob, one appliance, one stubbed gatekeeper, two seats,
   and every agent switched off. *Stops if* the kernel cannot stay inside its line budget while doing only
   this.
3. **The first election.** One real ask from the owner's request log, as a candidate on cloned data, judged by a
   shadow run over last month's ledger. *Stops if* replay cannot be made deterministic for the money paths.
4. **The incumbent's shadow.** The new room against the current app's whole history. *Stops if* the count of
   differing invoices does not fall to zero.
5. **The standing author.** One month of real asks routed down the slope. *Stops if* fewer than about four in
   ten are absorbed without the operator.
6. **A second room.** Only when a second paying engagement asks for it. This is where the fleet report, the
   release channel and any platform artifact are first allowed to exist.

---

## 11. What would tell us the sketch is wrong

- The slope absorbs about 40% of the owner's asks, not about 80%, over ninety days.
- The owner treats elections as friction. Three visibly annoyed elections in a row is the signal.
- The kernel outgrows its budget twice.
- Owners will not hold their own accounts, and hosting creeps in.
- An injected instruction produces one unapproved outside act. That halts all expansion of the slope.
- The bookkeeper's weekly reconciliation time does not fall.
- The owner does not use it daily, or does not renew. This outranks every other datum.

---

## 12. Questions left open on purpose

1. Which agent harness runs the standing author. Pi Durable fits the shape and is marked experimental by its
   authors.
2. Whether a subscription can pay for a standing agent's inference, and what the fallback costs if it cannot.
3. How long the backward step of an election is held, and who may shorten it.
4. How candidates' copies of customer data are bounded, expired and counted.
5. Where the owner's agent package lives when the room sleeps.
6. Whether Cloudflare OS's gatekeeper kit can be used on its own, saving us the connectors.
7. What the room is called by the people who use it, and what the gate is called once it is no longer a plugin.
8. The licence.

---

## 13. What was read, and what is not yet known

Read during the sitting (each once, on the date given, none tested by us unless it says so):

- workerd pull requests by Ryan Dahl, October–November 2026: clustering over a shared bucket, facets and
  alarms in a cluster, KV, D1, R2, queues, cron, Workflows, static assets, and "self-hosted Durable Objects"
  help text (2026-11-29).
- Our own measurement on celld 0.5.0 (2026-09-16, laptop, n=20): a facet fork and seed in 16 ms. The same
  reading found that celld had no facet clone and that a facet could not carry a WebSocket through its root.
- Pi Durable's README and its Cloudflare example (2026-12-02): commits before showing, resumes mid-turn,
  storage on a Durable Object's SQLite, forks a conversation at any entry.
- pi-claude-code's README and architecture note (2026-12-02): inference through the official CLI as a child
  process; it rejects inherited proxy and auth-token overrides.
- Cloudflare's changelog, 2025-12-02 to 2026-12-02 (1,080 entries).
- cloudflare/cloudflare-os at its head on 2026-12-02, through three readers who skimmed the largest files.
- The Cordis paper (arXiv 2608.25512v1), sections 1–3 in part and 5–6 in full.
- Morrell's two essays (2026-08-18).

Not yet known:

- What tomorrow's workerd release contains.
- Whether `ctx.facets.clone()` and the Worker Loader exist on self-hosted workerd.
- Whether Python Workers run on self-hosted workerd.
- Whether a subscription-billed model call can be made on behalf of an agent whose mind is in a cell.
- The current contents of the first owner's request log.
- Cold-start and memory figures for any of this on a machine the owner would actually hold.

---

*End of sketch. Argue with it.*
