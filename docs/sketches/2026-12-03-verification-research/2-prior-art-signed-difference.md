# Prior art: "the signed difference"

Search date: 2026-12-03. Web reading only.

## The idea, split into parts

| # | Part |
|---|------|
| P1 | No specification: the trusted current version is the oracle; run old and new side by side |
| P2 | Inputs: recorded real inputs + generated inputs + exhaustive short action sequences in a small world |
| P3 | Collect every observable output that differs (with noise removed) |
| P4 | Induce the shortest rule describing all differences, zero residual |
| P5 | Mechanically check the rule predicts every observed difference exactly |
| P6 | Render in plain language with before/after documents |
| P7 | A non-programmer owner approves that sentence; it is the gate |
| P8 | Refuse a change whose difference has no short description (a simplicity / MDL gate) |
| P9 | For table-like money rules, compute the difference for all inputs with an SMT solver |

## Evidence labels

- **read** — I fetched the page. Note the fetch tool returns a model-made summary of the page, so "read" means "fetched and summarised", not "every word checked". Long pages were cut at 100,000 characters.
- **snippet** — search-result summary only; page not fetched or fetch failed.
- **inference** — my own reasoning or memory; not confirmed by a source in this search.

Closeness: **identical** / **covers a part** (which) / **only analogous**.

---

## 1. Regression verification and relational / differential verification

| Item | What it does | Closeness | Evidence |
|---|---|---|---|
| **Godlin & Strichman, Regression Verification** (DAC 2009; STVR 23(3) 2013). https://cris.iucc.ac.il/en/publications/regression-verification-proving-the-equivalence-of-similar-progra/ | Proves two closely related C programs input/output-equivalent, using proof rules for recursive functions and a decomposition over a function mapping; tool built on CBMC. Sound, incomplete. Answer is equivalent / not. | Covers P1 and the "nothing else changes" half of P9, for general code. No description of a non-empty difference. | snippet |
| **SymDiff** (Lahiri et al., CAV 2012) and **Differential Assertion Checking** (Lahiri, McMillan, Hawblitzel, FSE 2013). https://www.microsoft.com/en-us/research/project/symdiff-differential-program-verifier/ , https://www.microsoft.com/en-us/research/publication/differential-assertion-checking/ | Checks properties over a pair of versions (Boogie level) using mutual summaries; DAC asks whether the new version fails an assertion the old one passed. Generates simple differential invariants. | Covers P1. Relative correctness, not a description of the difference. | snippet |
| **Conditional Equivalence** (Kawaguchi, Lahiri, Rebelo, MSR-TR-2010-119, Oct 2010). https://www.microsoft.com/en-us/research/publication/conditional-equivalence/ | Two versions need only agree on a subset of inputs; a fix-point procedure over an abstract domain *synthesises the condition* under which they are equivalent. Also "differential inlining", which builds summaries of behavioural differences. | Covers the where-clause of P4 (the complement of the equivalence condition is "which inputs change"), deductively and for all inputs. Does not say *how* outputs change, no simplicity criterion, programmer audience. | read (abstract page) |
| **Verification Modulo Versions** (Logozzo, Lahiri, Fähndrich, Blackshear, PLDI 2014). https://www.microsoft.com/en-us/research/publication/verification-modulo-versions-towards-usable-verification/ | Uses the previous version to suppress static-analysis alarms that are not new, with a semantic guarantee. | Covers P1 only (old version as baseline). | snippet |
| **Differential Symbolic Execution** (Person, Dwyer, Elbaum, Păsăreanu, FSE 2008) and **Generalized Abstract Symbolic Summaries** (Person & Dwyer, NASA FM 2009). https://ntrs.nasa.gov/api/citations/20100024480/downloads/20100024480.pdf | Symbolically executes both versions, discards equivalent pairs of path summaries, and uses what remains to characterise *when* (which part of the input space) and *how* (which effects) the versions differ. | Covers P3+P4 in symbolic form for all inputs: a "when and how" delta. Output is sets of logical formulae, not a shortest rule; no residual check against observations, no human approval. | read (pp. 46–48 of the 2009 paper, which restates the 2008 method); FSE 2008 paper itself: bibliographic record only |
| **Jackson & Ladd, Semantic Diff** (ICSM 1994). https://www.cs.cmu.edu/~Compose/paper_abstracts/dnj/semantic_diff.html | Compares two versions of a procedure and reports how observable input-output behaviour differs, instead of a syntactic diff. | Covers P3/P4 in spirit (the oldest "summarise the effect of a modification" tool found). Dependence-level, not exact. | read (abstract page) |
| **Abstract Semantic Differencing** (Partush & Yahav, SAS 2013; OOPSLA 2014). https://csaws.cs.technion.ac.il/~yahave/blog/semantic-diff.html | Abstract interpretation over a correlated program yields an over-approximate condition on inputs under which outputs differ; empty means behaviour-preserving. | Covers the where-clause of P4, over-approximately. | read (blog page) |
| **ModDiff** (Trostanetski, Grumberg, Kroening, SAS 2017). https://github.com/AnnaTrost/ModDiff | Modular, demand-driven "difference summaries" per procedure pair: the set of initial states leading to different final states, with under- and over-approximations. | Covers the where-clause of P4. | snippet |
| **ARDiff** (Badihi et al., ESEC/FSE 2020) and **PASDA** (Glock et al., J. Systems & Software 2024; arXiv 2311.08071). https://ar5iv.labs.arxiv.org/html/2311.08071 | Symbolic-execution equivalence checking of two versions. PASDA records, per input partition, the path condition and both versions' symbolic outputs, classified by Z3; results go to an SQLite database. No human-readable summary. | Covers P3 and the raw material for P4 (per-partition before/after). No induction of a short rule. | PASDA read; ARDiff snippet |
| **Quantitative non-equivalence reasoning** (ASE 2024). https://par.nsf.gov/servlets/purl/10539041 | Computes the share of the input domain on which two versions agree. | Only analogous (a size measure of the difference). | snippet |
| **DiffKemp** (Red Hat). https://research.redhat.com/wp-content/uploads/2023/02/DiffKemp_-Automatic-Analysis-of-Semantic-Differences-in-Kernel-Versions.pdf | Static semantic-difference analysis of Linux kernel versions via semantics-preserving change patterns. | Only analogous. | snippet |

