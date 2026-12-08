# The Room and the Gate — a sketch for the next generation

**Status: a sketch, unsigned. Read for disagreement.** Written 2026-12-02, evening Pacific, by the operator and
Claude, at the end of one long research sitting. It is the starting point for a clean-room rebuild of both
the first engagement's app and ultrapowers. It supersedes the framing of the August design sketch for the first engagement (2026-08-23, private)
where new evidence arrived, and keeps that sketch's invariants because they held. This copy is public, so
the engagement and its people are not named.

**Revised 2026-12-03** to agree with `2026-12-03-verification.md`, which is the later thinking on how a
change is judged. §14 lists every revision. Where that note marks a position as not adjudicated, this sketch
says so too and keeps its own text.

**Revised 2026-12-04** after the operator's decisions on ownership and platform, a reading of the first
self-hosted workerd release, a spike of Doltlite inside a Durable Object, and a check of TinyBase 10.1's
authorized sync. §15 lists every revision.

**Revised 2026-12-06** after the operator asked what fits in a room beyond a small business, and whether
views can span rooms. §16 lists every revision.

**Revised again 2026-12-06** after a review for internal consistency before the first build. §17 lists every
revision.

**Revised a third time 2026-12-06** after the first build ran steps 1 to 3 of §10 on a test bench, and the
operator's seven rulings on what it found. §18 lists every revision. The HTML page beside this file was brought
up to date in the same change; where the two differ, this markdown is the source of truth.

Nothing here is an implementation plan. No tool is chosen for good. Every fact read during the sitting carries
its date in §13, and every fact not yet tested is listed there as unverified.

---

## 1. The whole idea in five sentences

A small business owns a **room**: a small piece of software, on the owner's own account, that runs the
business and can be reshaped by asking. Almost every change the owner asks for is a dated value, a view, or a
small fenced extension, and none of them can reach the money. No change reaches production by being deployed.
It is built as a **candidate** in a copy of the room, judged by machines as a difference from the version
running today, over the business's own history, and then **elected** by the owner. The machinery that builds, judges and elects is **the gate**, and the gate
is what ultrapowers becomes.

Production is one candidate among many. Shipping is choosing.

A business is the first room, not the definition of one. §4h says what a room is and what crosses between
rooms.

---

## 2. The constitution

Ten rules. Everything later in the sketch is derived from them, and a design that breaks one is wrong however
clean it reads.

1. **The developer's code, the business's data.** The kernel's code belongs to the developer who ships it.
   The data always belongs to the business, whoever wrote the code that holds it. The room runs on an
   account or a machine the owner holds. Its data is ordinary SQL tables, and the business can take them
   away at any time as a plain SQLite file that any SQLite tool opens. The operator never hosts rooms.
2. **Build on what Cloudflare runs.** Durable Objects, facets, Dynamic Workers, SQLite, alarms. Self-hosted
   workerd is expected to follow, so running there is not a design gate (operator, 2026-12-03). The room
   keeps its platform list short all the same, because every product on it is one more thing an owner's
   account must hold.
3. **One person can read the whole kernel.** The kernel has a line budget, reported on every change. The first
   budget is two thousand lines (a target, not a measurement). It counts the room's own source, not vendored
   packages and not tests.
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
    unchanged from ultrapowers. In the gate a judgment may route or suggest, and it never passes or fails a
    change.

---

## 3. Who is who, and where things run

| Role | Who | What they do |
|---|---|---|
| Owner | The business owner | Asks, picks, approves. Never reads code or tests. |
| Second seat | The bookkeeper | Their own identity, their own lanes, their own rights. Never a view of the owner's seat. |
| Operator | The developer, later certified successors | Embeds, ships kernel releases, holds the maintenance relationship. |
| Standing author | An agent that lives in the room | Owns coherence. Writes every owner-scale change. Wakes when something breaks. |
| Builders | Agents in the factory | Build kernel releases and large first builds for the operator. |

The owner and the bookkeeper are the first engagement's seats. In any other room the seats are whatever roles
hold read, read-write or admin on its stores and appliances (§4g).

Two custody zones, and one rule between them:

| | The room | The factory |
|---|---|---|
| Whose account | The owner's | The operator's |
| What it may use | A short list of what Cloudflare runs (rule 2) | Anything |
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

- **One namespace per appliance** in the room's Doltlite file (§5a): its own tables under its own prefix,
  versioned and branched with everything else, and dropped whole when the appliance is removed. A facet, if
  an appliance has one, holds only what may be lost, such as a cache.
- **One Dynamic Worker per appliance**, loaded from source, handed only the capabilities it was granted, with
  no outbound network at all.
- **One capability object per seat.** The owner and the bookkeeper each receive a different object when they open the room.
  A new kernel method does not compile until someone decides which seats may call it.

This is the layout Cloudflare OS uses. We take the layout and none of its code (§9).

**The first build bundled its app instead** (2026-12-06). Every app version was bundled with the Worker and
listed in code; the registry said which version was in force, and an election switched between bundled
versions. The app received one context per event (a database handle bound to one branch, the event's number,
time and random numbers, the knobs as of that event, and a way to propose an outside act) and no network,
clock, environment or credential. What this does not prove is that an app cannot reach around that context: a
bundled module can import anything, and a Dynamic Worker cannot. **Ruling (operator, 2026-12-06):** fine for
steps 1 to 3 of §10; loading must change to a Dynamic Worker before a standing author exists (§4f), because
then the code on the ballot is no longer the operator's.

**One ledger, not one object.** A room has many objects: an agent's mind, each candidate's copy, anything
facing the public. What is single is the order of business events. Every write to business facts passes one
sequencer in the supervisor, gets the next number, and is written to the ledger before anything acts on it.
Appliances react to the ledger in that order and never write to one another directly. Exact replay, on which
the gate rests, depends on this.

**The room never waits on the outside.** If handling an event paused for an outside answer, other events
could be handled in the gap. So every slow thing is two events: a request recorded going out, and the result
arriving later with its own number.

