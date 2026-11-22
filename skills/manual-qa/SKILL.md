---
name: manual-qa
description: Manually test a PR or ticket on dev or staging the way a person would — real endpoints, real database, real logs. Reads the change, plans the tests with a danger review, waits for your approval, then runs them in a tmux session you can watch and renders a QA report as proof. Needs the qa-bot MCP server.
argument-hint: "[PR or ticket] [staging|dev]"
disable-model-invocation: true
---

# Manual QA

Gray-box testing: read the code to know what to test and how to trigger it, then
exercise the running system from outside, through the qa-bot tools. Every command runs
in a tmux pane the user can watch and type in; the tool records it and renders the
report. You plan, run and judge. You never write evidence yourself.

**Production is never a target.** Only dev or staging. The tool refuses production
contexts too, but never try to work around a refusal.

## Arguments

All optional:

- **Target**: a PR (number or URL), or a named feature (a ticket id or a description).
  Neither given → the PR of the current branch. No PR there → ask.
- **Environment**: `staging` (default) or `dev`.
- **Base URL, credentials, input files**: anything missing is asked for in the plan,
  not up front.

## 1. Understand (read-only)

Read-only commands only in this phase (cluster reads, `select`, HTTP `GET`s with no
side effects).

### Tools

Call `preferred_tools(dir)` with the planned session folder (e.g.
`./qa/<ticket>-<YYYYMMDD>-<HHMM>` in the repo) and plan with those tools: they say which command
to use for HTTP, DB reads, auth, cluster checks, tickets, PRs and deploys in this
project. If none are configured for a job, use what the repo and the env clearly
support, and say so in the plan.

### The change

- **PR target**: read the PR description and the diff with the configured PR tool. If
  the description embeds images or attachments (e.g. earlier QA evidence), read them
  too: they show what was already tested and how.