Section verdict: computing *where* two versions differ, for all inputs, is a 30-year research line. None of these chooses the shortest description, validates it against observed runs, or puts it in front of a non-programmer.

---

## 2. Behavioural diff tools in industry

| Item | What it does | Closeness | Evidence |
|---|---|---|---|
| **Twitter Diffy** (open-sourced 2015). https://github.com/twitter-archive/diffy | Proxy multicasts each request to candidate, primary and secondary (same known-good code twice). Primary-vs-secondary disagreement estimates non-determinism; candidate differences at about that rate are treated as noise. Differences viewed in a web UI. | Covers P1, P3 (recorded/live inputs, noise removal). No rule induction. | read (README); the 2015 engineering blog returned 403, so per-endpoint/per-field aggregation is snippet only |
| **GitHub Scientist**. https://github.com/github/scientist | Runs control and candidate code paths in production, compares results, publishes mismatches; hand-written `ignore` blocks for understood mismatches. | Covers P1, P3. Explanation of mismatches is manual. | read |
| **Echoproof** 0.4.0 (docs.rs, listed 2026-10-15). https://docs.rs/echoproof | Records traffic through a reverse proxy; replays base, base again, then PR build with state resets; learns noisy fields from base-vs-base; groups changes per endpoint and field with request counts and percentages and before/after examples; classes them breaking / behaviour / additive. Expected changes are *declared* by the user (`--expect`, `--intent`); with `--intent` an LLM judges each group intended / regression / unclear. Ships an MCP server for coding agents; there is deliberately no `accept` tool, so accepting a new baseline is a human act. | Covers P1, P3, part of P6 (one sentence per finding, before/after values), and a human gate. Not P4 (grouping is by endpoint/field, not an induced rule), not P5, not P7 (reader is a developer), not P8, not P9. **Closest product found.** Small, new project; description is its own. | read |
| **ProdCast** (PayU engineering blog, 2026-06-01). https://payu.in/blog/prodcast/ | Records a production response, replays the request against the proposed code, reports identical or drifted. A "Why Layer" maps each diverging field to code and commits and names a likely cause. Built because AI coding agents broke untested flows. Engineer decides. | Covers P1, P3 and the motive (AI-written changes). Per-divergence cause, not one rule. | read |
| **Curtail ReGrade** (agentic coding page, ©2026). https://curtail.com/products/regrade/agentic-coding | Agent replays the previous version's traffic against the new build; differences are recorded; the agent tags each intended / unintended; team reviews before merge. | Covers P1, P3. | read |
| **Datafold** deployment testing. https://docs.datafold.com/deployment-testing/how-it-works | In CI, diffs production data against data built from the PR branch at value level, posts a summary on the PR, optionally with an "AI Overview" of the code change's impact on data. | Covers P1, P3, part of P6 for data pipelines. No induced rule, no exactness check. | read |
| **ApprovalTests / golden master / snapshot tests** (Llewellyn Falco). https://github.com/approvals/ApprovalTests.Java/blob/master/approvaltests/docs/tutorials/GettingStarted.md | Output goes to a "received" file; a human approves it into an "approved" file; test fails when they differ. | Covers P1 and human approval of raw output diffs. Approver is a programmer; nothing is summarised. | snippet |
| **Practitioner gate** (DEV Community post). https://dev.to/devio_4040/a-repeatable-harness-for-catching-regressions-in-ai-generated-code-2fd0 | CI fails on any old-vs-new mismatch the author has not named with a one-line reason. | Covers a zero-unexplained-difference gate, with hand-written per-case reasons. | snippet |
| **tap-compare** | Generic name for the Diffy pattern. | — | inference; I ran no separate search and fetched nothing for it |

