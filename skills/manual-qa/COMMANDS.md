# Commands

How to write the commands in a plan: the recipes behind the core rules in [SKILL.md](SKILL.md#commands).

## Formatting

- **Pretty-print JSON** so the output (and the report) is readable:
  - Body only: `curl -s … | jq .`
  - Body + status code: `curl -s -w '\n%{http_code}\n' … | jq -Rr 'fromjson? // .'`.
    Each JSON line is pretty-printed, and the status line and non-JSON bodies (HTML
    error pages) pass through unchanged.
  - Status only: `curl -s -o /dev/null -w '%{http_code}' …` (nothing to pretty-print).
  - JSON from `kubectl`: `-o json | jq '<filter>'` and pick only the fields that prove
    the result.
  - Keep the output short enough to cite: filter with `jq` instead of dumping large
    documents.
- **Write commands over multiple lines** so they read well in the pane and the report.
  Put one flag, header or argument per line, end each line with ` \`, and indent the
  continuation lines by two spaces. A pipe goes at the start of its own line. Short
  commands (`curl -s <url> | jq .`) can stay on one line.

  ```bash
  curl -s -w '\n%{http_code}\n' \
    -X POST http://localhost:8099/v1/transfers \
    -H 'Content-Type: application/json' \
    -H 'Idempotency-Key: qa-pay123-t1-20261112' \
    -d '{"from":"acc_qa_1","to":"acc_qa_2","amount":1500}' \
    | jq -Rr 'fromjson? // .'
  ```
- **Write SQL over multiple lines** in a heredoc, never in a long `-c '…'`. Put one
  clause per line (`select`, `from`, `where`, `and`, `order by`) and list columns
  explicitly.

  ```bash
  psql "$DB_URL" <<'SQL'
  select id, amount, idempotency_key, state
    from transfers
   where idempotency_key = 'qa-pay123-t1-20261112';
  SQL
  ```
- **Loops** (`for`/`while`/`until … done`) are allowed, on one line or over several.
  Loop variables (`$i`) are control flow, not values, so the literal-values rule
  doesn't cover them. Every other limit still applies inside the loop.
- Anything else multi-line (a newline inside quotes, two heredocs, a heredoc inside a
  loop) is refused by `exec`. Only ` \` continuations, one heredoc and loops are
  allowed.


## Async behaviour: `poll` or a loop

When you design a test, choose how to wait or repeat:

- **`poll`** when the test waits for a state: a scheduler job, a listener, delayed
  processing. `poll(command, until, interval=20, max_attempts=10)` runs a read
  command until its output matches the `until` regex. Each attempt is a recorded
  entry, the group gets an id (`P1`), and the report shows the group as one block
  (first and last attempt). Size `interval × max_attempts` to the longest wait you'd
  accept, and write it in the plan as the expected outcome ("PROCESSED within 3 min").

  ```text
  poll(command="curl -s https://api.staging.example.com/v1/batches/276 | jq '{id, status}'",
       until='"status": "PROCESSED"', interval=20, max_attempts=9)
  ```
- **A loop in `exec`** when the iteration itself is the test, e.g. submit N requests
  and check where a rate limit kicks in. A loop is one entry.

  ```bash
  for i in {1..12}; do
    curl -s -o /dev/null -w '%{http_code}\n' \
      -H "Authorization: Bearer $TOKEN" \
      https://api.staging.example.com/v1/quotes
  done
  ```

The choice is yours; say which one each test uses in the plan. A `poll` or loop that
runs a dangerous command goes through the danger review with its repeat count.
- Created entities get **unique ids / idempotency keys** (e.g. `qa-pay123-t1-<date>`)
  so reruns don't collide.


## Loading credentials

- **Loading them into the pane**: by default the user loads them before the first test
  (e.g. by typing `source <env file>` in the pane). When the user asks, you may run
  `source <path>` yourself through `exec`: only the path is recorded, never the value.
  Never load a credential in a way that puts its value in the command or its output
  (`export TOKEN=eyJ…`, `cat <env file>`).
