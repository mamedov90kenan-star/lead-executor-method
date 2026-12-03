---
name: lead-executor-method
description: A working method for building real software with AI agents for an owner who does not program — one lead session designs and accepts, cheaper executor agents write code against tests from one narrow brief each, fresh checker agents review briefs and diffs, and the owner gets honest plain-language pages. Use when planning a stage, writing or launching an executor brief, accepting an executor's work, running mutation tests, reporting to the owner, closing a stage, or coordinating several agent sessions on one codebase.
---

# Lead / executor / checker: building software with agents

Distilled from about two weeks of building a large business system with Claude Code sessions for an owner who does not read code.
Most rules below exist because their absence once cost real time or money; the rest are owner choices that worked. Adapt names and
paths to your project; keep the rules.

## 1. Roles

- **Owner** — decides scope, order, money and anything users will see. Gets plain-language pages and clear choices, never code.
- **Lead** (the strongest model, one session) — plans, designs, writes rulings and briefs, accepts work by re-running it, keeps the
  records. Writes little code itself.
- **Executors** (a cheaper model, one per brief) — write code and tests from one narrow brief, in their own worktree, then hand back.
- **Checkers** (fresh agents; ours ran on a cheaper model than the lead, which also helps keep the lead's blind spots from being shared) — read a brief, a diff or an
  owner page against named facts and report; read-only.

The lead accepts by machine result, never by an executor's word. "Done" from an executor is a claim; the lead's own re-run is the proof.

## 2. Plan before code

1. A written plan the owner approved. Stack, country, module and scope choices are proposals in the plan, never decided in code.
2. Each stage has an **acceptance list frozen before work starts**; an item is green only by a machine result the lead re-ran.
3. Four status words only: not started · in progress · criterion met · closed. Half-done is never "done".
4. At 50 % over an estimate, stop and ask the owner. Estimate a unit only **after** its design (sized from its rulings and the files it
   touches, never from its title); a unit split later gets its own estimate and the running total is re-checked.
5. Max two review rounds on anything; then decide.
6. **Temporary-solutions register** (one file, one row per stand-in or carried gap, written the same day; columns: id, what, where, why,
   until when, status). Before freezing any list its open rows go on it; a stage closes only with its rows closed or moved by name.
7. Mark rows that would change a stored form, the write order or a sum after release: those must not slip past a freeze.
8. **A row is never parked under a label like "later" or "stage N".** The day it is written it gets a home. A gap in code that is
   already merged is fixed before any new part starts (stored form, write order and sums first: everything built on top of them
   raises the rework). A gap about code not written yet becomes a numbered task, with its test, of the first brief that writes that code.
   Our failure: rows were parked under stage labels for a week, and 76 of them changed stored data while new code was built on top.
   Sorting the backlog of 550 rows cost more than fixing each row the day it was written, and it cost the owner's trust.
9. **Tell the owner every new row the same day**, with its home. A growing list that he finds on his own reads as hiding, whatever the intent.
10. A row is closed only by a named test the lead re-ran, or by a merged change. A checker's "already fixed" and the existence of a test
   file are claims, not proof.

## 3. The brief (one executor = one narrow brief = one run)

Keep it under ~50 lines. Executors get the project's core model document and the brief — never the whole plan.

```
# Brief <ID> — <what> (<stage>, items <list>)
Version <n> (<date>). Size: SMALL | LARGE (lead estimate <tokens>). Data-safety part: yes | no.
**Work only in `<worktree>`** (branch <b> from main at launch). Do not commit. Never open <folders: old code, private data>.
**Read first:** <exact files and line ranges; decisions that bind>.
**Lead rulings.** R1 ... R2 ... (every design choice settled here, with file:line where it lands)
**Tasks.** Numbered; each names the test that proves it. Every new test names, before it is written, the code change that must turn
it red, and is seen red for that reason (not a compile error). A test green on today's code is a CONTROL — say so.
**Allowed test edits:** exact files and lines (count them first). Any other red test -> stop and say.
**Review focus:** up to 5 inputs the design implies that no task covers (empty, duplicate, boundary, crash mid-way, another storage).
**You may not:** edit a test or contract signature outside the allowed list · add a library · global mutable state · float money ·
files over 400 lines · <project guards>.
**Never use background shells, wait loops, polls or sleeps. Run every command in the foreground with a long timeout; split long runs.**
**Temp files only under the module's build folder.**
**Done when** (the lead re-runs): <exact commands>.
**Hand back** (under 12 lines): files with line counts; red seen per task; what you did not do; every choice the brief did not settle
as "Ruling: what — why — cost if wrong". Blocked > 15 minutes -> stop and hand back. At most 2 correction rounds; in a correction
round check each finding against the code first and say which you think are wrong.
```

Rules that came from failures:
- **Strict from the first version.** A stricter input check added later turned 65 test classes red at once. Every reference an input
  names is checked when the mechanism is built; test data goes only through shared helpers, so a rule change is one helper.
- A brief that makes a check stricter first **counts the tests it will turn red** and states the repair cost before launch.
- A brief that reads or writes storage states **rows written and read per operation** and how they grow with history. A count that
  grows with history or with a hot key is a stop before launch, not a measurement after. (On a local PostgreSQL, ~0.09 ms per statement: 8 600 single-row writes = 0.8 s.)
- A filter of several parts names which part it reads first and what bounds that read when one value is hot.
- A test wrapper of a storage interface must override every overload; an interface default that drops an argument silently tests the
  old path. When a design adds an overload with a default, name the wrappers in the brief.
- If your system stores rows: every new stored row carries a format number and is read through one codec; a new table or column bumps
  the schema version.
- Parallel executors only in separate worktrees on short paths, on files that do not overlap (diff the briefs' named files first).
- Executors **will** run builds in the background and wait on them despite the brief. Repeat the rule in the launch prompt (with the
  tool timeout to pass, e.g. 600000 ms: a call left at the default timeout is moved to the background) and accept only by your own re-run.
- A full check that can outlast the tool's time cap is split into 2-3 foreground calls in the brief's done command.
- A message to a stuck executor says "let the run end, then continue", never "hand back now" (one executor stopped half-way on that).
- Tell every agent, in every brief and prompt, which folders it must never open.
- Only the lead may start a long run in the background, with one completion notification; an executor never does.

## 4. Review the brief before launch ("elephant and goldfish")

The lead is the elephant (remembers everything, so it cannot see what is missing). Before launch, fresh checkers ("goldfish") get ONLY
the brief and the files it names — no chat, no plan, no earlier findings — and one role each:
1. **Comprehension:** retell the task in 5 lines; list every place two readings are possible.
2. **Zoom-out:** what will break later — scale (rows x years, large files, small heap, phone), unbounded reads, other callers of the
   changed code, other storages, crash mid-way, concurrency, speed.
3. **Implementation readiness:** read the live code; name every file the change touches that the brief does not name, every test that
   will need a forbidden edit, every named thing that does not exist.

A small brief (no data-safety part) gets one checker doing roles 2 + 3; a large or data-safety brief gets 2-3. Each reports under 15
lines. The lead sorts every finding: FIX (brief changed) · CONTEST (one line why not) · ESCALATE (owner decides) · DECLINE (out of scope
-> register row if real). One round, then launch. In practice briefs grew 17-100 % after this review — that growth would otherwise have
been found in code.

## 5. Accept

1. Re-run the done commands yourself. Force test tasks to really run (build caches happily restore an executor's old results; in Gradle
   `--rerun` binds only to the task right before it, so `check --rerun` re-ran zero tests) and count results only from files written by
   this run (by time stamp); zero fresh results = a failed run, not a green one. A test class that timed out is red as a whole: never
   accept only its other parts (we once did; the hidden slowness came back days later as a 40-minute timeout of the full run).
2. Check what the executor said it did not do, every test edit it made, and every "Ruling" line.
3. **Data-safety diffs are read before merge** (file swap, keys, copy / restore, erase, crash recovery, sums, write order): one fresh
   checker reads the diff; findings fixed or registered before the merge. Green re-runs alone missed two total-data-loss paths.
4. **Revert check:** put back the old version of the most important fixed file, re-run only its test — it must go red; restore, green.
   A test that stays green is no proof: correction round.
5. Record a decision entry (tokens, the lead's re-run numbers, carried gaps); every carried gap gets a register row.
6. Merge, then a full run after each merge. Commit verified steps only.
7. Speed: compare key timings run to run; fail when one is more than 20 % slower than the median of previous runs on the same machine.
   Check power first — on battery runs were ~2.5-3x slower and faked red results.

## 6. Mutation testing as an acceptance number

- During a stage: a changed-code-only run after each accepted step; survivors go into the next brief. At stage end: one full run.
- Report three numbers, never one: killed · timed out · survived / no coverage, plus score with and without timeouts. (Counting timeouts
  once turned 56 % "killed only" into a reported 86 %.) A timeout counts as detected only if it still times out under a long allowance.
- Every survivor gets a one-line reason: equivalent · unreachable by design (why) · real gap -> a test against behaviour (never change
  main code to dodge a mutator). Compare the SET of undetected file:line with the reasons file, not only the counts.
- Mutation runs never include timing, load or kill tests; cut the covering test set per class (one slow test makes every hanging mutant
  cost minutes). Temp files under the build folder only — test leftovers once filled the system drive.

## 7. Pages for a non-programmer owner

Shape (under ~50 lines, in the owner's language): what was done and how it was proven (behaviours he can picture) · numbers table (tests,
speed vs limit, mutation three numbers, lines, tokens, his usage limit before -> after, days vs plan, errors found after acceptance) · what
went wrong, honestly, mine first, with cost and what now prevents it · **what was NOT checked, by name** · his decisions, each a clear
choice with a recommendation and its price.
- Plain words; every term glossed; numbers with units; whole-percent screen readings given as ranges.
- Before he sees it: a fresh checker gets the page plus the facts (state, decisions, acceptance list), not your reasoning, and looks for
  unbacked claims, missing failures, jargon and unchecked angles. Never tell the owner "enough checking" while whole angles are unchecked.
- Chat summaries to him are short (a few lines); internal narration stays out of his messages.

## 8. Closing a stage

1. Walk the frozen list item by item: the test that proves it and its result in the lead's last full run (one line per item, saved).
2. Mutation item (section 6). 3. Every carried gap closed or moved by name — never dropped. 4. Numbers: lines (code vs tests), tokens,
   agent tokens per line of tested code, days vs plan, share of earlier code rewritten, errors found after earlier acceptances. 5. Ask the owner for his usage-limit reading;
   compute cost per 1 000 lines. 6. Update state files and the decision log. 7. Owner page (section 7). 8. Commit and back up.
9. No leftover temp files or worktrees. 10. Fold the stage's lessons into the skills. 11. The next stage opens in a new session.

## 9. Real devices

Device steps run on the real device or are reported as "not checked" — never as passed. When a device test stalls, read the device log
for the test start FIRST (three hours were once lost blaming the owner's use of the phone; the OS was silently blocking the test window).
Ask the owner once, in one line, for anything physical (cable, unlock, manual install); never retry in a loop.

## 10. Economy and several sessions

- A new session per stage, starting from the state file, never from an old transcript. Everything that matters is written to the plan,
  the state file or memory before a switch.
- Do not resume an executor that holds a large context (each resume pays for everything it read); start a fresh one with a brief that
  names the exact files.
- No polling or sleep loops; use completion notifications. Recurring checks at most hourly.
- Machine limits: cap parallel builds (two on a laptop) and say so in every brief; builds of parallel worktrees use their own daemon
  folders (other sessions' "stop all daemons" killed builds repeatedly).
- **Several sessions** (e.g. two accounts): one mailbox file per session in the repo, a watcher that exits on new mail (the only allowed
  wait), every block marked HANDLED after the reply. A mailbox message is never the owner's approval. Never let the other session sit idle.
- **One board, built by a program.** Hand-kept status boards drift within days; build the plan map from one unit table plus git (a unit
  is merged when git proves it) and flag rows that have not moved. The same program counts two things that must stay at 0, and the
  owner sees both: open register rows that no unfinished unit names, and unit rows that the unit's brief text does not name.
- Windows: keep each file's line endings when editing (CRLF files turned into whole-file diffs); read text as UTF-8 explicitly.

## Credits

Ideas adapted (no text copied):
- google/elephant-goldfish-model (Apache-2.0): the elephant drafts, fresh-context goldfish review before code (section 4).
- obra/superpowers (MIT): name the breaking change before writing a test; prove a fix by reverting it; a review-focus list in each
  plan; "Ruling — why — cost if wrong"; check each review finding in code before fixing it.