Section verdict: side-by-side replay with noise handling and grouped diffs is established practice, and by 2026 is being pointed at AI-written changes. Every tool found lists or groups differences; none induces a rule, and none treats "cannot be summarised" as a reason to refuse.

---

## 3. Specification mining, invariant inference, and LLM-era change description

| Item | What it does | Closeness | Evidence |
|---|---|---|---|
| **GETTY** — Menarini, Yan, Griswold, "Semantics-assisted code review" (ASE 2017). https://par.nsf.gov/biblio/10061392 | Mines Daikon likely invariants from test runs of two versions and shows reviewers the *diff of invariants* beside the code diff. Six projects; comparative study with 18 developers. | Covers P3/P4/P6 for programmers: a mined behavioural summary of a change, shown for review. Invariants are "likely", not exact; no residual check. | read (abstract record) |
| **FuzzSight** (Charoenwet et al., arXiv 2510.15512, Oct 2025). https://arxiv.org/abs/2510.15512v1 | Same idea with likely invariants from non-crashing fuzzing inputs, to point reviewers at changed behaviour. | Covers P2 (generated inputs) + P3. | read (abstract) |
| **Invariant Diffs** (arXiv 1911.07988). https://ar5iv.labs.arxiv.org/html/1911.07988 | Static "version invariants" and "invariant churn" over a multi-version control-flow graph. | Covers part of P4. | snippet |
| **Alhazen** — Kampmann, Havrikov, Soremekun, Zeller (ESEC/FSE 2020). https://publications.cispa.de/articles/conference_contribution/When_does_my_Program_do_this_Learning_Circumstances_of_Software_Behavior/24613233 | Learns a decision tree over input features that predicts when a behaviour occurs, then *generates new inputs to test the tree* and refines until it predicts. | Covers the P4→P5 loop (induce a predicate, test its predictions) for one program's failure, not a version difference. | snippet |
| **Differential performance debugging** (Tizpaz-Niari, Černý, Trivedi, arXiv 2006.01991, 2020). https://arxiv.org/abs/2006.01991v1 | Fuzz, cluster by behaviour, learn a decision tree over input parameters that separates the clusters. | Only analogous (induced input predicates explaining a behavioural split). | snippet |
| **Testora** (Pradel, ICSE 2026; arXiv 2503.18597). https://arxiv.org/html/2503.18597v3 | LLM generates tests for a PR, runs old and new commits, and an LLM classifies each behavioural difference as intended or not against the PR's title, description and commit messages. 525 PRs checked, 100 showed a difference, 19 regressions; classifier precision 55%, recall 67%. | Covers P1, P2 (generated), P3. Direction is opposite to P4: the natural-language description is *given* and differences are judged against it one at a time. No rule, no residual, no owner. | read |
| **PatchGuru** (Le-Cong, Le, Murray, Pradel, Cadar, arXiv 2602.05270, Feb 2026). https://arxiv.org/html/2602.05270v1 | From a PR's natural-language artefacts an LLM writes a "patch oracle": runtime assertions relating the pre- and post-patch function (e.g. post output equals a slice of pre output), run inside a comparison program holding both versions, then refined. 400 PRs, 24 true positives of 39 warnings. | Covers P5 in part: a *formal relational statement of the change, executed against both versions*. But it is derived from stated intent, is explicitly under-approximate, and is checked on LLM-chosen inputs. **Closest research on "a checkable description of what the change does".** | read |
| **DiffTestGen** (Hu, Cadar, Pradel, arXiv 2607.16024, Jul 2026). https://arxiv.org/abs/2607.16024 | Change-directed LLM test generation; exposes a behavioural difference in 78.2% of PRs; feeds Testora. | Covers P2. | read (abstract) |
| **DiffSpec** (Rao et al., arXiv 2410.04249, Oct 2024). https://arxiv.org/abs/2410.04249v3 | LLM generates differential tests across *implementations of one spec* (eBPF runtimes, Wasm validators) from spec text and code. | Only analogous: not about versions, and spec-driven. | snippet |
| **ARCTIC** — "From Code Review to Code Critique" (Maddila et al., arXiv 2607.29516, Jul 2026). https://arxiv.org/abs/2607.29516 | For AI-generated diffs: infers intent, measures "drift" by back-translating the diff into natural language and comparing with intent, and ranks regions for human scrutiny. | Covers P6 only (NL description of a change). Not validated against execution, per the abstract. | read (abstract) |
| **TiCoder** (Lahiri et al., arXiv 2208.05950; TSE 2024). https://www.microsoft.com/en-us/research/publication/llm-based-test-driven-interactive-code-generation-user-study-and-empirical-evaluation/ | The user approves or rejects LLM-proposed tests, which then prune LLM-generated code. Study with 15 programmers. | Only analogous: a human approves a small machine-proposed behavioural artefact; the approver is a programmer and the artefact is a test. | snippet |
| **"Change contracts"** | I searched the phrase and the search returned nothing. From memory there is an ISSTA 2013 paper on expressing intended changes as contracts over two versions. | Would be: a hand-written relational spec of a change. | inference (not confirmed in this search) |
| **Affidavit** — Fink, Meilicke, Stuckenschmidt, "Explaining differences between unaligned table snapshots" (EDBT 2020). https://madoc.bib.uni-mannheim.de/55359/ | Given two snapshots of a table, *induces transformation functions* that explain the differences, and picks the simplest explanation measured by **minimum description length**. NP-hard; heuristic search. | **Covers P4 almost exactly, on data rather than program outputs**: shortest induced rule explaining a set of differences. No program versions, no refusal gate, no owner. | read (abstract record) |
| **Explain-Da-V** (Shraga & Miller, PVLDB 16(6), 2023). https://www.vldb.org/pvldb/vol16/p1587-shraga.pdf | Explains the semantic change between two dataset versions as data transformations; measures validity, generalisability, explainability. | Covers P4 on data. | snippet |
| **ChARLES** (He, Meliou, Fariha, arXiv 2409.18386, Sep 2024; SIGMOD 2025 demo). https://arxiv.org/abs/2409.18386 | Summarises change between two database snapshots by fitting regression lines over data partitions and ranking summaries; user moves along an accuracy-interpretability trade-off. | Covers P4 on data, with a tolerated residual (the opposite of zero-residual). | read (abstract) |
| **DeltaXplainer** (arXiv 2309.17095). https://ar5iv.labs.arxiv.org/html/2309.17095 | Rule-based explanation of where two classifiers differ. | Only analogous. | snippet |