The sequencer is ours to build. workerd's facet documentation says "a root transaction does not include the
writes of a facet" (read 2026-12-03), so the platform gives no single order across the supervisor and its
facets.

### 4b. What the kernel contains

Seven things, and nothing else.

1. **The ledger.** Append-only, actor-attributed, numbered events. The class of change that rewrites a ledger
   row is empty. The ledger is the audit trail, the observability surface, and the replay source for every
   judgment the gate makes. So it records what came in, not only what resulted: the time each event was
   handled, any random number drawn, every answer an outside service gave, and the order. A short list of
   always-true sentences, such as "the books balance", is checked inside each write, and a write that would
   break one is refused. Each sentence carries a list of standing exceptions that may only shrink, because
   real books arrive with open mismatches. A request is numbered when the room takes it; the clock a browser
   stamped on it is ignored (§4g). Every request taken gets a number, accepted or refused, and a refusal is
   recorded with its reason, so a replay reproduces refusals too.
2. **The knob store.** Every business rule is a triple: value, effective-from, set-by. The kernel ships the
   validators and the owner supplies the values. A validator may be narrowed by the operator and is never
   widened silently.
3. **The money spine.** Numbering, deduplication, totals, approvals above a threshold. Deterministic code that
   must reproduce every historical invoice exactly before any change to it is accepted.
4. **The Broker** (§4c).
5. **The registry and loader.** Which appliances exist, at which version, with which grants.
6. **The election table.** Which candidate is production, which came before, and what each election's inverse
   is.
7. **The seats.** This includes how seats reach the room: the sync server and the inbox consumer (§4g) and the
   public edge (§4c).

**Where the truth is.** Three places hold state, and only one is true. The ledger is the record of what came
in. Doltlite's `main` (§5a) is the truth about the business. A TinyBase state table (§4g) is a projection of
`main`, rebuilt from it after a crash or an election, and never read back as a source.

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

**Requests coming in.** A website or a customer's payment page means strangers. They reach a separate,
stateless edge that can only place a typed request into the room. Public traffic never reaches the supervisor
directly.

### 4d. The slope

How an ask is routed. Each row is a larger step with a larger blast radius, and the owner climbs by asking for
more, never by learning more.

| The owner asks for | What it becomes | Who judges it | Worst case |
|---|---|---|---|
| A rule changed | A dated knob value | The validator | Wrong math from the cutoff forward, undone by re-dating |
| Something shown | A view generated from a fixed catalog of pieces, with no network | The owner's eye | A bad layout |
| A new tool | An appliance: a Dynamic Worker with its own tables in the room's Doltlite file and granted capabilities | The gate | Its own mess, which is removed whole |
| A new lane, stage or shape of data | A migration with a forward step and a backward step | The gate, including the undo check | A reshaped board, reversible within a window |
| A wall moved | Nothing. An issue for the operator, with a date. | The operator, in the factory | None |

Knobs and views skip the gate's slow judges entirely. If they did not, the slope would be a queue.

The verification note proposes three changes to this table, none adjudicated. The row a finished candidate
belongs to is read from what it actually touched, so a wrong routing cannot let a larger change through the
cheap lane. A knob change shows its difference over history before the owner confirms, if replay takes
seconds. And a view's worst case is more than a bad layout unless its pieces cannot misreport the data, which
is why pieces are built once by the operator and report their own state.

The first owner's own instinct, one small Flask app per concept, is honoured by the appliance row. Python Workers run
Flask on Cloudflare (read 2026-09-02), which is enough under rule 2.

### 4e. The router

The choice of row is a judgment, so it is a question put to a decision model, never a regex and never a
sentence in a prompt. It decides what to try, and nothing more. Low confidence takes the heavier row. The questions live in one data file beside their
reader, as they do in ultrawrite today. An open-weights decision model now exists (Clef, read 2026-10-01), so
this judgment can run in the owner's zone.

A refusal is never "I can't." It names the wall, opens the issue, and gives the date of the operator's next
working session.

### 4f. The standing author

One agent lives in each room. Its memory, its unfinished work and its schedule are held in a Durable Object, so a crash
or an expired sign-in costs it nothing: new hands attach and it continues mid-thought. It sleeps at no cost
and wakes on four things: an owner's ✎ note, a check failing or an outside act being held, a release arriving
from the operator, or a schedule the owner enabled.

It carries the owner's agent package (identity, voice, restrictions, accumulated business knowledge), loaded
before the room describes itself. The package is a directory of plain files the owner can
walk away with.

It is the single author of every owner-scale change, which is how a room stays coherent across a year of
elections.

### 4g. Clients: sync, seats and stores

A page reads the room through a TinyBase store kept in sync over a WebSocket with a server-side store in the
room (TinyBase 10.1, `WsServerDurableObject`). The page reads with ordinary hooks and needs no fetch code. It
changes nothing directly: it asks. One rule makes the sync safe for a ledger: **no two writers ever own the
same cell.**

- **Stores split by audience.** A room holds several stores, one per audience, such as the owner, the
  bookkeeper and the public page. A store's reader can read all of it, so what an audience may not see lives
  in a store it cannot join. The public audience is the exception: its store is a read-only copy the room
  pushes out to the separate edge (§4c), and a stranger's request enters at the edge as a typed request,
  never as a row in a store the supervisor hosts.
- **Three coarse roles.** Each seat, or a role that seats share, holds read, read-write or admin on each store
  (data) and on each appliance (code), in the manner of a shared document. Admin on code is the right to ask
  for changes to it and to see its candidates. Electing stays with the owner, who may hand it to another
  seat for named appliances (operator, 2026-12-04). The roles decide which capability object a seat receives (§4a); TinyBase's
  `authorize` admits a socket to a store and marks a reader read-only.
