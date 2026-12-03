# Prior art 3: "the held emission"

Searched 2026-12-03. Web reading only. Evidence marks: **[read]** = I read the primary page or paper text;
**[snippet]** = search-result excerpt or abstract only; **[inference]** = my reasoning from what was read.

## The idea, split into parts

| Part | Claim |
|---|---|
| P1 | One broker at the emission boundary can withhold any external side effect |
| P2 | After a new version goes live, the previous version keeps running silently on every live input as a reference |
| P3 | The change was accepted with an explicit, machine-checkable rule saying how new outputs may differ from old |
| P4 | Old and new outputs are compared exactly, per live event (not statistically) |
| P5 | A difference the rule does not predict holds the effect before it happens (fail-closed) |
| P6 | A human is asked about the held effect |
| P7 | Internal state is replayable, so correctness is only established at the boundary, per effect |

## 1. Shadow, dark launch, tap-compare, parallel run

| Item | What it does | Closeness | Source |
|---|---|---|---|
| GitHub Scientist (2015/2016) | Runs `use` (control) and `try` (candidate); always returns control; publishes mismatches. README: only safe for code that does not change data. `ignore` blocks declare known mismatches. `raise_on_mismatches` is "only ... in your test suite". | Covers P4, a weak P3 (`ignore`). Roles reversed (old is live). No P1, P5, P6. | https://github.com/github/scientist [read] |
| Twitter Diffy (2015) | Proxy multicasts to candidate, primary, secondary; subtracts noise; reports. POST/PUT/DELETE ignored by default. No way to declare approved differences; nothing is blocked. | P4 only, statistical noise filter. | https://github.com/twitter-archive/diffy [read] |
| Istio mirroring | Mirrored traffic is out of band; "responses are discarded". | Analogous only. | https://istio.io/latest/docs/tasks/traffic-management/mirroring/ [read] |
| Tap-compare articles | Mirror to both, log differences; shadow side effects are stubbed. | P4 only. A targeted search for a variant that rejects or blocks the live request on mismatch returned none; one source states the rule as shadow never blocks live. | https://rednafi.com/system/tap-compare-testing/ , https://www.infoq.com/articles/tap-compare-diferencia [snippet] |
| Stripe online migrations (2017) | Dual write, then Scientist-compare reads; mismatch raises an alert to engineers. | P4; alert not hold. | https://stripe.com/blog/online-migrations [snippet] |
| Banking parallel run (Oracle FLEXCUBE docs) | Old and new cores process the same business; results reconciled daily; cut-over when they match. | P2-like but old stays system of record; batch reconciliation; mismatch delays cut-over, not an individual effect. | https://docs.oracle.com/cd/E80148_01/html/Implementation/Implementation09_ParRun.htm [snippet] |
| Payroll and billing parallel runs | New system produces draft invoices or pay results; variances investigated; go-live on match thresholds (e.g. 99% net-pay match cited by one SAP source). | Analogous. Legacy remains the emitter. | https://ordwaylabs.com/blog/parallel-run-billing-system-migration/ , https://www2.deloitte.com/us/en/pages/technology/articles/demystifying-sap-payroll-parallel-testing.html [snippet] |
| Google Cloud Dual Run / Santander Gravity (2022) | Mainframe and cloud run the same workload simultaneously for real-time testing. | Analogous; no detail found on per-effect gating. | https://cloud.google.com/blog/products/infrastructure-modernization/dual-run-by-google-cloud-helps-mitigate-mainframe-migration-risks [snippet] |
| "The Shadow Run" (n8n workflow post, dated Oct 14, year not shown) | v2 replays live events with effects stubbed; diffs classed missing / extra / changed; human signs off before promotion. | P4, P6 before promotion. No in-flight hold; v1 emits. | https://dev.to/haopengai/the-shadow-run-how-i-test-a-new-workflow-version-on-live-traffic-without-firing-side-effects-2aho [read] |
| Hitachi Astemo patent US12536094 (priority 2020, granted 2026) | Old and new vehicle control software run together; old drives the actuator; mismatches go to the cloud for retraining. | Roles reversed; report only. | https://patents.google.com/patent/US12536094 [read] |

**Finding:** in every shadow-style source the *old* version is the emitter and the comparison is advisory.
I found no dark-launch or parallel-run variant where a mismatch blocks the live side effect.

## 2. Multi-version execution for updates (the closest research line)