Section verdict: the induction step exists, but in a neighbouring field. Database research induces the simplest transformation explaining the difference between two snapshots (Affidavit names MDL). Software research either mines likely invariants and diffs them (GETTY) or starts from a human-written description and tests differences against it (Testora, PatchGuru). I found nobody applying Affidavit-style induction to the outputs of two program versions.

---

## 4. Rule-language semantic diff by solver

| Item | What it does | Closeness | Evidence |
|---|---|---|---|
| **AWS Zelkova** (Backes et al., FMCAD 2018). https://cs.utexas.edu/~hunt/FMCAD/FMCAD18/papers/paper3.pdf | Encodes IAM policy semantics as SMT and decides whether one policy is less-or-equally permissive than another, over all requests, or returns a counterexample. | Covers P9 for access policies. | snippet (AWS blog fetch came back without its body) |
| **IAM Access Analyzer `CheckNoNewAccess`**. https://docs.aws.amazon.com/access-analyzer/latest/APIReference/API_CheckNoNewAccess.html | Takes an existing and an updated policy; returns PASS or FAIL ("might allow new access") plus reasons naming a statement index. | Covers P9 as a shipped product gate: all-input, old-vs-new. One-directional (new access only); does not describe the difference. That it runs on Zelkova is inference. | read |
| **Stratified Abstraction of Access Control Policies** (Backes et al., CAV 2020) — engine of IAM Access Analyzer (launched 2019-12-02). https://pmc.ncbi.nlm.nih.gov/articles/PMC7363185/ | Summarises a policy into a *minimal set of irreducible findings*: sound (every granted request is covered), precise, compact. Starts from one finding covering everything and refines with an SMT oracle. Users archive findings that reflect intended access. | **Covers P4+P5+P9 in structure**: a solver-derived, complete, minimal, declarative summary that a human then approves. It summarises one policy, not a diff; audience is a cloud administrator. | read |
| **Cedar symbolic compiler** (`cedar-policy-symcc` 0.9.1) and Cedar Analysis CLI. https://docs.rs/cedar-policy-symcc | Compiles Cedar policies to SMT-LIB (cvc5). Checks equivalence, subsumption (`check_implies`), disjointness, always-allows/denies; each has a variant returning a counterexample request and entity store. CLI classes policy-set pairs as equivalent / more / less permissive / incomparable. | Covers P9 for authorisation. Verdict plus one counterexample, not a description. | crate docs read; CLI classification snippet (AWS blog fetch came back without its body) |
| **Margrave** (Fisler, Krishnamurthi, Meyerovich, Tschantz, ICSE 2005). https://cs.brown.edu/~sk/Publications/Papers/Published/fkmt-verif-change-impact-xacml/ | "Change-impact analysis" for XACML: takes two policy versions and produces semantic differencing information via decision diagrams. | Covers P9 and P3 for access rules; the earliest solver-style "what did this rule edit change, for all requests" found. | read (abstract page); diagram details snippet |
| **Batfish** differential questions; "Provably safe ACL and firewall rule changes". https://batfish.readthedocs.io/en/latest/notebooks/linked/provably-safe-acl-and-firewall-changes.html | The engineer states the intended change as a header space. Batfish checks (a) every flow in that space is now permitted, and (b) a differential search *outside* the space, across all flows, finds nothing treated differently. Example: a /26 written where /27 was meant is caught as collateral change. | **Covers P5+P9 exactly in form**: "this region changes this way; nothing else changes", proved for all inputs. The rule is written by the engineer, not induced; network ACLs, not money; no non-programmer. | read |
| **Campion** (Tang et al., SIGCOMM 2021). https://www.microsoft.com/en-us/research/publication/campion-debugging-router-configuration-differences/ | Modular comparison of two router configs; aims to find *all* differences and localise each to affected headers and config lines, where earlier tools gave one counterexample. | Covers P3+P9 and part of P4 (differences reported as input sets). | abstract read; header/text localisation snippet |
| **DMN decision tables** — Calvanese et al., "Semantics and Analysis of DMN Decision Tables" (BPM 2016). https://arxiv.org/pdf/1603.07466 | Formal semantics; rules as hyper-rectangles; detects overlapping and missing rules. Commercial tools (DecisionRules, TIBCO) offer *structural* table comparison; Camunda and Pega users ask for a version diff. | Covers the foundation for P9 on decision tables. **I found no tool or paper that computes which inputs give different outputs between two DMN table versions.** | snippet |
| **Catala** (Merigoux, Chataing, Protzenko, ICFP 2021) and **CUTECat** (Goutagny, Fromherz, Monat, arXiv 2410.18212, Oct 2024). https://arxiv.org/abs/2410.18212 | Catala: a language for statute-as-code (French family benefits, US tax sections). CUTECat: concolic, SMT-backed test generation for Catala programs; authors say it opens the way to formal methods in legislative processes. | Covers the substrate for P9 on money rules. **No version comparison found**; the Catala authors list comparison as future use. | CUTECat abstract read; Catala snippet |
| **SQL equivalence**: Cosette, SPES, VeriEQL (arXiv 2403.03193). https://arxiv.org/pdf/2403.03193 | Prove two queries equivalent or return counterexample tables; VeriEQL is bounded. | Covers P9 in form for queries. Counterexample only; no description of the difference. | snippet |
| **Imandra region decomposition**. https://docs.imandra.ai/imandrax/decomp/ | Splits a function's whole input space into disjoint regions, each with constraints and an invariant output expression; used on a stock-exchange pricing function. | Covers the raw material for P4/P9 on financial logic (complete, per-region behaviour). The page mentions no two-version comparison and no plain-language rendering. | read |
| **Tax / billing / pricing rule diff by solver** | — | **Found nothing.** | — |

