# Commands

Recipes behind the **literal** command rules in [SKILL.md](SKILL.md#commands). The
examples use `curl`, `jq` and `psql`; format whichever tools the preferred list names
the same way.

## Pretty-printing JSON

Pretty-print JSON so the output, and the report, is readable:

- Body only: `curl -s … | jq .`
- Body + status code: `curl -s -w '\n%{http_code}\n' … | jq -Rr 'fromjson? // .'`.
  Each JSON line is pretty-printed, and the status line and non-JSON bodies (HTML
  error pages) pass through unchanged.
- Status only: `curl -s -o /dev/null -w '%{http_code}' …` (nothing to pretty-print).
- JSON from `kubectl`: `-o json | jq '<filter>'`, picking only the fields that prove
  the result.
- Keep output short enough to cite: filter with `jq` to the fields that matter.

## Worked examples

A request over several lines (short ones such as `curl -s <url> | jq .` can stay on
one line):

```bash
curl -s -w '\n%{http_code}\n' \
  -X POST http://localhost:8099/v1/transfers \
  -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: qa-pay123-t1-20261112' \
  -d '{"from":"acc_qa_1","to":"acc_qa_2","amount":1500}' \
  | jq -Rr 'fromjson? // .'
```

SQL in a heredoc, one clause per line (`select`, `from`, `where`, `and`, `order by`):

```bash
psql "$DB_URL" <<'SQL'
select id, amount, idempotency_key, state
  from transfers
 where idempotency_key = 'qa-pay123-t1-20261112';
SQL
```

## Async behaviour: `poll` or a loop

Choose per test, and say which one it uses in the plan:

- **`poll`** when the test waits for a state: a scheduler job, a listener, delayed
  processing. `poll(command, until, interval=20, max_attempts=10)` runs a read
  command until its output matches the `until` regex. Size `interval × max_attempts`
  to the longest wait you'd accept, and write it in the plan as the expected outcome
  ("PROCESSED within 3 min").

  ```text
  poll(command="curl -s https://api.staging.example.com/v1/batches/276 | jq '{id, status}'",
       until='"status": "PROCESSED"', interval=20, max_attempts=9)
  ```
- **A loop in `exec`** when the iteration itself is the test, e.g. submit N requests
  and find where a rate limit kicks in. A loop is one entry, on one line or several.

  ```bash
  for i in {1..12}; do
    curl -s -o /dev/null -w '%{http_code}\n' \
      -H "Authorization: Bearer $TOKEN" \
      https://api.staging.example.com/v1/quotes
  done
  ```

A `poll` or loop that runs a dangerous command goes through the danger review with
its repeat count.

## Loading credentials

By default the user loads credentials before the first test, e.g. by typing
`source <env file>` in the pane. When the user asks, you may run `source <path>`
yourself through `exec`: only the path is recorded. Load them only in ways that keep
the value out of the command and its output (so never `export TOKEN=eyJ…` or
`cat <env file>`).