| Item | What it does | Closeness | Source |
|---|---|---|---|
| **Mvedsua** (Pina, Andronidis, Hicks, Cadar; ASPLOS 2019) | After a dynamic update, old and new run together under MVE. "Expected divergences are specified by the programmer using an MVE-specific DSL. Unexpected divergences signal possible errors and roll back the update." Two stages: old as leader with new checked against it, then, at the operator's choice, new as leader with old as follower validating it. | P2 (the updated-leader stage is exactly the old version kept as a reference behind a live new one), P3, P4. **Missing:** the leader's system calls execute immediately and followers check afterwards, so nothing is held (no P1/P5). In the updated-leader stage a divergence terminates the old follower rather than protecting the effect. No human per effect. Rules are syscall-sequence rewrites, not business-output deltas. | https://www.cs.umd.edu/~mwh/papers/mvedsua.pdf [read pp. 1-8] |
| Varan DSL (Pina, Grumberg, Andronidis, Cadar; USENIX ATC 2017) | DSL to reconcile expected syscall divergences between versions; rules can be extracted from trace pairs; at most 14 rules per scenario. | P3 mechanism. | https://srg.doc.ic.ac.uk/publications/17-varan-dsl-atc.html [read abstract] |
| **Tachyon** (Maurer, Brumley; USENIX Security 2012) | Patched program runs live; unpatched runs in tandem on replayed syscall effects. A deviation is recorded and the user informed; options are "to halt the program, or to specify that the deviation is permitted" by a rewrite rule. Rules are per patch; "patch creators could write such rules and distribute them with their patches". | P2, P3, P4, partial P6. **Missing:** the live call is serviced before the tandem copy is compared, so the effect has already happened [inference from the described replay design]; no emission broker. | https://users.ece.cmu.edu/~dbrumley/pdf/Maurer,%20Brumley_2012_Tachyon%20Tandem%20Execution%20for%20Efficient%20Live%20Patch%20Testing.pdf [read] |
| Mx (Hosek, Cadar; ICSE 2013) | Old and new run side by side; on divergence (crash) picks the more reliable version's behaviour. | P2, P4. No delta rule, no hold. | https://srg.doc.ic.ac.uk/publications/13-mx-icse.html [read abstract] |
| Delta execution (Tucek, Xiong, Zhou; ASPLOS 2009) | Online patch validation; old and new share execution and split only where they differ. | P2, P4. | https://bibtex.github.io/ASPLOS-2009-TucekXZ.html [snippet] |
| **N-variant systems** (Cox et al.; USENIX Security 2006) | Diversified variants run on the same input; a shared output syscall is made once, only after all variants issue it with matching arguments; divergence is detected "before any external state is modified". | P1, P4, P5 exactly, at syscall level. **Missing:** variants are the same version, any divergence is an attack, no approved delta, no human; response is restart. | https://www.usenix.org/legacy/events/sec06/tech/full_papers/cox/cox_html/index.html [read] |

## 3. Fault-tolerance lineage

| Item | What it does | Closeness | Source |
|---|---|---|---|
| Recovery blocks (Randell 1975) | Primary alternate runs, an acceptance test checks the result, state is restored and an alternate tried on failure. | Acceptance test at run time plus rollback (P7 flavour). Not differential across versions; no human. | https://eprints.ncl.ac.uk/160041 [snippet] |
| N-version programming (Chen and Avizienis 1977-78; Avizienis 1985) | N independent implementations of one spec; decision algorithm votes. | P4 analog; versions are meant to be equal, so no approved delta. | https://en.wikipedia.org/wiki/N-version_programming , https://ntrs.nasa.gov/citations/19860020091 [snippet] |
| Back-to-back testing (Vouk 1990) | Compare outputs of functionally equivalent versions; agreement within tolerance is "no detected failure". | Analogous (test time). Original article not located. | https://ntrs.nasa.gov/api/citations/19910004591/downloads/19910004591.pdf [snippet] |
| Simplex (Sha et al. 1996; Seto et al. 1998; Sha 2001) | Built explicitly for "safe, reliable introduction of control system upgrades" while running: a simple trusted controller takes over when the new one would leave the safe region. | The old/trusted version stays live as fallback behind an upgraded one (P2 flavour). Check is a safety envelope, not an old-vs-new delta; no hold, no human. | https://experts.illinois.edu/en/publications/the-simplex-architecture-for-safe-on-line-control-system-upgrades/ [read abstract] |
| Runtime assurance, ASTM F3269-17/-21 | Safety monitor disengages an unassured complex function and switches to an assured recovery function. | Same as Simplex. Standard is paywalled, not read. | https://store.astm.org/f3269-21.html [snippet] |
| COM/MON self-checking pairs (Airbus-style patents) | Command and monitor lanes compute the same output with dissimilar software; a discrepancy beyond tolerance disables the computer's outputs. | P4 + P5 analog (mismatch withholds the output). Same spec on both sides; no approved delta; no human. | https://patents.google.com/patent/US9168995 [snippet] |
| Railway 2-out-of-2 interlocking | Fail-safe by comparison of two channels. | Analogous. I found no primary source stating the withhold-on-disagreement rule; EN 50129 not read. | https://ddd.fit.cvut.cz/ddd/publ/2004/Dobias_DSD.pdf [snippet] |