Section verdict: "compute the difference between two rule-sets for all inputs with a solver" is a shipped product for access control and networks and has been since 2005–2019. For money rules I found the ingredients (DMN semantics, Catala, Imandra) and no diff.

---

## 5. A non-programmer approves a machine-derived description of a behavioural difference

| Item | What it does | Closeness | Evidence |
|---|---|---|---|
| **Zhao, Zhang, Wang, Littman, Lu, Ur — "Understanding Trigger-Action Programs Through Novel Visualizations of Program Differences"** (CHI 2021). https://par.nsf.gov/biblio/10227479 | For if-this-then-that rules aimed at non-technical users: interfaces that use formal methods to compute and show differences between two similar programs in *outcomes* or *properties*, against a syntax-diff baseline. Online experiment, 107 participants; the outcome/property views helped people pick the program matching their goal in complex cases. | **Covers P6+P7 (and P9 in miniature)**: formally computed behavioural difference shown to end users who then choose. Smart-home rules; the user is choosing between variants they authored, not approving someone else's code change. Whether participants were non-programmers is not stated on the page. | read (abstract record) |
| **Payroll parallel run** (SAP, Oracle PeopleSoft, vendor guides). https://learning.sap.com/courses/managing-human-capital-management-implementations-with-sap-activate/conducting-parallel-payroll-testing_f024400d-f0e5-4c71-87c8-ccad11133f87 | Same pay period computed in legacy and new system; variance report; each deviation agreed as correct or a defect; tolerance fixed in advance; business stakeholder signs off. | Covers P1, P3, P7 as long-standing business practice. Differences are explained by people, one category at a time; no induced rule. | snippet |
| **Insurance dislocation analysis** (CAS seminar handouts). https://www.casact.org/sites/default/files/2022-11/CS-14_Dislocation_Analysis.pdf | Distribution of premium change across the in-force book under a proposed rating plan, summarised by segment, reviewed judgmentally. | Covers P1, P3, P7 for pricing rules; a statistical summary, not an exact rule. | snippet (fetch returned site navigation only) |
| **Rule-engine impact previews**: Oracle "Analyze Rule Impact", Oracle financial-services "impact preview", IBM ODM Decision Center simulation, Visier rule preview. https://docs.oracle.com/en/cloud/saas/supply-chain-and-manufacturing/24b/faipr/analyze-rule-impact.html | Business users run a draft rule against sample or existing data before activating it. | Covers P7 with sampled P3. No derived description. | snippet |
| **Stripe invoice preview**. https://docs.stripe.com/api/invoices/create_preview | Read-only preview of the invoice a subscription change would produce. | Only analogous: one customer's before/after document, not a diff between rule versions. | snippet |
| **Shopify, Salesforce Flow / CPQ** | — | **Found nothing** relevant in one combined search. | — |
| **Spreadsheet version comparison** (CompareXL, TU Delft; FormulaMatch 2018; SheetGit). https://repository.tudelft.nl/file/File_0cbc5487-8d3c-428f-9cff-130f043e1c60 | Cell and formula diffs between spreadsheet versions, some with user studies. | Only analogous: structural diffs. **Found no study of non-programmers approving a behavioural-difference summary.** | snippet |
| **Explanations of synthesised programs** (Nazari et al., arXiv 2403.03429, 2024; explanatory subspecifications, OOPSLA 2023). https://arxiv.org/abs/2403.03429 | Natural-language explanations of a synthesised program, checked by a verifier, to help users judge it. | Only analogous: verified NL readback of one program. | snippet |

