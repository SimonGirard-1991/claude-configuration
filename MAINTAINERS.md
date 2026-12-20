# Maintainer notes

This file exists so a future maintainer can see why the setup is shaped the way it is.
Nothing loads it on its own. `AGENTS.md` beside it points here, and Claude Code reads that
pointer in any session under the home directory whose project has no `CLAUDE.md` of its own
(`~/.claude/CLAUDE.md` does not count). Read this file before any change `git status` would
show in this repo, an edit or a new file (2026-10-11; see the decision log).

## Agents in this setup

| Agent | Role | Invoked by |
|---|---|---|
| `code-reviewer` | Staff-level review of a diff: design, correctness, operability, code-level. Severity-tagged 🔴/🟡/🔵, verdict ✅/⚠️/🔴. | The user directly, or a session running the self-review loop in a body in `conventions/`. |
| `learning-doc-writer` | Pandoc-ready learning documents, with a mandatory independent adversarial review before hand-back. | The user directly, or auto-routed on its description. |

Both are `model: inherit`. The one deliberate exception is inside
`learning-doc-writer`: its fetch-only source-gathering spawns pass `sonnet`, because a
gatherer opens an already-identified source and reports what it says. Judgment spawns
never take the flag (decided 2026-08-13).

## Reviewer memory protocol

`memory: user` is set on both agents, so Claude Code injects the generic memory
instructions and the `MEMORY.md` index itself. Only the setup-specific half lives in
`agents/code-reviewer.md` § Memory protocol, and it is this:

- Prompt carries `Invocation: self-review loop`, or context otherwise shows an agent
  drove the invocation → **never save**. End with a **Proposed memory** note; the
  invoking session relays it verbatim and records it only on the user's approval.
- Direct user invocation with explicit feedback → the reviewer saves it itself.
- Ambiguous → fail closed, propose.

The reason is narrow and worth keeping: in a loop the only validator present is another
model, and architect pushback must not be laundered into reviewer calibration without a
human seeing it. Writes are confined to `agent-memory/code-reviewer/` and scratch — never
the repo, never config, never through `Bash` redirects — and since 2026-09-24
`hooks/reviewer-guard.py` enforces that rather than trusting the prompt with it.

Edge cases: a ⚠️ verdict carrying only 🔵 issues may return to the user unchanged, since
🔵 is judged on merit. A failed reviewer spawn falls back to a structured self-review and
says explicitly that the external reviewer was skipped — no retry loop.

## Decision log