- **Each store is its own Durable Object, admitted by the supervisor** (operator's ruling, 2026-12-06, after
  the first build). TinyBase's `WsServerDurableObject` serves one store per object, so each store path,
  `<store>/e<election number>`, is its own object. It asks the supervisor to admit every socket, forwards
  each new inbox row to the supervisor's sequencer, and receives state rows only from the supervisor. What
  stays single is the order of events: every request still gets its number in the supervisor (§4a). The
  supervisor's memory holds Doltlite only, and a seat's key arrives as a cookie or a bearer header, never in
  the address.
- **Sign-in is not designed yet.** The first build opened a seat with a key the operator issues. Only the
  key's hash is stored, in native SQLite beside the ledger, and issuing it is recorded in the ledger without
  the key. Facts that exist before the room does come in as ordinary numbered requests from a reserved seat
  named `import`, which only the operator's key can use; `import`, `operator` and `broker` can never be issued
  a key. This is a test bench's stand-in: in a real room the operator's access is metadata only (§6), and how
  an owner and their people sign in is still open (§12).
- **Inbox tables and state tables.** A browser may only add a new row, whole, to an inbox table. Only the
  room writes state tables. The room takes each inbox row as a typed request: it numbers it, checks the
  always-true sentences, writes the ledger and the Doltlite tables, then updates the state tables, or refuses
  with a reason. TinyBase's `canWriteCell` enforces the split: it refuses any write to a state table and any
  write to an inbox row that already exists. A refused write is undone in that browser alone.
- **The election number is in the sync path.** At an election or an undo the path changes, and the page drops
  its copy and loads the new one. A browser never holds anything the room has not accepted, so nothing is lost.

The room owes four duties that TinyBase does not do for it:

1. **A request is written whole, in one change.** A row whose cells arrive in two changes is cut in half.
2. **An inbox row id is used once.** A consumed id sent again with a fresh stamp is accepted as new, so the
   room skips ids already in the ledger.
3. **At an election the room closes the old path's sockets.** `authorize` runs only when a socket joins.
4. **Each election starts a fresh inbox.** A deleted row leaves a stamp in the store for good, so a new path
   is also the cleanup. With a store per object, a new election number is a new object, so the fresh inbox and
   the cleared old store come for free.

All four ran on Cloudflare in the first build (2026-12-06): the first two in 2 of 2 runs, and at an election
the old path's socket closed with code 4000, the old path admitted nobody, and the new path carried the state
with an empty inbox (n=1).

What this costs users:

| What a user does | Cost |
|---|---|
| Fill a form, place an order, record a payment, tick a shared checklist | None. One request per action. |
| A quick inline edit, or drag to reorder | The saved value arrives after the room answers. The page shows the user's own pending request meanwhile, because their inbox row reaches their store at once. |
| Two people change the same price at once | The room decides, not a clock. A request says which version it saw, so the room can refuse a stale overwrite. |
| Save on every keystroke | Floods the ledger. Pages save when a field is left. |
| Several people typing in one paragraph live | Not possible. A document that needs it would get its own text store outside the ledger. |
| Work offline | Requests wait and land later, and may be refused with a reason. Nothing unaccepted shows as saved. |

Checked on 2026-12-04 against TinyBase 10.1.0's source and a local test with two writers and a reader on
`createWsServer` (n=1 run). The Durable Object server then ran on Cloudflare in the first build: 38 of 38
checks in 2 of 2 runs, and a request took 196 to 454 ms from inbox row to state row from a laptop in Pacific
time (medians 261 and 305 ms, n=30 each, 2026-12-06). Whether a facet can carry a sync socket through its root
is not known; the store objects above do not need it.

### 4h. What a room is, and what crosses between rooms

**No transaction spans rooms. Messages, references and reads do.** A room is one electorate, one ordered
history and one set of always-true sentences. A business is one example. So are a person, a household, a
team, a match, a study, a classroom and a contract. Cloudflare calls the unit of a Durable Object its atom:
"the largest unit you need to update atomically, and the smallest unit you can serve on its own" (read
2026-12-06).

A thing is one room if it answers yes to five questions:

1. **One electorate.** One party decides how its rules change.
2. **One truth at every instant.** Its facts must agree at every moment, such as seats sold never exceeding
   seats.
3. **One writer's pace.** Its writes fit one single-threaded writer. Cloudflare's soft limit is 1,000
   requests a second per object, and about 200 at 5 ms a call; a room's own figure, with the ledger and
   Doltlite, is not measured.
4. **One box.** It fits 10 GB of SQLite, with large files in R2.
5. **Stands alone.** It keeps working when its neighbours are down.

What fails a question has a known remedy:

| Fails | Shape | Remedy |
|---|---|---|
| One electorate | A truth two parties own: a trade, a shared ledger | A treaty room both elect, or a saga between their rooms |
| One truth | Facts that need only agree in time | Rooms that message each other |
| One writer's pace | Too hot: a flash sale, a fast game, telemetry | Shard by a stable key, or keep the stream outside the ledger |
| One box | Too big: an archive, media, years of readings | Bytes in R2, history in an analytics store, the working set in the room |
| Stands alone | A question over everyone: search, totals, feeds | An index fed by rooms, never a room that wakes all the others |

**Six patterns make many-room apps.**

1. **A room per person, plus shared rooms.** What is mine lives in my room. A shared room holds what we
   agreed and refers to my things. A page syncs one store per room it belongs to.
2. **A directory room.** It knows which rooms exist and who belongs to each, and it is never on the hot
   path.
3. **Messages between rooms.** A message out is an outside act: proposed, recorded in the sender's ledger,
   and applied through a gatekeeper (§4c). A message in is an inbox request, numbered in the receiver's own
   ledger or refused with a reason (§4g). Delivery is at least once, so the receiver skips ids it has seen.
4. **Sagas.** A process across rooms runs as steps, each with its undo: the Broker's lifecycle pointed at a
   neighbour. A coordinator room or a Cloudflare Workflow drives it.
5. **Treaty rooms.** A fact two parties must hold lives in a small room whose rules change only when every
   party elects the change.