Section verdict: business sign-off on old-versus-new variance is ordinary practice in payroll and insurance, done by hand. The one study of formally computed behaviour differences shown to end users is Zhao et al. I found no system where a non-programmer's approval of a machine-induced sentence is the gate on a code change.

---

## 6. Minimum description length or simplicity as an accept/reject criterion for a code change

**Found nothing.** Two searches. MDL appears as the selection criterion for explanations of *data* differences (Affidavit, read) and in program synthesis (e.g. MADIL on ARC, arXiv 2505.01081, snippet). Program-repair literature discusses overfitted patches (snippet) but I found no paper or tool that rejects a change because its behavioural difference has no short description.

## 7. Exhaustive short action sequences in a small world

Bounded exhaustive testing and the small-scope hypothesis are established (Khurshid & Marinov, ISSTA 2004, https://users.ece.utexas.edu/~khurshid/papers/BET-issta04.pdf; TestMC, ASE 2020, combines bounded-exhaustive inputs with differential testing) — snippet. **I found no source that uses bounded-exhaustive action sequences specifically to diff an old version against a new one.** That this would be a straightforward combination is inference.

---

## Verdict

**Established in practice**
- P1, P3: side-by-side replay of recorded inputs against old and new, with noise removal and grouped differences (Diffy 2015, Scientist, Datafold; aimed at AI-written changes in 2026: Echoproof, ProdCast, ReGrade).
- Human approval of raw output differences (ApprovalTests) and business sign-off on old-vs-new variance (payroll parallel runs, insurance dislocation).
- P9 for access-control and network rules: all-input solver diff as a shipped gate (Margrave 2005, Zelkova / `CheckNoNewAccess`, Cedar, Batfish, Campion).
- P2: generated inputs and bounded-exhaustive enumeration, each separately.

**Exists only in research**
- Symbolic "when and how do the versions differ" (Jackson & Ladd 1994, DSE 2008, conditional equivalence 2010, Partush & Yahav 2013–14, ModDiff 2017, PASDA 2024).
- Mined behavioural summaries of a change for reviewers (GETTY 2017, FuzzSight 2025).
- Induce a predicate, then test its predictions (Alhazen 2020).
- P4 on data: simplest induced transformation explaining two snapshots, by MDL (Affidavit 2020; Explain-Da-V 2023; ChARLES 2024–25).
- LLM-era: differences judged against stated intent (Testora 2026); executable relational oracles for a patch (PatchGuru 2026).
- End users shown formally computed behaviour differences (Zhao et al., CHI 2021).

**Could not find anywhere**
1. P4+P5 on program versions: inducing the shortest rule from observed output differences and requiring zero residual. Every software tool either groups differences by endpoint/field or checks them against a description a person wrote.
2. P8: refusing a change because its difference has no short description.
3. P7 as a gate on code: a non-programmer owner approving a machine-induced sentence, with before/after business documents, as the merge decision.
4. P9 for money: an SMT diff of two versions of a billing, tax, pricing or DMN table. Ingredients exist; no diff found.
5. The whole pipeline together.

**The inversion is the novel move.** Prior work goes description → check differences (Testora, PatchGuru, Batfish, Echoproof `--intent`). The idea goes differences → induced description → approval. The only places I found that direction are database change-explanation (Affidavit) and policy summarisation (Access Analyzer findings).

**Three closest existing systems**
1. **Echoproof** (2026) — closest product: replay old and new, learn noise, grouped before/after report, built for coding agents, human keeps the accept. Missing: induced rule, zero residual, non-programmer, simplicity gate, solver.
2. **Batfish "provably safe ACL change"** — closest in logical form: "this region changes this way and nothing outside it changes", proved over all inputs. Missing: the rule is hand-written; networks, not money; engineer audience.
3. **Affidavit** (EDBT 2020) — closest to the induction step: simplest transformation explaining all differences between two snapshots, chosen by MDL. Missing: program versions, exact-prediction gate, human approval.

Runners-up: IAM Access Analyzer's stratified abstraction (solver-derived minimal complete findings a human archives as intended); PatchGuru (executable relational statement of a change); Zhao et al. CHI 2021 (end users reading computed behaviour differences).

## Limits of this search

- About 45 searches and 40 fetches in one sitting; not a systematic review. Absence here is "not found", not "does not exist".
- Fetched pages were summarised by a small model; several long pages were cut at 100,000 characters; three AWS/Twitter/CAS pages returned without their body and are marked snippet.
- Echoproof, ProdCast and ReGrade are described from their own pages; I verified no claims about adoption or accuracy.
- Not searched: patents, tap-compare by name, PolicyEngine/OpenFisca reform-impact tooling, smart-contract upgrade equivalence checkers, Shopify and Salesforce separately.
