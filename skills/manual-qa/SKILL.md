---
name: manual-qa
description: Manually test a PR or ticket on dev/staging and produce a QA report as proof.
argument-hint: "[PR or ticket] [staging|dev]"
disable-model-invocation: true
---

# Manual QA

**Gray-box** testing: read the code to know what to test and how to trigger it, then
exercise the running system from outside, through the qa-bot tools. Every command runs
in a tmux pane the user can watch and type in; the tool records each one as an entry
and renders the report from those entries. You plan, run and judge; the evidence is
always the recorded entries.

**Dev or staging only; production is never a target.** The tool refuses production
contexts too. When it refuses, report the refusal and adjust the plan with the user.

## Arguments

All optional:

- **Target**: a PR (number or URL), or a named feature (a ticket id or a description).
  Neither given → the PR of the current branch. No PR there → ask.
- **Environment**: `staging` (default) or `dev`.
- **Base URL, credentials, input files**: ask for anything missing in the plan.

## 1. Understand (read-only)

Run only read-only commands in this phase: cluster reads, `select`, HTTP `GET`s with
no side effects.

### Tools

Call `preferred_tools(dir)` with the planned session folder and plan with those tools:
they say which command to use for HTTP, DB reads, auth, cluster checks, tickets, PRs
and deploys in this project. For a job with no configured tool, use what the repo and
the env clearly support, and say so in the plan.

### The change

- **PR target**: read the PR description and the diff with the configured PR tool. If
  the description embeds images or attachments (e.g. earlier QA evidence), read them
  too: they show what was already tested and how.