6. **Projections.** A room publishes a chosen slice of its events, stamped with its ledger and election
   numbers, to an index: another room, D1, or an analytics store.

**Replay still holds.** Because a neighbour's message enters through the inbox and is recorded in the
ledger, a room replays from its own ledger alone. Because a message out is an outside act, the held emission
(§5e) catches a candidate that would send a neighbour something different.

**Views across rooms.** A view asks each room at read time (fresh, but it wakes every room), reads an index
fed by projections (fast, but the index holds a copy), or sends a small query with no network to each room
and gets back only the answer (the data stays home). None sees one instant across rooms. Each part of a view
can say which ledger number and election it was read at.

**Rooms on other accounts.** Workers RPC and bindings reach only Workers on the same Cloudflare account
(read 2026-12-06). A room on its owner's own account is reached over HTTPS or a WebSocket with a credential
the owner grants. Cap'n Web, Cloudflare's open-source RPC library, passes capabilities across that line, so
a room can grant a view a stub it can later revoke.

**What many rooms cost.** Each room elects its own code, so two rooms that talk may run different versions.
Their messages are contracts, versioned like a public interface, and a change to one is the only change the
gate must judge across rooms (§12).

---

## 5. The gate

This is ultrapowers, next generation. Today it runs a plan and dies. Here it is a room's legislature: the
candidate is on the ballot, its computed difference from today's version is the case for it, and the receipt
is what the owner reads.

How a candidate is judged was rewritten a day after the rest. `2026-12-03-verification.md` holds the design,
its prior art and its order of proof. §5c below is a summary of it.

### 5a. A candidate

A candidate is a copy of the room: the changed code, plus a copy of the data. Its copy holds no credential
at all, so withholding outside acts is not a switch that can be left in the wrong position. A candidate can
read everything and say nothing.

