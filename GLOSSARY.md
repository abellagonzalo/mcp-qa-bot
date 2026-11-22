# Manual QA

Agent-driven manual testing of a change on dev or staging, recorded in a pane a human can watch, and proven by a report built from that record.

## Planning

**Target**:
The PR or named feature (ticket or description) a QA run tests.
_Avoid_: Subject, scope

**Behaviour**:
One thing the target adds or touches that can be triggered and observed from outside: an endpoint, state transition, job, validation, limit or flag.
_Avoid_: Feature, functionality

**Regression candidate**:
The existing behaviour closest to the target's behaviours, tested to show the change did not break it.

**Test**:
One planned exercise of a behaviour with one representative input and a concrete expected outcome.
_Avoid_: Test case, scenario

**Danger review**:
The labelling of every planned command as read-only or dangerous, with what each dangerous command changes and whether it can be undone.
_Avoid_: Risk review, safety check

**Dangerous command**:
A command that changes state on the environment or reveals a secret.
_Avoid_: Write command, unsafe command

**Approval gate**:
The point where the plan and danger review wait for the user's explicit approval before anything but read-only commands runs.

## Recording

**Session**:
One recorded QA run in a single pane, from open to close.
_Avoid_: Run, recording

**Entry**:
One command line that ran in the session, with its output, exit code and id (`#N`).
_Avoid_: Step, command, log line

**Agent entry**:
An entry the agent ran.

**Manual entry**:
An entry the human typed in the pane.

**Forged entry**:
Marker pairs that appear inside another entry's output rather than at the top level of the log.

**Missing entry**:
A command the agent issued that left no entry in the log.

**Poll group**:
The entries produced by repeating one read command until its output matched or attempts ran out, identified as `P<n>`.
_Avoid_: Retry loop

## Judging

**Verdict**:
The outcome of one test: pass, fail or skipped.
_Avoid_: Result, status

**Check**:
One observable fact a test verified, with its expected and actual value.
_Avoid_: Assertion, expectation

**Evidence item**:
A citation of an entry, line range or poll group that proves a check; shown in the report as a numbered block (E1, E2 …).
_Avoid_: Proof, screenshot, artefact

**Finding**:
Something a reader should act on regardless of verdicts: a surprising behaviour, a risk, or a gap in the ticket.
_Avoid_: Note, issue, observation