## 4. Runtime verification, enforcement, shields

| Item | What it does | Closeness | Source |
|---|---|---|---|
| Edit automata (Ligatti, Bauer, Walker 2005) | Monitors as transformers that suppress or insert actions of an untrusted program. | Theory of P1/P5 for single-trace policies. | https://www.cs.princeton.edu/~dpw/papers/editauto-tr-720-05.pdf [snippet] |
| Shield synthesis (Bloem et al. TACAS 2015) and shielded RL (Alshiekh et al. AAAI 2018) | A synthesized shield corrects an output only if it violates a safety property. | P5 analog; property is absolute, not relative to a previous version; corrects rather than asks. | https://arxiv.org/abs/1501.02573 , https://arxiv.org/abs/1708.08611 [snippet] |
| Monitoring and enforcing hyperproperties (Finkbeiner et al., RVHyper 2018; Coenen et al. 2021) | Monitors relate several executions; enforcers correct output that would violate a HyperLTL property; a parallel model fits multi-execution. | General theory that would contain P3+P4+P5 as a 2-trace relational property. No instance for old-vs-new program versions found. | https://arxiv.org/abs/1906.00798 , https://arxiv.org/abs/2203.04146 [snippet] |
| Differential monitoring (Mühlböck, Henzinger; RV 2021) | A second program is the implicit spec; outputs compared online, black-box. Notes one implementation may over-constrain the other. | P4 as a named RV method. Detect only. | https://research-explorer.ista.ac.at/record/10108 [snippet] |
| Secure multi-execution (Devriese, Piessens 2010) | Run the program once per security level; route outputs by level. | Analogous (multi-execution deciding which output is emitted). | cited in https://arxiv.org/abs/2203.04146 [snippet] |

## 5. Change contracts and approved-delta specifications

| Item | What it does | Closeness | Source |
|---|---|---|---|
| Software change contracts (Qi, Yi, Roychoudhury FSE 2012; Yi et al. ISSTA 2013; TOSEM 2015) | A contract that "formally specif[ies] the intended effect of program changes", relating previous and current version behaviour; checked "via runtime checking" and, in the journal version, statically. | P3 exactly as a concept. **Missing:** it is a development and test-time check; I found no deployment that enforces it on live traffic or gates outputs. | https://dl.comp.nus.edu.sg/items/7c0f1a0e-b69f-40b9-9ef7-ac63e2729670/full [read abstract]; papers returned 403 |
| Differential assertion checking (Lahiri et al. FSE 2013); regression verification (Godlin, Strichman 2009) | Static proof of relative correctness or equivalence of two versions. | Static cousins of P3/P4: all inputs before release, the opposite trade to P7. | https://www.microsoft.com/en-us/research/publication/differential-assertion-checking/ [snippet] |

## 6. Output commit and held effects