- **Named feature** (a ticket or a description, no PR): find the code that implements
  it (search the repo, the git log, the ticket's links), then confirm that code is in
  the build the env runs (below).
- Read the linked ticket when one exists, with the configured ticket tool.
- Read the service's code: endpoints, request shapes, feature flags, DB tables, and
  which process does any async work (app, worker, scheduler). The repo is the source
  of truth for endpoints.

### The deployed build

- Find the image tag or commit the env runs, for the app and for any worker or
  scheduler deployment the change touches, e.g.
  `kubectl get deploy <svc> -o jsonpath='{.spec.template.spec.containers[0].image}'`.
- PR target: compare it with the PR head. If the PR isn't deployed, or the env is
  behind by commits that touch application code, **the deploy becomes a plan
  prerequisite**: write the deploy command with the configured deploy tool and put it
  through the danger review like any other dangerous command. Don't stop.
- Once any deploy has rolled out, check the deployed build again right before the
  first test call.

### Behaviours

Name the behaviours the change adds or touches (endpoints, state transitions, jobs,
validations, limits, flags), and the closest existing behaviour as the regression
candidate. Understanding is done when every behaviour has:

- how to trigger it;
- how to observe it (API response, log line, DB row);
- whether it is enabled on the env (feature flags, config);
- the concrete test data it will use (ids, accounts).

## 2. Plan

Pick as many tests as the behaviours from step 1 need; there is no fixed count. Cover
at least the happy path, the riskiest edge case, and a regression check on the nearest
existing behaviour.

- **One representative input per test.** Leave combinations to unit and integration
  tests. Size inputs to the behaviour: big enough to cross a limit, no bigger.
- An **idempotency check** resubmits the same key and the same payload after a first
  submit that succeeded.
- Behaviour that can't be triggered from outside (it needs a code change, a fault
  injection, a credential you don't have) is listed as **skipped**, with the reason.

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
- **Credentials needed**: the shell variables the test reads (e.g. `$TOKEN`, `$DB_URL`),
  or "none".
- **Exact commands** it will run, with literal values: full URL, ids, payloads,
  idempotency keys, so a reviewer can read the command and rerun it. The only exception
  is credentials, which are always shell variables (see [Credentials](#credentials)). No
  other variables. Use the preferred tool for each job. The examples below use `curl`,
  `jq` and `psql`; apply the same formatting to whichever tools the list names.
- Write each command following [COMMANDS.md](COMMANDS.md): pretty-printed JSON,
  one flag per line, SQL in a heredoc, loops.

### Async behaviour: `poll` or a loop

When a test waits for a state or repeats a request, choose `poll` or a loop as
described in [COMMANDS.md](COMMANDS.md#async-behaviour-poll-or-a-loop), and say which
one each test uses in the plan.

### Credentials

Tokens, JWTs, passwords, API keys and DB credentials are **never typed literally**.
Anything typed into the pane ends up in `session.log`, the index, the report and the
evidence images. Reference credentials as shell variables (`$TOKEN`, `$JWT`, `$DB_URL`)
and leave everything else literal.

```bash
curl -s \
  -H "Authorization: Bearer $TOKEN" \
  https://api.staging.example.com/v1/transfers/tr_qa_1 \
  | jq .
```

- **Loading them into the pane**: see [COMMANDS.md](COMMANDS.md#loading-credentials).
- **Never print a credential**: no `echo $TOKEN`, `env`, `printenv`, `set -x`, or
  `curl -v` with auth headers. To check that a variable is set, use a check that doesn't
  print the value, e.g. `test -n "$TOKEN" && echo TOKEN set`.
- Loop variables and other shell control flow are not values and are not covered by
  this rule.

## 3. Danger review

Label every command **read-only** or **dangerous**.

Follow [DANGER-REVIEW.md](DANGER-REVIEW.md): what counts as dangerous, the highlighted
**⚠️ Dangerous commands: approval required** section the plan shows, and surgical SQL
writes.


## 4. Approval gate

**Stop.** Show the plan and the danger review, then wait for the user to explicitly
approve it. Don't run anything except the read-only commands from step 1 before that.
If you need to change, add or reorder commands after approval, show the change and get
approval again. The user's own commands in the pane need no approval.

## 5. Execute

1. `open_session(name, dir)`: use e.g. `name="pay-123"` and a fresh folder named
   with the date and the local hour and minute it starts, like
   `./qa/pay-123-20261113-1909`, so reruns on the same day don't collide. Give the user the `tmux attach` command it returns, then
   **wait** until they say they've attached (or that they don't want to watch) before
   the first `exec`. Commands finish in milliseconds, so without this pause the whole
   run is over before anyone can attach.
2. Start with a context check, e.g. `kubectl config current-context`.
   If the plan has a deploy prerequisite, run it now, wait for the rollout, and check
   the deployed build again. Don't start testing until it matches the target.
3. Run each approved command with `exec`. Note the entry id (`#N`) of every result;
   verdicts cite them. Line numbers in `exec` output are the ones you cite.
4. If `exec` (or `poll`) returns:
   - **BUSY**: the user is typing or a command is running. Don't type over them. Wait,
     `peek`, or ask.
   - **TIMEOUT**: `peek` to see progress; `interrupt` if it hangs. Never retry a
     dangerous command blindly.
   - **NO_START**: the command was typed but the shell never reported it starting.
     `peek` to see what the pane shows; tell the user rather than retyping it.
   - A refusal (hard limit, production, forbidden SQL): don't try to get around it.
     Report it and adjust the plan with the user.
   - From `poll`: **exhausted** means the state wasn't reached in time, which is a
     result: judge it, don't extend the poll on your own. **busy**, **timeout**,
     **no_start** or **interrupted** stopped the poll early: find out why before
     polling again.
5. If the user runs commands in the pane, they are recorded as manual entries. You may
   cite them.
6. `close_session(keep_tmux=true)` when done, so the user can still scroll the pane
   (recording has stopped). Tell them to end it with `tmux kill-session -t <name>`.

## 6. Verdicts

Write the verdicts for every planned test: `pass`, `fail` or `skipped` (with the
reason in `note`). Each non-skipped test cites at least one log entry. Use line ranges
for long output.

Write them in the shape and by the rules in [VERDICTS.md](VERDICTS.md).


## 7. Report

Call `render_report(verdicts)`. If it returns warnings about the verdicts, fix the
verdicts and render again until none are left. Warnings starting "Log anomaly" or
"Manual entries no verdict cites" are about the log itself (forged or stray markers,
`exec` calls with no markers, commands typed in the pane that no test cites): they
can't be fixed through verdicts. Don't hide them by citing entries that don't support
a test; list them for the user in your chat reply.

For image evidence see [VERDICTS.md](VERDICTS.md#image-evidence). Then reply in chat with the report path, the
pass/fail summary, any side effects left in the env (created rows, messages), and
anything that needs a follow-up.