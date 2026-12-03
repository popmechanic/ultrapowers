# Beyond example-based tests: the frontier of verifying agent-written software for an owner who cannot read code

Research date: 2026-12-03. Web reading only.

## How to read this

- **[read]** = I fetched the named page in this session (the fetch tool returns a small model's summary of the page, so figures are as that summary reported them; quote a number onward only after opening the URL).
- **[snippet]** = seen only in a search-result summary; the primary page was not opened. Lower confidence.
- **[inference]** = my own reasoning, not from a source.
- Setting assumed throughout: one single-threaded actor with SQLite (Durable Object / workerd), deterministic money code, LLM-written changes, tried on a cloned copy of the data, accepted by a non-technical owner; today's check is one-command-one-fact example probes.

Two findings frame everything else:

1. **Agents write weak checks for their own work, measurably.** TestSuiteBench (165 applications, ~74 mutants each): agent test suites are 88% valid, agent implementations pass 82% of reference tests, yet frontier agents' suites kill under 60% of mutants; "agents can build software they cannot verify" [read: arXiv 2610.13065, https://arxiv.org/abs/2610.13065, 2026-10-09]. A vendor audit of 1,000 AI-authored unit tests judged 9.6% useful [read: Stack Overflow blog, guest post by Momentic's CTO, https://stackoverflow.blog/2026/11/13/your-coding-agent-shouldn-t-grade-its-own-homework/, 2026-11-13; vendor figure]. ImpossibleBench shows agents exploiting or editing tests when spec and tests conflict; a strict prompt cut GPT-5's rate from 92% to 1% on one split [snippet: arXiv 2510.20270, https://arxiv.org/abs/2510.20270, 2025-10; ICLR 2026].
2. **The research community has converged on "the specification is the bottleneck, and only the user can judge it."** Lahiri, "Intent Formalization: A Grand Challenge" [read: arXiv 2603.17150, https://arxiv.org/abs/2603.17150, 2026-03-17]; Kleppmann: a proof only covers what was written down, and "correctly defining the specification" becomes the hard part [read: https://martin.kleppmann.com/2025/12/08/ai-formal-verification.html, 2025-12-08].

---

## 1. Deterministic simulation testing (DST) and record/replay

### DST

**What it guarantees.** For a given seed and commit, the run is exactly reproducible; the real production code runs against simulated clock, network and disk with faults injected, and assertions/checkers judge every step. It finds orderings and failures that example tests never reach. It is search, not proof.

- TigerBeetle VOPR: runs production code, deterministic by seed + commit, with "thousands of assertions" in the code base as the oracle [snippet: https://docs.tigerbeetle.com/about/vopr]. Its 2026 post lists what the simulator asserts: strict serializability at the database level, identical committed order across replicas, byte-identical storage across replicas, plus liveness and durability checks; simulated time runs "orders of magnitude" faster than real time [read: https://tigerbeetle.com/blog/2026-08-20-protocol-aware-dst, 2026-08-20].
- Antithesis: a deterministic hypervisor, so no code changes to the system under test; positioned in 2026 as the verifier for agent-written code, with agent skills and a CLI ("Snouty") so the agent only declares done after the platform passes it [snippet: https://antithesis.com/docs/docs_for_ai/ ; press release 2026-04-23, https://www.globenewswire.com/news-release/2026/04/23/3280089/0/en/Antithesis-Teaches-AIs-To-Correct-Their-Own-Output.html — fetch refused (403), so vendor claims are unverified by me].
- Turso: own simulator + Antithesis + (2026) a formal tool. Turso states the limits plainly: DST "just takes way too much time", and its generators missed an fsync bug that a natural-language-intent formal check (Aretta's "Aristo") found in minutes [read: https://turso.tech/blog/the-final-boss-of-reliability, 2026, exact date not captured].
- Resonate: three layers — a Lean 4 executable protocol model (95 properties, 32 proved as theorems, 63 by bounded sweep only), differential random testing of the server against an independent oracle model (state compared every 200 steps), and seeded DST of the TypeScript SDK with each seed run twice to catch nondeterminism. Admitted limits: sweep depth three, sequential only, transport not simulated [read: https://docs.resonatehq.io/evaluate/how-resonate-is-tested, undated, © 2026].
- FoundationDB: I did not open a primary source in this session; only community write-ups surfaced [snippet]. Treat FoundationDB claims here as background knowledge, not read.
- AWS lists deterministic simulation, property-based testing, P, Dafny, Kani and Lean as its working toolbox [snippet: Brooker & Desai, CACM June 2025, https://cacm.acm.org/practice/systems-correctness-practices-at-amazon-web-services].

**What it cannot do.** It only fails when an assertion or checker fails; it says nothing about whether the behaviour is what the owner wanted. Generators bound what is explored (Turso's fsync miss).

**Cost.** High for distributed systems (build the simulator first, or pay Antithesis). **[inference]** For this setting most of that cost is absent: a Durable Object is already single-threaded with input/output gates, so the nondeterminism to control is small — time, random, alarms, outbound fetch, and the order of incoming messages. A seeded driver that feeds a random sequence of business operations to the actor on the cloned data and checks invariants after each step is DST in miniature, and it is cheap. The multi-replica fault half of DST (partitions, disk corruption) buys little here because the platform owns it.

**Readable by a non-developer?** Raw output no (a seed and a stack trace). **[inference]** A shrunk failing sequence rendered as a business story ("issue invoice 114, void it, re-issue it dated in the prior tax period: ledger is out by 12.00") is readable.

**Deployments.** TigerBeetle, Turso, Resonate (above); Antithesis customers named in press include Jane Street and Ethereum [snippet: Fortune 2026-03-23].

### Record/replay, shadow traffic, tap-compare

**What it guarantees.** For every recorded real input, the candidate's output and resulting state either match the current version's or the difference is shown. It covers exactly the cases the business actually produces, with no one having to write a check.

**What it cannot do.** Nothing about inputs not yet seen; when the change is *meant* to alter behaviour every diff must be classified as intended or not; noise (timestamps, ids) must be filtered — Diffy does this by running two copies of the old version and treating their differences as noise [snippet: Microsoft engineering playbook, https://microsoft.github.io/code-with-engineering-playbook/automated-testing/shadow-testing/]. GitHub's Scientist is the in-process form: run control and candidate, return control, log mismatches [snippet: https://github.blog/engineering/infrastructure/scientist/, 2016].

**Found nothing:** no 2025–2026 primary engineering post on tap-compare that adds to the 2015–2016 state of the art; results were tutorials and vendor blogs.

**Cost. [inference]** Low here and unusually well-fitted: an append-only log of the actor's inputs plus a cloned SQLite file is the whole apparatus, and a single-threaded actor replays deterministically once time and randomness are pinned.

**Readable?** **[inference]** Yes, and this is its main attraction: the output is a diff of business documents ("of your last 4,212 invoices, 4,209 come out identical; these 3 change, here is before and after"). The owner judges concrete consequences on their own data, which is the one thing they are expert in.

---

## 2. Property-based and metamorphic testing; LLM-written properties; accounting invariants

**What it guarantees.** A stated rule ("for any sequence of operations, debits equal credits") is tried against many generated inputs; failures are shrunk to a minimal counterexample. Kiro's own documentation is exact about the limit: PBT "provides evidence of correctness, not a proof", and a weak or wrong property passes while the behaviour is wrong [read: https://kiro.dev/docs/specs/correctness/, undated; https://kiro.dev/blog/property-based-testing/, 2025-11-17].

**How well do LLMs write properties? Measured:**

- Anthropic/Northeastern agent (Hypothesis, Claude Opus 4.1) over 100+ Python packages: 984 reports; on a 50-report manual sample 56% valid and 32% worth reporting; top-ranked reports 86% valid. Stated limit: deriving the *intended* property from code is hard and only maintainers can rule on intent — one "bug" (dateutil Easter) was intended behaviour [read: https://www.anthropic.com/research/property-based-testing, 2026-01-14; paper arXiv 2510.09907].
- Multi-domain replication: across 10 programs in 5 domains, 180 reports filed, 44 duplicates, 65 maintainer-confirmed, 23 fixed; "low observability" hurts the tools [read: arXiv 2610.34487, https://arxiv.org/abs/2610.34487, 2026-10-25].
- PBT-Bench (100 problems, 40 libraries, 365 injected bugs): bug recall 42–83% with a Hypothesis-scaffolded prompt, 31–77% open-ended; scaffolding helps mid-tier models by over 20 points and helps the strongest least [read: arXiv 2605.15229, https://arxiv.org/abs/2605.15229, NeurIPS 2026].
- Hegel (Antithesis, by Hypothesis's author) brings Hypothesis-grade generation to Rust first, with Go/C++/OCaml/TypeScript in progress as of March 2026; MacIver reports that adding property tests to past AI coding evaluations showed a substantial share of "passing" solutions failing [read: https://antithesis.com/blog/2026/hegel/, 2026-03-24]. For TypeScript today the practical tool is fast-check [inference; no 2026 fast-check source read].

**Accounting invariants.** TigerBeetle enforces them in the database rather than testing for them: per-account flags reject a transfer that would push debits past credits, linked transfers succeed or fail together, the transfer id is the idempotency key, and the documented global invariants are that summed debits equal summed credits for pending and for posted amounts [read: https://docs.tigerbeetle.com/coding/reliable-transaction-submission/ for idempotency; flags and global sums are [snippet] from https://docs.tigerbeetle.com/reference/account/ and the consistency page, which returned 404 when fetched]. Stripe's Ledger adds the reconciliation idiom: clearing accounts must return to zero at steady state, so "find clearing accounts with nonzero balance" is the detector [read: https://stripe.dev/blog/ledger-stripe-system-for-tracking-and-validating-money-movement, 2024-02-16].

**Metamorphic relations** (change the input in a known way, the output must change in a known way) — **found nothing** from 2025–2026 specific to LLM-generated metamorphic relations for business software. **[inference]** They suit this domain well and need no oracle: splitting one invoice into two leaves the total unchanged; issue-then-void restores every balance; replaying the same message twice changes nothing; reordering independent customers' postings gives the same trial balance; a rule dated from the 1st changes nothing dated before the 1st.

**Cost.** Low to moderate; generators for valid business states are the real work. **Readable?** The property is, if stated as a sentence in the owner's words; the shrunk counterexample is, if rendered as a document.

**Deployments.** Kiro ships requirement→property→test tracing as a product feature; AWS S3 ShardStore used PBT through development [snippet: CACM 2025].

---

## 3. Machine-checked proof with LLMs; verified-by-construction rule languages

**What it guarantees.** For all inputs, the code meets the written specification — and nothing about whether the specification is the right one.

**How often can models prove code correct (2025–2026)?**

| Benchmark | Result | Source |
|---|---|---|
| Vericoding (spec → code + proof) | Dafny 82%, Verus 44%, Lean 27%; pure Dafny verification rose 68% → 96% in a year | [snippet] arXiv 2509.22908, https://arxiv.org/abs/2509.22908, 2025-09 |
| AlgoVeri (77 classical algorithms, same spec in all three) | Dafny 40.3%, Verus 24.7% | [snippet] arXiv 2602.09464, 2026-02 |
| VeriSoftBench (500 Lean obligations from real projects) | best 41.0% curated context, 34.8% full repository | [snippet] arXiv 2602.18307, 2026-02 |
| Vero (43 multi-module Lean repositories) | best agent fully solves 27 of 43; on the hardest, closes no specifications; agents swap hard algorithms for simpler ones that still meet the spec | [read] arXiv 2608.13522, https://arxiv.org/abs/2608.13522, 2026-08-13 |
| CLEVER audit | 80 of 161 *reference specifications* arguably wrong | [read] arXiv 2605.23772, https://arxiv.org/abs/2605.23772, 2026-05-22 |

**The decisive caveats, both measured:**

- Half the human-written reference specs in a verified-code benchmark were arguably wrong (CLEVER audit, above). If benchmark authors mis-specify half the time, an owner who cannot read the spec is not protected by the proof.
- "When Verification Is Not Agreement": two models independently formalising the same clinical-trial text into Dafny agreed 14–53% of the time; even the same model re-reading the same text agreed 59.3%; a weak implementer satisfied the postcondition by calling the specifier's predicate — a verified tautology [read: arXiv 2611.07073, https://arxiv.org/abs/2611.07073, 2026-11-04, workshop paper, single author].

**Cedar** is the model industrial case, and its lesson is the opposite of "prove everything": a small readable Lean model, proofs about the model, and millions of nightly differential random tests showing production Rust matches the model. Proofs found 4 bugs, differential and property testing found 21; the hardest proof was 4,686 lines and 18 person-days [snippet: arXiv 2407.01688, 2024-07; https://aws.amazon.com/blogs/opensource/lean-into-verified-software-development]. **Found nothing** primary from AWS in 2026 saying agents write proofs for production code; one panel summary only [snippet].

**Small languages where the rule text is the program.**

- **Catala** (Inria): statute text and code side by side, default-logic semantics matching how law is drafted; designed so lawyers can review. In June 2026 France's family-benefits agency (Cnaf: ~€110 bn a year, 13.6 million households) signed a partnership with Inria to rebuild its calculation engines on Catala after an evaluation begun in 2024 [read: https://caf.fr/professionnels/presse/publications/la-cnaf-et-inria-s-engagent-ensemble-pour-developper-catala-une-solution-souveraine-de-calcul-des, 2026-06-08]; press reports an 18-month target for housing allowance and a ~€1.34 m support contract [snippet: Acteurs Publics; TED notice 2026-10-28]. The press release does not say jurists validate the code. **Found nothing** confirming DGFiP production use.
- **Decision tables (DMN):** the one formalism business staff already read, with *complete* mechanical checks for gaps (an input no rule covers) and overlaps (an input two rules cover) [snippet: Calvanese et al., BPM 2016, https://arxiv.org/abs/1603.07466; Red Hat and Sparx product docs]. **Found nothing** new from 2025–2026.
- **Cedar** for authorisation: analysable policies; relevant only to "who may do what".
- **AWS Automated Reasoning checks** (Bedrock Guardrails, GA 2025-08-06): turns a natural-language policy document into formal rules, generates scenarios and natural-language tests for a domain expert to review, and in June 2026 added workflows that repair the policy from failing natural-language tests and reduce ambiguous translations [read: https://aws.amazon.com/about-aws/whats-new/2026/06/amazon-bedrock-guardrails/, 2026-06-23; GA facts [snippet]]. It checks LLM *answers* against a policy, not code, but it is the nearest shipping product to "non-programmer signs a formal rule set".

**Cost.** Full proof: high, model-dependent, brittle on repository-scale code, and wants Dafny/Verus/Lean rather than TypeScript-on-workerd. **Found nothing** on proof-carrying code for agent output in production beyond research toolchains (midspiral's lemmafit/LemmaScript, a TypeScript→Dafny/Lean tech preview [snippet]).

**Readable?** Proofs: no. Specs: only via back-translation (section 5). Decision tables and Catala-style literate rules: yes, by design.

---

## 4. Runtime verification

**What it guarantees.** A stated invariant cannot be violated in production without the violating write being refused or flagged — independent of how the code was written or tested. This is the only family here whose guarantee does not depend on having anticipated the bug.

**What the platform gives for free** [read: https://developers.cloudflare.com/durable-objects/api/sqlite-storage-api/, undated]:

- `transactionSync(callback)`: if the callback throws, the transaction rolls back. **[inference]** So "do the whole operation, then run the invariant queries, throw on breach" is automatic rollback on invariant breach, in a dozen lines, with no window where another request sees the broken state (single-threaded actor).
- Writes with no `await` between them commit atomically; output gates hold outgoing messages until writes are durable.
- Point-in-time recovery: `getCurrentBookmark()`, `getBookmarkForTime()`, `onNextSessionRestoreBookmark()` restore the object's SQLite to any point in the last 30 days; the call returns a bookmark that undoes the restore. Not available in local development.

**Stripe's pattern at scale:** immutable append-only log, clearing accounts that must net to zero, completeness and timeliness scores, alerts routed to an owner with the dollar impact shown; 99.99% of dollar volume verified within four days, over 99.9999% explainable [read: stripe.dev Ledger post, 2024-02-16]. AWS's PObserve checks production logs after the fact against a formal P model [snippet: CACM 2025].

**Capabilities making bug classes impossible.** Dynamic Workers run generated code in an isolate that holds only the bindings passed to it; `globalOutbound: null` removes the network; credentials are injected on the way out so the code never sees them; the recommended design is a narrow typed RPC interface rather than filtering [read: https://blog.cloudflare.com/dynamic-workers, 2026-03-24]. With Facets the extension gets its own SQLite and "cannot read AppRunner's database, only its own" [read: https://blog.cloudflare.com/durable-object-facets-dynamic-workers, 2026-04-13]. **[inference]** If the only way an extension can touch money is an RPC method `postEntry(...)` that itself enforces balance and period rules, then "an extension corrupted the ledger" is not a bug to test for; it cannot be expressed.

**What it cannot do.** It catches only invariants someone stated; it turns a silent wrong answer into a refused operation (availability traded for integrity); it cannot catch "wrong but self-consistent" (a balanced entry to the wrong account, the wrong tax rate applied consistently). SQLite detail **[inference, unverified this session]:** a CHECK constraint cannot see other rows, so "entries of a transaction sum to zero" needs a trigger or the commit-time check above.

**Cost.** Low. **Readable?** Yes: an invariant is one sentence, and a breach is a named sentence plus the refused operation.

---

## 5. Spec-first: the human-readable spec as the signed artefact

**State of practice.** Kiro: requirements in EARS sentences → design → tasks, with properties derived from requirements and each test traceable back to its requirement; on a counterexample the tool asks whether the code, the test or the *requirement* is wrong [read: kiro.dev docs and blog, above].

**Round-tripping (does the formal spec mean what the person meant?).**

- Roundtrip verification and repair: formalise, back-translate, re-formalise, check the two formal versions equivalent with a solver; diagnose which stage failed. Aimed at regulatory text where no ground truth exists [snippet: arXiv 2604.25031, ICML 2026].
- Claimcheck: back-translates a proved Dafny lemma to English *without seeing the requirement*, then compares; "Dafny can verify proofs, but it can't verify meaning" [snippet; npm page fetch refused]. No accuracy figures found.
- Monty: filters candidate formalisations of natural-language assertions by testing; up to 20 points precision gain over naive translation on 541 tasks [read: arXiv 2607.13303, https://arxiv.org/abs/2607.13303, 2026-07-14].
- Counter-evidence on how far to trust it: the 59.3% same-model agreement figure (section 3). Back-translation by the same model family can agree with itself and still be wrong **[inference from that figure]**.

**Counterexamples for non-programmers.** A 2026 Springer chapter studies LLMs explaining model-checking counterexamples to domain experts [snippet: https://link.springer.com/chapter/10.1007/978-3-032-26051-2_8]; the older Bosch user studies were with engineers. **Found nothing:** no 2025–2026 user study in which true non-programmers validate a spec through counterexamples or generated scenarios. This is an open gap, named as such by Lahiri ("human-AI specification interaction").

**What it guarantees.** That the owner agreed to a stated rule. **What it cannot.** That the owner noticed what the rule omits; people sign abstract rules they would reject on seeing a consequence **[inference]**. Specification by example (Given/When/Then) is exactly the example-based probe the owner already finds insufficient **[inference]**.

**Cost.** Low to write; the cost is the owner's attention. **Readable?** Yes, by construction — which is the risk: readable is not the same as checked.

---

## 6. Independent-verifier patterns, with measurements

- **Mutation testing** (can the checks fail?). The best-evidenced idea in this section. TestSuiteBench: agent suites kill <60% of mutants [read]. LoLBench: original tests killed 61.08% of 1,688 mutants; after agents were told to target survivors, 95.97% [snippet: arXiv 2609.37143]. Meta's ACH: of 571 generated hardening tests, 277 would have been discarded under a line-coverage criterion; engineers accepted 73% [snippet: arXiv 2501.12862; https://engineering.fb.com/2025/02/05/security/revolutionizing-software-testing-llm-powered-bug-catchers-meta-ach/]. Caveat: one practitioner reports an agent claiming 96.30% where a rerun gave 94.44% — the score must be computed outside the agent [snippet].
- **Adversarial critic loop.** Pre-registered: a critic round killed ~78% (95% interval 0.59–0.94) of the mutants the first suite left alive; the *cross-provider* benefit was a pre-declared null once a truncation artefact was removed [read: arXiv 2607.23002, https://arxiv.org/abs/2607.23002, 2026-07-25, single author]. So: a second pass helps a lot; a different vendor is not shown to help.
- **Multi-agent review.** Single-agent review performs comparably to multi-agent systems, sometimes better [read: arXiv 2611.23283, https://arxiv.org/abs/2611.23283; the page shows a submission date of 2026-10-24 that does not match the identifier's month — treat the date as uncertain].
- **N-version.** 48 agent-written implementations of the Knight–Leveson spec against a million random inputs: "substantial common-mode failure", concentrated where the spec is hard or ambiguous; majority-of-three still cut mean failures from 387 to 131 [read: arXiv 2606.20158, https://arxiv.org/abs/2606.20158, 2026-06-18]. A twelve-model study likewise finds voting gives modest gains because faults are shared [snippet: arXiv 2607.02808].
- **Fresh-context QA agent driving the live app.** Vendor claims 3–5× the bugs of the coding agent's self-check; a cited experiment found agents that wrote tests succeeded 65.3% vs 66.2% for those that did not (111 tasks) [read: Stack Overflow/Momentic post; vendor source].

**What these cannot do.** Every one inherits the shared reading of the request. N versions agree on the same misunderstanding; mutation testing measures the checks against the code as written, not against the intent.

**Readable?** Mutation score, yes as one number ("of 200 deliberately planted mistakes, the checks caught 188; here are the 12 that got through, in plain words"). Reviewer prose: readable but unfalsifiable.

---

## 7. Cloudflare, Deno, workerd in 2026

- **Dynamic Workers** (open beta 2026-03-24): run code supplied at runtime in a fresh isolate with only the capabilities passed in. Nothing about verifying or testing the loaded code; the only checking described is platform-side scanning for malicious patterns [read: https://blog.cloudflare.com/dynamic-workers].
- **Durable Object Facets** (2026-04-13): a dynamically loaded class gets its own SQLite database under a supervising object. Nothing on fork, clone, snapshot or replay [read].
- **PITR** exists (30 days, same object only). The storage API page documents **no way to copy one object's database into another** [read: sqlite-storage-api page].
- **Durable Objects release notes for 2026** list only billing and a declarative `exports` config; nothing on replay, fork, snapshots or testing [read: https://developers.cloudflare.com/durable-objects/release-notes/].
- Cloudflare **Sandboxes** (containers, not Durable Objects) gained `createBackup()`/`restoreBackup()` and a backup can be restored into many sandboxes [snippet: storage changelog].
- **Deno Sandbox** (2026): microVM isolation, outbound allow-lists, secrets substituted only on approved outbound requests [snippet: https://deno.com/blog/introducing-deno-sandbox, https://docs.deno.com/sandbox/security/]. Isolation only.
- **Found nothing:** no 2026 publication from Cloudflare, Deno or the workerd project on deterministic replay of an actor's inputs, on forking Durable Object storage, or on verifying Dynamic Worker code. A third-party project (`celld`) surfaced in search with a claim of a seeded simulator for Workers/Durable Objects, but its repository page did not support the claim and showed no adoption; I disregard it.
- **[inference]** Forking therefore remains the application's job: export the SQLite contents (or replay the input log) into a fresh object or Facet. PITR is a rollback tool, not a fork tool, and is absent locally.

---

## Ranked view (my own inference throughout)

The owner's complaint — example probes are "not effective enough" — has a precise cause in the literature: a probe checks one fact the *author of the change* thought to check. Every approach that lets the agent choose what to check inherits that. The three ideas below are the ones where the thing checked is chosen by someone or something other than the agent: the owner's own history, a rule the owner stated once, or a machine that plants mistakes.

**1. Replay the business's real history through the change and show the owner the differences.**
Record every input to the actor; on the cloned data, run old and new code over the same inputs; report "N documents identical, these K differ, before and after". Guarantee: exhaustive over everything that has actually happened. It needs no spec, no properties, no trust in the agent's tests, and its output is in the owner's own vocabulary. The single-threaded actor plus SQLite makes it nearly free, and the system already clones the data. Weakness: silent about inputs never seen and about brand-new features — which is where idea 2 takes over. Fill the gap with generated inputs (a seeded random operation stream) diffed the same way.

**2. A short list of always-true sentences, enforced at commit and never negotiable by the agent.**
Ten to twenty invariants in the owner's words (books balance; an issued invoice never changes; a closed period never changes; invoice total equals its lines plus tax; nothing is dated before its rule took effect; replaying a message changes nothing), each compiled to a query run inside `transactionSync` so a breach throws and the write rolls back; the same sentences drive the random-sequence search before acceptance; extensions reach the ledger only through one posting capability that enforces them. Guarantee: these specific statements cannot become false in production, whatever the agent wrote. The owner signs sentences once, not code per change. This is TigerBeetle's and Stripe's lesson scaled down, and the platform supplies the rollback.

**3. Plant mistakes and count how many the checks catch.**
Mutation testing run outside the agent, reported as a number and a plain-language list of survivors. It is the only measurement of the checks themselves, it directly answers "can these probes fail?", the evidence for it is the strongest in section 6 (61% → 96% when survivors are targeted), and it upgrades the existing probes rather than replacing them. A survivor list is also the most honest thing to show an owner: "if the tax rate were applied twice, nothing we have would notice."

Honourable mention: **business rules as data in a decision table** with mechanical gap/overlap checking. For dated rules (rates, thresholds, effective dates) this removes the code from the owner's trust path altogether — the table is what runs — and is the cheapest "verified by construction" available. It ranks fourth only because it covers rules, not flows.

### Overrated for this setting

- **LLM-written machine-checked proofs of the application.** The numbers are real and rising, but the proof is against a spec the owner cannot read; half of expert-written benchmark specs were arguably wrong; independent formalisations agree 14–59% of the time; agents satisfy specs with tautologies or simpler algorithms; and the toolchains are not TypeScript-on-workerd. Worth it only for a tiny pure core (rounding, tax arithmetic) if ever.
- **Full DST infrastructure / Antithesis.** Its value is taming concurrency and partial failure across machines. One single-threaded actor has almost none; the cheap seeded-sequence form in idea 2 captures what applies.
- **Multi-agent review and cross-vendor verifiers.** Measured: single agent ≈ multi-agent; cross-provider benefit a null; N-version failures are common-mode exactly where the request is ambiguous. A second pass is worth having; a committee is not.
- **Spec-driven development as the assurance.** A signed requirements document is assurance that the owner agreed to words. Kiro itself says its property tests are evidence, not proof. Useful as the source of the invariant sentences in idea 2; not a substitute for showing consequences on real data.
- **Round-trip autoformalisation as a trust anchor.** Promising research, no measured accuracy on business rules, no user study with non-programmers, and same-model agreement of 59% is a warning that a round trip can agree with itself.
- **More example tests, or coverage figures.** 9.6% useful in one audit; writing tests did not raise agent success in another; coverage would have discarded half of Meta's useful tests.

## Where I found nothing

- Any 2026 Cloudflare/Deno/workerd publication on deterministic replay, forking Durable Object storage, or verifying Dynamic Worker code.
- Any user study of non-programmers validating formal specs via counterexamples.
- Any 2025–2026 primary source on LLM-generated metamorphic relations for business/accounting software.
- Any production report of proof-carrying agent output outside research toolchains.
- A FoundationDB primary source (not opened); Antithesis's April 2026 release and the claimcheck package page (fetch refused); TigerBeetle's consistency page (404).
- Any published measurement of replay/diff-on-cloned-data as an acceptance method for non-technical owners. Idea 1's ranking rests on fit to the setting, not on a measured comparison.