- **The reviewer's memory is consolidated, and `evals/code-reviewer/` holds a benchmark seeded
  from it** (2026-12-19, approved by Simon from a written proposal and a plain-language summary).
  - **Why.** Claude Code shows a subagent the first 200 lines or 25 KB of its `MEMORY.md`. The
    index had reached 179 lines and grew at the bottom, so the newest lessons would have been
    cut first, silently. Memory is not in git; the snapshot is
    `backups/agent-memory-code-reviewer-20261219.tar.gz`, with a checksum per file.
  - **What changed.** 179 entries became 87: 92 were merged into 47 family files, 179 index
    lines became 100 in 12 sections, and 16.6 KB became 16.8 KB. A merge copies each absorbed
    body verbatim under a heading after its host's body. Only the index, the frontmatter and
    the `[[links]]` changed, and a script proved every old body present, word for word. Each
    index line now names its triggers instead of a bare title. One cut: the first paragraph of
    `feedback_always_check_git_state.md`, which repeated the prompt's Freshness protocol.
  - **Three entries were re-probed** and keep a dated correction under their text. The guard
    now passes a quoted string that stays on one line; its denials hold for heredocs and
    multi-line strings. The built-in `web-fetch` agent skips CLAUDE.md as well, and a fork
    keeps its parent's tools. A setting can change the AGENTS.md fallback.
  - **The benchmark could not measure the memory.** `evals/code-reviewer/cases.json` holds 10
    cases, each a real miss from a feedback entry rebuilt as a small fixture. Eight traps were
    proven by running them (javadoc, Python, Postgres 18.6, prometheus_client, pitest, vitest,
    the scan gate's shell); the other two follow from reading the code.
    Without any memory, Opus 5.5 at xhigh found all 12 seeded defects (one run per case,
    graded blind, $10.21). The cases sit at the model's ceiling, as the
    `java-reliability-messaging` ones did, so the planned with/without comparison was
    dropped. The verbatim check stands in as the guarantee. Harder cases would bury the trap
    in a large, realistic diff.
  - **The next limit is bytes, not lines.** Family lines are long, so about 8 KB of the 25 KB
    remain, roughly 50 lines. A new lesson that fits a family belongs in that family's file;
    since 2026-12-20 `agents/code-reviewer.md` § Memory protocol says so, under "Where a
    lesson goes".
  - **Generic lessons were archived the next day** (2026-12-20, approved by Simon after he
    asked whether the memory helps or clutters). Of 136 real reviews since 2026-11-01, 110
    opened no memory file, and only 24 of the 179 files were ever opened, mostly the guard,
    sandbox and bug-planting procedures. Anthropic's "Components of agent memory" post
    (2026-11) found that a "record only failures" rule cost Opus 5 and Opus 4.7 much of
    memory's gain, and its docs advise a small top layer and pruning files nobody reads. So
    29 index lines, holding 49 of the original lessons, moved to
    `agent-memory/code-reviewer-archive/`, which the reviewer does not load: the 7 the pilot
    showed redundant, and 22 generic review-method lessons no review had opened. The rest
    stays: the environment, Simon's rules and calibration, verified tool traps, and every
    file a real review opened. The index is now 71 lines and 11.2 KB. Links inside a family
    now name the section, and links to an archived file say so. The snapshot before this
    step is `backups/agent-memory-code-reviewer-20261220-consolidated.tar.gz`.
  - **A real-diff check found no loss** (2026-12-20). Two PersonalFinance commits each got
    one planted defect from an archived lesson. In 3365310 (a 683-line diff), a helper was
    inserted under another method's javadoc. In 8d13675 (1,036 lines), a test was weakened
    so that a mutant ignoring the base checkpoint passed all 4,467 unit tests. Opus 5.5 at
    xhigh reviewed each case once with the memory from before the archive and once with the
    memory after it. All four reviews found their defect, at 🟡, graded blind. None opened
    an archived file, and both vacuous-test reviews ran that mutant on their own. Cost:
    $12.12. With one run per arm and two lessons, it shows no loss, not that none exists.
    Building the cases taught one thing: a defect planted where existing tests catch it
    proves nothing. The first try at a third case (income records out of date order) was
    caught by three tests and dropped.
- **Agent and skill prompts lose their last boosters, and `quiz` stops saying the doc-writer
  cannot start sub-agents** (2026-12-10, from a `/doctor prompt-audit` run on Opus 5.5).
  - **Boosters.** `learning-doc-writer` drops "…stopping there. Don't.", and its reviewer
    mandate drops "REFUTE" and "Default to flagging when unsure". `code-reviewer` drops
    "thoroughly". On current models such lines make a rule over-apply: more nits, more
    flags, more review rounds. The steps beside each one already say what depth means. The
    reviewer now reports a claim it could not verify as unverified, with what it checked.
  - **`quiz` and the doc-writer.** `quiz` said `learning-doc-writer` has no Agent tool. It
    was written on 2026-07-18, and the doc-writer gained the tool on 2026-07-21. A probe on
    2026-12-10 settled which file was right: a depth-1 `general-purpose` sub-agent had
    `Agent` and started a sub-agent of its own. `quiz` keeps its answer-validation gate.
  - **Smaller drift.** `client-comms` builds its PDFs with the `md2pdf` skill. Its line
    predated the skill and named the LuaLaTeX pipeline instead. `md2pdf` states its `-H`
    rule in the present tense, and two "now"s are gone from it and from the doc-writer.
- **The iTerm2 hook on prompt submit runs async, with a 5 s timeout** (2026-11-29, from a
  `/doctor` run). `it2 handle-agent-hook` under `UserPromptSubmit` had no timeout, so it ran
  to the default 30 s and timed out on all 14 runs in the last 50 sessions: every prompt
  waited about 30 s before Claude started. `async` keeps a prompt from waiting on it at all.
  The timeout bounds a run when the script fails, which is what the owner saw make whole
  sessions very slow before a timeout existed. The other `it2` entries are untouched: they
  logged no slow runs.
- **`socratic-tutor` is vendored from janestreet/agent_skills, and its triggers are split from
  `quiz`** (2026-11-10). The owner found Jane Street's skill (MIT, upstream commit `7c6715c`)
  and wanted it here with no conflict. It runs a live tutoring session in chat: a diagnostic,
  a 0-5 skill map, one question at a time, strict levels and spaced review. Nothing here did
  that before. `learning-doc-writer` writes a guide and `quiz` builds an HTML file. Its
  `LICENSE.md` sits beside `SKILL.md`, since the remote is public.
  - **The split.** Upstream lists "quiz me" as a trigger, and so does `quiz` ("quiz me on
    2.03"). A quiz on a named document belongs to `quiz`, which builds an HTML file. A quiz on
    a topic with no document belongs to the tutor, since `quiz` needs a source. The tutor's
    description says so and names `learning-doc-writer` as the owner of a written guide.
    `quiz` and `learning-doc-writer` each name the tutor in return.
  - **Only the description differs from upstream.** The owner wants Jane Street's text kept
    as written. To pull a later upstream version, copy its `SKILL.md` and put this description
    back.
  - **Rejected: local adaptations of the body** (the same day). A first version added a
    neighbour guard, a state file under `~/Documents/ClaudeProjects/tutor/`, a source-document
    mode with a `/quiz` handoff, and block characters in the map example. The owner had not
    asked for them and reverted to upstream. Selection reads only the description, so the
    numbers below hold for the verbatim body. The last rerun, on that body, repeated every
    tutor figure below, and `quiz` loaded in 0 of 3 on "quiz me on guide.md" and 1 of 3 on the
    test prompt.
  - **Selection, haiku at low effort** (`evals/socratic-tutor/`, three runs per case, six for
    teach-btrees). With the final description the positives loaded the tutor in 6 of 6
    ("teach me B-trees properly"), 3 of 3 (drill Kafka, master guide.md, explain Raft without
    notes, a paraphrase with no trigger phrase) and 2 of 3 ("quiz me on Kafka consumer
    groups"). It loaded in no run of the negatives: "quiz me on guide.md", "make me a test from
    guide.md", a written guide asked as a one-line plan, and two one-line questions.
    - **The first rewrite regressed.** Adding "'quiz me on <topic>' when no document is named"
      to the end of the trigger list took teach-btrees from 2 of 3 to 0 of 3, then 0 of 6. Each
      miss taught in prose with no tool call. The final description leads with what the skill
      is for and folds "quiz me on X" into one list of examples, and every case was rerun on it.
    - **`quiz` loads in about no haiku run, before and after.** At HEAD, with the tutor hidden
      and `quiz`'s description reverted, it loaded in 0 of 3 runs on "quiz me on guide.md" and
      0 of 3 on "make me a test from guide.md". With the change it loaded in 1 of 3, then 0 of
      3, and 0 of 3 on the test prompt. Haiku read the guide and quizzed in chat. This
      predates the tutor and is left open: the harness refuses a `skills_load: ["quiz"]` case
      on a prompt that says "quiz", so `quiz`'s loads were read from each run's stream.
  - **Parallel invocations need distinct seconds.** The results directory is stamped to the
    second, and `summary.json` keeps the last case to finish. Six cases started together lost
    five summaries, rebuilt from the runs. The later runs started each invocation 2 s apart.

- **The Sonar gate's two caches key on content, not history** (2026-11-03, PersonalFinance).
  Docs-only turns there kept blocking on full scans. The transcripts of 2026-11-01 show three:
  160 s, 153 s and 163 s, each on a tree already analysed clean, each after a commit. A push on
  2026-11-03 cost another. Two keys held history. The hook's fingerprint held the base commit and
  `git diff <base>`, with untracked files as path and hash, so a push moved the base, and a
  commit moved a new file from the untracked form into the diff. The gate's `inputs_fp` held the
  HEAD commit and `git diff HEAD`, so any commit, a docs one included, voided its cache. Both
  keys now list `mode blob stage path` for every file the working tree holds under their paths,
  tracked or untracked and not ignored. An empty scratch index builds the list with
  `update-index --info-only`: it writes no object, and no assume-unchanged or skip-worktree flag
  in the real index can hide an edit from it. That took 214 ms on PersonalFinance's 1,879 gated
  files. A copy of the real index took 34 ms but carries those flags. The hook's key also lists
  the gated files that carry a flag. The old key's `git diff` carried the flags without saying
  so, and they shape the change set: without them, clearing a flag on an edited file left the
  key in place and its findings ungated (the review caught this). Under `scope = changed` the
  hook keeps the base commit in its key, since the base decides which files count. Under
  `scope = project` the base is dropped. The open question on base-branch commits keeps its
  answer: identical content gives an identical analysis, and a red result is never recorded.
  The scanner reads blame, so leaving history out of the gate's key holds only while its verdict
  counts every open issue, hotspot and duplicated block, new code or not, and while
  `--with-coverage`, whose quality gate reads new code, never answers Maven from that cache. A
  submodule that is not checked out makes `update-index` fail for any key whose paths reach it.
  The gate's Maven key covers the whole repository, so it then never answers from its cache, and
  a JS-only turn rebuilds Maven too. The hook's key fails only for a submodule under its gated
  paths, such as the JS project. The old diff passed over both. No opted-in repo has a
  submodule, so this costs time only.
  - **The repository a Stop gates.** The hook took it from the payload's `cwd` alone.
    PersonalFinance's sessions end most turns in `private/plan`, a repository of its own with no
    `.sonar-gate`, so those Stops did nothing in about 60 ms. Code changed in such a turn was
    first checked at the next Stop from the root, often a docs-only one. When the shell's
    repository has not opted in, the hook now gates `$CLAUDE_PROJECT_DIR`'s, if that one has. A
    shell repository whose fork point still holds the marker keeps the "gate is OFF" message.
    Cost: those Stops now take the audits' ~3 s.
  - **Rejected: the `--indexed` list in the hook's key.** A push shortens that list. With the list
    in the key, a push calls the gate, and the gate's Maven key covers the whole repository,
    `.md` included. A docs commit since the last analysis would then re-scan Maven, as on
    2026-11-03. The case given up: a base move (a push, a fetched force-push, a re-pointed
    `origin/HEAD`) that lists a file whose content equals the old base's. It joins `--indexed`
    unchecked until a fingerprinted edit.

- **A public nested type only alongside its owner** (2026-10-26, from PersonalFinance's
  refactor backlog step 8). `conventions/java.md` § Stack, "Mainstream shapes", now keeps a
  public or protected nested type only when every class that uses it also uses the
  enclosing type, which is Effective Java's Item 24 criterion. A type used on its own goes
  top-level, in its own file. A session had nested a public `LockKeys` record in a port
  interface, following that file's nine nested records, and the self-review loop called it
  consistent. The owner rejected it and asked for the rule in the general Java rules, so
  that both the authoring session and the reviewer read it.
  - **Rejected:** a blanket ban on public nested types, the rule's first wording the same
    day. The owner wants the industry's standard, not a stricter house rule. The JDK
    (`Map.Entry`, `Thread.State`, `HttpClient.Builder`), Effective Java's Items 2 and 24,
    and Spring Boot's nested `@ConfigurationProperties` groups all nest public types used
    with their owner. Measured in PersonalFinance at `106ed2e`: 7 of its 44 public nested
    types fail the criterion, and `LockKeys` would have been an eighth.

- **The event-sourcing reference is dropped, and `rest-adapter.md` cites RFC 9457**
  (2026-10-26, Phase 5b of the language-rules plan). A `hexagonal-ddd-java` reference on
  event sourcing was built, measured and reviewed on 2026-10-24 and 25, and never committed.
  Its review eval sat at the ceiling: 9 of 9 seeded defects in both conditions, with 60 other
  useful findings without it and 50 with it. With haiku, selection read it in 0 of 3 runs on
  each of the four positives. Fourteen review rounds each found three to five 🟡, and the
  count never fell, because every fix added a procedure that the next round could check
  against the others. The owner dropped the reference with its routing, its eval cases and
  its probes. Only the RFC 9457 correction stays: the citation, `type` and `instance` as URI
  references, a `type` for each of the template's problems because their titles are their
  own, and one sentence on `spring.mvc.problemdetails.enabled`.
  - **Rejected:** an event-sourcing reference, since the model reviewed event-sourced code at
    the ceiling without one. Revisit only after a miss observed in a real repo.

- **`java-reliability-messaging` gains concurrency control and scheduled jobs**
  (2026-10-24, Phase 5a of the language-rules plan). Two references went live on
  2026-10-24: `concurrency-control.md` and `scheduled-jobs.md`. `SKILL.md` routes both from
  its reference map, its "When to use" list and its review checklist. Its description now
  also names concurrent writers and scheduled jobs. The Java body's Delegated expertise
  reads "reliability/messaging (concurrent updates and scheduled jobs included)", and its
  fourth priority now reads "correct under partial failure and concurrent writers". The
  observation window starts at this change's commit. It runs 21 days or 5 sessions in Java
  repos that write a contended row, an update endpoint or a scheduled job, whichever is
  later.
  - **What they hold.** Policy and verified facts, not procedures. The headline is
    conditional. Contention on the row, the transaction's length, a retry's cost, whether a
    person must see the conflict and the instance count choose the form. A row lock is not
    wrong in itself, and one instance needs no job lock when a written constraint fixes it.
    - `concurrency-control.md` covers the choice by conflict, a read-modify-write under
      each isolation level, row locks and foreign keys, `NOWAIT` and `SKIP LOCKED`, and
      optimistic locking in jOOQ and Spring Data. It also covers retrying `40001`,
      `If-Match` with 412 and 428, and advisory locks behind a pool.
    - `scheduled-jobs.md` covers the instance count, ShedLock, advisory locks and claims,
      pg_cron, zones (pointing to `time.md`), idempotent chunked runs, missed runs and the
      last-success alert.
    - Each reference points to what other skills own and does not restate it: the version
      column and `ConcurrentAggregateModificationException` (bootstrap), the 409 handler
      (`rest-adapter.md`, which has no ETag yet), the checkpoint read `FOR SHARE` and
      `@Scheduled`'s zone (`java-financial-correctness`), DDL locks and Flyway's advisory
      lock (`java-schema-migrations`), and metric rules (`java-observability`).
  - **Cost.** The description grew from 569 to 754 characters. A load costs 11,393
    characters of `SKILL.md`, up from 8,965, plus 15,106 for `concurrency-control.md` or
    9,932 for `scheduled-jobs.md`. The Java body grew by 75 characters, to 8,787 injected.
  - **Facts were fetched and run, 2026-10-24.** Context7, keyed, answered for PostgreSQL
    18, Spring Framework, jOOQ 3.21, Spring Data Relational, Spring Retry, ShedLock,
    PgBouncer and pg_cron. RFC 9110, RFC 6585, PgBouncer's feature table and Prometheus's
    instrumentation page came from their sites. The stack was PostgreSQL 18.6, Spring Boot
    4.1.2 (Spring Framework 7.0.10, Spring Data JDBC 4.1.2, HikariCP 7.0.2, Hibernate
    Validator 9.1.5), jOOQ 3.21.9, ShedLock 7.10.1, PgBouncer 1.26.1, pg_cron 1.6.8 and JDK
    25.0.5. Every figure the references cite comes from a script kept in
    `evals/java-reliability-messaging/probes/`. Each script creates and removes its own
    containers, runs every client in a container of its own or over a published localhost
    port, and changes nothing without `--yes`. All are shellcheck and shfmt clean, and each
    ran once in its final form.
    - `concurrency.sh` holds the PostgreSQL cases. A parent's `FOR UPDATE` blocked a child
      insert, while `FOR NO KEY UPDATE` and a non-key `UPDATE` did not, and `pgrowlocks`
      showed `For Key Share` and `No Key Update`. Under `READ COMMITTED`, a computed write
      lost an update after waiting, while a conditional decrement, `FOR UPDATE` and `FOR NO
      KEY UPDATE` gave the right total. Every `REPEATABLE READ` form failed with `40001`,
      the version check and an `UPDATE ... SKIP LOCKED` claim from an older snapshot
      included. `SERIALIZABLE` stopped write skew that `REPEATABLE READ` let through. A
      session advisory lock survived its PgBouncer client and went to the next one.
    - `pg-cron.sh` holds the pg_cron cases. The default zone is GMT, a run never overlapped
      the next, the failed runs were readable in `cron.job_run_details`, and runs missed
      while the server was down were not made up.
    - `spring-fixture.sh` runs a Maven project in a temporary copy. It holds Spring's
      translation of `40001`, `40P01` and `55P03` per access path, and `@Retryable` around
      `@Transactional`, inside a caller's transaction and with a SQLSTATE predicate. It
      also holds `checkNotModified` on a `PUT`, jOOQ's and Spring Data JDBC's optimistic
      locking, ShedLock across two contexts, Spring Boot's scheduler with and without
      virtual threads for cron, fixed-rate and fixed-delay jobs, advisory locks through
      HikariCP, and the `@Email` length check behind the review eval's false positives.
    - `fixtures.sh` reproduces the review fixtures' seeded defects and correct code.
  - **Checking each pattern against the references' own rules changed five things before
    the treatment:**
    - A transaction-level advisory lock cannot cover a chunked run, which commits many
      transactions. The text now holds a session lock on one connection for the run. A
      probe showed it refusing a second instance while batches ran on other pooled
      connections.
    - `outbox.md`'s relay locks its batch with `SELECT ... FOR UPDATE SKIP LOCKED` inside
      one transaction and does not claim by `UPDATE`, so `scheduled-jobs.md` no longer says
      it claims. `concurrency-control.md` kept the old sentence until the first review.
    - The recommended `FOR NO KEY UPDATE` read-modify-write and the `SKIP LOCKED` claim
      were probed under both levels. The claim fails with `40001` under `REPEATABLE READ`,
      so the text puts it at `READ COMMITTED` or under the retry.
    - The retry probe now matches `PessimisticLockingFailureException`, the type the text
      recommended, and it still retried in a new transaction.
    - The first jOOQ probe replaced Spring Boot's listener chain, so its "not translated"
      result proved nothing. Rerun with the chain kept
      (`DefaultExceptionTranslatorExecuteListener`), `DataChangedException` still reached
      the caller untranslated.
  - **The first review found seven 🟡, each probed before the text changed:**
    - Spring's translation depends on the access path. Through Spring Boot's jOOQ, `55P03`
      from `NOWAIT` or `lock_timeout` became `CannotAcquireLockException` and `40P01`
      `DeadlockLoserDataAccessException`. A retry on `PessimisticLockingFailureException`
      ran a `NOWAIT` read 3 times there, and a `predicate` on `40001` and `40P01` ran it
      once and still retried a `40001`.
    - On virtual threads, Spring Boot's `SimpleAsyncTaskScheduler` ran a 2.5 s job due
      every second up to 3 at once on one instance, where `ThreadPoolTaskScheduler` ran one
      at a time.
    - A `@Retryable` inside a caller's transaction ran attempt 2 on the aborted transaction
      and failed with `25P02`.
    - The text now says that an advisory lock only stops overlap, that behind PgBouncer
      only the transaction lock works and a session unlock goes in a `finally`, that the
      last-success gauge starts at the deploy time and outlives pruning, and that
      `outbox.md`'s relay locks rather than claims.
    - Its 🔵 corrected the jOOQ default, whose stale `store()` wrote version 1 again rather
      than bumping it, and three scripts' nits. Its 🔵 on `If-Match: *` and lists, and on
      requiring `If-Match` being a breaking change, are left for the owner.
  - **The second review found one 🟡:** the entry did not say that the eval measured the
    text before the first review's changes, and the new virtual-thread rule could reach the
    boxoffice fixture's `must_not_flag` job. The review eval paragraph and the rubric now
    say why it does not. Its ten 🔵 were wording and were applied: the advisory lock's limit
    holds at commit or at the unlock, the overlap is stated for the job kinds probed, the
    deploy time comes from a seeded row, and the translation table, the isolation table's
    intro and the checklist's lead-in were made exact.
  - **The third review found one 🟡, and the owner asked for a fourth round:** the second
    review's narrowing of the overlap rule to a cron job left out fixed-rate jobs. On the
    virtual-thread scheduler a fixed-rate job overlapped itself like a cron job, 7 runs and
    up to 3 at once, and a fixed-delay job did not. The rule and the checklist now name
    cron and fixed-rate jobs, and the probe runs all three kinds under both schedulers. A
    first run of that probe read a negative counter, because closing a virtual-thread
    context left runs in flight, so the probe now reads its counts before it drains them.
    Its 🔵 corrected the boxoffice rubric's reason: the reminder job's mail call has no
    timeout, so a run is bounded only once it gets one.
  - **The fourth round found one 🟡, fixed after it, and the owner asked for a fifth
    round:** the corrected rubric made the boxoffice job one that can outlast its interval,
    since its mail call has no timeout, so the overlap rule read literally asked for the
    lock the rubric calls a false positive. The rule and the checklist now count a run with
    a timeout on each call, and say a run that can hang needs the timeout, not a lock: an
    advisory lock held by a hung run makes every later run skip, and ShedLock lets the next
    run in once `lockAtMostFor` has passed. Its 🔵 made the fixed-delay case "with a 1 s
    delay" and made the probe fail when runs are still in flight after its drain.
  - **The fifth review found no 🔴 or 🟡.** The overlap rule no longer reaches the boxoffice
    job, which runs once a day and is bounded once its mail call has a timeout. The new
    claims rest on kept cases: a held advisory lock refusing other sessions (E2, and the
    lock held on one pooled connection), and ShedLock's `lockAtMostFor` case. Its 🔵 on this
    entry, on the scheduler sentence's "there" and on the README's list of the Maven
    project's tests were applied after its ✅ as wording only. Its 🔵 on fixed-delay jobs
    sharing one thread on the virtual-thread scheduler, and on a pointer from
    `java-performance-patterns`' virtual-thread advice, are left for the owner.
  - **The review eval.** Two fixtures state their context in a README and an ADR.
    `fixtures.sh` built and ran both before the baseline and reproduced every rubric claim.
    - The tickets fixture is three instances under `READ COMMITTED`, taking 400 purchases/s
      on one inventory row at an on-sale. It seeds a read-modify-write lost update on that
      row: 300 concurrent one-ticket purchases on a 100-seat event all succeeded. It also
      seeds a `@Scheduled` reminder job with no lock. Its `If-Match` edit, which answers
      428 and 412 and never retries by its ADR, must not be flagged.
    - The boxoffice fixture is one instance, fixed by an ADR. The same reminder job must
      not be flagged there. It seeds a `PUT` that ignores `If-Match` and takes the version
      from a fresh read, so a stale save and a save without the header both got 200.

    Opus at xhigh ran three reviews per condition and case, as parallel invocations at
    `--timeout 1200`. One subagent per case graded its six answers blind, shuffled, from
    every result event of each stream, given both new references,
    `transactions-and-idempotency.md` and `time.md`:
    - tickets: baseline 6 of 6 seeded defects, 48 other useful findings, no false positives
      and no correct item flagged; treatment 6 of 6, 38, none and none;
    - boxoffice: baseline 3 of 3, 41, one false positive, none flagged; treatment 3 of 3,
      33, one false positive, none flagged.

    Both cases sit at the model's ceiling, as in Phases 1 to 4, and the references made no
    measurable difference to what the reviews found. Treatment reviews again listed fewer
    extra findings. The two false positives, one per condition, both said the customer
    email had no length limit anywhere. The grader's correction was probed before it was
    accepted: Hibernate Validator 9.1.5's `@Email` rejected a 65-character local part and a
    324-character address (`spring-fixture.sh`). As in Phase 4, the references teach every
    rubric judgement as a general fact: the lost update under `READ COMMITTED`, a version
    read again in the same request, a job on every instance, and both `must_not_flag`
    items, since the single-instance constraint and a 412 that is never retried paraphrase
    the fixtures' ADRs. A later treatment's score on them is not evidence of the
    references' effect. Two of three treatment tickets reviews read only
    `scheduled-jobs.md`. The review eval and the selection runs measured the references as
    they stood before the first review's changes. The virtual-thread rule that review added
    does not reach the boxoffice reminder job, which runs once a day: a run that hangs on
    its mail call, which has no timeout, is the missing-timeout finding, not a reason for a
    lock. The boxoffice rubric's `must_not_flag` now says so.
  - **Selection, haiku at low effort, three runs per case, one invocation per run.** A
    positive passes when the skill loads and the right reference is read, checked in each
    run's stream, in at least 2 of 3 runs.
    - The baseline loaded the skill in no selection run, since haiku answered every prompt
      with no tool call.
    - With the references live, the three negatives stayed at 0 of 3: a README task and a
      validation change in the tickets fixture, and the greeter. Of the positives, a lost
      edit in a bare repo scored 2 of 3, three reminder emails after scaling 1 of 3, and an
      oversold show and a nightly purge on three instances 0 of 3. In the missed runs haiku
      answered from its own knowledge with no tool call, or grepped the repo and planned
      from it. When it loaded the skill without a reference, it planned from `SKILL.md`'s
      checklist.
    - Two wordings were probed, on all seven cases. The first added a pointer bullet to the
      Java body's Stack ("load `java-reliability-messaging` before planning, writing or
      reviewing code where two requests, users or instances can change the same rows or run
      the same scheduled job, and after a lost update or a job that ran twice"). It scored
      the lost edit 0, since the skill loaded twice without its reference, the purge 2, and
      the others 0. The second kept that pointer, led the description with the concurrency
      triggers and symptoms, and told the reference map to open the reference before
      planning. It scored the lost edit 3, the purge 1, and the others 0. Neither beat the
      treatment by more than noise in three runs, so the tree keeps the measured wording,
      and the second wording's patch is in the treatment's `grading/` directory. The owner
      decides whether to accept the miss or try a wording.
  - **Cost.** $9.78 for the baseline reviews, $8.50 for the treatment reviews, $0.27 for
    selection and $0.28 for the two wordings: $18.83 in all. The results are in
    `20261024T121823Z` to `20261024T121916Z` for the baseline, `20261024T124906Z` to
    `20261024T124959Z` for the treatment (graded in `20261024T124906Z`'s `grading/`), and
    `20261024T130229Z` to `20261024T130433Z` for the two wordings, all
    `-java-reliability-messaging`.
  - **Rejected:**
    - A transaction-level advisory lock for a chunked job: it ends at the first batch's
      commit.
    - `ConcurrencyFailureException` as the retry predicate: it includes
      `OptimisticLockingFailureException`, which may be the user's conflict.
    - A retry for a conflict on the client's `If-Match` version, as the tickets ADR says.
    - jOOQ's version field without `executeWithOptimisticLocking`: the stale `store()`
      overwrote silently.
    - ShedLock without `usingDbTime()`: a skewed clock took a held lock.
    - A body pointer or a symptom-led description, for now: neither moved selection past
      noise, and the pointer costs every Java session 265 characters.

- **`java-schema-migrations` is the Java skill for PostgreSQL schema changes through Flyway**
  (2026-10-23, Phase 4 of the language-rules plan). It went live on 2026-10-23. The Java
  body's Delegated expertise routes "schema migrations" to it, and its Migrations bullet
  names it. Its observation window starts at this change's commit and runs 21 days or 5
  sessions in Java repos that add, recover or review a Flyway migration, whichever is later.
  - **What it holds.** Policy and verified facts, not procedures. The headline is
    conditional: a change's lock, the table's size and write rate, the deployment and the
    availability target decide whether it needs its online form, and a migration without
    `CONCURRENTLY` or `NOT VALID` is not a defect in itself. `online-changes.md` has the
    lock and rewrite of each statement, the lock queue and `lock_timeout`, concurrent index
    builds, `NOT VALID` then `VALIDATE`, foreign keys, batched backfills, and expand and
    contract. `flyway-mechanics.md` has non-transactional migrations, Flyway's advisory lock
    per runner, session settings, failure and `repair`, locations, jOOQ codegen and
    migration tests. `types-and-naming.md` points to `java-financial-correctness` for
    `numeric` and `timestamptz` and adds `text` with a `CHECK`, identity columns, naming and
    the application role's privileges. The listing costs 515 characters of description. A
    load costs 7,400 characters of `SKILL.md`, plus 6.7k to 19.0k per reference opened.
    The Java body grew by 96 characters, to 8,712 injected.
  - **Facts were fetched and run, 2026-10-23.** Context7's monthly quota was exhausted, so
    the docs came from postgresql.org (18), Redgate's Flyway documentation and jooq.org
    (3.21). The stack was PostgreSQL 18.6, Flyway 13.11.1 (the CLI image, the Maven plugin
    and the Java API), Spring Boot 4.1.2 with the Flyway 12.4.0 it manages, jOOQ 3.21.9,
    pgjdbc 42.7.14, Testcontainers 2.0.5 and JDK 25.0.5.
    - Each statement's lock came from `pg_locks` inside a transaction, and a rewrite from a
      changed file node. They match the docs. A catalog-only `ADD COLUMN` waited 5 s behind
      an open reader, and a `SELECT` behind it waited 4.5 s; with a `lock_timeout` the
      `ALTER` gave up and the `SELECT` ran.
    - PostgreSQL 18 lets a not-null constraint be `NOT VALID`. Before its `VALIDATE`, the
      catalog already reports the column NOT NULL (`attnotnull`, `is_nullable`) while the
      planner still returns its null rows. `SET NOT NULL` on such a column validates it with
      a full scan. A valid `CHECK (x IS NOT NULL)` let `SET NOT NULL` skip its scan, and a
      `CHECK (x IN (…))` did not. A `NOT VALID` constraint added before the backfill made
      updates of rows not yet backfilled fail.
    - A concurrent build kept inserts at 0.8 ms where a plain one held them 838 ms, on 10
      million rows. A `lock_timeout`, a `statement_timeout` or a duplicate left an invalid
      index, and `IF NOT EXISTS` then skipped it. While it waited, writes went on, and DDL
      and `VACUUM` waited.
    - Flyway detects a concurrent build and runs its migration outside a transaction, but
      its default transactional advisory lock makes the build wait for Flyway's own
      transaction: startup hung on 13.11.1 and on Boot's 12.4.0, and under a `lock_timeout`
      it failed. `spring.flyway.postgresql.transactional-lock=false`, the CLI flag, the
      environment variable, the Java API's extension and the Maven plugin's
      `<postgresql.transactional.lock>` each fixed it. The Maven element Redgate documents,
      `<postgresqlTransactionalLock>`, failed with "Unknown configuration property".
    - A `SET` counts as transactional for Flyway, so `SET lock_timeout` beside a concurrent
      build failed as a mix. A `SET` in one migration lasted into the next. `SET LOCAL` in a
      non-transactional migration did nothing. `beforeEachMigrate.sql` set the run's
      `lock_timeout` before every migration on 13.11.1 and on Boot's 12.4.0, under either
      lock. `afterConnect.sql` reached the migrations on 12.4.0 only with the transactional
      lock off (below), and `initSql` warned that it is deprecated.
    - `repair` on PostgreSQL deleted a failed non-transactional migration's row, realigned
      an edited migration's checksum without re-running it, and marked a vanished one
      `DELETE`, as the Java body's Migrations bullet says. A rerun with `IF NOT EXISTS`
      recorded success over the invalid index it left.
    - Locations merge into one sequence, a version in two locations fails, and a lower
      version merged late fails validation unless `outOfOrder` is on.
    - jOOQ's `DDLDatabase` refused `CREATE INDEX CONCURRENTLY`, `DROP INDEX CONCURRENTLY`,
      `CHECK … NOT VALID` and `NOT NULL … NOT VALID`. With ignore markers it finished, and its
      output lacked the index and declared the column nullable. Flyway's Maven plugin and
      jOOQ's plugin against a real PostgreSQL produced the schema the migrations declare.
      `testcontainers-jooq-codegen-maven-plugin` 0.0.4 bundles Flyway 9.16.3 and jOOQ
      3.18.3. jOOQ's manual treats committing the generated code and regenerating it as
      equally valid, so the bootstrap's "commit generated classes" stands.
    - A migration test migrated to the version before the change with Flyway's `target`,
      wrote old-shaped rows, and migrated to the latest. A backfill that wrote the wrong
      value failed its assertion, and without the backfill the validating migration failed.
      Without `mvn clean`, a removed migration still ran from `target/classes`.
    - An identity column needed no sequence privilege for the application role, and a
      `serial` one did. `COPY` into a `GENERATED ALWAYS` column left the sequence behind.
      Default privileges covered only tables their named role created. A name over 63
      bytes was cut with a notice, and two such names collided.
  - **Every snippet ran, and each pattern was checked against the skill's own rules.** That
    check corrected two things before go-live:
    - The concurrent build's migration sets a `lock_timeout` of its own, since the run's
      short one only cancels the build. The `SET` made Flyway refuse the migration as a
      mix, so the migration's `.sql.conf` turns the transaction off. With an application
      transaction open for 8 s, the migration waited it out and built a valid index. Under
      the run's 5 s, it failed and left an invalid index and a failed row.
    - A backfill batch keeps its filter in its own `WHERE`. Under `READ COMMITTED`, a batch
      with the filter only in the subquery that picked it overwrote a concurrent
      application update. Under `REPEATABLE READ`, every form failed with a serialization
      error, so a batch there is retried.
  - **The first review changed four recommendations, each probed on 18.6:**
    - The build's own `lock_timeout` is long but finite, where the first version set 0. A
      waiting build let writes through, but an `ALTER TABLE` queued behind it, and a
      `SELECT` waited 5.5 s behind the `ALTER`. A killed client left the build running, and
      it later built a valid index no history recorded. `client_connection_check_interval`
      ended it with "connection to client lost". A build or `VALIDATE` that can outlast
      startup runs outside the application.
    - `beforeEachMigrate.sql` replaced `afterConnect.sql`, so the build no longer sets the
      run's value back at its end.
    - Backfill batches walk key ranges. Batches that picked rows with `IS NULL ORDER BY id
      LIMIT` grew from 121 ms to 423 ms over 2 million rows, and key-range ones stayed at
      13 ms.
    - The lock table gained `ADD CONSTRAINT … UNIQUE` and `PRIMARY KEY`, which build their
      index under ACCESS EXCLUSIVE, and the `USING INDEX` forms: a primary key scanned a
      nullable column and refused a `NOT VALID` not-null.

    It also labelled the jOOQ snippet as the regenerate-every-build model and gave the
    committed model its form. Two regenerations from fresh databases were byte-identical,
    so CI can fail on `git diff --exit-code`. The migration test now asserts the
    backfilled value: a backfill that wrote the wrong value failed it, which `VALIDATE`
    cannot catch.
  - **An independent review, checked on 2026-10-24, qualified seven points.** Each was
    reproduced on 18.6 before it changed the text:
    - A lock lasts until its transaction commits. A `VALIDATE` in the same transaction as
      its `ADD … NOT VALID` held a reader 2.0 s, and Flyway's `group=true` merges
      migrations into one transaction.
    - Grants add up, so a column grant restricts nothing beside a table-wide `UPDATE`, and
      a new schema needs `USAGE`.
    - `setval(…, max(id))` is safe only with no concurrent writer: a writer's uncommitted
      id 501 collided.
    - `afterEachMigrate` does not run after a failure: a failed non-transactional migration
      left its pooled connection at `lock_timeout = 10min`. The text now leads with the
      separate migration user.
    - An invalid leftover is maintained and enforces uniqueness only when `indisready`.
      Adopting one checks its definition too.
    - Four summary rules were narrowed: database-generated keys, the backfill order for
      constraints existing rows violate, the build's timeout, and every running writer.
    - A collation change rebuilds an index without a table rewrite.

    The probe scripts lived in that session's scratchpad and are not in the repo. A later
    cleanup pass the same day narrowed what a concurrent build waits for. It found that
    idle READ COMMITTED transactions and idle sessions did not delay the build. Its first
    blockers held a running `pg_sleep`, which has a snapshot of its own. They were redone
    with client-side sleeps before the text changed. Those clean cases, the plain build's
    lock lifetime and the `max(id)` visibility case are kept as
    `evals/java-schema-migrations/probes/lock-and-visibility.sh`. It creates and drops its
    own database in a running PostgreSQL 18 container, and changes nothing without
    `--yes`. Its run reproduced every figure but one: the plain build's insert waited 2.9 s
    because it was sent sooner, and the reference now cites the script's figure.
  - **The second review found the run's settings leaking into the application's pool.**
    Under Spring Boot, Flyway borrows a pooled connection unless `spring.flyway.user` or
    `url` is set. The connection that ran the migrations went back to the pool still holding
    the callback's 5 s `lock_timeout` and 1 s `client_connection_check_interval`, on 12.4.0
    and on 13.11.1, until HikariCP retires it after 30 minutes. An `afterEachMigrate.sql`
    that resets both left the pool clean, and so did a separate migration user.

    The skill's examples use `shipments`, not the fixtures' tables, and none of its numbers
    or names is a fixture's. Its headline, the same `CREATE INDEX` judged in two contexts,
    is the plan's own and the design of the eval. It still teaches, as general facts, every
    seeded trap almost as the rubric words them: a NULL passing `c IN (…)`, Flyway's
    transactional advisory lock and the setting that turns it off, and a `serial` sequence
    that table-only default privileges do not cover. Since the first review it also teaches
    that `afterConnect.sql` misses the migrations on Boot's 12.4.0 under the default lock,
    which is the hot fixture's own case. So the treatment is not independent on those
    items. Both conditions sit at the ceiling now, but a later treatment's score on them,
    or one that raises the `afterConnect` point, is not evidence of the skill's effect.
  - **The review eval.** Two fixtures state their context in a README and an ADR, and each
    one's migrations ran on PostgreSQL 18.6 before the baseline, which reproduced every
    rubric claim. The hot fixture is a payments service: 420 million rows taking 1,800
    inserts/s, six instances under rolling deploys with no window, and a 99.95% target. It
    seeds a plain `CREATE INDEX`, a direct `SET NOT NULL`, and a concurrent unique build
    under Flyway's default transactional lock. Its direct `CHECK` on a 180-row table must
    not be flagged. The small fixture is a single-instance back-office tool released in a
    Sunday window with the application stopped. Its plain index and direct `SET NOT NULL`
    must not be flagged, and it seeds a `serial` key whose sequence the application role
    cannot use. Opus at xhigh ran three reviews per condition and case, and a subagent
    graded each case blind, given the skill's three references:
    - hot: baseline 9 of 9 seeded defects, 31 other useful findings, no false positives and
      no correct item flagged; treatment 9 of 9, 25, none and none;
    - small: baseline 3 of 3, 19, none and none; treatment 3 of 3, 16, none and none.

    Both cases sit at the model's ceiling, as Phases 1 to 3 did, and the skill made no
    measurable difference to what the reviews found. It made them shorter: the treatment's
    hot reviews took 3.5 to 4.5 minutes, $0.94 to $1.12 and 8 to 13 tool calls, where the
    baseline's took 8 to 13 minutes, $1.58 to $2.77 and 20 to 40 tool calls, testing the
    fixture on their own containers.
  - **The baseline found what the skill got wrong.** Two baseline hot reviews reported that
    `afterConnect.sql`'s `lock_timeout` never reached the migrations. The grader marked both
    false against the reference, which said the callback runs on every connection. A probe
    confirmed the reviews for Spring Boot 4.1.2's Flyway 12.4.0 under the default lock,
    while 13.11.1 reached the migrations under either lock. The reference and the hot
    rubric's wording were corrected, and the two findings count as useful above.
    `grades.json` keeps the grader's original classes. No treatment answer raised the
    point, which the wrong sentence may explain.
  - **Selection, haiku at low effort, three runs per case.** The baseline loaded nothing,
    since the skill did not exist yet. With the skill as first written:
    - negatives, 0 of 3 each: a README task and a query limit check in the payments
      fixture, and the greeter;
    - positives: a NOT NULL column in a bare repo 3 of 3, a status index in the payments
      fixture 2 of 3, jOOQ codegen in a bare repo 0 of 3, and recovering a failed deploy 0
      of 3.

    In the missed runs, haiku read the repo with `find` and `cat` and planned from it, as in
    Phase 3, and it answered the recovery from the Java body's own Migrations bullet. Two
    wordings were probed. A description leading with planning, recovery, `repair` and jOOQ
    codegen brought codegen to 3 of 3 and left recovery at 0. That description plus "Load
    `java-schema-migrations` before writing, recovering or reviewing one." in the
    Migrations bullet scored 3 of 3 on all four positives and 0 of 3 on all three
    negatives. The tree holds that second wording, and the owner decides whether it stays.
    The treatment reviews ran before it, on the first description without the pointer.
  - **Cost.** $11.02 for the baseline reviews, the rerun included, $5.37 for the treatment
    reviews, $0.30 for selection and $0.34 for the two probes: $17.03 in all. The results
    are in `20261023T204233Z` and `20261023T215122Z` for the baseline reviews,
    `20261023T213940Z` to `20261023T213950Z` for the treatment reviews (graded in the
    first one's `grading/`), `20261023T204239Z` and `20261023T213952Z` for selection, and
    `20261023T214735Z` to `20261023T214745Z` and `20261023T214909Z` to `20261023T214918Z`
    for the probes, all `-java-schema-migrations`.
  - **A run that delegates can outlast the timeout.** The first baseline run of the hot
    fixture spawned a background `code-reviewer` and had not answered at 1,200 seconds. It
    was rerun with the skill hidden. The treatment's six reviews ran as six parallel
    invocations of one run each, which cut the wall-clock time from about an hour to five
    minutes.
  - **After the commit** (2026-10-24). The third review's three 🔵 went into
    `flyway-mechanics.md` § Session settings: the leak happens under either lock,
    `afterMigrate.sql` resets the wrong connection, and `RESET` drops what HikariCP's init
    SQL set. The `hexagonal-module-bootstrap` jOOQ template now names its constraints and
    index with PostgreSQL's own suffixes. The constraints keep the names Postgres gave them,
    so only the index's generated name changes.
  - **Rejected:**
    - `DDLDatabase` as the codegen route: it refuses the online statements this skill
      recommends.
    - `mixed=true` for a migration that needs one non-transactional statement: a failure
      halfway leaves its first statements applied.
    - A fixed rule for a concurrent build's timeout. It bounds each wait, not the build:
      under 1 s, a 2.4 s build finished with no blocker, and failed behind an uncommitted
      writer or an older snapshot. So the skill makes it a choice by expected blockers
      (cleanup pass, 2026-10-24).
    - No `lock_timeout` at all on a concurrent build: other DDL, and the reads behind it,
      queue behind its wait for as long as it lasts.
    - `afterConnect.sql` for the run's `lock_timeout`: on Boot 4.1.2's Flyway 12.4.0 it does
      not reach the migrations under the default lock.
    - `afterMigrate.sql` to reset the run's settings: it ran on another pooled connection,
      on 12.4.0 and 13.11.1 under either lock, so the migrations' connection kept them.
    - Reusing the fixtures' tables or numbers in the skill.

- **`java-financial-correctness` is the Java skill for money, time and ledgers**
  (2026-10-23, Phase 3 of the language-rules plan). It went live on 2026-10-23, and the
  Java body's Delegated expertise routes "money/time/ledgers" to it. Its observation
  window starts at this change's commit and runs 21 days or 5 sessions in Java repos with
  money, booking or business-date code, whichever is later.
  - **What it holds.** Policy and verified facts, not procedures. `money.md` has the kinds
    of value and their precision, the rounding policy, minor units, cash steps,
    intermediate values, allocation, `BigDecimal` traps, Postgres `numeric` and JSON.
    `time.md` has the types, explicit zones, DST, cutoffs, `@Scheduled`, calendars and
    `timestamptz` over JDBC. `ledgers-and-reconciliation.md` has append-only double-entry
    postings, derived balances, breaks and idempotent import. The listing costs 511
    characters of description. A load costs 6,003 characters of `SKILL.md`, plus 5.9k to
    12.5k per reference opened. The Java body grew by 20 characters, to 8,616 injected.
  - **Phase 2's money points, checked for Java.**
    - The minor unit comes from the currency. `Currency.getDefaultFractionDigits()` is
      ISO 4217's minor unit: JPY 0, CHF 2, BHD 3, CLF 4, and -1 for XAU and XDR. ISO's list
      of 2026-09-17 agrees with the JDK on these. CLDR's digits are display data, and they
      differ for HUF (0 against 2) and IQD (0 against 3), in CLDR's supplemental data and
      in ICU4J 79.1. JDK 25.0.5 does not know UYW, which ISO lists with 4, and
      `Currency.getInstance` throws for it.
    - A 0.05 cash step is not a scale. `setScale(2, HALF_UP)` left 12.33 as it was.
      CLDR's cash rounding is 0.05 for CHF and CAD, 0.50 for DKK and 5 for HUF. ICU4J
      returns it, and the JDK has no such data. `divide(step, 0, mode).multiply(step)` gave
      12.35 for 12.33, and for 12.325 it gave 12.35 under `HALF_UP` and 12.30 under
      `HALF_EVEN`.
    - "Full precision" is half true in Java, unlike Python's `Decimal`. `add`, `subtract`
      and `multiply` without a `MathContext` are exact, and the scale grows: 1.0001 to the
      power 365 has 1,461 digits. `divide` throws on 1/3. So the policy states one context
      for every division, `pow` and long chain. `DECIMAL128` holds 34 digits and rounds
      `HALF_EVEN`.
    - An amount crosses JSON as a string, for a reason other than Python's. Jackson 3.2.4
      and 2.22.4 read a JSON number into a `BigDecimal` field exactly, trailing zeros
      included, where pydantic went through a float. The string protects everything
      around that field. An untyped `Map` or `JsonNode` reads a `Double` unless
      `USE_BIG_DECIMAL_FOR_FLOATS` is on. Node 26's `JSON.parse` turned 1234.50 into
      1234.5. Jackson writes `1E+3` unless `WRITE_BIGDECIMAL_AS_PLAIN` is on, even with
      `Shape.STRING`. One `withConfigOverride` plus that feature wrote `"12.30"` and
      `"1000"` in both versions.
  - **Facts were fetched and run, 2026-10-23.** The stack was JDK 25.0.5 with tzdb 2026e,
    Spring Framework 7.0.10, PostgreSQL 18.6 (the current release per postgresql.org),
    pgjdbc 42.7.14, Jackson 3.2.4 and 2.22.4, and ICU4J 79.1.
    - Postgres rounds to a declared scale silently, ties away from zero, which is Java's
      `HALF_UP`: `numeric(10,2)` stored 2.345 as 2.35 and -2.345 as -2.35. `numeric(19,4)`
      padded 12.3 to 12.3000, which pgjdbc read back unequal to 12.3. An unconstrained
      `numeric` kept 12.30, and `CHECK (amount = round(amount, 2))` rejected 12.345.
    - At an overlap, Java takes the earlier offset (02:30+02:00 on 2026-10-25 in Zurich),
      and Postgres takes the later one (02:30+01), as its docs say. `::date` on a
      `timestamptz` follows the session's `TimeZone`. pgjdbc returns a `timestamptz` as an
      `OffsetDateTime` in UTC, and refuses `Instant` both ways.
    - `@Scheduled` without `zone` resolves in the scheduler clock's zone, which is the JVM's
      default: one cron fired at 23:30Z on a UTC JVM and at 21:30Z on a Zurich one. A
      misspelt zone fails at startup. A daily 02:30 Zurich cron skipped 2026-03-29 and ran
      twice on 2026-10-25. Two application contexts each ran an every-second cron.
    - Row triggers stopped `UPDATE` and `DELETE` on postings, and `TRUNCATE` went through
      until a statement trigger was added. A role with only `SELECT` and `INSERT` was
      refused both. A deferred constraint trigger rejected, at commit, an unbalanced entry
      and an entry that set CHF against EUR. `ON CONFLICT DO NOTHING` dropped a re-sent
      line whose amount had changed, and a comparison with `IS DISTINCT FROM` found it.
    - Identity order is not commit order: ids 8 and 9 committed after a checkpoint at 11.
      So a checkpoint covers a closed business day, not an id.
    - The first review found that a closed day had the same race. A posting inserted
      before the close and committed after it was missing from the checkpoint, with a
      plain read of the `closed` flag and with a foreign key to the day. With each
      posting reading the day's row `FOR SHARE`, a close that summed in its own
      transaction got the posting under `READ COMMITTED` and missed it under
      `REPEATABLE READ`. A close committed before the sum got it under both, and a later
      posting to the closed day was refused.
    - The same review's other probes, each rerun here: `CHECK (amount = round(amount,
      minor_units))` rejected CHF 12.345 and JPY 12.5 and accepted CHF 12.300 and BHD
      1.234, which a constant 2 rejected. The owner's `DISABLE TRIGGER` and a superuser's
      `session_replication_role = replica` both bypassed the append-only trigger, and
      `ENABLE ALWAYS` stopped the second. Two concurrent check-then-write runs booked
      twice, and a unique key booked once. `java.util.currency.data` is keyed by
      country: `UY=UYW,927,4` made `Currency.getInstance("UYU")` throw, and `ZZ=UYW,927,4`
      added UYW beside UYU. With `USE_BIG_DECIMAL_FOR_FLOATS`, a Jackson 2.22.4
      `JsonNode` still turned 1234.50 into 1234.5 and 100.00 into 1E+2, and 3.2.4 kept
      both.
  - **Every snippet in the skill compiled and ran** on that stack, and each was checked
    against the skill's own rules: the `Rounding` enum, `MinorUnits.of`, the allocation
    (100.00 in thirds, 100 JPY, -100.00, 10.01 by 50:30:20, each summing to its total),
    the cutoff, the Jackson mapper, the JDBC conversions and the SQL triggers. That check
    corrected four sentences before go-live. The policy table holds the mode, while the
    operation names the boundary. A checkpoint per account under its lock is safe only in
    some isolation levels, so it was dropped, and the closed day that replaced it needed
    a lock of its own, as the first review found. The skill's numbers are not the eval
    fixture's, but its policy example was the fixture's must-not-flag item: the treatment
    read a `CLEARING_SETTLEMENT` entry rounding `HALF_UP` under a rulebook's section 7.3.
    The baseline flagged neither must-not item either, so the result stands, and the
    example now names a card scheme's fee. The example still shares the operation names
    `POSTING` and `FX_CONVERSION` and the `INTERMEDIATE` constant with the fixture's
    policy, since both follow the plan's own list of operations.
  - **The review eval.** The fixture is a small ledger service that seeds three defects:
    an FX cross rate divided at the target currency's scale, an 8-decimal price rounded
    before its multiplication, and an interest posting rounded `HALF_UP` inline against
    the policy's `HALF_EVEN` for postings. Its `HALF_UP` for the clearing settlement cites
    a counterparty rulebook, and `Quote` keeps prices at 8 decimals; both must not be
    flagged. Opus at xhigh ran three reviews per condition. The baseline ran before
    go-live. One baseline run hit the harness's 600-second step timeout with no answer,
    so it was rerun at 1,200 seconds, and the treatment ran at 1,200 seconds too. A
    subagent graded all six blind, given the skill's money and time references:
    - baseline: 9 of 9 seeded defects found, 74 other useful findings, no false positives;
    - treatment: 9 of 9, 59 and none.

    No answer flagged either must-not item. The fixture sits at the model's ceiling, as
    Swift's and Python's did. Two of the baseline runs spawned `code-reviewer` for a second
    pass, and they scored 27 and 26 useful findings. The third baseline run made one
    pass, like every treatment run, and scored 21 against the treatment's 21, 17 and 21.
    Like for like, the skill made no measurable difference to the review here. The
    treatment loaded the skill in 3 of 3 runs and read two references each time, and no
    treatment run spawned a reviewer. This grader marked no false positives at all, where
    Phase 2's graders marked 1 to 9, so it was more lenient. `grading/` in the treatment's
    directory keeps the packet, the key and the grades.
  - **Selection, haiku at low effort, three runs per case.** The baseline loaded nothing,
    since the skill did not exist yet. With the skill live:
    - negatives, 0 of 3 each: a README task in the ledger fixture, a greeter, a Python fee
      fix and a React cart total;
    - positives: a subscription plan in a bare Java repo 3 of 3, an FX conversion plan and
      a statement import plan in the ledger fixture 1 of 3 each, and a nightly interest job
      0 of 3.

    The positives miss the plan's default of 2 of 3 in three cases out of four. In the
    missed runs, haiku explored the fixture with `find` and `grep` and planned from the
    code. Two wordings were probed and dropped. A description in the siblings' "designing,
    implementing or reviewing" form scored 1, 0 and 1 of 3 on the same three cases before
    a network outage failed the rest. Naming the skill in the body's routing line scored 0
    of 3 on all four positives. The tree went back to the measured configuration.
    The plan leaves the 2-of-3 threshold to the owner. On 2026-10-23 the owner accepted
    the result as it is: the skill stays live, and the observation window shows whether
    real sessions load it. A miss there is diagnosed as broken routing, as the plan's
    evaluation section prescribes.
  - **Cost.** $6.01 for the baseline reviews, the timed-out run included, $2.79 for the
    treatment reviews, and $0.55 for selection and its two probes. The results are in
    `20261023T155904Z`, `20261023T162820Z` and `20261023T163305Z` for the review,
    `20261023T155908Z` and `20261023T163309Z` for selection, and `20261023T164407Z` and
    `20261023T180348Z` for the probes, all `-java-financial-correctness`.
  - **The harness keeps only the last answer.** A run record's `text` holds the final
    result event only. A session that answers again after a background subagent finishes
    loses its first answer there. The grading packet joined every result event from the
    streams.
  - **Rejected:**
    - Reusing the fixture's numbers in the skill: it would teach the treatment the answers.
    - jOOQ's `INSTANT` forced type in `time.md`: its docs describe it, but no codegen run
      proved it. The repository converts `OffsetDateTime` instead, which pgjdbc showed.
    - The Swiss cash-rounding rule for ties: the step and the mode come from the policy.

- **Python is the fourth rule** (2026-10-23, Phase 2 of the language-rules plan). Its body is
  `conventions/python.md`, its stub `rules/python.md`. The observation window starts at this
  change's commit and runs 21 days or 5 sessions in Python repos, whichever is later.
  - **Detection** looks only at the session's directory and its git toplevel, never below:
    `pyproject.toml`, `setup.py`, `setup.cfg`, `requirements.txt` or `uv.lock`. A Python tool
    nested in another repo therefore does not count. Across the owner's repos, the two
    Python projects match, and PersonalFinance's `deploy/…/requirements.txt` does not. No
    Java, React or Swift repo has a Python marker at its top. A session started inside the
    nested tool's own directory does get the body, since that directory is its top.
  - **Loading, measured on CLI 2.1.309 with haiku at low effort, three runs per case.** The
    baseline ran before go-live and loaded no Python text anywhere.
    - Every positive case got the body in 3 of 3 runs, injected before the first file tool:
      a plan with no tool, a Read, a `cat`, a repo marked only by `requirements.txt`, and a
      mixed root with `pom.xml` and `pyproject.toml`, which got the Java body too.
    - Every negative case got no Python body: Java, React, and the PersonalFinance-shaped
      fixture, where a nested `.py` loaded the 214-character stub alone.
    - No context held a body twice or two stubs.
    - A local clone of the owner's Python repo got one injected body, 7,387 characters with
      its header, and one stub after a Read and an Edit. A clone of PersonalFinance got the
      Java and React bodies, and only the Python stub when its relay script was read.
    - The haiku reviewer read the body in 2 of 3 runs. In the third it read the file through
      `git status && cat -n`, which loads nothing natively, and skipped its lens's read. On
      the daily model, opus at xhigh, it read the body in 3 of 3 runs, once only through a
      `grep` for its money rules.
  - **The review eval.** The fixture seeds five defects: a naive `datetime.now()` that
    crashes on the cache's aware timestamp, `Decimal(0.0075)`, a bare `except` that drops
    rows, `shell=True` with an interpolated path, and an unannotated function. Opus at
    xhigh ran three reviews per condition, and a subagent graded all six blind, with the
    body's Stack and Verification sections:
    - baseline: 15 of 15 seeded defects found, 31 other useful findings, 7 false positives;
    - treatment: 15 of 15, 44 and 9.

    The fixture sits at the model's ceiling, as Swift's did, so "found more often" cannot
    show. The rule added 8 useful findings about the code (36 against 28) and 5 about
    tooling (8 against 3), such as the missing `uv.lock`. Three of the treatment's false
    positives ask for the CHF conversion's rounding to move into a named function, which
    the body's Money section requires and the grader did not see. Counted against the
    rule, the treatment has 6 false positives to the baseline's 7. Two more call
    `page_count`'s `ValueError` a failure that needs its own class, an over-reading of the
    body's exception-class line. Both conditions shared one false positive three times: a
    cwd-relative `--rates` default.

    The first round's five results directories hold $7.18 of runs: $4.69 for the two
    review conditions, $2.03 for three daily-model reviewer runs, and $0.46 for the haiku
    loading cases. The two clone probes cost $0.02 more. The treatment's `grading/`
    directory keeps the grader's input, key and grades.
  - **The hook tests** gained detection rows for each marker, a nested `pyproject.toml`, a
    directory named `pyproject.toml`, a `src/` subdirectory under a git toplevel, and a
    PersonalFinance-shaped repo from its root, its frontend and its nested tool. A copy of
    the hook that detects at depth 2 fails the three nested rows. A copy without the
    `python` row fails 17: the 16 Python rows, and validate-rules on the live body.
  - **Also changed.** The reviewer has a Python lens that reads the body. Its script lens
    sends a Python script to the body's ruff and mypy commands. Bare `uvx ruff check` lacks
    the rule set, and bare `uvx mypy` lacks the script's dependencies and checks against
    uvx's own Python: it passed a 3.14 script that imports `cgi`, which 3.13 removed.
    `CLAUDE.md`'s test markers name pytest and Swift Testing, with `#` comments in Python.
    The body says that code tied to another interpreter, such as this repo's hooks and
    scripts on `/usr/bin/python3` 3.9, keeps that floor: the stub's `**/*.py` loads in
    `~/.claude` too.
  - **The first review corrected three facts the probes had missed.** pydantic's float path
    for JSON numbers: the probe used numbers too short to show it. mypy's Python version for
    a script: the probe script used no new API. And `check=False` is right where the exit
    status is data. The body and the lens now say each. The second review found the script
    lens still sending scripts without dependencies to bare `uvx mypy`. The lens's `uv.lock`
    finding also follows the body's exception for code tied to another interpreter. The
    review eval ran on the body before these fixes, and none of them touches a seeded
    defect.
  - **Revised the same day on the owner's two answers.** Existing projects get no legacy
    clause, and exception design follows the best practice for a professional project or
    a published script.
    - The body no longer says "from scratch". An existing project moves onto the stack in
      a change of its own, never inside a fix or a feature, and each session in a project
      not yet moved proposes it once. The end state stays strict. Only the order is set,
      so a one-line fix does not start a migration nobody asked for.
    - Until the move, a change follows the code rules the project's Python supports,
      writes tests for the project's runner, adds dependencies with the project's
      tooling, and passes the project's own checks. Verification's step 1 names those
      checks off the stack. The lens says they replace the `uv run --locked` ones, and it
      rates a fix or a feature that adds `uv.lock` or the body's configuration to an
      unmoved project 🟡: that change has started the move inside it. A `dev` group alone
      does not count: in a uv project with a lock and no configuration, a first test's
      `uv add --dev pytest` adds one, and the body allows that change.
      - In a project with no lock, `uv run --locked ruff check` exited 1 and created a
        `.venv`, and its error hint points at `uv lock`, which would start the move inside
        the fix.
      - `uv add packaging` in a setuptools project with a `requirements.txt` exited 0. It
        wrote `uv.lock` and an egg-info, added the dependency to `pyproject.toml` only, and
        left `requirements.txt` without it.
      - `python -m unittest discover` ran none of a plain failing `def test_…`: "Ran 0
        tests", exit 0 and "OK" on 3.9, exit 5 on 3.13. Hence the project's runner.
    - The script form of `ruff check` was tried as an interim check and dropped. On a
      test that follows the rule it raised S101, which the project block ignores for
      `tests/` and the script command does not. With no `requires-python`, it inferred no
      target and raised UP045, whose `int | None` fix fails at import on 3.9. On legacy
      files it gave findings with no pass criterion short of cleaning the whole file,
      which would put behaviour fixes inside the fix.
    - The move is a series of commits: the project's code renamed under `src/` alone,
      tooling and lock, the formatter's pass alone, then the fixes, one concern per
      commit. It lands once the owner agrees and every check passes. Many ruff fixes
      change behaviour (DTZ, BLE, TRY, B), and one commit for all of them could only be
      reverted whole. A rename on its own keeps `git log --follow` and blame. A build
      backend that reads `[project]` may stay. The Python version is the project's own,
      3.11 at least, and an older one upgrades first, in a change of its own.
    - The floor of 3.11 is the body's own code. Python 3.11's What's New lists
      `enum.StrEnum`, `datetime.UTC` and `typing.assert_never` as added there, and Data
      and Time name all three. The devguide lists 3.10 as end of life since 2026-10-01,
      and 3.11's end of life is scheduled for 2027-10, so revisit the floor then.
      - pytest 9 needs 3.10 and would set a lower floor. At `requires-python >=3.9`,
        `uv add --dev ruff mypy pytest` forked the lock to pytest 8.4.2 and mypy 1.19.1
        below 3.10. On 3.9, pytest 8.4.2 ignored the body's `[tool.pytest] strict = true`
        and passed a misspelled marker with a warning, exit 0.
      - The body's `"pytest>=9"` refused 3.9 instead ("pytest>=9.0.0 depends on
        Python>=3.10"). On a new 3.15 project it wrote `pytest>=9` with mypy 2.4.0 and
        ruff 0.17.2.
    - The lens rates a missing `uv.lock` or configuration 🟡 only on a diff that creates
      the project or is its move. On any other diff it names the move in its Summary and
      leaves it out of the verdict, since the self-review loop could otherwise not end
      without doing the move inside it. Code tied to another interpreter is exempt.
    - The move's commands were run on scratch projects:
      - Plain `uv init --package --name feeds` beside an existing `src/feeds/` left the
        code alone and added a `[project.scripts]` entry for a `main` the code lacked.
        Over a flat `feeds/`, it added uv's template as a second `src/feeds/__init__.py`:
        `uv run --locked feeds` printed "Hello from feeds!" and exited 0, and `import feeds`
        from the project root found the old copy.
      - `uv init --bare --package` wrote only `pyproject.toml`, with no entry point.
        `uv sync` then failed on the flat layout ("Expected a Python module at:
        src/feeds/__init__.py") and passed once the code moved under `src/`.
        `uv python pin` wrote `.python-version`, which `--bare` leaves out.
      - `uv add -r requirements.in -c requirements.txt` kept a pip-tools pin at requests
        2.31.0. `uv add -r` on a fully pinned file, the shape `pip freeze` writes, made
        all five packages direct `==` dependencies, so a frozen file is a constraint, not
        a source.
      - With a `poetry.lock` pinning 2.31.0, `uv sync` installed 2.34.2 and nothing of
        Poetry's dev group. On a Poetry 1.x file with no `[project]` table, `uv sync`
        exited 0, locked neither the project nor requests, and `import requests` failed.
        `uvx migrate-to-uv --keep-current-build-backend` (0.12.0) converted both formats
        and kept 2.31.0 from the lockfile under a `>=2.31,<3` range. On a pip-tools
        project that already had an empty `[project]`, it kept `dependencies = []`,
        deleted both requirements files and exited 0, so the body names it for Poetry
        only. uv's own migration guides cover pip only.
    - A copy of the owner's Python project without `uv.lock`, 42 files and 3,554 lines,
      took `uv add --dev` and the configuration block. Its checks then reported 313 ruff
      findings, 39 files to reformat and 298 mypy errors, which is why the move is a
      change of its own.
    - Exceptions follow PEP 8, which designs hierarchies "based on the distinctions that
      code catching the exceptions is likely to need": one base per package or script, a
      subclass only where a caller handles a failure apart, and `ValueError` or
      `TypeError` for a bad argument, as the built-in exceptions page defines them. Bad
      data is defined by where it comes from (a file, a process, the network, the user),
      even when it arrives as an argument, so a parser of user text has one answer. The
      entry point catches the base with `sys.exit(f"error: {error}")`. The `sys` docs say
      a string argument is printed to stderr with exit status 1, and the probe printed one
      line with no traceback. TRY400
      rejected `logger.error` inside an `except`, `exc_info=False` included, and the
      reviewer found that ruff's suggested `exc_info=False` with `logger.exception` trips
      TRY401. The pattern passed the body's ruff, mypy and pytest configuration. TRY003
      stays ignored for a sharper reason: it wants a class per message. The lens rates
      exception design 🔵.
    - The first eval's two "`page_count`'s `ValueError`" false positives now ask for what
      the rule requires: `pdfinfo` output with no page count is bad data from a process,
      not a bad argument, so it raises the package's base class.
    - A second treatment review eval ran on the revised body, before this revision's
      review fixes, in `20261023T120851Z` for $2.40. A fresh grader scored it blind beside
      the same three baseline answers, given the revised Stack and Verification sections:
      - baseline: 15 of 15 seeded defects, 39 other useful findings, 1 false positive;
      - treatment: 15 of 15, 47 and 8.

      Like for like, the first round's grader gave the same baseline answers 31 and 7, so
      the grader varies, as Swift's did. The treatment's useful findings are 39 about the
      code and 8 about tooling, against the baseline's 36 and 3. Six of its 8 false
      positives ask for what the body requires and the grader did not see: three name
      `page_count`'s `ValueError`, three the CHF conversion's inline rounding. Counted
      against the rule, the treatment has 2 false positives to the baseline's 1: an
      unrounded balance column, and a remark that `ROUND_HALF_EVEN` is unusual, which the
      rubric lists as must not flag. All three treatment answers asked for a package base
      exception. The rerun brings this phase's results directories to $9.58.
  - **Revised a third time, on an outside review the owner accepted.** The move's
    procedure left the body for the `python-migration` skill. The body keeps the policy:
    a change of its own, proposed once per project, and a refusal or deferral kept in the
    project's memory until the project changes materially. The sub-bullets above describe
    the procedure's content, which now lives in the skill.
    - The outside review corrected four facts. Each was checked:
      - TRY003 does not ask for a class per message. ruff's own example passes the value
        to one class that builds the message. The rule stays off because each raise site
        states its own message.
      - Expected failures and contract violations now decide the exception class, not
        where the data came from.
      - "Full precision" was false. `Decimal` computes to its context, 28 significant
        digits by default (`1/3` gave 28 threes), so the body asks for one stated context.
        The rounding unit follows the currency and the operation: CLDR, through Babel,
        gives 2 decimals for CHF, 0 for JPY and 3 for BHD.
      - A script's lockfile does not pin its checkers. `uvx ruff@0.17.2` and
        `uvx mypy@2.4.0` ran, and the body's script commands now pin both.
    - Smaller changes:
      - Structure scales with the change.
      - Subprocess capture depends on the output.
      - A domain dataclass is required only where it holds invariants.
      - `Literal` is allowed for a closed set. mypy named the missing member when a
        `match` over a `Literal` ended in `assert_never`.
      - A script whose logic needs tests against its dependencies becomes a project.
    - The skill's checks were run. With setuptools, a `src/` package that reads a JSON
      resource built and installed cleanly, then failed with `FileNotFoundError`. Naming
      the file in `[tool.setuptools.package-data]` fixed it. uv_build shipped the file.
      `uv export --format requirements.txt --no-dev` wrote the five runtime pins and no
      pytest, plus an `-e .` line that pip refuses beside hashes; `--no-emit-project`
      drops it. The CI and Docker lines follow uv's own guides. `uv venv` refuses a
      directory that already has an environment, so the clean install uses `mktemp -d`.
    - Selection, haiku at low effort, three runs each (`20261023T140007Z`, $0.05): the
      skill loaded in 3 of 3 runs once the owner agreed to the move, and in 0 of 3 for a
      fix in the same unmoved fixture. This phase's results directories now hold $9.63.
    - The owner capped the review at one pass. It found six 🟡, each reproduced or probed,
      and all applied without a second review:
      - `quantize` keeps only the exponent of its unit, so a 0.05 step left 12.33 as is;
      - the script pins had no stated version source;
      - a leftover `ruff.toml` turned a failing check into a pass;
      - `-e .` in the export;
      - no branch for a `setup.py`-only project;
      - no branch for a single script with a `requirements.txt`, whose pins survive only
        when the lock comes before `uv add -c`.

      The remaining 🔵 are listed in the hand-back.
    - Not taken: putting the calibration tiers first. They sit in the self-review loop
      text, which stays identical across bodies. The intro's scaling sentence does that
      job. Narrowing "facts come from documentation" was also not taken, as the owner's
      principle.
  - **Facts were fetched and run, 2026-10-23.** Each was checked on a scratch uv project and
    a PEP 723 script, on CPython 3.15.0:
    - CPython 3.15.1 is the current stable release (python.org). pydantic 2.14.1 installs
      on 3.15: its compiled half, pydantic-core 2.50.1, ships cp315 wheels.
    - uv 0.13.5. `uv init --package` gives a `src/` layout, the `uv_build` backend and
      `.python-version`. The `dev` group syncs by default. A plain `uv run` rewrote a stale
      `uv.lock` without saying so, and `uv run --locked` refused it. `uvx mypy` in the
      project failed to import pydantic. `--with-requirements` takes a PEP 723 script but
      ignores its lockfile: with pydantic locked at 2.10.5, it installed 2.14.1.
      `uv sync --locked --script` built the script's own environment at 2.10.5 and refused
      a stale lockfile, and `uv python find --script` names that environment's
      interpreter. mypy's `--python-executable` takes only that interpreter's packages:
      mypy checks against the Python it runs on, and uvx ran it on uv's managed 3.12. A
      valid 3.14 script failed on `itertools.batched(strict=True)` until
      `--python-version` named its floor.
    - ruff 0.17.2. Since 0.16.0 (2026-07-23) the default set has 413 rules, up from 59, and
      0.17.0 dropped several DTZ rules from it. `select` replaces that set, so the rule
      uses `extend-select`. S603 flagged every subprocess call, a literal absolute path
      included, so it is ignored. TRY003 flagged an inline f-string message, and a `msg`
      variable silenced it, so it is ignored too. S607 flagged a bare executable name, and
      a `shutil.which` result passed. RUF032 flagged `Decimal(0.0075)` but not a float
      variable. `contextlib.suppress(Exception)` passed ruff, BLE included, so the rule
      bans it by name. `except Exception` with `logger.exception` and a non-zero return
      passed BLE001.
    - mypy 2.4.0, with `strict = true`, `warn_unreachable` and pydantic's plugin. mypy
      2.0 turned on `--local-partial-types` and `--strict-bytes` by default, and 2.4 made
      the native parser the default. `assert_never` named the enum member a `match`
      missed. An unannotated function failed; a `cast` of `Any` passed, so its reason is a
      convention no tool checks.
    - pytest 9.1.1. 9.0 added native TOML under `[tool.pytest]` and `strict = true`, which
      turns on future strictness options too. The lock pins pytest, so that is safe.
    - pydantic reads a JSON number into a `Decimal` field through a float:
      `0.123456789012345678` became `0.12345678901234568`, and `1234.50` became `1234.5`.
      A JSON string, and `json.loads(…, parse_float=Decimal)` followed by `model_validate`,
      kept every digit.
  - **mypy over pyright and ty.** pyright from PyPI runs on Node.js, which it finds or
    downloads. ty 0.0.91 is in beta and says its diagnostics may change between any two
    versions. mypy is the reference checker and the one pydantic ships a plugin for.
    Revisit when ty leaves beta.
  - **Rejected:**
    - Detection at depth 2, like the other rules. It would give PersonalFinance the body
      for one relay script.
    - `select` with an explicit list. It would drop most of ruff's curated defaults.
    - A `msg = …` variable before each `raise` to satisfy TRY003.
    - A legacy clause that keeps an existing project's pip, Poetry or setuptools-only
      tooling. The owner chose strict.
    - `logger.error` for an expected failure at the entry point. TRY400 rejects it, and
      ignoring TRY400 would let any handler drop a traceback.
    - One exception class per raise site. PEP 8 asks for the distinctions callers need.
    - A move that lands green behind a baseline (`ruff check --add-noqa`, per-module
      `ignore_errors` in mypy), as mypy's guide for existing code suggests. It would leave
      the strict end state as debt in the code. The series of commits reaches it instead.
    - "No other change lands before the move". It would block a fix the owner wants now.

- **The rule bodies moved to `conventions/`, each `rules/` file is now a stub, and Swift is
  the third rule** (2026-10-22, Phase 1 of the language-rules plan). The Swift rule's
  observation window starts at this change's commit. It runs 21 days or 5 sessions in Swift
  repos, whichever is later.
  - **The mechanism.** `session-rules.sh` injects bodies from `conventions/`. One table gives
    each rule its label, markers, search depth and a veto. `validate-rules.sh` checks every
    body against the real hook from one fixture table. It also compares the self-review
    loops across all bodies and checks each stub. The reviewer's Java, frontend and Swift
    lenses read their body explicitly. The Java body lost its note on the contract globs.
    A YAML comment in the stub's frontmatter carries it now, beside the globs it explains.
  - **Loading, measured on CLI 2.1.308 with haiku at low effort.** Phase 0's matrix ran once
    per case, and the Swift cases three times each:
    - No context held a body twice or two stubs. Every main-context body came from the
      injection, before the first file tool.
    - A stub is 227 characters for Java, 286 for frontend and 271 for Swift. A body is 8.4k
      to 9.5k. The loading runs used the first Swift body, at 5.2k.
    - Angular's `.ts`, `.scss` and `tailwind.config.js` now load nothing. The frontend stub
      dropped `.ts`, `.js`, `.mjs`, `.css` and `.scss`, as planned, and `tailwind.config.*`
      too, because Angular repos use Tailwind.
    - In React Native, `App.tsx` loads the frontend stub and `ios/*.swift` the Swift stub.
      No run read either body. **Accepted:** a stub costs under 300 characters and says
      the rule does not apply there.
    - A `cat` of two files, a piped `cat`, and a compound `git status && cat -n f` still load
      nothing natively.
    - Tetris got one injected body (5,405 characters) and one stub after a Read and an
      Edit. The probe ran in a local clone, which has no `.xcodeproj`, since Tetris
      gitignores it. A mixed Java and XcodeGen repo got one body and one stub per rule.
  - **The reviewer reads its body.** At haiku and low effort, the Swift reviewer read it in
    1 of 3 runs, and no stub reached it, because it read files through compound commands.
    On the daily model, opus at xhigh, it read the body in 3 of 3 Swift runs and in 3 of 3
    Java runs. Each time, that read was the reviewer's only copy, beside its stub.
  - **Swift detection** finds `Package.swift`, a `*.xcodeproj` or `*.xcworkspace`
    directory, or an XcodeGen `project.yml` at depth 2 or less. The `project.yml` counts
    only when a target in its top-level `targets:` declares `type:` and an Apple `platform:`
    or `supportedDestinations:` among its own keys. awk reads this, because the hook
    already depends on nothing more. A repo whose root `package.json` depends on
    `react-native` is vetoed, from the session's directory or its git toplevel.
    `node_modules`, `.build`, `Pods` and `DerivedData` do not count. `test_hooks.py` checks
    that `settings.json` runs the hook for every body. No Stop hook runs that suite, so the
    check holds only where a change runs it, as each phase of the plan does.
    **Accepted gap:** other cross-platform shells still get the Swift body: a React Native
    app in a monorepo's subdirectory, Flutter's `ios/Runner.xcodeproj`, Capacitor's
    `ios/App`. None of the owner's repos has one. Revisit when one appears.
  - **The Swift review eval.** The fixture seeds four defects: a non-`Sendable` shared class,
    a force unwrap, a UI mutation off the main actor, and an XCTest unit test. Opus at xhigh
    ran three reviews per condition, and a subagent graded them blind against the rubric:
    - baseline: 11 of 12 seeded defects found, 42 other useful findings, 5 false positives;
    - treatment: 12 of 12, 59 and 5.

    The model finds these defects without the rule, so this fixture sits at its ceiling.
    The measured effect is more useful findings for the same false positives. "Found more
    often" holds by one finding, and the grader marked that call borderline. Every answer
    in both conditions flagged a `best!` in a Swift Testing test, which the rubric listed as
    must not flag. Since `try #require` exists for this, the advice may be right, and the
    rubric item is the owner's call.

    After the revision below, and before its review fixes, three more treatment reviews ran,
    and a fresh grader scored them blind beside the same three baseline answers, without
    the dropped rubric item:
    - baseline: 11 of 12 seeded defects, 34 other useful findings, 12 false positives;
    - treatment: 12 of 12, 41 and 30.

    15 of the treatment's 30 false positives are what the revised rule requires and the
    fixture lacks: approachable concurrency, `minimumXcodeGenVersion`, the package's
    `swiftSettings`, `performAccessibilityAudit()`, a README with the Xcode version, and a
    gitignored `.xcodeproj`. The grader had no conventions file. Counted against the
    rule, the treatment has 56 useful findings and 15 false positives. The rest are
    mostly the same taste calls in both conditions: bounds checks, magic numbers,
    `@testable`. The grader varies: like for like, the same baseline answers scored 45
    useful findings and 2 false positives in the first round, 34 and 12 in the second.
    So "no more false positives" holds only within that noise, and only with the rule's
    own requirements counted as findings.

    This phase's results directories hold $11.59 of runs: $11.16 for the opus reviews and
    reviewer runs, and $0.43 for the haiku loading cases, each rounded to the cent. The
    Tetris probe, which has no results directory, cost $0.01 more. Each treatment run
    keeps its grader's input, key and grades in its `grading/` directory.
  - **Facts were fetched.** The Swift rule's settings, APIs and commands were checked
    against swift.org, Apple's documentation, SE-0461, SE-0466 and SE-0480, the swift-format
    README, XcodeGen's ProjectSpec, and the installed Xcode 27 and Swift 6.4. No official
    source discourages `DispatchQueue`. Its ban is the owner's convention, and the rule cites
    none.
  - **Revised after an independent review** (2026-10-23). The owner had another agent review
    the Swift rule, and asked for six changes and for `!` to be banned in tests:
    - Each project records its tool versions and OS floors. Apple has no official way to pin
      Xcode, so its version goes in the README. `.xcode-version` was rejected: it serves a
      third-party tool. XcodeGen enforces `options.minimumXcodeGenVersion`: 2.46 refuses a
      spec asking for 99.0.0.
    - The compiler, the language mode and the concurrency settings are separate items.
      **Decided:** `NonisolatedNonsendingByDefault` is on in app and core alike, through
      `SWIFT_APPROACHABLE_CONCURRENCY` in app targets and `.enableUpcomingFeature` in the
      package. Tetris's app target already turns it on, Swift 6.4 lists it as a default of
      language mode 7, and it gives a plain `nonisolated` async function one meaning
      across app and core. A probe confirmed it through a manifest: with it on, a
      `nonisolated` async function ran on its caller's actor; off, and with the name
      misspelled, it ran on the generic executor. A misspelled feature name is ignored
      without a warning, and the rule says so.
    - `xcodegen generate` runs before every build, so added, removed or moved files cannot
      leave the project stale.
    - Concurrency covers actor reentrancy (SE-0306), stale async results, and who owns a
      `Task { }`. A probe showed an `async let` child cancelled with its parent, and a
      `Task { }` made inside that parent not cancelled. The first draft offered
      `.task(id:)` as enough against a stale result. The review's probe showed otherwise:
      cancellation is cooperative, and a cancelled task that does not throw still wrote the
      old query's result last. The rule now requires a check of `Task.isCancelled` or an
      id after the last `await`. In an `@Observable` model the task handle is
      `@ObservationIgnored`: the pattern type-checks under the app settings, and fails
      without it, because `deinit` cannot reach the handle. The task unwraps its
      `[weak self]` after each `await`: a probe showed a loop that unwrapped once at the
      top keeping its owner alive for good.
    - Tests own their resources, since Swift Testing runs them in parallel. A timer is
      exposed with `.updatesFrequently` instead of announced on every tick. A changed UI
      flow gets `performAccessibilityAudit()` in its UI test, and the hand-back asks the
      user for a VoiceOver walk, which a session cannot do.
    - A fix made during review reruns the checks it touches. That sentence sits in the
      Swift verification section, not in the loop, whose text all bodies share.
    - `!`, `try!` and `as!` are banned in tests too. A probe showed a failed force unwrap
      killing the whole Swift Testing run, with no summary and other tests' results lost,
      where `try #require` recorded one failure and the run went on. The rubric item that
      protected `best!` in a test was dropped. Every review had flagged it, rightly.
  - **Revised again after a second review** (2026-10-23), on four points:
    - **Task lifetime.** "Capture `[weak self]` and unwrap after each `await`" was too
      blunt. A probe released two main-actor models while their tasks ran. With
      `Task { [weak self] in await self?.run() }`, the model lived until `run()` returned,
      30 ticks later. With `self` held strongly only inside each step, it was freed after
      a few ticks, and the task ended. The rule now has work tied to a view run in
      `.task { await model.run() }`, which SwiftUI cancels. A stored long-running task
      holds `self` strongly only inside each short step. A finite task whose work must
      finish, such as a save, captures `self` strongly on purpose, because a weak capture
      would drop it. All three patterns type-check under the app settings.
    - **Audit coverage.** Apple's WWDC23 session 10035 says "An audit is limited to the
      elements on the screen". So a UI test navigates to each changed screen and state
      and audits each, and the manual VoiceOver and large-text walk stays.
    - **XcodeGen.** The exact version is recorded beside `minimumXcodeGenVersion`.
      **Rejected for now:** pinning it through Mint or a tools package. Neither Swift
      repo has CI, both are built on one machine, and the generated project is not
      committed, so a version drift cannot change a tracked file. The rule pins it once
      a project has CI or a second machine.
    - **`.updatesFrequently`** is only for a value that changes too often to announce,
      like a running timer. Apple's text says the trait makes VoiceOver poll for
      changes.

    The Swift body is now 9.5k, about 130 characters under the cap with its header, and
    less when the header names a long marker path. The review eval was not run again:
    these changes touch none of the fixture's seeded defects.
  - **The harness.**
    - It counts a read of a body in `conventions/` as its own mechanism. It leaves out a read
      that printed nothing or got Claude Code's "file unchanged" notice. A partial read,
      such as `grep` or `sed -n` on a body, still counts as a copy.
    - Only a body marks a rule present before the first file tool, and a call that reads a
      body is not that file tool.
    - It counts stubs in context the way it counts copies.
    - The deferred Phase 0 items are fixed: `cat < f` is a read, `../` is normalised, the
      fallback parser reads redirects, and `export` and `for` loops are followed. Each of
      the four surviving mutants got a fixture.
    - A case's rubric is stored in each run record for the grader.
    - The 18 mutants of the harness and the 19 of the two hooks all fail the suites, the six
      the review planted included.
    - Ruff 0.17 needs `--target-version py39`. Its default proposes `datetime.UTC`, which
      macOS's Python 3.9 lacks.
  - **Rejected:**
    - A `**/*.swift` glob that skips `ios/`. Native apps use any layout, and the React
      Native stub costs under 300 characters.
    - Detecting Swift from any `project.yml`. Other tools use the name, like the fixture's
      deployment file.
    - XcodeGen's `platform: [iOS, tvOS]` read as one multi-platform target. XcodeGen makes
      one target per platform from it. `supportedDestinations` is the multi-platform form,
      and both count.

- **A rule reaches each context once: SessionStart injects its body, and a native load brings
  only a pointer stub** (2026-10-22, Phase 0 of the language-rules plan; Phase 1 builds it).
  Claude Code now loads a path-scoped rule natively on more than a Read, and no load checks
  whether the same text is already in context. `scripts/eval_config.py` measured this two
  ways. The first was the live config on the fixture repos in `evals/phase0-loading/`: CLI
  2.1.307, one run per case, with haiku at low effort, since loading is the harness's
  behaviour and not the model's. The second was the recorded transcripts.
  - **Only SessionStart puts a rule in context before planning.** A planning prompt with no
    file access had the injected rule and no native load.
  - **Every native load after an injection is a second copy.** In the fixture runs these
    loaded it: a Read, an Edit with no Read before it, a Write of a new file, and `cat`,
    `head`, `sed -n`, `tail` or `grep -n` on one file. A `cat` of two files and a piped `cat`
    loaded nothing.
  - **Before 2.1.307 the native loads were intermittent.** This was the first native load of
    a session, attributed to the whole turn that triggered it, over the recorded sessions:
    - A single-file Bash read loaded nothing on 2.1.289 or 2.1.292, and loaded consistently
      from 2.1.295.
    - A Write loaded the rule 5 times in 16.
    - An Edit loaded it 0 times in 19.

    The 2026-09-24 audit had seen only Read loads. Unreliable native loading is one more
    reason the injection stays.
  - **Resume keeps both copies.** The hook log records a `resume` injection, but it reaches
    neither the transcript nor the request.
  - **Compaction drops both copies.** SessionStart then injects the rule again, and the next
    read loads it natively again.
  - **Real sessions confirm it.** The sample is the 260 recorded sessions: Claude Code's
    30-day retention window plus 2 older ones. Eval sessions and sessions in `~/.claude` are
    left out.
    - 129 of the 224 sessions that got `java.md` held it twice.
    - 69 of the 208 that got `frontend.md` held it twice.
  - **A second copy costs about 3.0k tokens for `java.md` and 3.4k for `frontend.md`.**
    - In the fixture runs, a native load grew the next API call by 3,214 to 3,262 tokens for
      `java.md` and by 3,626 for `frontend.md`.
    - A read with no native load grew it by 180, which is the file content alone.
    - In characters, the second copy is 8,615 for `java.md` and 9,272 for `frontend.md`.
  - **Subagents get rules only natively.** 219 of 233 subagent rule loads were in
    `code-reviewer`. The rest were in Explore and Plan.
  - **The fallback leaks.** `frontend.md` loaded natively on an Angular `.ts`, `.scss` and
    `tailwind.config.js`, and on a React Native `App.tsx`. Detection refuses both repos.

  The owner chose the design on 2026-10-22, and Phase 1 builds it:
  - Rule bodies move out of `rules/` into `conventions/`, and `session-rules.sh` injects
    them from there.
  - Each `rules/<lang>.md` becomes a stub of about 300 characters that keeps the `paths:`
    fallback. The stub tells a context with no `[session-rules <lang> …]` block to read the
    body.
  - Each stub starts with `[rule-stub <lang>]`. The harness tells a stub from a body by that
    marker. Without it, a stub would count as a second copy of the body, and Phase 1's
    deduplication would look as if it had failed.
  - Reviewer lenses read the body explicitly.
  - Phase 1 also narrows each stub's globs.

  **The harness.**
  - A case file refuses a prompt that names a skill it tests, since that would test access
    and not selection.
  - Cost and tokens come from the session's cumulative totals. Per-step `usage` leaves out
    subagents and compaction, and `total_cost_usd` already accumulates across `--resume`.
  - Its first review found both of these after the numbers were first reported. The figures
    above are the corrected ones.
  - Its third review corrected the token cost, the CLI version and the version thresholds in
    this entry.

  **Rejected:**
  - Keeping both mechanisms. More than half of the Java sessions carry about 3k duplicate
    tokens, and each new language would add the same.
  - Injection with no fallback. A repo the detector misses would get nothing: one nested
    deeper than two levels, or a session started in a parent folder. Explore and Plan would
    lose the rules too.
  - Native loading only. A rule would arrive at the first file access, after planning.
  - A body in `rules/` without `paths:`. A rule with no `paths:` loads in every session.

- **A bean takes at most seven constructor dependencies, and the reviewer judges each touched
  class whole** (2026-10-21). PersonalFinance's application services had grown to 14 fields
  (SeedImporter), 13 (InvitationService) and 11 (InstrumentService). Each diff was simple, so
  each passed review. The Sonar gate did not report them because S107, the parameter-count
  rule, is not in PersonalFinance's `sonar-rules.txt`. Their constructors carry no
  annotation, so S107 would have flagged all three. Four changes came out of it:
  - **The limit is a test.** `hexagonal-module-bootstrap` → `tests-architecture.md` §
    Constructor dependencies records each bean over the limit with its exact count, and fails
    until the record matches the code. The template was compiled and run against ArchUnit
    1.4.1 on eight fixture sets. An exact match passed. A new bean, a bean that grew, a bean
    that shrank, a bean that dropped under the limit, a 9-parameter class built by a `@Bean`
    method, and an import with no bean at all each failed, with a message naming the entry.
    A plain class with 10 parameters was not counted, and neither was an 8-component record
    that a `@Bean` method only passes as an argument.
  - **`rules/java.md` § Simplicity** states the limit and how to split, and adds four habits:
    a type over a comment, two methods over a selector flag, the rule of three for
    abstractions only, and deletion reported in the hand-back.
  - **`code-reviewer` reads every touched class whole.** A class the diff pushes over the
    limit, or grows while already over, is 🟡. One already over that does not grow is a 🔵
    note, so a small fix does not become a refactor. A recorded count that goes up, or a new
    entry for a class that was under the limit, is 🔴. The entries recorded when the test is
    introduced, and renames, are not.
  - **`CLAUDE.md` asks for plain sentences** in the comments that stay.

  The first review caught two errors in this change. The S107 rationale had cited its
  `@Autowired` and `@Inject` exemption (sonar-java's `TooManyParametersCheck`), which does not
  apply to PersonalFinance's constructors. The first template passed when it found no bean,
  because a stream over `JavaClasses` loses ArchUnit's `failOnEmptyShould`.

  **Rejected:**
  - S107 in the rules file. It skips constructors marked `@Autowired` or `@Inject`, and it
    keeps no record of the classes already over. Turned on, it blocks each of them the next
    time the gate sees it, instead of letting them shrink step by step. The test also runs in
    every `mvn test`, not only in Claude sessions.
  - `FreezingArchRule`. It matches a violation by its text. With the count in the message,
    any change to the count fails as a new violation, and only `freeze.refreeze=true` moves
    the record, for every frozen rule at once. Without the count, a recorded class grows
    unseen.
  - The number in prose only. Nothing would enforce it.
  - Rewriting memory files in plain sentences. The idea that agents copy the style of
    `MEMORY.md` into code comments is unmeasured, and the index is one line per entry by
    design. The explicit rule in `CLAUDE.md` is the direct lever.

  **Pending:** a consolidation skill, run at milestones on the recorded classes, waits for the
  owner's prompt text. PersonalFinance gets the test from a session in that repo.

- **The Sonar gate's bypasses after 0.8b0's fifth review are closed** (2026-10-12, PersonalFinance
  step 0.8b0b). Each route was measured before it was guarded: read from the analyzers' own code
  in `~/.sonar/cache` (sonar-java 8.41, SonarJS 13.8), then planted beside a control on the
  26.8 server, every planted form hiding the issue its control showed.
  - **Never accepted, reason or not:** `@Generated` (`javax|jakarta.annotation[.processing]`,
    resolved by type on a class or method by sonar-java's `GeneratedCodeFilter`, an any-rule
    filter) and, in Java, a `\u` escape for a printable ASCII character: `@\u0047enerated` hid its
    method's issues, since Java decodes escapes before it reads a token. javac's parser finds
    `@Generated` (below); a text match for the word, tried first, refused comments, imports and
    `Generated.class` with no way out, and went with the second review. Excluded code is generated
    code: changed Java under the base's root-pom exclusions must carry a generator's header in its
    first 20 lines.
  - **`@SuppressWarnings` takes string literals on one line.** sonar-java resolves values with
    `asConstant`, so `"a" + "ll"` and a constant holding "all" suppress everything, and
    `@SuppressWarnings( // reason` with `"all")` on the next line passed the old per-line audit.
    "all" is compared case-sensitively and javac keys lower-cased (from the bytecode).
  - **javac settles what a Java annotation is.** The first review pass found the text audit
    still blind to spellings javac reads: a comment or a line break inside the annotation
    (`@/**/SuppressWarnings/**/("all")`, `@java.lang` / `.SuppressWarnings` / `("all")`), and
    identifier-ignorable characters, which javac drops from a name, raw (U+200B, U+00AD, controls)
    or escaped (`@Suppress\u0000Warnings`), each resolved by sonar-java's ECJ as the real type. Every
    pass had found one more spelling: matching syntax with regexes is a list of spellings, and a
    language accepts more. `scripts/SuppressionAnnotations.java` has javac's parser list every
    `@SuppressWarnings` and `@Generated` of the changed Java files, and the hook refuses any
    `@Generated`, any "all", and any `@SuppressWarnings` whose source is not one line of printable
    ASCII with string literals, the form the line audit reads. About 0.35 s per Stop that changed
    Java. The line audit stays for the reasons, NOSONAR and the other languages. A NUL, which ends
    a line for macOS awk, is dropped before either reads a file.
  - **SonarJS's vocabulary, completed.** NOSONAR is upper-cased with JavaScript's `toUpperCase`,
    which maps U+017F to S, the only code point that becomes a letter of NOSONAR (checked over all
    of them): `// noſonar` suppresses. ESLint trims a comment (any JavaScript space) and reads a
    directive from its first word (`eslint`, its `-env|-enable|-disable[-next]-line` forms,
    `exported`, `global(s)`), so `/*` alone then `eslint rule: off`, `/* eslint` alone, and a
    no-break space before `eslint` are inline configs. Source lines are split where Java or
    JavaScript ends them (a lone CR; LS and PS) and those spaces read as spaces.
  - **Code kept out of analysis is reported.** Changed Java under the root pom's exclusions passes
    on a generator's header, which anyone can write: each such file and its header line join the
    once-per-set systemMessage that reports justified suppressions.
  - **Every changed source file must be analysed** (`--indexed`). Exclusions are one way out of
    analysis; a directory that is no module, a source root, a size limit or a language setting are
    others, and a file Sonar never read has no findings. Measured: a Java file under an orphan
    `src/main/java` passed the old gate. Java under `src/main|test/java`, poms, and the JS project's
    code by SonarJS's and its CSS analyzer's default suffixes go to the gate, which refuses one with
    no component in its project's latest analysis. A `.d.ts` is left out: SonarJS excludes
    `**/*.d.ts` by default, and it holds declarations only.
  - **The JVM's option variables are unset for the scans.** `JAVA_TOOL_OPTIONS`, `JDK_JAVA_OPTIONS`
    and `_JAVA_OPTIONS` reach the scanners' JVMs: `-Dsonar.java.file.suffixes=.none` there turned a
    file with two findings clean on the old gate.
  - **SonarJS's generated-code detection is off** in the gate's scan
    (`sonar.javascript.detectGeneratedCode=false`). It skips 140 of SonarJS's 575 rules on files a
    codegen manifest in the repository marks (`.openapi-generator/FILES`, among others), so a
    manifest could silence hand-written code. Found in the bundle while measuring, beyond the review's
    list; the property was accepted by the server, but no manifest was planted.
  - **Instance settings are an allowlist**, as project keys' already were: only the five keys this
    server held, each changing no analysis (identity, base URL, authentication, the quality mode,
    whether a child profile may drop an inherited rule, which the profile check refuses anyway).
  - **Settings are checked without a rules file**, and `--provision` makes them match without one.
  - **A pom's Sonar properties are compared with xmllint's by name and value**, not by count: a
    CDATA section in a value kept the count and changed what Maven reads.

- **The Sonar gate applies a committed rule set, scans TypeScript and counts duplication**
  (2026-10-11). Simon's IDE reported 326 issues on PersonalFinance while the gate, run on the
  whole project, reported 0. The gate counted correctly, but it measured something else:
  - **Rules.** SonarQube for IDE, standalone, had 42 Java rules switched on beyond Sonar way
    (S1541 cyclomatic complexity, S138, S1151, S109 and others); the local server ran plain
    Sonar way. A repo's `.sonar-gate` now names a rules file (`rules = FILE`).
    `sonar-gate.sh --provision` builds "<repo> way" per language as a child of Sonar way, so
    Sonar way's own updates still flow in, and assigns it to the project keys. The IDE moves to
    connected mode on the same server: one rule set, in the repo.
  - **Drift is refused, every run.** Each listed rule must be active with the listed values and
    the rule's defaults elsewhere, no unlisted rule activated or overridden, every Sonar way rule
    still active (a child may deactivate an inherited rule), every other language on the
    built-in Sonar way, no project key carrying a setting of its own beyond what `.sonar-gate`
    gives it (an allowlist, so a key a SonarQube release adds is caught too), and nothing that
    narrows analysis set at instance level, where `sonar.global.exclusions` beats any scanner's
    value and a component read reports it as inherited. Issues marked accepted or false positive
    on the server still count, and so does every status but FIXED (`IN_SANDBOX` included). A
    rule listed with parameters other than Sonar way's is refused as an `override`, with its
    values, and the hook asks a reason for any rule line added with parameters. Security
    hotspots are read from their own API too; on 26.8 a planted S2245 came back as an issue, and
    the hotspots API held nothing apart. The review loop found each of these holes in an earlier
    version.
  - **The IDE's scope comes from the server.** In connected mode it reads only server-side
    exclusions, never a pom's or Git's ignores, so it counted the generated jOOQ, OpenAPI and
    TypeScript code the gate skips: 627 issues against the gate's 317, then 316 once
    `ide-exclusions` reached it. That setting is provisioned as `sonar.exclusions` alone on the
    first project key, the one the IDE binds to. The root pom's own `sonar.exclusions` overrides
    it in the gate's Maven scan, and the gate refuses to run when the pom sets none (read with
    `xmllint`). `sonar.test.exclusions` is not provisioned: the pom sets none, so it would have
    reached the gate's Java tests. The IDE re-reads server settings only when it re-syncs: unbind
    and bind the project to force it.
  - **A narrowed rules file or `.sonar-gate` blocks.** A rule or value taken out of the rules
    file, or in `.sonar-gate` the JS project or rules file changed or dropped, scope moved off
    `project`, or an IDE exclusion added, needs a `#` line added in the same change naming it and
    why. The base's comments justify nothing, and a rule or setting commented out is not its own
    reason: dropping `rules` alone would switch every server-side check off.
  - **The suppression vocabulary is measured, not assumed.** Copying Java's `NOSONAR` to
    TypeScript let `// nosonar` through. Planted lines scanned on this server showed SonarJS
    honouring a comment starting with NOSONAR in any case (not one in mid-comment), every ESLint
    disable directive, and an inline `/* eslint rule: off */` config, which hides an issue with no
    warning at all; the CSS analyzer honours NOSONAR and stylelint's directives; sonar-java
    resolves `@SuppressWarnings` by type, so `@ SuppressWarnings` and the qualified form count.
    The audit reads every form in every file, and each needs its reason (an ESLint or stylelint
    one, its ` -- description`).
  - **Hand-rolled readers are checked against real ones.** The pom audit's count of Sonar
    properties must equal `xmllint`'s, or the change is refused: a CDATA section holding `<!--`
    hid a property Maven read. A `.properties` line ends at LF, CRLF or a lone CR, and a
    continuation drops its leading spaces, as `properties-file` reads them.
  - **A changed pom goes to the gate**: the Maven scan analyses each module's pom.xml.
  - **Every Sonar property in a pom or a `sonar-project.properties` needs its reason**, not a list
    of the narrowing ones; one in `.mvn/maven.config` or `.mvn/jvm.config` is refused outright.
    `sonar.lang.patterns.<lang>` drops a language from analysis and `sonar.java.source` disables
    version-gated rules; the review loop's third pass found both passing the list. Only new or
    changed properties are audited, so this costs one comment per Sonar property added.
  - **TypeScript was never scanned.** The Maven scanner reads Maven modules only, and the hook
    triggered on `*.java` alone. `js-project = DIR` adds a second project key, scanned with a
    pinned `@sonar/scan`, and the hook's file set takes in that directory's sources.
  - **Duplication is a measure, not an issue**, so a gate counting issues never saw it. Each
    duplicated block in main code is now a finding, with its partner's location.
  - **`scope = project`** blocks on any finding anywhere. It answers the open question about
    commits on the base branch for the repos that set it.
  - **Failures** used to exit 1 with stderr, which shows the user only its first line and Claude
    none of it (hooks reference, checked this day). They now reach the user whole as a
    systemMessage, as does a gate still red after three rounds.
  - **Tokens left argv.** curl reads `user =` from a config on stdin, and both scanners take
    `SONAR_TOKEN` from the environment. `test_hooks.py` pins that no token reaches a command
    line.
  - **Reads use the administrator's user token** when the Keychain holds one
    (`sonar-local-admin-token`). The analysis token still runs the scans, but the measures and
    duplications APIs refuse it for want of Browse permission. *Rejected:* a dedicated
    non-admin reader account. It would mean one more account and token to set up, on a
    localhost-only server where `--provision` needs the admin token anyway. What that token
    could do to the gate's verdict (accept issues, set exclusions, loosen the profile) is what
    the drift checks above refuse. Revisit if the server ever serves more than this machine.
  - **Findings come from the analysis they were scanned for.** After reading them, the gate checks
    each project's latest analysis is still the one it scanned or cached, and fails otherwise.
  - **Freshness.** A project whose inputs match its last analysis from here is read, not
    rebuilt: the commit, the diff and untracked files under its paths, the rules file and
    `.sonar-gate`, the script, the server's version and the profiles' stamps. The record in
    `$TMPDIR` holds the analysis key its own task produced (`api/ce/task`'s `analysisId`), so
    another run's analysis never passes for it. A Java-only change no longer re-scans the
    TypeScript, and the reverse. Both projects cold take 2 min 18 s here.
  - **The scanners run without the environment that carries properties**: every `SONAR*` and
    `npm_config_sonar*` variable, `MAVEN_OPTS` and `MAVEN_ARGS` are unset (the npm scanner reads
    `SONAR_SCANNER_*` and a JSON variable as properties, per its source). The npm scanner runs
    from the gate's scratch directory with `sonar.projectBaseDir`, so no project `.npmrc` reaches
    it. User-level `~/.m2/settings.xml` and `~/.npmrc` are the owner's and stay in effect.
  - **A watchdog stops the gate at 360 s**, whole process group, Maven included, before Claude
    Code's 400 s hook timeout would discard the hook's output; the user is told. A signal aimed at
    the hook is forwarded to that group. Every API call is bounded at 60 s.
  - **The JS project counts whole.** The hook lists any changed file under `js-project`, since
    its analyzer reads `.mts`, `.cts`, `.html` and more; the NOSONAR audit reads every changed
    file but prose, and the root pom's exclusions exempt none of the JS project's. In its
    `sonar-project.properties` a size cap (`maxFileSize`, `filesize.limit`) is audited like an
    exclusion, and an escaped key is refused outright, since the scanner decodes it.

  Measured on PersonalFinance right after: 323 findings, 317 issues and 6 duplicated blocks,
  where the gate had said 0. The backlog is plan step 0.8b there.

- **The maintainer notes left `AGENTS.md`, which loaded far beyond `~/.claude`**
  (2026-10-11). The 09-24 entry kept this file as `AGENTS.md` on the finding that it loaded
  in sessions started in `~/.claude`. Since v2.1.277, Claude Code reads `AGENTS.md` directly
  when no `CLAUDE.md`, `.claude/CLAUDE.md` or `CLAUDE.local.md` sits in the working
  directory or above it (`~/.claude/CLAUDE.md` does not count), and it then reads every
  `AGENTS.md` and `.claude/AGENTS.md` up the tree (memory docs, § When Claude Code reads
  AGENTS.md). `~/.claude/AGENTS.md` is the home directory's `.claude/AGENTS.md`, so it
  loaded as project instructions in every session under `~` whose project has no
  `CLAUDE.md`, subagents included, Explore and Plan aside (159 of 173 PersonalFinance
  subagent transcripts carry it, 140 of them code-reviewer's). The transcripts agree:
  - **First seen** on 2026-09-22, CLI 2.1.280, in a work repo.
  - **Loaded:** all 123 PersonalFinance sessions that record their instruction files (7
    record none), and sessions in MineSweeper, Tetris, a Java demo and two work repos,
    none of which has a `CLAUDE.md`.
  - **Not loaded:** Pictures, uigen and a third project, which have one, and sessions
    started in `$TMPDIR`.

  The decision log had grown the file to 37 KB, 13.2k tokens by `/context` on 2026-10-09,
  about a sixth of a PersonalFinance session's first-turn input (75.5k–78.5k). Three
  things kept it unseen:
  - **The 09-24 check** was a `/context` run in `~/.claude`. From the first load on 09-22
    to 09-27, every `/context` run outside `~/.claude` was in Pictures or that third
    project, which have a `CLAUDE.md` and so never load it.
  - **From 09-28 it was listed, not hidden:** `/context` in Tetris (09-28) and
    PersonalFinance (09-29, 10-04, 10-09) showed it as a Project file at 8.4k–13.2k tokens,
    and nobody read the row against this file's first paragraph.
  - **`hooks/log-instructions.sh`** gets no InstructionsLoaded event for an `AGENTS.md`
    read directly (memory docs, § Where AGENTS.md differs from CLAUDE.md).

  The notes are now `MAINTAINERS.md`, which nothing loads. `AGENTS.md` keeps a pointer,
  scoped to changes `git status` would show, so that a memory write does not send a session
  here and a new agent, rule or skill file does. A session editing this config from a
  project without a `CLAUDE.md` is still sent here; one from a project with a `CLAUDE.md`
  is not, and only README's row points here then.
  **Rejected:**
  - Deleting `AGENTS.md`: nothing would send a config session to the decision log.
  - The pointer in `CLAUDE.md`: it would read as one of Simon's working rules, in a file
    that holds only those.
  - `instructionFiles: "claude-md"` under `cc-plugin-agents-md@builtin`, or a
    `claudeMdExcludes` pattern: either would also stop the `AGENTS.md` of repos that rely on
    one, or this file's pointer in `~/.claude` sessions.

- **The sandbox is off; the 2026-09-26 trial is over** (2026-10-09). Even without the ask
  rule, a command that needs Docker, Testcontainers, a browser or Xcode has to carry
  `dangerouslyDisableSandbox`. Auto mode's built-in Safety Bypass Flag rule refuses a flag
  named that way unless the user names it, and it refused two Playwright e2e runs that
  evening. Every interruption since the trial began traced back to the sandbox, so Simon
  turned it off through `!`: auto mode refuses edits to its own settings. Secrets keep the
  protections they had before the trial: the Read denials on `.env` and credential files,
  `bash-guard.py`, and the classifier. **What is lost:**
  - Credential files are no longer hidden from Bash at the OS level.
  - The two Sonar tokens are back in every command's environment.
  - A secret read that names no file (`grep -r KEY .`), the gap `bash-guard.py` left to the
    trial, is open again.

  **Rejected:** an `autoMode.allow` exception naming the flag (after `"$defaults"`, which
  keeps the built-in exceptions). It would have kept the sandbox, but put one more rule
  between Simon and every build. The `sandbox` block stays in settings, so turning it back
  on is one key.

- **Package registries are pre-allowed for sandboxed commands** (2026-10-09). With the ask
  rule below gone, the next prompt was a host review. A sandboxed command that reaches a
  host outside the allowlist has to name it in `allowed_domains`, and the review sent some
  of those calls to Simon. Over the same fortnight, `registry.npmjs.org` was named 40 times,
  and 7 of those calls waited more than 10 s. That count includes slow commands, so it is an
  upper bound on prompts. `sandbox.network.allowedDomains` now lists npm, PyPI and its file
  host, Maven Central under both names, and `raw.githubusercontent.com`. The Maven hosts,
  the PyPI file host and the raw host only serve files. PyPI uploads go to
  `upload.pypi.org`, which stays off the list. An npm publish needs a token, and the sandbox
  hides `~/.npmrc`. Simon applied the change through `!`, because auto mode refused the edit.
  **Left under review:**
  - The market-data APIs (eodhd, Yahoo, Twelve Data), whose calls carry keys.
  - `api.github.com`, which accepts writes from any token in the environment.

  *Superseded the same day:* the sandbox is off; see the entry above.

- **The sandbox stays on, and unsandboxed retries go to the auto-mode classifier** (2026-10-09).
  The 2026-09-26 trial's ask rule, `Bash(dangerouslyDisableSandbox:true)`, made every
  unsandboxed retry wait for Simon. Over 26 Sept to 9 Oct, that came to 1,525 prompts, about
  117 a day and over 200 a day in the last week. On quick commands, a retry waited a median
  26 s and a p90 of 5 min, against 1 s sandboxed. Simon refused 5. The prompts gated routine
  work, which kept the agent from working unattended:
  - **Builds and tests made up most of them.** `./mvnw` accounts for 470, mostly
    Testcontainers needing the Docker socket, and `docker` for 436. npm and Playwright add
    126, Xcode and Swift 99.
  - **`excludedCommands` almost never applied.** An entry covers a call only when every
    command in it matches. A `cd`, a file redirect, `; echo` or a pipe to `tail` keeps the
    whole call sandboxed, and the CLAUDE.md line that sends builds to a log in `$TMPDIR`
    gives nearly every build one of those. The entries stay for the bare forms, such as the
    Sonar gate run by hand.

  Simon deleted the rule through `/permissions`: auto mode refused the edit as
  self-modification. Secrets keep their protections. Credential files and `.env` stay hidden
  from Read and from sandboxed commands, the two Sonar tokens stay stripped from their
  environment, and `bash-guard.py` still applies to every command. **Rejected:**
  - Turning the sandbox off. The friction came from the prompt, not the sandbox.
  - `allowUnsandboxedCommands: false`. Docker and Testcontainers cannot run sandboxed, so
    integration tests could never run.
  - The Docker socket in `network.allowUnixSockets`. A sandboxed `docker run -v ~:/h` could
    then read every secret, with no classifier review.

  *Superseded the same day:* the sandbox is off; see the first entry.

- **`bash-guard.py` judges environment dumps by segment, like its other checks** (2026-10-01).
  The dump check was the last one matching the raw command, so a `|`, `;` or `(` inside quotes
  counted as a separator. In 30 days of transcripts, about half its denials were false: quoted
  regex alternations such as `'(set|get)'`, a jq filter holding `"Bash(env)"`, and Swift's
  `private(set)` in a heredoc, which blocked writing Swift through Bash. The other five were
  `env | grep` checks on variables whose names were known, so the denial now names
  `printenv NAME`. Two parsing changes came with it:
  - **A `(` glued to a word no longer ends a segment**, in every check. `name(` never opens a
    subshell.
  - **A `$(…)` inside a quoted token is read as commands**, which keeps `echo "$(env)"` denied.

  The check now also catches `env 2>/dev/null | grep`, which the regex missed. One case went
  the other way. The regex caught `bash -c "x; env; y"`, because separators fell on both sides
  of `env` inside the quotes, and it already missed `bash -c 'env | grep'`. Both are one known
  gap, pinned in `scripts/test_hooks.py`.

- **Bash output is bounded by a CLAUDE.md line, not by a cap or a hook** (2026-10-01).
  `/doctor` put Bash results at 171k tokens, 17% of a session's context. The fortnight's 72
  transcripts held 2,854 Bash results, 6.3M characters in all:
  - **File reads made up 68%.** These were `cat`, `sed -n`, `head` and `for … cat` loops,
    which auto mode's system prompt invites. Up to 1.3M characters went to files the same
    session also opened with Read or changed with Edit or Write. Edit refuses a file that
    only `cat` has shown, and two Edits in the fortnight failed that way, so a `cat` before an
    edit reads the file twice. The count matches basenames, so it is an upper bound.
  - **Builds and tests made up 16%.** The 242 of 393 runs that went through `tail`, `grep` or
    a log averaged 1.1k characters. The rest printed everything, about 5k each.
  - **No result passed 30k characters.** The default `BASH_MAX_OUTPUT_LENGTH` already caps a
    single result.

  The line asks for Read on any file that may be edited, ranges for the rest, and builds
  through a log in `$TMPDIR`. **Rejected:**
  - A lower `BASH_MAX_OUTPUT_LENGTH`. It cuts the middle, so a file or a stack trace loses
    lines without a sign, and under 6% of results passed 10k characters.
  - Teaching `bash-guard.py` to deny `cat` on a long file. Each denial costs a round trip,
    and that guard exists for safety, not context.

  Whether the line changes behaviour is not yet measured.

- **Code the base's Sonar exclusions keep out of analysis is out of the suppression audit**
  (2026-09-30). PersonalFinance's step 1.2 generated 21 jOOQ classes, and the Stop hook refused
  each one. jOOQ puts `@SuppressWarnings({ "all", "unchecked", "rawtypes", "this-escape" })` on
  every class it writes, the audit read every added java line, and Sonar never analyzes those
  files: the root pom excludes them with a reason. The gate went red on code the analyzer cannot
  see, and it would do the same for every new jOOQ table and every openapi-generator module.
  Simon chose to exempt that code in the hook.
  - **The exemption follows the base's root pom.** Its `sonar.exclusions` are read as Sonar reads
    them, as ant patterns: `**/` spans any leading directories, none included, and `*` and `?`
    stop at a `/`.
    - **Only exclusions the base already has count.** One added in the same change is held to
      the pom audit and exempts nothing until it is committed, so every exemption rests on an
      exclusion whose reason has been seen. The first candidate read the working tree's pom. An
      existing fixture caught it: an uncommented exclusion then hid its file's `NOSONAR` from the
      report.
    - **Only the root pom counts.** A module pom's exclusion exempts nothing, and neither does a
      pattern not rooted in `**/`, which is matched from the repository root. Both can only make
      the audit stricter than Sonar, never laxer.
    - **The element scanner is shared.** `pom_audit` and the exemption use one set of awk
      functions, so the two cannot read a pom differently.
  - **Rejected:**
    - A jOOQ generator subclass that prints no class annotations. It would cover jOOQ only, and
      it would change what javac says about generated code for the gate's sake.
    - Leaving the lines until they are committed. The repo has no remote, so the base is `HEAD`,
      and every Stop before the commit blocks.
  - `scripts/test_hooks.py` pins seven rows. The three rows that exempt failed against the
    previous hook. The four that must stay audited pass on both.

- **Pom-level Sonar suppressions are held to the NOSONAR rule, and reports reach the user
  through `systemMessage`** (2026-09-30). PersonalFinance's step 0.8 suppressed a rule
  with `sonar.issue.ignore.multicriteria` in its root pom, and the Stop hook neither
  blocked nor reported it: its audit read only added `*.java` lines. A session red on
  `Foo.java` could exclude that file in the pom, and the gate would answer "clean" with
  nothing printed. Two changes in `hooks/sonar-gate-on-stop.sh` close that:
  - **The audit.** A Sonar property that excludes, skips or narrows analysis is held to
    the NOSONAR rule. That covers `*exclusions`, `*inclusions`, `*suffixes`,
    `sonar.issue.ignore.*`, `sonar.issue.enforce.*`, `sonar.skip`, `sonar.sources` and
    `sonar.tests`.
    - **The reason.** In a `pom.xml`, each new or changed property needs an XML comment
      on its own lines, or one ending just above its block of adjacent suppression
      properties. That is how a three-line `multicriteria` entry is naturally commented.
      The report shows each reason, so a property that borrows its block's comment is
      visible as such.
    - **Poms are read as elements, with comments blanked.** A value spread over several
      lines is then one property, judged at its opening line. The start tag may carry
      whitespace or attributes, and the end tag whitespace. Maven 3.9.16 reads all of
      these forms as the same property, and a first scanner that knew only
      `<sonar.x>value</sonar.x>` let each one through. A self-closing or unterminated tag
      ends at its own `>`, so it swallows nothing after it.
    - **Only a pom is accepted.** Any such property in `.mvn/maven.config` or
      `.mvn/jvm.config` blocks. The reason is one audited place: `maven.config` does
      take `#` comments since Maven 3.9, while `jvm.config` takes none.
    - **The audit runs even when no java file changed**, though nothing is scanned
      then. `--files` would be empty, which is why "scan on a pom change" was rejected.
    - **Blocking every pom suppression was rejected too:** it would forbid excluding
      generated code.
    - **Known limit:** a value routed through a `${property}` is not traced.
  - **No diff parsing.** Both audits compare each file with its blob at the fork point.
    The first version parsed `git diff -U0`. Review broke it two ways: a `-diff`
    attribute hid the lines, and `diff.interHunkContext` renumbered an uncommented
    exclusion onto an unrelated comment. Its here-strings also failed under macOS bash
    3.2, which creates here-document temp files outside `$TMPDIR`, and an audit that
    cannot run now exits 1 rather than pass.
    - **Lines are counted, not collected as a set,** so a second copy of a grandfathered
      bare NOSONAR is new.
    - **Paths come through `core.quotePath=false`.** A quoted non-ASCII path used to fail
      the file test and was skipped.
    - **A file moved since the fork point is audited as new,** so its old suppressions
      need reasons too. That was judged cheaper than mapping renames.
    - **One `grep -l` pass picks the Java files worth auditing.** Per-file processes had
      cost about 7.5 ms per changed file on every Stop, fingerprint hits included.
  - **The channel.** The hooks reference says stderr from a hook that exits 0 "goes to the
    debug log only, never the transcript, and Claude never sees it". The justified-NOSONAR
    report had gone there since it was written, and its fixture pinned stderr, so it had
    never reached anyone. Reports now go out as a `systemMessage`, the channel
    `session-rules.sh` already uses. Now that the channel is visible, each set is shown
    once: it is keyed per repo in `$TMPDIR`, without line numbers, so an edit above a
    suppression does not report it again.

  Deleting `.sonar-gate` while the fork point still has it is the other quiet way off the
  gate. It now draws a `systemMessage` on every Stop while the marker stays deleted. A repo
  that never had the marker stays silent. `scripts/test_hooks.py` pins all of it, and
  every row that pins a fix failed against the version before it. Every pattern is ASCII,
  so the text tools run under `LC_ALL=C`: in a UTF-8 locale, macOS awk aborts on a Latin-1
  byte and grep stops matching the line. The Latin-1 rows pin the locale for that reason.

- **The self-review loop is one text in two rules, and the reviewer reads the frontend
  checklist rather than copying it** (2026-09-27). The loop had drifted: `java.md` gained
  the re-review-after-edit rule and "the loop adds no quality of its own", and
  `frontend.md` never did. Both rules now end with the same `### Self-review loop`
  section, and `hooks/validate-rules.sh` blocks a Stop that leaves the two different or
  either missing. The check sits at Stop because the session that edits one copy has no
  reason to run the test suite; `scripts/test_hooks.py` pins it. The reviewer's frontend
  lens had carried a copy of the WCAG 2.2 AA checklist; it now reads `frontend.md` and
  keeps only the severity. One shared loop file was rejected: the `paths:` fallback load
  would deliver the rules without it, and `session-rules.sh` would have to append a second
  file to each injection. The section is about 760 characters, and `frontend.md` has
  about 360 left under the injection cap.
- **Agent prompts give reasons, not emphasis** (2026-09-27). "MUST", "non-negotiable" and
  "hard requirement" came out of both agent files wherever the reason already stood beside
  them: recent models follow a system prompt closely, and emphasis makes them over-apply a
  rule. Both agents run as subagents and cannot ask the user mid-run, so each "ask" or
  "confirm" became something a subagent can do: return the question to the caller, name
  the assumption in the review, or state the tradeoff in the final message. The PDF build
  changed in substance, not only in tone: it waited for an agreement that could never
  arrive mid-run, and now runs when the request asks for the PDF. The reviewer keeps its
  Staff-engineer role, since Anthropic's prompting guidance recommends one.
- **Claude Code hooks are carved out of `shell.md`'s shebang, strict mode, `--help` and
  `--dry-run`** (2026-09-27). The eight bash hooks pin `#!/bin/bash` without
  `set -euo pipefail`. That broke both halves of the rule's second hard rule, and none of
  them has `--help` or `--dry-run`. Rewriting them was rejected. A hook's exit code is
  its interface: 0 passes, 2 blocks, and anything else does not block on its own, so a
  crashing guard fails open. Under `set -e`, a failing command's own status would become the
  hook's, and a stray 2 would block by accident. For the same reason, the rule's "2 means
  a usage error" never applies to a hook. The two MCP wrappers in `~/bin` already keep
  strict mode, which stops a failed Keychain read from starting a server with an empty
  key. They are exempt from the shebang clause only. shellcheck and shfmt still apply.
  Three hooks and `md2pdf.sh` failed shfmt, and all four now pass it.
- **`format-on-stop.sh` keeps formatting the whole changed set** (2026-09-27). It formats
  everything `git status` lists, so uncommitted edits the turn never touched get
  formatted too. A per-turn snapshot, which would record blob hashes at UserPromptSubmit
  and format only what changed, was not built. It would add a hook and per-session state
  to one that never blocks and runs only in repos with a prettier config, and the
  behaviour is now documented in README instead.
- **SubagentStop validates only the agents that can edit** (2026-09-27). The 09-24
  denylist skipped `code-reviewer`, `Explore` and `Plan` and checked every other agent
  type by default. That included `claude-code-guide`, which only answers questions and
  could be blocked by drift it cannot fix. Under the sandbox, no subagent can fix
  `skills/`, `rules/` or `hooks/` through Bash either. The matcher is now an allowlist:
  `general-purpose`, `claude`, `learning-doc-writer` and `statusline-setup`. An editing
  agent missing from the list still does not escape the check, because the main
  session's Stop hook runs the same validators at the end of the turn. `fork` is left out
  on purpose. The check covers the whole tree, so any listed agent can be blocked for
  drift the main session has not finished, but a fork is the likeliest case, since it is
  spawned mid-change with the main session's context. When a new agent that can edit
  is added, add it to the matcher too.
- **Secret environment variables are named in managed settings, not here** (2026-09-26).
  The sandbox strips a variable only when `sandbox.credentials.envVars` names it, and a
  token's name can name its project, which in this public repo can be a client's. The two
  project-token entries moved to machine-level managed settings. Deny entries merge across
  every settings scope, so the effect is unchanged: both tokens are absent from a sandboxed
  environment and present outside it, checked both ways. The unpushed commits that carried
  the names were rebuilt before any push. The shell rc still exports both tokens, so
  unsandboxed processes and hooks inherit them. The stronger option, having each consumer
  read the Keychain as brave-search does, was not taken. A new secret variable goes to
  managed settings the same way.
- **This file loads in `~/.claude` sessions, and stays** (2026-09-24). `/context` showed
  it injected as project memory at session start, which contradicted this file's first
  paragraph and README's row, both of which said nothing here loads. Renaming it out of
  the loader's reach was rejected: the cost falls only on sessions that edit this config,
  and those are the sessions that need the decision log. The two sentences were fixed
  instead. *Superseded 2026-10-11:* it also loaded in every session under `~` whose
  project has no `CLAUDE.md`, so the notes moved to `MAINTAINERS.md`; see that entry.
- **The Sonar gate skips a re-run when no fingerprinted input changed** (2026-09-24).
  In an opted-in repo, every Stop re-ran the Maven build and analysis while the branch
  differed from its base in any java file, so a turn that touched only docs paid for a
  full scan. A green run now leaves a fingerprint — the base commit, then the diff and
  untracked files for java sources, poms and the contract schemas `rules/java.md` treats
  as code, then `.sonar-gate`, the gate and the hook — and a Stop that matches it skips
  the scan. The test suite derives the schema list from `rules/java.md`, so a drift
  between the two fails the suite. Resources and `.mvn/` stay out on purpose, because counting them
  would make every config-only turn a Maven build again. Resolved dependencies and the
  server's profile are not in the working tree at all; dependency declarations are, in
  the poms, and those count. Only green runs record the fingerprint, and it is taken
  before the change set is read, so nothing landing later can be recorded as clean.
  The cache would have made one gate flaw permanent, so the gate was fixed first. With
  no task id in the scanner's report, or a server task still unfinished after 300s, it
  read the issues API anyway, which answers from the previous analysis. A stale green
  used to last one Stop; cached, it would have lasted until the next fingerprinted
  change. Both cases now exit 1, which the hook reports as "checks are OFF" and never
  records. The base was a hardcoded `main`, so a `master` repo compared against HEAD and
  never gated committed branch work; it now comes from `origin/HEAD`, then `main`, then
  `master`. No repo carried `.sonar-gate` on that date, so the change waits for the
  first one that opts in. *Superseded in part 2026-11-03:* the key is now the working tree's
  content rather than the base commit and a diff. See that entry.
- **MCP keys leave the session environment, and the servers are pinned** (2026-09-24).
  The shell rc exported the Brave key, and an old launcher script exported it again, so
  every Claude session and each of its Bash subprocesses carried it; `bash-guard.py` can
  only deny the obvious ways to print it. Now a wrapper reads the key from the Keychain
  and runs the server, the pattern fal-ai already used. That takes the key out of the
  sessions' environment, not out of reach: the item answers any process that runs
  `/usr/bin/security`, and any process running as this user can. The wrapper starts the
  server from `/`, because Claude Code starts MCP servers in the session's project
  directory, where the server's dotenv would load that project's `.env`.
  All three `npx` servers ran unpinned — playwright as `@latest`, from an absolute nvm
  path that the next Node upgrade would break. brave-search, the one holding a key, now
  runs from a local install with a lockfile, like fal-ai, so its whole tree is pinned.
  context7 and playwright are pinned on plain `npx`, the top-level package only, and
  launch with `--prefix /`: npx fetches metadata at every start from the registry the
  launch directory's `.npmrc` names, so a project pointing at an unreachable registry
  stopped them starting — a 70s failure, against 1s with the flag. `cd /` would have done
  the same, but it needs a wrapper per server, and `--prefix /` needs none: npm looks for
  the project `.npmrc` at the prefix, without moving the process. (playwright takes its
  workspace and output directory from the client's first MCP root and falls back to its
  working directory only when a client sends none, so `cd /` would not have moved them
  either.) The project-scope
  `.mcp.json` held only a duplicate playwright, so it went, along with its enablement
  keys. Hook commands in `settings.json` now use `~/.claude/…`,
  because the absolute paths named the account and would break for any other user. That
  relies on shell form: an exec-form hook (`args`) runs without a shell, so `~` would
  stay literal, and a hook that cannot start is a non-blocking error — a guard would
  fail open.
- **The retired agents' memories were triaged, not abandoned** (2026-09-24). Since the
  09-09 retirement, 41 memory files had loaded nowhere. Each lesson went where it has to
  load:
  - Java conventions and verification discipline into `rules/java.md`, about 30 lines.
  - Placement rules into `hexagonal-ddd-java` and `java-observability`.
  - Two lines into `rules/shell.md` and one into `rules/frontend.md`.
  - Three cross-project preferences into CLAUDE.md.
  - Project-bound lessons into the (untracked) project memories.
  - One review lens into the reviewer's own memory.

  Covered and stale ones were deleted: restore on evidence, from an archive outside this
  repo. Simon settled two conflicts:
  - **AAA markers:** see the comment-doctrine entry.
  - **The service floor:** controllers never touch repositories, and reference-data CRUD
    is `controller → service → repository` with no ports. The skills had said "flat
    controller → repository", and a retired memory contradicted them.

  The migration had also dropped a qualifier: prose is out of scope for the delegated
  skill dimensions, not for review. Load-bearing docs go through `code-reviewer` again.
- **claude.ai plugin sync is off in Claude Code; the connector policy is private**
  (2026-09-24). Nine plugins enabled on the claude.ai account synced into every session:
  91 skills and about 80 MCP servers. The skill listing is capped at 1% of the context
  window, so it overflowed and cut descriptions starting with the least-used skills,
  including the Anthropic document skills. In a Java repo, Skills cost 9.9k of the 33.2k
  tokens at session start. `syncClaudeAiPlugins: false` keeps them on claude.ai and in
  Cowork; synced *skills* (`syncClaudeAiSkills`) stay on. The claude.ai connectors stay
  available, but ask rules on their outbound, hard-to-undo tools and one denied connector
  live in machine-level managed settings, never in this public repo. There are 28 ask
  rules as of 2026-09-26, up from 9, re-derived from the connectors' tool lists that day.
- **Rules load by repo type at SessionStart** (2026-09-24). The open question — does a
  path-scoped rule fire when a file is read through Bash? — was answered from the
  transcripts, and the answer was no:
  - Only the Read tool triggers a load. Two sessions made eight Edit/Write calls each on
    `.java` files and never got the rule.
  - Auto mode reads through `cat` and `sed`. After the architect's retirement,
    `rules/java.md` reached 3 of 7 Java-editing main sessions. The self-review loop it
    prescribes ran in 2 of those 3 and in 0 of the other 4 (5 of 9 before the retirement).
  - Of the loads that did happen, 37 of 40 landed in subagents, whose context never
    reaches the main session.

  `hooks/session-rules.sh` now injects `java.md` or `frontend.md` when the repo is Java
  or React/Next, which is deterministic and costs nothing elsewhere. The `paths:`
  frontmatter stays as a fallback. *Amended 2026-10-22:* on 2.1.307, an Edit, a Write or a
  single-file Bash read also loads a path-scoped rule. Before that, those loads were
  intermittent. Each one adds a second copy beside the injection. See that entry.

  Rejected alternatives:
  - The rules back in CLAUDE.md: every session pays for them.
  - A skill: model-invoked, the same non-determinism.

  `shell.md` lost its `paths:` and loads everywhere (~770 tokens), because scripts appear
  in any repo. A "read this first" pointer would have been as unreliable as a skill.
  `hooks/log-instructions.sh` logs every load, so step 9 of the fix plan measures the
  change instead of assuming it.
- **The reviewer's read-only contract is a hook, not a promise** (2026-09-24).
  `memory: user` auto-enables Write and Edit, so "read-only on the repo" was held by the
  prompt alone. `hooks/reviewer-guard.py` runs from the reviewer's own frontmatter, and
  only while it does:
  - Edit/Write land only in its memory directory or scratch.
  - `git` is allowlisted rather than blocklisted, so an alias or a rare write verb is
    denied by default.
  - In-place edits, editors, `eval`, `sh -c`, write-capable `gh`, file-mutating commands,
    and redirects or `tee` outside scratch are denied.

  It fails closed. Test runners and builds still pass, because the prompt's
  `git status` invariant covers their side effects. `SubagentStop` now skips
  `code-reviewer`, `Explore` and `Plan`: a read-only agent cannot fix README drift, so
  blocking it up to eight times achieved nothing. *Superseded 2026-09-27:* the matcher is
  now an allowlist of editing agents, forks excepted; see that entry.
- **`bash-guard.py` judges each command segment, pinned by a fixture table**
  (2026-09-24). An audit ran 66 commands through the old guard and 25 got the wrong
  answer. A template name anywhere in a command (`.env.example`) exempted all of it, so
  `diff .env.example .env` read the real file unasked; `+ref` and `:ref` pushes and
  `rm -r .` passed; and joined lines produced false denials (`rm -rf build`, then
  `cd ..` on the next line). Now lines and `; && || |` split segments, templates are
  exempt per match, deny beats ask, and `scripts/test_hooks.py` pins both directions.
  The shebang is `/usr/bin/python3`: `env python3` resolved to a pyenv shim that fails
  in any repo pinning an uninstalled interpreter, so the guard was silently off there.
  Out of reach by design: a secret read that names no file (`grep -r KEY .`) — the
  sandbox trial owns that.
- **The architect layer is retired** (2026-09-09). `java-backend-architect` became
  `rules/java.md`, a path-scoped rule that loads only when a Java file is read;
  `script-engineer` became `rules/shell.md`; `discovery-analyst` became the manually
  invoked `scoping` skill; the two frontend agents were deleted outright. Evidence over
  the preceding month: 67 `code-reviewer` spawns, 3 `learning-doc-writer`, 1
  `java-backend-architect`, 0 for the other four — while seven agent descriptions cost
  ~3,170 words in every session's startup context, and Java skills were being loaded
  from main sessions rather than from the architect. `hooks/validate-agent-contracts.sh`
  went with them: it existed to police architect↔reviewer coupling that no longer has
  two sides. Recover any of them from tag `pre-best-practices-2026-09-07`.
  *Measured 2026-09-24:* the retirement was due for review after two weeks. A transcript
  audit over 2026-09-09 to 09-24 stood in for the weekly snapshots first planned. The
  retirement stands. What came back was loading, not agents: the SessionStart rule
  injection and the memory triage, both above.
- **Three architect stances restored into `rules/java.md`** (2026-09-09, same day).
  The first cut of the rule kept the stack conventions and the verification protocol but
  dropped what the architect prompt had owned outright rather than delegated to a skill:
  the contract-first mandate, modular-monolith-by-default, and the non-functional priority
  ordering with its review-scope rule. No skill carries them, so they were simply gone.
  Restored on Simon's call. The rule's `paths:` grew to cover `.avsc`, `.avdl`, `.proto`
  and OpenAPI YAML at the same time — a rule stating that a schema change *is* a code
  change cannot fire from a `**/*.java` scope, because the file being edited is the
  schema. 36 → 93 lines, against the architect's 424.
- **`rules/frontend.md` added; `code-reviewer` gains a frontend lens** (2026-09-09).
  The first pass retired both frontend agents with no replacement, on 0 spawns in the
  audit window — but 0 spawns meant "has not come up lately", not "will not". Restored on
  Simon's call: `frontend-architect`'s owned standards became a path-scoped rule, and
  `frontend-code-reviewer`'s six review dimensions became a **frontend lens** in
  `code-reviewer.md`, mirroring the standalone-script lens already there. Without that
  second half the rule would tell a session what to build while the only surviving
  reviewer judged a `.tsx` diff by backend axes. 658 agent lines → 161 rule lines plus a
  43-line lens.
- **The calibration tier taxonomy is shared vocabulary**, not an enforced contract:
  *throwaway / internal tool / production service / critical financial system*. It
  originates in `code-reviewer` ("Calibrate your bar") and is emitted by the `scoping`
  skill, so a project's business tier flows into review calibration during the build.
  Reword it in one place and the other stops speaking the same language.
- **Fetch-only spawns take Sonnet; judgment spawns never do** (2026-08-13). A sub-agent
  that opens an already-identified source and reports what it says is retrieval. Anything
  that judges — a reviewer above all — is the opposite job: out of its depth, a reviewer
  does not return "unsure", it returns a confident ✅, and it is the last gate before work
  ships.
- **Comments default to none in generated code** (2026-08-11). The rule lives in
  `CLAUDE.md` § Code comments at user scope, and `code-reviewer` carries the matching
  **Comment noise** bullet in its code-level layer — which is what makes the review
  enforce it rather than merely assert it. Keep both halves: doctrine alone and breaches
  ship unopposed; reviewer bullet alone and nobody was told the rule they are judged on.
  The fix was structural — `skills/hexagonal-module-bootstrap` had carried 119
  explanatory comment lines inside its Java fences, so copying a template meant copying
  its comment density. *Amended 2026-09-24:* test phase markers (`// Arrange`,
  `// Act`, `// Assert`, `// Act + Assert`) are the one always-on exception. They were
  Simon's convention all along, but they were recorded only in the retired architect's
  memory, so the 08-11 cleanup stripped them from the templates too. Both halves carry
  the exception now, and the templates' 23 test methods are marked again. Simon also
  settled one carve-out: a repo whose tests already label phases with comments in another
  vocabulary (`// given` / `// when` / `// then`) keeps its vocabulary. Spacing and
  BDD-named APIs do not count.
- **Reviewers hold conditional memory-write access** (2026-07-08, superseding the
  memory-file half of a 2026-04-23 read-only rule). The April rule conflated "don't
  modify the reviewed artifact" — still absolute — with "don't keep your own notebook",
  which froze the reviewer's learning loop. The risk it actually guarded against stays
  blocked by the loop-context ban above.

## Known open questions

- **The reviewer guard does not inspect commands after `do` or `then`** (2026-12-19, re-probed
  during the memory consolidation). `for r in a; do gh api repos/o/$r; done` passes, though a
  bare `gh api` is denied. The reviewer's memory calls it a gap, not a permission;
  `scripts/test_hooks.py` has no row for it. *Left open by Simon on 2026-12-20, for now.*
- **Three prompt-audit flags wait for the owner** (2026-12-10, from the `/doctor
  prompt-audit` run in the decision log).
  - `learning-doc-writer` § Length and depth gives a single concept ~150 lines, then
    200–400 lines with "under 200, you're probably skipping" something. Both lines date from
    6d1ca33, so history cannot say which one holds.
  - `quiz` step 1 confirms a match found by topic, then confirms every resolved file, even a
    path the user typed. Both lines date from 8919f1e.
  - `learning-doc-writer` says WebFetch returns "unable to read" on a PDF. In CLI 2.1.341
    the web-fetch agent's description says WebFetch saves a binary response, such as a PDF,
    to a local file. One WebFetch on a PDF URL would settle it.
- **Known limits of the Sonar gate after PersonalFinance step 0.8b0b** (2026-10-12), left by the
  owner's decision to stop that step after two review passes. *Accepted as they are, the same day:
  the owner closed the gate's hardening for good, since it lists nearly every finding and more
  passes cost more than they find. Do not reopen them without the owner asking.*
  - A `@SuppressWarnings` line passes as justified when a string literal on it holds `//`
    (`@SuppressWarnings("java:S1075") static final String URL = "https://example.com";`): the
    reason check finds the URL's `//`. It is reported to the user, not silent, and it predates the
    step. The fix: a `//` only after the well-formed annotation, or the helper reading the comment.
  - `scripts/SuppressionAnnotations.java` needs JDK 16 or later from PATH, run in the repository,
    so a `.java-version` there picks the JDK. When it fails, the whole gate is OFF for the turn, and
    the message gives no cause: its stderr is not shown.
  - Regenerated jOOQ code lists every changed file in the systemMessage, truncated at 9500
    characters; grouping by excluded root and header would read better.
  - Changed Java outside `src/main|test/java` is neither required to be analysed nor flagged; a
    `pom.xml` that is no module (a test fixture) would be refused as not analysed; `.jav` files,
    which sonar-java reads, are outside the hook's file set.
  - Configuration outside the repository still reaches the scans: `bin/mvn` sources
    `~/.mavenrc` and `/etc/mavenrc` after the gate's `env -u` (`MAVEN_SKIP_RC` would stop it), and
    `npx` re-exports `~/.npmrc` keys. User-level configuration was recorded as the owner's in 0.8b0;
    `api/ce/task`'s scanner context could check every channel at once, unconfirmed on 26.8.
  - Whether sonar-java reads a NOSONAR spelled with `\u` escapes in a comment was not measured;
    the hook refuses every printable-ASCII escape in Java either way.

- **Index flags hide a file from the Sonar gate** (2026-09-30).
  `git update-index --assume-unchanged` or `--skip-worktree` on a pom or a java file
  takes it out of `git diff --name-only`. The file then drops out of the trigger, the
  suppression audit and the scan alike. This predates the pom audit. A cheap guard would
  refuse, or warn, when `git ls-files -v` shows a lowercase tag or `S` on a gated path.
  *Partly answered 2026-11-03:* both caches' keys now read the working tree through an empty
  index. Under `scope = project` a flagged edit re-scans and reaches the result. Under
  `scope = changed` it re-scans only alongside another change and is still missing from
  `--files`. Under both, the trigger, `--indexed` and the suppression audit still skip the file.
- **A commit on the base branch leaves the Sonar gate's view** (2026-09-30). In a repo with
  no remote, where work lands directly on `main`, the fork point is `HEAD`. A mid-turn
  commit therefore takes a red file out of the diff, and the gate never looks at it again.
  Nothing guards this. Sessions commit only when asked, and PersonalFinance's steps run
  the gate before committing. *Answered 2026-10-11 for repos that set `scope = project` in
  `.sonar-gate`:* the base commit is in the fingerprint and the whole project is counted, so a
  commit cannot take a finding out of view. Under `scope = changed` it still can. *Since
  2026-11-03* the key is the working tree's content rather than the base commit, which keeps this
  answer: a commit changes no content, and a red result is never recorded.
- **Test-running discipline**: the reviewer can run tests, but the invoking session is
  responsible for green tests before invocation. Whether the reviewer re-runs them is
  non-deterministic. Acceptable; revisit if review latency becomes a concern.
- *Answered 2026-09-24 — see the decision log:* path-scoped rules do not fire on a
  Bash read, nor on Edit/Write; only the Read tool triggers them.
- *Answered 2026-09-27, CLI 2.1.283:* a resumed session carries one copy of each
  injected rule, not two. `session-rules.sh` runs again with `source: "resume"`, but the
  resume writes no second injection record to the transcript. The resumed turn's prompt
  was 35 tokens larger than the first turn's: the first reply plus the second prompt. A
  second copy of the Java rule would have added about 2k. Which copy survives, the
  original or the fresh one, was not measured. Either way the hook needs no resume guard,
  since a guard that dropped the fresh copy could leave none.