| Item | What it does | Closeness | Source |
|---|---|---|---|
| Output commit (Strom, Yemini 1985; Elnozahy et al. 2002) | Messages to the outside world, which cannot roll back, are released only from recoverable state. | P1 and P7 are this, established. Hold reason is durability, not correctness. | https://www.doi.org/10.1145/3959.3962 , https://www.doi.org/10.1145/568522.568525 [snippet] |
| Speculator (Nightingale, Chen, Flinn; SOSP 2005) | Prevents "speculative processes from externalizing output ... until the speculations on which that output depends have proven to be correct"; rollback to checkpoint on a wrong guess. | P1 + P7 with a *correctness* condition on release. Closest systems statement of the principle; the condition is a prediction check, not a version comparison. | https://web.eecs.umich.edu/~pmchen/papers/nightingale05.pdf [read abstract] |
| Rethink the Sync (OSDI 2006) | External synchrony: output buffered until the disk commits it depends on. | P1. | https://www.usenix.org/legacy/event/osdi06/tech/nightingale/nightingale_html/index.html [snippet] |
| Remus (Cully et al.; NSDI 2008) | "No output will be made externally visible until the associated system state has been committed to the replica." | P1. | https://www.usenix.org/legacy/event/nsdi08/tech/full_papers/cully/cully_html/ [read] |
| Durable Objects output gates (Varda, 2021-08-03) | "any new outgoing network messages will be held back until the write has completed"; on failure they are discarded and the object restarts. | P1 in a single-actor runtime, shipped. Durability only. | https://blog.cloudflare.com/durable-objects-easy-fast-correct-choose-three [read] |
| Transactional outbox; Temporal; Restate | Effects recorded with state and relayed after commit; journaled side effects; replay with version patches. | P1 plumbing. Temporal's replay check detects code/history non-determinism, not business-output deltas. | https://microservices.io/patterns/data/transactional-outbox , https://docs.temporal.io/develop/go/versioning , https://docs.restate.dev/develop/ts/durable-steps [snippet] |
| **Fowler, Event Sourcing and Retroactive Event (2005-12-12)** | Wrap external systems in gateways that are silent during replay. After a bug fix, "the gateways need to track the difference between what happened with the bug, and what happens without it". Retroactive Event: record external updates in both timelines, drop those that match, pass the rest to an adjuster; when not automatable "a human has to intervene". Suggests buffering notifications so reprocessing can happen before release. | P1, P4 (diff of external effects across two runs), P6, P7, in exactly the business-system setting. **Missing:** P2 as a standing live reference, P3, and P5: the diff is computed after the fact and repaired by compensation. | https://martinfowler.com/eaaDev/EventSourcing.html , https://martinfowler.com/eaaDev/RetroactiveEvent.html [read] |
| Write-audit-publish (Netflix 2017; Iceberg branches) | Batch written to a hidden snapshot, audited, published only if the audit passes. | P1 + P5 for data batches; audit is absolute checks. | https://aws.amazon.com/blogs/big-data/build-write-audit-publish-pattern-with-apache-iceberg-branching-and-aws-glue-data-quality [snippet] |

## 7. Canary analysis and progressive delivery

Kayenta's default judge runs a Mann-Whitney U test per metric over baseline and canary populations; Argo Rollouts
samples metrics against `successCondition` / `failureLimit` and aborts to the stable version.
Both judge aggregates over a traffic slice after the effects have happened, so a single wrong invoice inside
tolerance passes and nothing is held. Closeness: analogous only (automatic rollback of the version, not a hold
of an effect). https://spinnaker.io/docs/guides/user/canary/judge , https://argo-rollouts.readthedocs.io/en/latest/features/analysis/ [snippet]

## 8. Human approval for agent actions

- Cloudflare Agents: `waitForApproval()` on Workflows and `needsApproval` on tools (boolean or a function of the
  input, e.g. amount over a threshold). https://developers.cloudflare.com/agents/guides/human-in-the-loop [snippet].
  I found no Cloudflare source using the word "gatekeeper" for this.
- OpenAI Agents SDK: `needsApproval` pauses the run and returns interruptions. https://openai.github.io/openai-agents-js/guides/human-in-the-loop [snippet]
- shadow-agent (GitHub, 2026): candidate preset beside production with mutating tools stubbed; verdicts include
  HOLD = "Notable drift; human review". The gate blocks promotion in CI, not a live action. https://github.com/vladduucckk/shadow-agent [read]

All triggers are a static policy on the action. **I found no framework where approval is triggered by a
divergence between two code versions.** Covers P1 + P6.

## 9. Financial controls

