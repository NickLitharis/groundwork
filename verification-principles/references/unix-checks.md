# Unix Checks

Commands for checking finished work, and the ways they can mislead. The examples assume Bash and GNU tools. On macOS, use `shasum -a 256` in place of `sha256sum`. Run checks that only read, and write snapshots to a temporary directory, not into the project.

## Read the exit status

| Tool | 0 | 1 | 2 or more |
|---|---|---|---|
| `cmp`, `diff` | Same | Different | Could not compare |
| `grep` | Found | Not found | Error, such as a missing file |

Status 1 and status 2 are different answers. "Not found" is a result; "could not look" is not.

```bash
grep -q 'old_name' src/app.py
case $? in
  0) echo "FAIL: still present" ;;
  1) echo "PASS: gone" ;;
  *) echo "NOT VERIFIED: could not search" ;;
esac
```

## Keep evidence

Save the output and the status together, then read the file.

```bash
out=$(mktemp)
make test > "$out" 2>&1
echo "exit=$?"
tail -n 20 "$out"
```

Look in the output for how many tests ran. Zero tests can still exit 0 in some runners.

## Show that only the intended files changed

In a Git repository, `git status --short` also lists new files, which `git diff` does not. Ignored files appear in neither.

```bash
git status --short
git diff --stat
git diff -- tests/      # were the checks themselves edited?
```

Outside Git, take a snapshot before the work and compare after it:

```bash
snap=$(mktemp -d)
(cd data && find . -type f -exec sha256sum {} + | sort -k 2) > "$snap/before"
# ... the work happens here ...
(cd data && find . -type f -exec sha256sum {} + | sort -k 2) > "$snap/after"
diff "$snap/before" "$snap/after"
```

## Show that every item was handled

`comm` needs both lists sorted the same way. This prints what was requested but not done; empty output means nothing is missing.

```bash
LC_ALL=C sort requested.txt > "$snap/want"
LC_ALL=C sort handled.txt > "$snap/got"
LC_ALL=C comm -23 "$snap/want" "$snap/got"
wc -l "$snap/want" "$snap/got"
```

## Run the check on the version before the fix

A separate worktree leaves the current work alone. The check should fail there and pass here.

```bash
base=$(mktemp -d)
git worktree add --detach "$base/old" main
(cd "$base/old" && ./check.sh); echo "before: exit=$?"
./check.sh; echo "after: exit=$?"
git worktree remove "$base/old"
```

If the check is new, copy it into the old worktree first, then remove the worktree with `--force`.

## Check values, not appearance

```bash
jq -e '.status == "ok" and (.items | length) == 3' result.json
curl -fsS http://localhost:8080/health
test -s report.csv
```

`jq -e` exits nonzero when the result is false or null. `test -s` shows only that a file is not empty.

## Ways a check misleads

- **A pipeline hides a failure.** `false | tail -1` exits 0. With `set -o pipefail` it exits 1.
- **`diff <(a) <(b)` hides a failure in `a` or `b`.** If both commands fail with no output, `diff` sees two empty inputs and exits 0. Write each output to a file and check each status first.
- **`curl` without `-f` exits 0 on a 404 page.**
- **Finding a process in `ps` output does not show that it works,** and the search can match itself. Ask the service, for example with `curl -f`.
- **`command || true` always succeeds.** Look for it in scripts you rely on.
- **A shell variable or path is empty,** so the command ran on nothing. Print the count of items checked.
- **The shell is not the real environment.** A program can work in your shell and fail under a service account, another directory, or CI.
