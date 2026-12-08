# Verification by difference — how a room judges a change

**Status: a sketch, unsigned. Read for disagreement.** Written 2026-12-03 by the operator and Claude, in one
sitting, as the verification facet of `2026-12-02-the-room-and-the-gate.md`. Where the two differ on how a
change is judged (that sketch's §4d, §5c and §5d), this one is the later thinking. The operator set the
direction: as much machine verification as the fixed stack allows, and as little judgment as possible. The
three inventions in §5 are Claude's proposal and are not yet confirmed. Sections marked *not adjudicated* were
never put to the operator as a question.

Nothing here is built or tested. Every outside fact was read once, on 2026-12-03, by a reader agent that
fetched pages and returned summaries; none was checked at its source by us. §16 lists them. The map is
#1620; the steps of §14 are filed as #1627 to #1630, with notes on #1621, #1624 and #1625. §14's steps are
the inside of step 3 of the Room and the Gate sketch's §10, which keeps the one numbering.

---

## 1. The whole idea in five sentences

A room already contains one thing its owner trusts: the version running today. So a change is never checked
against a written specification. The machine runs today's version and the candidate side by side, finds
every place they differ, and fits the shortest sentence that explains all of those differences with nothing
left over. The owner signs that sentence, and answers a concrete case wherever candidates disagree about what
was meant. After the election the old version keeps running in silence, and an outside act that differs in a
way the signed sentence did not predict is held for a person before it leaves.

Production is the specification. The owner signs differences.

---

## 2. Why today's verification is not carried over

The operator's finding, in their words: most of our verification is some form of judgment, so it is slow and
gathers slop, and it is not worth iterating on. Two readings say why.

- **A probe checks one fact that the author of the change thought to check.** Our probes, a unit test and a
  scripted end-to-end test all share this. The operator has found unit tests unproductive in general.
- **Agents write weak checks for their own work.** On one benchmark, agent-written suites were 88% valid and
  caught under 60% of deliberately planted mistakes (read: TestSuiteBench, 165 applications, October 2026).
- **The specification is the weak point, and only the asker can judge it.** Half of one benchmark's
  expert-written specifications were arguably wrong, and two formalisations of the same text agreed 14–59% of
  the time (read: two 2026 papers, §16).

So the new design removes the author's choice of what to check, and removes the written specification.

---

## 3. Four laws

1. **Production is the specification.** A change is described and judged as a difference from the version the
   owner already trusts.
2. **Models propose, and nothing a model says is evidence.** A model may produce a candidate, a situation to
   try, a sentence describing a difference, or a case that separates two candidates. Each is checked by
   running it. No model's opinion passes or fails a change.
3. **Checks belong to the stack, not to the change.** Because every room is the same stack, the rules that
   must always hold are written once and inherited by every change in every room.
4. **Builders sit a sealed exam.** A builder cannot see or touch the checks, so many attempts cannot learn to
   pass them wrongly. The exam holds only rules the builder was told and cases the owner has ruled on, never a
   requirement nobody stated (read: an audit of one benchmark found hidden tests doing exactly that).

Law 2 is the rule-10 sentence of the earlier sketch ("a judgment is a question") taken one step further: in
the gate, a judgment may route or suggest, and it never decides.

---

## 4. The order of preference

Adapted from a talk by Lauren Tan (read from a transcript, 2026-12-03). Spend effort at the top first.

| Layer | What it means in a room | Who does it, how often |
|---|---|---|
| Impossible by construction | An extension holds only the powers it was handed. A view is data from a fixed catalog. A rule is a dated value behind a validator. | The operator, once per stack release |
| Always true, enforced on every write | A short list of sentences such as "the books balance" and "an issued invoice never changes", checked inside the write and refused on a breach | The operator writes the stack's list once. An owner may add their own. |
| Machine exploration | Old and new compared over real history, invented futures and every short sequence in a miniature business (§6) | The gate, on every candidate |
| Measured checks | Mistakes are planted to count how many the layers above catch | The gate, on every candidate |
| One question for a person | "Is this difference what you meant?" | The owner, once per change |

The second layer is the only one whose guarantee does not depend on anyone having foreseen the bug, and it
holds with every agent switched off.

---

## 5. Three inventions

### 5a. The signed difference

**What happens.** Today's version and the candidate are fed the same situations (§6). Every observable result
that differs is collected: ledger entries, proposed outside acts, and what each seat can see. A model guesses
the shortest rule that describes those differences. The machine then runs the rule against every case and
accepts it only if it predicts every difference exactly and predicts none that did not occur.

**What the owner reads.** One sentence, with the documents that changed beside it: "Jobs outside the home
county, dated on or after 3 December, total 3% more. Nothing else changes."

**Two consequences.**

- Nobody writes a specification. It is recovered from behaviour and checked for fit.
- Slop becomes measurable. A change whose effect cannot be described by a short rule is doing things nobody
  asked for, and it is refused. The length allowed is a threshold, so it lives in a policy cell with its
  rollback.

**Two places where "nothing else changes" is stronger than a search.**

- **The fence.** A candidate that holds no power over invoices cannot alter one. For everything outside its
  granted powers, "unchanged" is established by construction, for all inputs.
- **The money tables.** Where money rules are restricted tables and simple arithmetic, a solver can compare
  two versions for all inputs at once and list the regions where they differ. No one writes a proof. This is
  shipped practice for access and network rules and was not found for billing or tax tables (§16).

**What it cannot do.** A change that adds something wholly new has little to differ from, so its sentence is
longer and the deciding case (§5b) carries more of the weight. Text a model drafts and the look of a screen
are outside it (§8).

**Prior art.** Side-by-side replay with grouped differences is established, and three 2026 products aim it at
AI-written changes. Describing when and how two versions differ, symbolically and for all inputs, is a
research line going back to 1994. Fitting the simplest rule to a set of differences exists for database
snapshots. *Not found:* fitting a rule to the observed differences between two program versions with nothing
left over; refusing a change for lacking a short description; a non-programmer's approval of a machine-fitted
sentence as the gate. Prior work runs from a human-written description to a check of differences, and one
2026 system that has a model judge each difference against such a description reports 55% precision. This
runs the other way.

### 5b. The deciding case

**What happens.** Agents write many candidates, deliberately from different readings of the ask. The machine
groups them by what they do. Code is not compared and does not matter: the unit that is elected is a
behaviour. Where two groups disagree, the machine searches for the smallest real situation that separates
them and puts it to the owner.

> A job is part-paid, then voided. Version A refunds the surcharge. Version B keeps it. Which is right?

Each answer removes a whole group and is kept as a permanent rule of the room. The owner is asked only where
the ask was ambiguous, and always about a concrete case from their own business.

**What it cannot do.** If every candidate shares one misreading, no case appears. A July 2026 paper names this
"semantic collapse": samples often agree on one wrong reading. So forcing different readings is essential, and
it is the least studied part. Silence from this judge is never taken as proof the ask was clear.

**How the question is put is open.** One April 2026 study found that a worded choice between outcomes beat
labelling a raw case (88.5% against 64.1%, 18 students). The question may need both: the case, and each
version's outcome in words.

**Prior art.** Grouping candidate programs by behaviour (2022), and finding an input that separates two
candidates and asking an oracle (2010), are established. One 2024 system does nearly this mechanism with a
model in the owner's seat. Showing a user where generated programs differ was proposed, and not built, in a
December 2024 paper. Checks hidden from the builder are in production at one company found, and hiding them
is measured to stop gaming at some cost to honest performance. *Not found:* candidates written on purpose
from different readings; the smallest separating case shown in business terms to someone who is not a
programmer; hidden checks made of an owner's accumulated rulings; any shipped product in which the user
chooses by behavioural difference.

### 5c. The held emission

**What happens.** After an election the previous version keeps running, silently, on every live event. Its
results are compared with the new version's. A difference the signed sentence predicts is expected. Any other
difference holds the outside act at the Broker and asks a person, before anything irreversible happens.

**Why it matters.** No amount of checking before an election covers a situation that has never occurred. With
this, such a situation becomes a question to the owner the first time it occurs. Internal state can always be
replayed, so correctness has to be settled only where an effect leaves the room.

**What it cannot do.** It protects outside acts, not what a person reads on a screen. It costs running each
event twice. How long the old version is kept is open (§15).

**Prior art.** Holding effects at one boundary is forty years old, but the reason has been durability, not
correctness. Running old beside new on live traffic is common, and in every case found the old version still
sends and a mismatch is only logged. Research systems from 2012–2019 keep both versions live with written
rules for expected divergence, and see the difference after the effect. One 2006 research system releases an
output only after several copies agree, but the copies are the same version. The nearest everyday practice is
a bank holding a cheque that fails to match the issuer's approved list until the customer rules on it. *Not
found:* an approved difference rule enforced on each live event at the point of sending, with a hold for a
person.

### 5d. What is and is not claimed as new

Every ingredient has an ancestor. Three searches found the three combinations nowhere. The searches were web
reading on one day, not a systematic review; patents were barely searched. "Not found" is the honest wording.

On whether a person who does not program can do the signing and deciding, the evidence is thin and mixed. A
2015 study (29 people, some with no programming experience) found people could choose between two concrete
outcomes on their own data, and a 2021 study (107 participants) found computed behaviour differences helped
end users pick the program they wanted. A 2025 study reports business users could not reliably verify
AI-generated analyses from natural-language explanations alone. So the documents beside the sentence may carry
more of the judgment than the sentence does. No study was found of an owner ruling on changes to their own
business system.

---

## 6. Where the situations come from

Nobody writes a test case. Situations come from three sources, and the same always-true sentences are checked
after every step of each.

| Source | What it is | What kind of claim it supports |
|---|---|---|
| Real history | Every recorded event the business has had | Complete over everything that has happened |
| Invented futures | Real history resampled and altered in known ways: dates moved across a year end, an invoice split in two, a message delivered twice, amounts scaled | Broad, with a stated count. Each alteration has a known right relation to the original, so no expected answer is written. |
| The miniature business | Two customers, two jobs, a few amounts, dates either side of a cutoff: every possible sequence of actions up to a stated length | Exhaustive within its bounds |

Three requirements follow, and they land on the kernel before the gate.

- **The ledger records what came in, not only what resulted.** The time each event was handled, any random
  numbers drawn, every answer an outside service gave, and the order. Without this, replay is not exact.
- **Every run has a control.** A do-nothing candidate is compared too. If it shows any difference, the replay
  is not exact and the report is void.
- **A seat is a fixed list of actions.** The machine presses those actions directly, with no browser.

---

## 7. What the owner reads

The receipt is assembled from typed fields by code. No model writes it. The numbers below are an illustration.

```
You asked:  add 3% to jobs outside the home county.

What this change does, exactly:
  Jobs outside the home county, dated on or after 3 Dec, total 3% more.
  Nothing else changes.

How that was established:
  4,212 past documents     4,209 identical, 3 differ, all 3 fit the sentence   [see them]
  50,000 invented futures  every difference fits the sentence
  Miniature business       every sequence of up to 6 actions: all rules held
  New powers               none
  Planted mistakes         197 of 200 caught                                   [see the 3]

One thing only you can answer:
  A job is part-paid, then voided. Refund the surcharge, or keep it?

Can be undone until 17 Dec. Undoing would lose: nothing.
```

"New powers" is a line the earlier sketch lacked: any new permission, schedule or kind of outside act a change
asks for is listed before the pick.

---

## 8. Screens, and what is judged by eye

- **A view is data.** Most screen checking needs no browser: the view is checked against the catalog.
- **A piece reports itself.** The gate depends on one contract: *a piece reports its label, value and
  available actions, and accepts an action by name.* Then "the screen shows what the data says" is a
  comparison of two lists, with no screenshot and no model looking at pixels.
- **The first thing proposed to satisfy that contract is Vercel's UI SDK** (read: beta since 2026-11-12). An
  `experiment`, confirmed by the operator in this sitting, on two conditions. Our contract sits in front of
  it, so it can be replaced. And it stays only if, on five or more real screens, what its snapshot says
  agrees with a real browser's own accessibility reading. Its rollback is the contract with another
  implementation behind it. It is dropped if that comparison disagrees, if a release breaks our pieces twice,
  or if it does not run where a room runs.
- **The look is a person's.** A piece's own report says nothing about what is painted. Anything judged by eye
  is shown from a real browser. Drafted text is shown beside what was actually sent on the same occasions;
  amounts inside it come from typed fields and are compared exactly.
- **Kitesurf is set aside** (read: Cloudflare's post of 2026-08-06). It is not the browser an owner uses, and
  it runs only on Cloudflare's network, so at most it is a factory tool for wide, cheap sweeps. Three unknowns
  could rule it out: whether it opens a page that is not public, whether it carries a live connection, and its
  price after beta.

---

## 9. The slope, revisited (*not adjudicated*)

Claude's positions where they differ from the earlier sketch.

- **Lane is computed, not chosen.** The router picks what to try. Which row a finished candidate belongs to is
  read from what it actually touched. A "knob change" that contains anything but one knob row is not one.
- **A knob gets its difference sentence too.** The earlier sketch has knobs skip every slow judge. If replay
  over history takes seconds, the owner should see "last month under this value: 6 invoices differ, +$212"
  before confirming. Whether it does take seconds is unmeasured.
- **Undo is proved by replay, not by a hand-written backward step.** An agent-written inverse is exactly the
  code we cannot fully check. Un-electing means returning to the earlier version and replaying the events
  since. Events the old version cannot accept are listed, and that list is the honest cost of undoing.
- **Uninstall is checked after use.** Install, use, remove, then compare. The ledger keeps its rows by design;
  pending acts and schedules must be zero; anything that now depends on the appliance is listed.
- **Comparison is of contents, not bytes.** Whether two SQLite files can be byte-identical after such a round
  trip is unknown.

---

## 10. Outside acts (*not adjudicated*)

- **In the gate, an outside act is its proposal.** Proposals are typed fields, so they are compared exactly
  like any other result. A candidate's copy holds no credential at all; withholding is not a switch.
- **A gatekeeper is verified in the factory**, against the vendor's own test environment and against recorded
  traffic with its date. A situation in which a candidate asks a service something production never asked is
  reported as "could not be judged", never answered from the live service.
- **The unknown outcome is tested by injected faults** in the stand-in service: a timeout after sending, a
  duplicate, a dropped connection. The fact to compute is that nothing is retried.
- **It cannot be shown** that the real service will behave tomorrow as it was recorded.

---

## 11. Operator releases across rooms (*not adjudicated*; deferred until a second room exists)

- A release is judged in each room by the same machinery, and its signed difference should read "nothing
  changes". A room where it reads otherwise is where the operator looks.
- **Replay is a census, not a sample.** "0 of 1,204 invoices differ" is exact about the past and is not a
  probability about the future. The honest measure of reach is which kinds of event and which rule settings
  the history exercised, so a report states those beside its counts.
- Rooms are not interchangeable. Twenty-nine clean rooms do not make the thirtieth safe.
- The operator sees counts and kinds. Seeing content needs a stated reason and an expiry, as before.
- The incumbent gate judges a new one. A gate never grades itself.

---

## 12. The verifier itself, and agents off

- **Every judge is code.** With every agent switched off, replay, the always-true sentences, the comparison,
  the held emission, election and un-election all still work. Only authoring stops.
- **The control run** (§6) is the verifier's check on itself at every election.
- **Known-bad candidates.** A fixed set of deliberately wrong changes, such as a wrong surcharge, a step that
  loses a column, an appliance that leaves a row behind, an act that tries to escape, which the gate must
  refuse. It is run on every gate release.
- **Planted mistakes** measure the gate on the candidate in hand, and the score is computed outside any agent.
- **Readings.** Elections later undone, and held emissions, are counted with their `n`. They are the gate's
  miss rate in the only terms that matter.

---

## 13. From ultrapowers: what survives, changes and goes

| | |
|---|---|
| **Survives unchanged** | A fact is a computation. A reading carries its size. A claim is confirmed in one touch, with *Please explain*. Three outcomes, never two: pass, a finding, could not run. A candidate judged on a base that has since moved is judged again. A good copy and broken copies to score the checker. No comments; a correction becomes a check or a change to the stack. |
| **Changes** | A probe is no longer a shell command the author writes; a room has no shell and the author no longer chooses the checks. The refusal of a check that already passes before the change becomes the control run. The walk of a built app stays a report and never a gate, and narrows to the look. The proof-gate reader's question, "could this leg fail?", is answered by planted mistakes. |
| **Goes, inside a room** | Per-change probes as the proof. A model reading a diff against a clause. The plan's Files, edges and widths. The shared-text merge. All of these stay in the factory, where the Flock is unchanged. |

---

## 14. The order of proof

Each step names the result that would stop it.

1. **Exact replay with a control**, on the smallest room (#1625's stop condition, sharpened; the kernel's
   part is noted on #1624). *Stops if* a do-nothing candidate cannot be made to show zero differences.
2. **Fit one sentence** (#1627). A planted surcharge change, real or realistic history. *Stops if* no short
   rule fits with nothing left over, or if a wrong rule is accepted.
3. **Force a deciding case** (#1628). One ambiguous ask, candidates from deliberately different readings.
   *Stops if* the candidates collapse into one behaviour on asks a person finds plainly ambiguous.
4. **Hold one emission** (#1629). On the stand-in service, an unpredicted difference after election. *Stops
   if* the act can leave before the comparison.
5. **A person reads it** (#1630). Five real changes put to someone who does not program, some planted wrong.
   *Stops if* they cannot tell a right sentence from a subtly wrong one.
6. **The piece contract**, with the UI SDK behind it, against a real browser on five screens. No issue yet; it
   waits until screens come up.

Step 5 is the one nobody has published and the one the whole design leans on.

---

## 15. What would tell us this is wrong, and what is left open

**Wrong if:**

- Differences do not compress. Most real changes need a sentence too long to read.
- Candidates collapse. Forced readings still agree, so the deciding case rarely appears.
- An owner signs a wrong sentence. One election later undone because the sentence was accepted unread
  outranks every other datum here.
- The sentence is not what people read. If the documents carry the judgment and the sentence is skipped, the
  fitted rule still serves the machine (§5c) but the receipt must be redesigned around the documents.
- The owner tires. Three visibly annoyed elections in a row, as in the earlier sketch.
- Held emissions are frequent enough to be ignored.
- Replay cannot be made exact on a machine an owner would hold.

**Open:**

1. How long the old version is kept running beside the new one, and who may shorten it.
2. How short "short" is for a signed sentence, and in what language the fitted rule is written.
3. How far the solver comparison reaches beyond simple arithmetic.
4. What a brand-new business, with no history and no "today", is compared against. The earlier sketch's answer
   for the first engagement is the incumbent app.
5. Whether the judges count against the kernel's line budget.
6. How different readings of an ask are forced, and how to know they were different enough.
7. Whether a room's storage can be forked off Cloudflare's network. The earlier trail read a facet clone call
   inside Cloudflare OS; today's reading found nothing published on forking. This belongs to #1621.
8. The sections marked *not adjudicated*.
9. The name. **Showtime** is the working name for the pattern as a whole (operator's pick, 2026-12-03), from
   the theater: a stage manager calls every cue in order from the prompt book, and show time is the position
   in that line of cues, not the wall clock. It is a well-known television brand, so it is checked by someone
   qualified before anything is published under it. A theater vocabulary for the other named things is in the
   appendix, as a draft.

---

## 16. What was read, and what is not known

Read on 2026-12-03, each once, by reader agents returning summaries. Figures are as those summaries gave them.
The four research files are kept as written in `2026-12-03-verification-research/`, with an index.

- **A survey of the frontier.** TestSuiteBench (arXiv 2610.13065); a critic pass killing about 78% of
  surviving planted mistakes, with no benefit shown from a second vendor (arXiv 2607.23002); single-agent
  review matching multi-agent; N-version failures being shared; machine-checked proof rates of 27–82% by
  language against specifications of which half were arguably wrong (arXiv 2605.23772); Durable Objects'
  rollback of a write that throws and 30-day point-in-time recovery; Catala's adoption by a national benefits
  agency in June 2026.
- **A talk by Lauren Tan,** from a transcript supplied by the operator: the order of preference in §4, the
  rule that a correction becomes a check or an API change, a feature map with a reusable driver.
- **Prior art for §5a.** Diffy, GitHub Scientist, Echoproof, ProdCast; Jackson and Ladd's semantic diff (1994)
  and differential symbolic execution (2008); Batfish's "this region changes, nothing else does" for network
  rules; Zelkova and Cedar; Affidavit (EDBT 2020) for the simplest rule explaining two data snapshots; Testora
  (ICSE 2026), which judges differences against a description a person wrote; Zhao et al. (CHI 2021) on end
  users reading computed behaviour differences.
- **Prior art for §5b.** Jha et al. 2010; FlashProg (UIST 2015); AlphaCode, CodeT, MBR-Exec; LLMCodeChoice
  (ISSTA 2024); TiCoder; ARTEMIS (ICSE 2026); Socrates (arXiv 2604.08792); "semantic collapse" (arXiv
  2607.01953); ImpossibleBench; SpecBench; an audit of one benchmark's hidden tests; StrongDM's held-out
  scenarios.
- **Prior art for §5c.** Output commit (1985), Speculator (2005), Remus, Durable Objects' output gates;
  parallel runs in banking; N-variant systems (2006), Tachyon (2012), Mvedsua (2019); software change
  contracts (2012–2015); Fowler's event-sourcing gateways (2005); positive pay; agent tool-approval patterns.
- **On non-programmers verifying.** A 2025 study of business users and AI-generated analyses (arXiv
  2508.06484, seen in a search excerpt only).
- **Kitesurf** (Cloudflare's post, 2026-08-06) and **the UI SDK** (ui-sdk.dev, several pages unread).
- **TanStack Oracles,** one post, from a reader agent's summary; its lessons are in §18.
- **Effect,** the repository and four outside articles, from a reader agent's report; the reading is in §19.

Measured by us, earlier: a facet fork and seed in 16 ms (2026-09-16, laptop, celld 0.5.0, n=20).

Not known:

- Whether a non-programmer can tell a right difference sentence from a subtly wrong one (#1630).
- How fast replay, the invented futures and the miniature business run on any machine.
- Whether anyone has shipped these combinations. The searches were not systematic.
- Everything in the earlier sketch's own list of unknowns, which this design inherits.

---

## 17. Revisions after reading the first engagement's current tools

Added later on 2026-12-03. The operator showed Claude the system the first room will replace. Read: one
dashboard page and its menu, read-only; the tools behind the menu were not opened. It is about twenty small
tools, each with its own store, and the dashboard alone joins at least six concerns on one screen. The plan is
a full rewrite onto this design, keeping the business logic and the rough experience, so the twenty stores are
not kept.

Claude's judgment: the design can carry a business of this complexity, by load with a wide margin, if four
things are revised. This is reasoning, not a measurement.

### 17a. Four revisions

1. **One ledger, not one actor.** "Single actor" was loose wording. A room has many objects: an agent's mind,
   each candidate's copy, anything facing the public. What must be single is the order of business events.
   Every write to business facts passes one sequencer, gets the next number, and is written to the ledger
   before anything acts on it. Appliances react to the ledger in that order and never write to one another
   directly. If each appliance kept its own log, the order between them would be undefined and exact replay,
   on which §5 and §6 rest, would be lost.
2. **The room never waits on the outside.** If handling an event pauses for an outside answer, other events
   can be handled in the gap. So every slow thing is two events: a request recorded going out, and the result
   arriving later with its own number.
3. **Public traffic gets its own way in.** A website or a customer's payment page means strangers. They reach
   a separate, stateless edge that can only place a typed request into the room. The earlier sketch has a gate
   for acts going out and nothing equivalent for requests coming in.
4. **Always-true sentences allow known exceptions.** Real books carry open mismatches: the current system
   shows dozens of vendor orders matched to no customer order. A rule that refused every such case would
   refuse writes on the first day. Each rule carries a list of standing exceptions, and the list may only
   shrink.

### 17b. How the twenty tools would be sorted

For each tool, one question: does it own facts nobody else owns?

| It | Becomes |
|---|---|
| Owns money facts | Part of the money spine |
| Talks to an outside service | A gatekeeper |
| Owns facts of its own that are not money | An appliance |
| Only shows or arranges facts held elsewhere | A view |
| Is a number someone tunes | A dated knob |
| Is not the business | Outside the room |

A first guess, from one page: about five appliances, a handful of gatekeepers, and the rest views. The
dashboard's own buttons are already a fixed list of actions, which is what §6 needs.

### 17c. What this changes in the order of proof

- **Start recording now.** Replaying the incumbent's history (the earlier sketch's step 4) assumed a record of
  what came in. Twenty stores probably hold results and no such record. A recorder added to the current tools,
  logging every action and every outside answer, gives real inputs to replay by the time a room exists.
- **Port the order pipeline and the money first**, run it beside the current system until the two agree, then
  port the remaining tools one at a time, each as its own election.
- **Checking costs more with size.** A copy holds every appliance, and the miniature-business search grows
  quickly with many lists of actions. The fences bound it: a change to one appliance is judged against what
  can reach that appliance.

### 17d. What this does not settle

- Whether a call from the supervisor into an appliance's own database stays inside one turn. If not, the
  sequencer is ours to build. This belongs to #1621.
- Whether the money spine for a business with deposits, balances, credits, returns and drop shipping fits the
  kernel's line budget (#1624).
- What the other tools actually do. No census was taken, by the operator's choice; a surprise could add an
  appliance or a gatekeeper.

The pattern underneath is old and well understood: an append-only log of inputs handled strictly in order,
known as event sourcing with a single writer. What is new in this note sits on top of it.

---

## 18. Lessons from TanStack Oracles (*not adjudicated*)

Added later on 2026-12-03. Read: the post "Introducing TanStack Oracles" by Kyle Mathews
(https://tanstack.com/blog/introducing-tanstack-oracles), once, through a reader agent's summary. The page
showed 2026-12-03, which may be the day it was fetched and not the day it was published. It calls itself an
early preview. Everything below is Claude's proposal and was not put to the operator as a question.

### 18a. What it is

A person writes a **law**: one plain sentence about how the software must behave, with the decision behind
it and what it does not claim. Beside the law sits a **model**, a deliberately simple second calculation of
the right answer. The tool generates sequences of actions, runs them against the real code, and compares the
result with the model after every step. A failing sequence is shrunk to its smallest form.

### 18b. How it differs from this design

| | TanStack Oracles | This design |
|---|---|---|
| The code is compared against | A simple second implementation someone wrote | The version running today |
| It serves | A developer working on a library | An owner who does not read code |
| The person approves | Laws, written before the work | A sentence fitted to the observed difference |
| Its weak point | The model may share the code's mistake, and its independence is reviewed by hand | Today's version may itself be wrong, and a wholly new feature has little to differ from |

The two weak points are each other's strengths. Theirs needs nobody to trust a running version. Ours needs
nobody to write or review a model.

### 18c. Five things to take

1. **Reach checks.** They confirm, from what actually ran, that a situation was entered, and not only that
   the input contained it. The receipt in §7 says every short sequence held, and says nothing about whether
   those sequences exercised the changed code. So each source of situations in §6 reports how many of its
   cases reached the change, and a run that reached it zero times is "could not be judged", never a pass.
2. **A surviving planted mistake is explained, not counted.** §7 shows "197 of 200 caught" with a link.
   Theirs may not be waived: each survivor is traced to a missing situation, something the comparison could
   not see, a weak always-true sentence, or behaviour the rules permit. The receipt would carry the reason
   for each survivor, and an unexplained one would block the election. Who writes the reason, when Law 2 says
   a model's word is not evidence, is open.
3. **Calibrate the checker directly.** They hand the checker a deliberately wrong observation and require
   the right law to reject it. §12's known-bad candidates test the gate through a whole candidate, which is
   coarser. A calibration per always-true sentence and per kind of comparison is cheaper and names what
   failed. Their own account is the argument: tightening one lenient checker made 26 of 378 existing cases
   fail with no new cases generated.
4. **A law carries its authority and its limits.** Each always-true sentence, and each ruling an owner gives
   on a deciding case (§5b), would record the decision behind it and what it does not claim. A ruling that
   has outlived its reason can then be found and retired by the owner.
5. **Compare after every step.** §6 says the always-true sentences are checked after every step. The
   comparison of old against new should say the same: a wrong state in the middle that a later event corrects
   is a difference, and a comparison of final states alone would miss it.

### 18d. One thing it may answer

Open question 4 in §15 asks what a wholly new feature, or a business with no history, is compared against.
Their answer is a model: the simplest possible second calculation, kept independent of the real code. For a
new money rule that could be the table itself, read directly. This is a possible route and not a decision;
it brings back a thing someone must write and someone must judge to be independent, which §2 set out to
remove.

### 18e. What it does not show

The post reports bugs found in every one of more than 100 repositories and gives no counts, no rate of false
alarms and no cost. It says nothing about hiding checks from the agent that writes the code. Its only
measured figure is the 26 of 378.

---

## 19. A reading of Effect (*not adjudicated*)

Added later on 2026-12-03. The question: would the Effect TypeScript library
(https://github.com/Effect-TS/effect) give a room better end-to-end verification, or other benefits worth the
cost of something new? Read once, by a reader agent that fetched page summaries: the repository, its
migration guide and agent guide, several source files, and four outside articles. Figures are as that report
gave them. Claude's position: leave it out of the room and take three of its ideas. It was not put to the
operator as a question.

### 19a. What was read

- Version 4.2.0, MIT, no runtime dependencies. Version 4.0 shipped on 2026-09-30 and renamed much of version 3.
- A virtual clock for tests and a seeded random source exist.
- The workflow, event log, SQL (including a Durable Object SQLite driver) and cluster modules are marked
  unstable and may break in a minor release.
- No official example inside a Durable Object, no cold-start figure on workerd, and no sign that Cloudflare
  uses it. The size figures found are the vendor's own.
- Nothing was found, in its documents, talks or posts, on deterministic simulation or on record and replay.

### 19b. Why it does not help the gate

- **Time and randomness are not forced through its services.** A direct call to the platform's clock or
  random source still works. In version 4 those two services no longer appear in a function's type, so the
  type does not show whether code uses them.
- **Its list of required services is not a list of powers.** It names declared services only, and any
  ordinary global bypasses it. The fence in §5a is stronger: a sandbox with no network and only the bindings
  it was handed holds for any code.
- **Its durable replay is another kind.** The workflow module stores the results of completed steps and
  returns them on resume. It keeps no ledger of what came in and compares no two versions.
- **Its event log is not strictly append-only.** Compaction can replace entries.

### 19c. What it would cost

- **The kernel rule.** One person must be able to read the whole kernel. One reviewer describes adopting
  Effect as closer to adopting a new language.
- **Churn.** The modules a room would want are the unstable ones, two months after a major version.
- **Agents drift.** One team reports agents falling back to ordinary error handling and swallowed errors,
  held in line by custom lint rules. No measured study of agents writing Effect application code was found.
- **Two schedulers.** Effect brings its own, and §17a wants one order of events, owned by the room's
  sequencer.

### 19d. Three ideas to take

1. **Time and randomness as powers handed in.** An appliance receives a clock and a random source from the
   kernel and has no other, enforced by the sandbox and not by a library's convention. Whether a Dynamic
   Worker can be denied the platform's own clock and random source is not known, and belongs to #1621.
2. **One schema per event and per proposal, used for everything.** Validation, generated test data and
   equality all derived from a single definition. The invented futures of §6 and the typed proposals of §10
   need this. Which library provides it is not decided.
3. **An undo registered at the moment of acquiring.** Each step is paired with what reverts it, run in
   reverse on failure. That is the shape the Broker's declared undo should have.

### 19e. Where it could fit

The factory, where the rule about self-hosted building blocks and the kernel's readability do not apply. Not
proposed now.

---

## Appendix. A theater vocabulary (draft)

**A draft and a thought experiment. It may be too clever by far.** Nothing is renamed: the sketches, the
issues and the rest of this note keep their words, and this table only translates. The operator chose the
reading in which agents are the actors.

> Actors audition, the director casts, and the stage manager calls the show.

The actors' work happens in the rehearsal room. What they devise is shown to the director as an audition. Once
cast, it is written into the prompt book, and from then on the stage manager runs it from the book.

One caution wherever this is used: engineers say "actor" for a unit that handles one message at a time. Here
that is the stage manager, not an agent.

**People**

| In the sketches | In the theater | Why |
|---|---|---|
| Owner | Director | Decides what the show is and does not operate it |
| Second seat | Company member | Their own pass and their own duties |
| Operator | Technical director | Builds and maintains the stage itself |
| Agents | Actors | The operator's pick |
| Standing author | The lead | The resident actor who holds the show together |
| Builders | The ensemble | Actors working in numbers |

**The place**

| In the sketches | In the theater | Why |
|---|---|---|
| Room | Theater | The building the director holds |
| Production, the running version | The show | What is on tonight |
| Kernel | The stage | Fixed, load-bearing, never up for casting |
| Factory | The workshop | Where actors develop new work away from the house |
| Seat | Pass | Which doors you may open |
| The wall | The stage itself | Changing it is the technical director's job |

**Running the show**

| In the sketches | In the theater | Why |
|---|---|---|
| Sequencer, supervisor | Stage manager | One voice calls the show |
| Ledger | Prompt book | Every cue, numbered, in order |
| Event | Cue | "Cue 42, go" |
| Position in the ledger | Show time | The count of cues, not the wall clock |
| Knob | Level | A setting, with the date it was set |
| Knob store | The board | Where levels are set |
| Money spine | Box office | Where the money is counted, strictly |
| Always-true sentences | House rules | They hold whatever is playing |
| Appliance | Set piece | Built, brought on, and removed whole |
| Registry | The plot | The list of what is on stage |
| View | Scene | What the house sees, arranged from stock |
| Catalog and its pieces | Stock and props | Ready-made, reused |
| Every agent switched off | Cue-to-cue | The stage manager works through the cues with no actors performing |

**The outside world**

| In the sketches | In the theater | Why |
|---|---|---|
| The outside | The house | Once said to the house, it cannot be unsaid |
| Outside act | A line | Something delivered to the house |
| Broker | Stage door | Everything in or out passes it |
| Gatekeeper | Doorkeeper | One per outside service |
| A public way in | Front of house | The audience never comes backstage |
| Held emission | A hold | "Hold, please" is the call that stops a show for safety |
| Propose | Standby | The warning before a cue |
| Simulate | Mark it | Going through the motions without performing |
| Approve and apply | Go | The call |
| Compensate | Cover | Recovering from a line that went wrong |
| Unknown outcome | Unknown outcome | No theater word was found that does not also mean "failed" |

**Changing the show**

| In the sketches | In the theater | Why |
|---|---|---|
| The gate | Casting | The whole process of choosing |
| Claim, the owner's note | A note | Directors give notes; this already is one |
| Candidate | An audition | One attempt |
| The copy a candidate runs on | Rehearsal room | The full show with no house |
| Replay of history | Run-through | The whole show from the book |
| The miniature business | Model box | The scale model designers use |
| Invented futures | Improv | Variations on real material |
| Control run | Clean run | Nothing changed, so nothing should differ |
| Sealed exam | Closed audition | The auditioner does not see the panel's notes |
| Planted mistakes | Flubs | Deliberate ones, to see who notices |
| Signed difference | New pages | Script changes are issued as pages, and the director approves them |
| Deciding case | Line reading | Two actors read one line differently and the director picks |
| Tournament | Callbacks | The finalists, compared |
| Receipt | Casting sheet | What the director reads before choosing |
| Elect | Cast | The choice |
| An election takes effect | Opens | It is now in front of the house |
| The previous version, kept ready | Last night's book | A script, not a performer |
| Un-elect | Go back to last night's book | |
| Uninstall | Strike | The word for taking a set piece away |
| Migration | Restaging | The shape of the show changes |
| Kernel release | Refit | Work on the stage, proposed by the technical director |
| Time slider | Revival | The show as it stood on an earlier night |

Left alone: the Flock, which is the workshop's own tool and has a name.

---

*End of sketch. Argue with it.*