| Item | What it does | Closeness | Source |
|---|---|---|---|
| Positive pay | Each presented cheque is compared with the issuer's approved file; a mismatch becomes an exception the customer must pay or return by a cut-off. | P1, P4, P5, P6 in business practice: per-item exact match against a pre-approved list, hold, human. The reference is a list, not a second program. | https://www.commercebank.com/business/trends-and-insights/2026/positive-pay [snippet] |
| Three-way match | Invoice vs purchase order vs receipt; outside tolerance places a matching hold that must be released before payment. | Same shape, with tolerances as a crude approved delta. | https://docs.oracle.com/cd/A60725_05/html/comnls/us/ap/pomatc04.htm [snippet] |
| SAP IS-U outsorting | Billing documents failing validation checks are outsorted; a clerk reverses or releases them. | Held invoice + human, by plausibility rule. | https://learning.sap.com/courses/configuring-billing-and-invoicing-in-sap-s-4hana-utilities/understanding-outsorting-in-billing [snippet] |
| Maker-checker | A second person approves each sensitive payment. | P6 on every item, no differential trigger. | https://docs.ripple.com/products/payments-direct-2/user-interface/payments/payment-approvals [snippet] |
| SEC Rule 15c3-5 | Automated pre-trade controls must prevent entry of orders over thresholds or that appear erroneous. | P1 + P5 mandated by regulation; reject rather than ask. | https://www.ecfr.gov/current/title-17/chapter-II/part-240/subject-group-ECFRc8401dcba174f73/section-240.15c3-5 [snippet] |
| Stripe settlement pauses | Proceeds routed to a reserved balance until a review resolves. | Hold-until-review analog. | https://support.stripe.com/questions/settlement-pauses-faq [snippet] |

Shadow or dual-ledger accounting that blocks settlement on a reconciliation break: nothing specific found.

## Where I found nothing

- No shadow, dark-launch, tap-compare or parallel-run variant in which a mismatch blocks the live effect.
- No system where the *new* version emits, the old version is the standing reference, and a divergence holds
  the effect. Mvedsua and Tachyon have the first two and act after the effect.
- No change-contract or approved-delta specification enforced on live traffic after deployment at an emission boundary.
- No agent or workflow framework that triggers human approval from a version divergence.
- No hyperproperty monitor or enforcer instantiated for old-vs-new program versions.
- No patent matching the whole claim (one light search only; not a patent clearance).
- Not confirmed: DieHard's replicated-mode voter; the railway 2oo2 withhold rule; Vouk's 1990 article; ASTM F3269 and EN 50129 full texts (paywalled).

## Verdict

**Established in shipped systems and practice**
- P1, holding effects at one boundary until a condition holds: output commit since 1985; Remus; Durable Objects output gates; outbox.
- P7, state can roll back so only output needs care: the output-commit literature; Speculator states it with a correctness condition.
- P4 in advisory form: Scientist, Diffy, tap-compare, parallel runs.
- P5 + P6 against a fixed rule or list: positive pay, three-way match, outsorting, maker-checker, agent tool approval.
- Blocking an output on disagreement between two channels of the *same* spec: COM/MON pairs (and, in research, N-variant systems).

**Exists only in research**
- P2 + P3 together: old version kept beside a live new one with programmer-written rules for expected divergence (Tachyon 2012, Varan DSL 2017, Mvedsua 2019). Syscall-level, C servers, no hold, no human queue.
- P3 as a specification language: change contracts (2012-2015), checked in development.
- Relational runtime enforcement in general: hyperproperty enforcement (2021), differential monitoring (2021).

**Not found anywhere**
- The conjunction P2 + P3 + P5 + P6: an approved-delta rule that travels with the accepted change and is enforced per live event at the emission broker, with an unpredicted old-vs-new difference holding the effect for a human.
- The framing that this replaces pre-release verification for all inputs with per-effect verification at the boundary, for a business system.

Each ingredient has clear prior art; the combination, and its placement at a business emission broker, is what
I could not find. This is a web search, not an exhaustive literature or patent review.

**Three closest existing systems**
1. **Mvedsua** (ASPLOS 2019): old kept as reference behind a live new version, DSL of expected divergences. Lacks the hold and the human.
2. **Tachyon** (USENIX Security 2012): patched live, unpatched in tandem, per-patch permitted-deviation rules, administrator informed, halt or permit. Lacks the hold before the effect.
3. **Fowler's event-sourcing gateways with Retroactive Event** (2005): business systems, external effects diffed between two runs, human adjudication, internal state reprocessed freely. Lacks the standing reference version, the approved-delta rule, and the pre-emission hold.

Runner-up for the missing half: **N-variant systems** (2006), which does release an output only after the executions agree.