**The leading way to copy the data is a Doltlite branch.** Neither Cloudflare nor workerd can clone a Durable
Object's storage (read 2026-12-03 and 2026-12-04). So the room's business tables live in
[Doltlite](https://dolthub.com/blog/2026-08-31-doltlite-beta), DoltHub's fork of SQLite with git-style
branches, diffs and merges, and `main` is production. A candidate is a branch off `main`. Its code, a Dynamic
Worker with no credential, is handed a stub bound to that branch: it reads everything and writes only its
branch. The isolation is a capability, not a copy. The ledger and the supervisor's own bookkeeping (the
sequencer, alarms, the Broker's queue) stay in native SQLite beside it, so no branch operation touches them.
`main` is committed at every ledger checkpoint, at least daily, and each commit names the last ledger number
it reflects, so a replay of any window starts from a commit (a design inference, not tested).

A spike on 2026-12-04 (n=1, local workerd, one instance, not Cloudflare) ran DoltHub's WebAssembly build
0.51.18 inside a Durable Object, with the database file stored in the object's own SQLite. On a
20,000-row table:

- a new branch cost about 4 KB, and about 33 KB after a three-row change;
- merging two candidates into `main` took 296 ms;
- edits to different cells of one row merged cleanly, and edits to the same cell came back as conflict rows
  to resolve, not as a failed merge;
- branches and history survived a restart of workerd.

The risks are real. The room's engine becomes a fork of SQLite that DoltHub calls beta, with about 50,000 new
lines of C and a storage format stable only since 0.50. It runs through an unofficial build: Workers will not
compile WebAssembly at run time, so one line of SQLite's JavaScript glue was patched and 11 small modules
precompiled. Tables must have a primary key to be versioned. Stock SQLite tools cannot open a Doltlite file,
so rule 1's plain SQLite file is an export of `main` together with the ledger, in one file.

**On Cloudflare at size** (#1621, 2026-12-06, the first build's stage 1): the same object held a table of
1,000,000 rows in 42.0 MB. A new branch took a median of 34 ms (n=10), a catch-up merge after `main` moved 21
to 1,928 ms, medians 58 and 78 ms (n=10 + 10), and a fast-forward a median of 31 ms (n=10). Cloudflare accepted
the bundle (4,431 KiB, 1,579 KiB gzipped). No stop condition of §10 step 1 fired. Three readings are limits
rather than stops, and are open questions in §12: cleanup with `dolt_gc()` pauses the room for 18.5 to 27.1 s
at this size (n=6), one large write took Doltlite's memory to 183 MB against Cloudflare's documented 128 MB
(n=8, with one failure whose cause was not captured), and four of ten catch-up merges took 0.8 to 1.9 s with
no known reason. The spike needed three changes to run there: a gap in the file is read as zeros, one Doltlite
runtime serves each isolate with a volume per object, and file sizes are kept in memory.

### 5b. The claim

An owner's ✎ note is already a claim in their own words. The standing author restates it as one do-and-see
sentence and the owner confirms it in one touch. Their edit is the claim. Where the ask can be read more than
one way, the owner also rules on a deciding case (§5c).

### 5c. Judged by difference

The first draft had three judges: the claim's own probes, every earlier election's probes, and a shadow run.
The first two are withdrawn. A probe checks one fact its author thought to check, and a standing set of them
rots. The shadow run survives and becomes the centre.

The three inventions below (the signed difference, the deciding case and the held emission, §5e) are the
verification note's proposal and are not yet confirmed by the operator. The control and exact replay are the
parts the first build relies on.

**Production is the specification.** A room already holds one thing its owner trusts, the version running
today. A change is described and judged as a difference from it, never against a written specification.

- **The signed difference.** Today's version and the candidate are fed the same situations: real history,
  history altered in known ways, and every short sequence of actions in a miniature business. Every result
  that differs is collected. The machine fits the shortest rule that explains all of it with nothing left
  over, and the owner signs that sentence with the changed documents beside it: "it would have sent the same
  43 invoices and 2 different ones; here are the two, and here is the rule." A change whose effect has no
  short description is refused.
- **The deciding case.** Agents write several candidates from deliberately different readings of the ask. The
  machine groups them by what they do, finds the smallest real situation that separates two groups, and asks
  the owner which is right. Each answer is kept as a permanent rule of the room.
- **The control.** Every run includes a candidate that changes nothing. If it shows a difference, the
  comparison is not exact and the report is void.
- **Planted mistakes.** Deliberate errors are put in the candidate to count how many the layers above catch.

Money paths are deterministic, so they are compared exactly. Drafted text and the look of a screen are not,
so they are shown to the owner and judged by eye.

Two laws sit over all of it. Models propose, and nothing a model says is evidence: a candidate, a situation, a
rule and a deciding case are each checked by running them. And the agent writing a change cannot see or touch
the checks.

The three combinations were searched for on 2026-12-03 and not found; every ingredient has an ancestor.
Whether a person who does not program can tell a right difference sentence from a subtly wrong one is the
largest unknown (#1630).

### 5d. Two checks that branches make possible

- **The undo check.** Run the migration forward, run the checks, run it backward, and compare with the
  original. "This can be undone" becomes a computed fact. On Doltlite the comparison is two root hashes
  (`dolt_hashof_db`), since identical rows give identical hashes. Run by us on Cloudflare at a million rows: a
  change forward then `dolt_revert('HEAD')` left the hash equal to before in 5 of 5, on each of two objects
  (2026-12-06).
- **The uninstall check.** Install the appliance, remove it, and compare root hashes the same way. An
  appliance that leaves anything behind is not eligible.

The verification note proposes two changes here, not adjudicated. Undo would be proved by replay and not by a
hand-written backward step: un-electing returns to the earlier version and replays the events since, and the
events the old version cannot accept are the stated cost. And uninstall would be checked after the appliance
has been used, not only after it was installed.

The first build takes the replay reading: un-electing is a revert commit (§5e) followed by replay, and no
backward step is written by hand. Whether a migration that reshapes tables needs one stays open.

### 5e. Election

The owner picks. The branch was the rehearsal: the elected change is then applied to live data, and the backward
step is held for a set window. Before the pick, the receipt states what un-electing would cost, including any
outside act that could only be compensated and any that could not be undone at all. It also lists any new
power the change asks for: a permission, a schedule, a kind of outside act.

On Doltlite, election is a catch-up merge then a fast-forward: `main` is merged into the candidate, because
production moved while it was judged, the difference is checked again, and `main` moves to the candidate. A
clean cell-level merge is not proof the result is right, which is why the difference is re-checked.

**A candidate is elected from a clean branch, and replay branches are scratch** (operator's ruling,
2026-12-06). The first build elected the very branch it had replayed history on, so the replay's rows came
into live data with the election. For a stricter rule that changed nothing (0 rows); for a planted candidate
that let editors change status it added 4 rows that never happened in production. So the branch a candidate
is judged on is thrown away after the judgment, and a candidate whose change is to rules only is elected from
a fresh branch off `main` that carries the code change and nothing else. Decided, not yet built: the first
build's code still merges the replay branch.

At each election the new version's always-true sentences are run over all of `main`, and whatever they find
is recorded as that election's standing exceptions (§4b). Without this the first build's stricter candidate
refused every later status change, because one event accepted under the old rule broke the new sentence.

There is one way back. Un-electing is a revert: a new commit on `main` that undoes the election's merge,
written to the ledger like any other event. In the first build `dolt_revert` could not do it, because an
election arrives as a fast-forward of many commits, so the revert is a new commit that puts every table back
to its rows at the commit before the election, checked against the root hash recorded then. Elect then revert
left the hash equal to before in 3 of 3 on Cloudflare, including once when the election had changed rows
(2026-12-06). Requests that arrived in between are then handled again by the earlier version, and those whose
outcome changes are listed. The ledger lives outside Doltlite (§5a), so no branch operation
touches it. Cloudflare's point-in-time restore rewinds the whole object, ledger included, so it is kept for
disaster recovery and is never how an election is undone.

**The held emission.** After the pick, the previous version keeps running, silently, on every live event. A
difference the signed sentence predicts is expected. Any other difference holds the outside act at the Broker
and asks a person before it leaves. A situation nobody foresaw then costs a question, not a wrong act. How
long the old version is kept is open.

### 5f. Tournaments

For asks judged by taste, the gate may build several candidates, each by one author in its own copy of the
room, and let the owner choose blind or by living with each for a day. Each candidate costs tokens, and the
receipt says how many.

### 5g. The time slider

Every election is kept. The room can be served as it stood at any of them, which answers "what changed, when,
and who asked." On Doltlite this is `dolt_at_<table>('<commit>')`. An elected commit is never deleted, so
`dolt_gc()` keeps it.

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
- **Builders become durable.** A builder's mind lives in a Durable Object and its hands are borrowed: an isolate for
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
- **A test bench.** Steps 1 to 3 of §10 may first run on an app with no paying owner (operator, 2026-12-06: a
  volunteer project with no users, ported to a new Worker beside the current one). It proves the room's
  plumbing and exact replay, not the money path, so it is not the first room and does not count against the
  thesis rule in §3.

  The first build did this on 2026-12-06: the volunteer project's workspace, ported, agreed with it on 310 of
  310 scripted requests and on every compared part of the state. One always-true sentence follows the
  incumbent rather than the brief. The brief said "verified needs in audit", but the incumbent accepts draft
  to verified when a working group is named, so the port keeps that rule and the comparison could reach zero.
  **Ruling (operator, 2026-12-06):** the stricter rule stays out of the baseline and arrives by election when
  the operator and the project's owner want it. It was the first build's own election candidate.

No migration day exists in this plan. There is an election, and the incumbent stays available.

A reading of the first engagement's current system on 2026-12-03 (one page and its menu) found about twenty
small tools, each with its own store. Three things follow.

- **The rewrite sorts them.** A tool that owns money facts joins the money spine; one that talks to an outside
  service becomes a gatekeeper; one that owns other facts becomes an appliance; one that only shows facts
  becomes a view. A first guess is about five appliances, a handful of gatekeepers, and the rest views.
- **Recording starts now.** Twenty stores hold results, not a record of what came in. A recorder added to the
  current tools gives real inputs to replay by the time a room exists.
- **The elections come one at a time.** The order pipeline and the money first, run beside the current system
  until the two agree; then each remaining tool, as its own election.

---

## 9. What we take, and what we refuse

| From | We take |
|---|---|
| The August sketch | Room and agent, dated knobs in the owner's hands, the Keeper and the Broker, the second seat, the falsification log |
| Ultrapowers | A fact is a computation, claims confirmed in one touch, judgments as questions, readings with sizes, the plan as a submission. Probes as the only proof stay in the factory and are not carried into a room. |
| The Cordis paper | Acquisition and emission, effects that carry their inverse, extensions that declare what they need |
| Morrell | Object capabilities, no ambient authority, the harness around untrusted code |
| Cloudflare OS | The supervisor-and-facets layout, the lifecycle of an outside act, release lineage, role-shaped seats, metadata-only operator access |
| Pi Durable | An agent that commits before it shows, and resumes mid-turn |
| The platform | Facets, Dynamic Workers, interception of outbound traffic, point-in-time restore |
| Doltlite | Branches, diffs and cell-level merges of rows, as the candidate's copy of the data |
| TinyBase | Synced client stores, with authorization per store and per cell |

What we refuse, and why:

- **Cloudflare OS as a base.** It is a workspace for many users sharing agent-written apps, and our essential
  pieces would mean patching a kernel of seventeen thousand lines.
- **A shared-text merge inside the room.** A room has one author per change. It merges rows only, with
  Doltlite at an election (§5e), never text. The weave stays in the factory.
- **Operator-hosted rooms.** That is a hosted service with a pager and hostage data.
- **Free-form code as the default route.** It is the last row of the slope, never the first.
- **A preview that shares production's data.** That is the gap this whole design exists to close.

---

## 10. The order of proof

A sequence of things to prove, each with the result that would stop it. It is not a schedule.

1. **Read the ground.** On Cloudflare: a facet, a Dynamic Worker with no network, a Python Worker, and
   Doltlite inside a Durable Object at a realistic size (#1621). On the inference route: one agent turn billed
   to a subscription from inside a Durable Object. The earlier stop condition, that loading might exist only on
   Cloudflare's network, is retired with rule 2's old wording (2026-12-04). *Stops if* Doltlite cannot hold a
   room on Cloudflare: the object runs out of memory, merging a `main` that moved takes more than a few
   seconds, or Cloudflare refuses the bundle. Candidates would then need another way to copy data.
2. **The smallest room.** A supervisor, a ledger, one knob, one appliance, one stubbed gatekeeper, two seats,
   and every agent switched off. *Stops if* the kernel cannot stay inside its line budget while doing only
   this.
3. **The first election.** One real ask from the owner's request log, as a candidate on a branch of the
   data, judged by its difference from the running version over the ledger (#1625). *Stops if* replay cannot be made
   deterministic for the money paths, which a do-nothing candidate shows at every run. The verification note
   splits what follows into four steps of its own: fit one sentence (#1627), force a deciding case (#1628),
   hold one emission (#1629), and have a person who does not program read the result (#1630). The note's
   own order of proof (its §14) is the inside of this step and keeps this numbering: its first step, exact
   replay with a do-nothing control, comes before any of the four.
4. **The incumbent's shadow.** The new room against the current app's whole history. *Stops if* the count of
   differing invoices does not fall to zero. It needs a record of what came in, so a recorder goes into the
   current tools first.
5. **The standing author.** One month of real asks routed down the slope. *Stops if* fewer than about four in
   ten are absorbed without the operator.
6. **A second room.** Only when a second paying engagement asks for it. This is where the fleet report, the
   release channel and any platform artifact are first allowed to exist.

**Steps 1 to 3 ran once on a test bench** (§8) on 2026-12-06, every agent off, and no stop fired. Doltlite held
a million rows on Cloudflare (§5a). A kernel of 1,199 of 2,000 lines did the seven parts at their smallest and
the four duties of §4g. A do-nothing candidate showed zero differences in 5 of 5 runs on Cloudflare and 15 of
15 locally, over 318 to 322 ledger events, and a planted change showed exactly the eight requests it touches.
A candidate was elected and un-elected three times through the ledger. What the test bench cannot show is the
money path: the volunteer project has no money, so step 2's line budget for a money spine (§12, question 10)
and step 3's stop condition on money paths are both still untested, and the history replayed was a scripted
session, not a real request log.

---

## 11. What would tell us the sketch is wrong

- The slope absorbs about 40% of the owner's asks, not about 80%, over ninety days.
- The owner treats elections as friction. Three visibly annoyed elections in a row is the signal.
- The kernel outgrows its budget twice.
- Owners will not hold their own accounts, and hosting creeps in.
- An injected instruction produces one unapproved outside act. That halts all expansion of the slope.
- The bookkeeper's weekly reconciliation time does not fall.
- An owner signs a wrong difference sentence, or cannot tell a right one from a subtly wrong one.
- Differences do not compress: most real changes need a sentence too long to read.
- The owner does not use it daily, or does not renew. This outranks every other datum.

---

## 12. Questions left open on purpose

1. Which agent harness runs the standing author. Pi Durable fits the shape and is marked experimental by its
   authors.
2. Whether a subscription can pay for a standing agent's inference, and what the fallback costs if it cannot.
3. How long the backward step of an election is held, and who may shorten it.
4. How candidates' copies of customer data are bounded, expired and counted. On Doltlite a branch is counted
   by its own diff (`dolt_diff_stat`) and expired by deleting it and running `dolt_gc()`; how long a losing
   branch is kept is still open.
5. Where the owner's agent package lives when the room sleeps.
6. Whether Cloudflare OS's gatekeeper kit can be used on its own, saving us the connectors.
7. What the room is called by the people who use it, and what the gate is called once it is no longer a plugin.
8. The licence.
9. ~~Whether the platform gives one order of events across the supervisor and its facets (#1621).~~ Settled
   2026-12-03: it does not, so the sequencer is ours (§4a).
10. Whether the money spine of a business with deposits, credits, returns and drop shipping fits the kernel's
    line budget (#1624).
11. How long the previous version is kept running after an election.
12. Who may elect a treaty room's changes, and what happens when its parties disagree (§4h).
13. How the gate judges a change to a contract between rooms, when each room elects on its own (§4h).
14. How a projection is revoked: what an index must delete when a room withdraws a grant (§4h).
15. How big one room can get before cleanup hurts. `dolt_gc()` rewrites the whole Doltlite file and pauses
    the room while it does: 18.5 to 27.1 s at 42 MB and a million rows (n=6), and 5.7 s on a room of far fewer
    rows whose storage went from 58 MB to 37 MB (n=1), so the pause does not follow file size alone
    (2026-12-06). Ruled for now: it runs on a
    schedule when nobody is on, and a third size is measured before any forecast.
16. Whether a room stays inside Cloudflare's memory limit. One write that updated 10,000 or more rows took
    Doltlite's own memory to 183 MB against a documented 128 MB per isolate (n=8, 2 objects); the object was
    not stopped. One request that updated 100,000 rows and then ran `dolt_gc()` failed with a Cloudflare error
    page, and its cause was not captured (n=1). The figure is the WebAssembly heap, not the whole isolate,
    which a Worker cannot read. Ruled for now: bulk work goes in pieces, and memory is measured again on a
    larger room.
17. Whether judging a change is fast enough for the slope. Replaying one window of 318 to 322 events through
    both versions took 31 to 67 s on Cloudflare (n=5) and 8.5 to 20 s locally (2026-12-06). §4d's hope that a
    knob change shows its difference over history before the owner confirms needs seconds, not a minute.
18. How an owner and their people sign in. The first build used keys the operator issues (§4g).

On question 7: **Showtime** is the working name for the pattern as a whole (operator's pick, 2026-12-03),
with a draft theater vocabulary in the verification note's appendix. Nothing is renamed.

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
- The first self-hosted workerd release: Cloudflare's changelog entry and workerd.dev's guarantees,
  limitations, Durable Objects, facets and Dynamic Workers pages (2026-12-03).
- Cloudflare's SQLite storage API and its point-in-time restore, DoltHub's Doltlite posts, and our own spike
  of Doltlite 0.51.18 inside a Durable Object on local workerd (2026-12-04, n=1).
- TinyBase 10.1.0's source and release notes, and our own test of its authorized sync (2026-12-04, n=1).
- Cloudflare's Durable Objects limits and architecture guidance, Workers RPC, D1 limits, Workflows,
  Dynamic Workers, Workers for Platforms and Basin pages, Cap'n Web's repository, and workerd.dev's
  limitations and compatibility pages (2026-12-06).

Settled by the 2026-12-03 release (read, not tested):

- **What the workerd release contains.** Workers and Durable Objects on your own machines from a
  `wrangler.json`, clustered over one bucket behind `--experimental`, under Apache-2.0.
- **Loading.** Facets are supported; Dynamic Workers run, experimentally, loaded only from `config.capnp`.
- **Cloning.** No clone or fork of a Durable Object's storage exists, on workerd or on Cloudflare. The
  Cloudflare OS reading above was wrong on this point. Candidates copy data with Doltlite branches (§5a).
- **Python Workers** run on self-hosted workerd, experimentally, with no flag.
- **One order of events.** A facet's writes are outside its root's transaction, so the sequencer is ours (§4a).

Not yet known:

- Whether a subscription-billed model call can be made on behalf of an agent whose mind is in a Durable Object.
- The current contents of the first owner's request log.
- Cold-start and memory figures for any of this on a machine the owner would actually hold.
- How many writes a second one room takes with the ledger and Doltlite (§4h). Not measured as a rate; one
  request at a time took 53 to 1,310 ms on Cloudflare, median 266 ms (n=310, 2026-12-06).
- How long a message takes from one room's ledger to another's on Cloudflare (§4h).
- Whether a facet's work completes inside the supervisor's turn. The first build used no facet.

Settled by the first build (2026-12-06, on Cloudflare unless it says otherwise; receipts in its report):

- **Doltlite on Cloudflare at size.** It runs, with the readings and limits in §5a and §12 questions 15 and 16.
- **A client request from inbox row to state** takes 196 to 454 ms from a laptop, medians 261 and 305 ms (n=30
  each, §4g).
- **Memory for Doltlite and the synced stores together** is not a question this design asks: each store is its
  own object (§4g). Doltlite's memory in the supervisor was 8.4 to 21 MB.
- **Cold start after a redeploy** took 425 to 649 ms from a laptop against 308 ms warm (n=5 each); opening the
  million-row file inside the object took 3 to 4 ms.

---

## 14. Revised 2026-12-03

Made to agree with `2026-12-03-verification.md`. The original is commit `75a06dfa`.

| Where | What changed |
|---|---|
| §1 | A candidate is judged as a difference from the version running today |
| §2, rule 10 | A judgment may route or suggest and never decides |
| §4a | One ledger, not one object; the room never waits on the outside |
| §4b | The ledger records what came in; always-true sentences are checked on every write, with standing exceptions |
| §4c | A separate way in for public traffic |
| §4d, §4e | Three proposals noted as not adjudicated; the router decides only what to try |
| §4f | The standing author wakes on a failed check or a held act, not a red probe |
| §5, §5a, §5b | The gate's framing; a candidate holds no credential; the deciding case |
| §5c | Three judges replaced by judgment by difference. The two probe judges are withdrawn. |
| §5d | Undo by replay and uninstall after use noted as not adjudicated |
| §5e | New powers on the receipt; the held emission |
| §8 | The current system is about twenty tools: how they are sorted, recording now, one election at a time |
| §9 | Probes as the only proof are not carried into a room |
| §10 | Steps 3 and 4 point to the verification note's steps and the recorder |
| §11, §12, §13 | Two more ways to be wrong, three more open questions, the working name, one conflicting reading |

Not changed: the ten rules apart from the clause on rule 10, the Broker's lifecycle, the factory, and the
positions on Cloudflare OS, the shared-text merge and building for the first engagement.

---

## 15. Revised 2026-12-04

From the operator's decisions of 2026-12-03 and 2026-12-04, the workerd release read on 2026-12-03, the
Doltlite spike (#1625) and the TinyBase check, each of 2026-12-04.

| Where | What changed |
|---|---|
| §2, rule 1 | The developer owns the kernel's code; the business always owns its data, and can take it as a plain SQLite file |
| §2, rule 2 | Build on what Cloudflare runs; self-hosting is expected to follow and is not a design gate |
| §3 | The room's platform list follows rule 2 |
| §4a | The sequencer is ours: facet writes are outside the root's transaction. An appliance's data is a namespace in the room's Doltlite file, not a facet's database |
| §4b | A request is numbered on arrival; a browser's clock stamp is ignored |
| §4f, §7, §10, §13 | "Cell", celld's word for a durable home, replaced by "Durable Object" |
| §4g | New: client sync with TinyBase, stores split by audience (the public store served from the edge), read, read-write and admin roles (electing stays with the owner, who may delegate it per appliance), inbox and state tables, the election number in the sync path, the room's four duties, and the cost to users |
| §5a | Doltlite branches are the leading way to copy a candidate's data, with the spike's results and its risks. The ledger stays outside Doltlite; `main` is committed at each ledger checkpoint |
| §5d, §5e, §5g | The undo and uninstall checks by root hash; election as a catch-up merge and fast-forward; un-electing only by a revert, with point-in-time restore kept for disaster recovery; the time slider on Doltlite |
| §9 | Cloning removed from what the platform gives; Doltlite and TinyBase added; the room merges rows, never text |
| §10, step 1 | Read on Cloudflare; the "loading exists only on Cloudflare" stop is retired, and Doltlite at size is the new stop |
| §12 | Question 4 partly answered; question 9 settled |
| §13 | Three readings added; five unknowns settled by the 2026-12-03 release; three new unknowns |

Not changed: the ledger's rules, the Broker, judgment by difference, the factory's shape, and the order of
proof after step 1.

## 16. Revised 2026-12-06

From the operator's question of 2026-12-06: what fits in a room beyond a small business, and whether views
can span rooms. Written up first as a separate note, then adopted by the operator's pick the same day.

| Where | What changed |
|---|---|
| §1 | A business is the first room, not the definition of one |
| §4h | New: no transaction spans rooms, while messages, references and reads do. Five questions for what is one room, remedies for what fails them, six many-room patterns (treaty rooms among them), why replay still holds, views across rooms, rooms on other accounts, and the cost of versioned contracts between rooms |
| §12 | Questions 12 to 14 added: treaty rooms, contracts between rooms, revoking a projection |
| §13 | One reading added; two unknowns added |

Not changed: the kernel's seven parts. A neighbouring room is reached through the Broker and the inbox the
kernel already has.

## 17. Revised again 2026-12-06

From a review for internal consistency before the first build (operator's pick, 2026-12-06). Nothing in the
design changed; stale sentences were brought in line and eight unstated answers written down.

| Where | What changed |
|---|---|
| Header | The HTML page is marked as behind; this markdown is the source of truth |
| §2, rule 3 | The line budget counts the room's own source, not vendored packages or tests |
| §3 | The owner and bookkeeper are the first engagement's instance of §4g's roles |
| §4b | A refused request is numbered and recorded; item 7 includes the sync server, inbox consumer and edge; the ledger, Doltlite `main` and TinyBase state each have one stated role |
| §4d | The appliance row says Doltlite tables, not a facet, agreeing with §4a |
| §5a | Each commit names its ledger number; rule 1's export carries the ledger; the Cloudflare step is #1621, not #1625 |
| §5c | The three inventions are marked as not yet confirmed |
| §5d | The first build undoes by revert and replay, with no hand-written backward step |
| §8 | A test bench may run steps 1 to 3 without becoming the first room |
| §10 | Step 1 cites #1621; the verification note's order of proof sits inside step 3 |

## 18. Revised a third time 2026-12-06

From the first build (`popmechanic/showtime-room`, steps 1 to 3 of §10 on the test bench of §8, 2026-12-06) and
the operator's seven rulings on its report the same day. Each departure from the sketch is recorded where it
applies, with the ruling beside it.

| Where | What changed |
|---|---|
| Header | The HTML page is up to date again |
| §4a | The first build bundled its app instead of loading a Dynamic Worker; ruled fine for steps 1 to 3 and to change before a standing author exists |
| §4g | Each store is its own Durable Object, admitted by the supervisor (ruled); sign-in by operator-issued keys as a test bench's stand-in; the four duties and the round trip measured on Cloudflare |
| §5a | Doltlite on Cloudflare at a million rows, with its three limits and the spike's three changes |
| §5d | The undo check's root-hash comparison run at size |
| §5e | Elect from a clean branch, with replay branches as scratch (ruled; decided, not yet built); standing exceptions recorded at each election; the revert as a restoring commit, since `dolt_revert` cannot undo a fast-forward |
| §8 | The test bench ran: 310 of 310 agreeing; the incumbent's draft-to-verified rule kept, the stricter rule held for an election (ruled) |
| §10 | Steps 1 to 3 ran once with no stop fired; the money path is untested |
| §12 | Questions 15 to 18 added: the cleanup pause, memory against the 128 MB limit, how long a judgment takes, and sign-in |
| §13 | Four unknowns settled by the first build; one added (facets and the supervisor's turn) |

Not changed: the kernel's seven parts, the ledger's rules, the Broker, judgment by difference, and the order of
proof.

---

*End of sketch. Argue with it.*
