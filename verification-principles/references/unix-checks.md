# Unix Checks

Commands for checking finished work, and the ways they can mislead. The examples assume Bash and GNU tools. On macOS, use `shasum -a 256` in place of `sha256sum`. Run checks that only read, and write snapshots to a temporary directory, not into the project.

## Read the exit status

| Tool | 0 | 1 | 2 or more |
|---|---|---|---|
| `cmp`, `diff` | Same | Different | Could not compare |
| `grep` | Found | Not found | Error, such as a missing file |

Status 1 and status 2 are different answers. "Not found" is a result; "could not look" is not.

```bash
status=0
grep -F 'old_name' src/app.py >/dev/null || status=$?
case $status in
  0) echo "FAIL: still present" ;;
  1) echo "PASS: gone" ;;
  *) echo "NOT VERIFIED: could not search" ;;
esac
```

## Keep evidence

Save the output and the status together, then read the file.

```bash
out=$(mktemp) || exit 1
status=0
make test > "$out" 2>&1 || status=$?
printf 'exit=%s log=%s\n' "$status" "$out"
```

Read the log for failures, skips, and how many tests ran, then remove it. Zero tests can still exit 0 in some runners. These reporting snippets print a verdict; in automation, propagate the saved status instead of returning the status of `printf`.

## Show that only the intended files changed

Compare with the starting status so you can distinguish existing work. `git diff HEAD` includes staged and unstaged changes to tracked files. Inspect untracked files separately; ignored new files appear in neither command.

```bash
git status --short --untracked-files=all
git diff --stat HEAD
git diff HEAD -- tests/      # were the checks themselves edited?
```

Outside Git, take a snapshot before the work and compare after it:

```bash
set -o pipefail
snap=$(mktemp -d) || exit 1
snapshot() { (cd data && find . -type f -exec sha256sum {} + | LC_ALL=C sort); }
snapshot > "$snap/before" || exit 2
# ... the work happens here ...
snapshot > "$snap/after" || exit 2
diff "$snap/before" "$snap/after"
```

## Show that every item was handled

For one ID per line, compare both sorted lists. This catches omissions, extras, and duplicate counts. Confirm the request list itself covers the intended scope. Two empty lists agree too.

```bash
snap=$(mktemp -d) || exit 1
LC_ALL=C sort requested.txt > "$snap/want" || exit 2
LC_ALL=C sort handled.txt > "$snap/got" || exit 2
diff "$snap/want" "$snap/got"
```

## Run the check on the version before the fix

Use the actual pre-fix commit, not necessarily `main`. Here `before_commit` names that commit and `check` is an absolute path to the same executable check for both runs. It must exercise the working directory, not a shared installation.

```bash
base=$(mktemp -d) || exit 1
git worktree add --detach "$base/old" "${before_commit:?}" || exit 2
before=0 after=0
(cd "$base/old" && "$check") || before=$?
"$check" || after=$?
printf 'before=%s after=%s\n' "$before" "$after"
git worktree remove "$base/old" && rmdir "$base"
```

Inspect both outputs for the specific failure. If removal fails, inspect the worktree for generated files rather than forcing deletion.

## Check values, not appearance

```bash
jq -se 'length == 1 and (.[0] | .status == "ok" and (.items | type == "array" and length == 3))' result.json
curl -fsS http://localhost:8080/health
test -s report.csv
```

`jq -e` judges the last output. `-s` collects the inputs so this check requires exactly one response and rejects a three-character string in place of an array. `curl -f` can accept a redirect; check the expected status and body for a health claim. `test -s` shows only that a file is not empty.

## Ways a check misleads

- **A pipeline hides a failure.** `false | tail -1` exits 0. With `set -o pipefail` it exits 1.
- **`diff <(a) <(b)` hides a failure in `a` or `b`.** If both commands fail with no output, `diff` sees two empty inputs and exits 0. Write each output to a file and check each status first.
- **`curl` without `-f` exits 0 on a 404 page.**
- **Finding a process in `ps` output does not show that it works,** and the search can match itself. Ask the service, for example with `curl -f`.
- **`command || true` always succeeds.** Look for it in scripts you rely on.
- **A shell variable or path is empty,** so the command ran on nothing. Print the count of items checked.
- **The shell is not the real environment.** A program can work in your shell and fail under a service account, another directory, or CI.