- **Named feature** (a ticket or a description, no PR): find the code that implements
  it (search the repo, the git log, the ticket's links), then confirm that code is in
  the build the env runs (below).
- Read the linked ticket when one exists, with the configured ticket tool.
- Read the target repo's `GLOSSARY.md` and name behaviours, tests and findings in its
  terms.
- Read the service's code: endpoints, request shapes, feature flags, DB tables, and
  which process does any async work (app, worker, scheduler). The repo is the source
  of truth for endpoints.

### The deployed build

- Find the image tag or commit the env runs, for the app and for any worker or
  scheduler deployment the change touches, e.g.
  `kubectl get deploy <svc> -o jsonpath='{.spec.template.spec.containers[0].image}'`.
- PR target: compare it with the PR head. If the PR isn't deployed, or the env is
  behind by commits that touch application code, **the deploy becomes a plan
  prerequisite**: write the deploy command with the configured deploy tool, put it
  through the danger review, and carry on planning.
- Once any deploy has rolled out, check the deployed build again right before the
  first test call.

### Behaviours

Name the behaviours the target adds or touches (endpoints, state transitions, jobs,
validations, limits, flags), and the closest existing behaviour as the regression
candidate. Understanding is done when every behaviour has:

- how to trigger it;
- how to observe it (API response, log line, DB row);
- whether it is enabled on the env (feature flags, config);
- the concrete test data it will use (ids, accounts).

## 2. Plan

Pick as many tests as the behaviours need. Cover at least the happy path, the riskiest
edge case, and the regression candidate.

- **One representative input per test.** Leave combinations to unit and integration
  tests. Size inputs to the behaviour: just big enough to cross a limit.
- Created entities get **unique ids / idempotency keys** (e.g. `qa-pay123-t1-<date>`)
  so reruns don't collide.
- An **idempotency check** resubmits the same key and the same payload after a first
  submit that succeeded.
- A behaviour that can only be triggered from inside (it needs a code change, a fault
  injection, a credential you don't have) gets a **skipped** test, with the reason.

### Plan header

Start the plan with:

- **Target**, **env**, **deployed build**, and whether the build matches the target.
- **Prerequisites** (e.g. a deploy, a flag to turn on), each one a command that goes
  through the danger review.
- **Credentials needed**: every variable across all tests, e.g.
  `$TOKEN (admin API token), $DB_URL (read-only DB URL)`, so the user knows what to load
  before approving.
- **Skipped tests**, with the reason.
- **Side effects** the run leaves on the env (created rows, messages, jobs).
- **Missing inputs** (base URL, credentials, ids, files), asked for in one message.

### Tests

For each test, write:

- **Goal**: one line.
- **Input**: payload or file (save it as `<dir>/inputs/<test>.json`).
- **Expected outcome**: concrete and checkable (status codes, row counts, log lines).
- **Credentials needed**: the shell variables the test reads, or "none".
- **Commands**: the exact commands it will run, using the preferred tool for each job,
  and whether it waits with `poll` or repeats with a loop.

The plan is done when every behaviour from step 1 maps to at least one test or a
skipped test, and every command is labelled read-only or dangerous (step 3).

### Commands

Commands are **literal**: the command itself is the proof, so a reviewer can read it
and rerun it.

- Full URL, ids, payloads and idempotency keys are written out. Credentials are the
  one exception: always shell variables (below). Loop variables (`$i`) are control
  flow, so they are fine too.
- One flag, header or argument per line, each line ending in ` \`, continuations
  indented two spaces, a pipe at the start of its own line.
- SQL goes in one heredoc, one clause per line, columns listed.

The recipes (pretty-printing JSON, `poll` or a loop for async behaviour, worked
examples) are in [COMMANDS.md](COMMANDS.md).

### Credentials

Every command, and everything it prints, lands in `session.log`, the index, the
report and the evidence images. So a credential (token, JWT, password, API key, DB
URL) is always a shell variable (`$TOKEN`, `$JWT`, `$DB_URL`) and its value stays out
of every command and every output:

- Check that a variable is set with a test that prints only its name:
  `test -n "$TOKEN" && echo TOKEN set`. Never print a credential: no `echo $TOKEN`,
  `env`, `printenv`, `set -x`, or `curl -v` with auth headers.
- Load credentials into the pane as described in
  [COMMANDS.md](COMMANDS.md#loading-credentials).

## 3. Danger review

Label every command **read-only** or **dangerous**, and write the highlighted
**⚠️ Dangerous commands: approval required** section, following
[DANGER-REVIEW.md](DANGER-REVIEW.md). Every SQL write is **surgical**.

## 4. Approval gate

**Stop.** Show the plan and the danger review, then wait for the user to explicitly
approve it. Until then, run only the read-only commands from step 1. Any change,
addition or reordering of commands after approval goes back to the user for approval.
The user's own commands in the pane need no approval.

## 5. Execute

1. `open_session(name, dir)` with a fresh folder under `./qa/` in the repo. Give the
   user the `tmux attach` command it returns, then **wait** until they say they've
   attached (or that they don't want to watch) before the first `exec`. Commands
   finish in milliseconds, so without this pause the whole run is over before anyone
   can attach.
2. Start with a context check, e.g. `kubectl config current-context`. If the plan has
   a deploy prerequisite, run it now, wait for the rollout, and check the deployed
   build again. Start testing once it matches the target.
3. Run each approved command with `exec` (or `poll`). Note the entry id (`#N`) of every
   result and the line numbers in its output: evidence items cite them.
4. On each outcome:
   - **BUSY**: leave the pane to the user. Wait, `peek`, or ask.
   - **TIMEOUT**: `peek` to see progress; `interrupt` if it hangs. Before rerunning a
     dangerous command, check what the first run changed.
   - **NO_START**: `peek` to see what the pane shows, and tell the user.
   - **A refusal** (hard limit, production, forbidden SQL): report it and adjust the
     plan with the user.
   - **exhausted** (`poll`): the state wasn't reached in time. That is a result: judge
     it as it stands. **busy**, **timeout**, **no_start** or **interrupted** stopped the
     poll group early: find out why before polling again.
5. Commands the user runs in the pane are recorded as manual entries. You may cite
   them.
6. Execution is done when every approved command has an entry id (`#N`) or a recorded
   reason it didn't run. Then `close_session(keep_tmux=true)`, so the user can still scroll the pane
   (recording has stopped). Tell them to end it with `tmux kill-session -t <name>`.

## 6. Verdicts

Write a verdict for every planned test: `pass`, `fail` or `skipped` (with the reason
in `note`). Every non-skipped test cites at least one entry as an evidence item. Follow
[VERDICTS.md](VERDICTS.md) for the shape and the rules.

## 7. Report

Call `render_report(verdicts)`. Fix the verdicts and render again until no verdict
warnings are left. Log warnings stay as they are: cite only entries that support a
test, and list the log warnings for the user in your chat reply.

For image evidence see [VERDICTS.md](VERDICTS.md#image-evidence). Then reply in chat
with the report path, the pass/fail summary, any side effects left on the env (created
rows, messages), and anything that needs a follow-up.
