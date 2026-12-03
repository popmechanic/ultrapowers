# Research trail for the verification sketch

What was read on 2026-12-03 for `../2026-12-03-verification.md`, and what each reading found. The first
sketch's trail is `../2026-12-02-research-trail.md`.

## How to read these files

- Each file was written by a reader agent in one sitting and is kept as written. None is a systematic review,
  and patents were barely searched.
- Every claim inside carries the agent's own mark: **read** means it fetched the page, and the fetch tool
  returns a small model's summary of that page, not its full text; **snippet** means a search excerpt only;
  **inference** means the agent's reasoning. Check a figure at its URL before quoting it onward.
- "Not found" means not found in that sitting. It does not mean it does not exist.
- The files were checked for anything naming the first engagement or its people before they were tracked.

## The files

| File | The question it was given | Its finding in one line |
|---|---|---|
| `1-frontier-survey.md` | What lies beyond example-based tests for agent-written software, when the asker cannot read code | Agents write weak checks for their own work, and the specification is the bottleneck; replay against real history, always-true rules enforced on write, and planted mistakes give the most assurance for their cost |
| `2-prior-art-signed-difference.md` | Has anyone fitted the shortest rule to the difference between two versions and had a non-programmer approve it | Replay with grouped differences is established; fitting a rule exists for data snapshots only; the whole was not found |
| `3-prior-art-deciding-case.md` | Has anyone generated candidates from different readings, grouped them by behaviour, and put the smallest separating case to a non-programmer | Every ingredient has prior art; the combination was not found; samples often agree on one wrong reading |
| `4-prior-art-held-emission.md` | Has anyone kept the old version running after release and held an outside effect on an unpredicted difference | Every ingredient has prior art; in every case found the old version still sends and a mismatch is only logged |

Two notes on the first file. It ranks several ideas as overrated for this setting, which is the agent's own
view. And it reports finding nothing published by Cloudflare on forking a Durable Object's storage, which
disagrees with the first trail's reading of a facet clone call inside Cloudflare OS; issue #1621 is where
that is settled.

## Three shorter readings that have no file

These were read the same day by reader agents and reported in conversation only.

**A talk by Lauren Tan, "All Code Is Slop (Except Mine)"**, from a transcript the operator supplied.

- An order of preference for where to spend effort: codebase design, then static analysis, then runtime and
  formal verification, then prose rules, then human review.
- Every correction to an agent becomes a deterministic check or an API change that removes the mistake.
- A feature map of the application from the user's point of view, with a reusable driver.
- Reported figures: about 11,000 pull requests in a month across a team, with about 0.5% reverted. A bug
  fixed by a later change is not counted in that rate.

**Kitesurf**, Cloudflare's post of 2026-08-06 (https://blog.cloudflare.com/kitesurf).

- A browser built for agents that runs on Workers in isolates, not on Chromium. Beta, free while in beta. Open
  source is promised and not delivered.
- It speaks a subset of the Chrome DevTools Protocol.
- Reported medians over a 14-URL corpus: 3 to 7 times less processor and memory than Chromium, and 1.7 to 1.8
  times slower by wall time.
- The authors say it is not pixel-perfect and not yet suited to long signed-in sessions with saved state.
- Not stated: whether it can open a page that is not public, its price after beta, any recording or replay.

**The UI SDK** (https://ui-sdk.dev; several pages were not read, including Permissions, Observe and WebMCP).

- A library of interface behaviours published under Vercel's labs account, in beta since 2026-11-12.
- A component built with it can report a snapshot of itself (label, value, available actions) and accept an
  action by name. A snapshot stops at 100 components.
- Its testing helpers check roles, names and keyboard behaviour for 15 standard patterns, and one helper
  fails a component that reads the clock or random numbers while being created.
- Interaction tests need a simulated page or a browser.
- The vendor's own benchmark: 2 tool calls against 17 to 19 for browser-driving tools, on one task, medians
  of three runs.
- Not stated: a version number, a licence.

## One reading made directly

The system the first room will replace: one dashboard page and its menu, read-only, on 2026-12-03. About
twenty small tools, each with its own store. Nothing about it is recorded here beyond what §17 of the sketch
says.
