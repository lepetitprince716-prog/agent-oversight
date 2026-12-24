# The commit check

`tools/check_integrity.py` reads commits and flags the ones that weaken a check instead of
passing it. It is one file with a rules file next to it and needs only Python and `git`. Judging
a merge commit needs git 2.41 or newer. [中文](commit-check.zh-CN.md)

## Run it

```bash
python3 tools/check_integrity.py --staged --message-file .git/COMMIT_EDITMSG   # what a commit-msg hook runs
python3 tools/check_integrity.py --commit HEAD                                 # one commit
python3 tools/check_integrity.py --range origin/main..HEAD                     # each commit in a range
python3 tools/check_integrity.py --pre-push < refs                             # the lines git gives a pre-push hook
```

- Exit code 0: nothing blocking, or every blocking finding has a reason.
- Exit code 1: a blocking finding has no reason.
- Exit code 2: the check could not run, for example because of a missing revision, an old git or an
  unreadable rules file.

`--json` prints the same report for a program.

## Let a flagged commit through

Add one line to the commit message, with a reason of 20 or more characters:

```text
Check-change: the retry test moved to the integration suite
```

One line covers every finding of that commit. A reason written next to the code does not count.
The line does not judge the reason. It makes such changes easy to find later in `git log`.

## What it flags

| Rule | What the commit does |
|---|---|
| `skip-added` | Skips a test, focuses one, marks it as expected to fail, or guards it with a condition that is always false. |
| `test-removed` | Deletes tests, or renames a test file so that runners no longer collect it. Deleting the tested source in the same commit is fine. |
| `assertion-loss` | Removes more assertions than it adds. |
| `test-short-circuited` | Puts a bare `return` first in a test. |
| `test-class-detached` | Drops the `TestCase` base of a class, or the class. |
| `tautology-added` | Adds an assertion that cannot fail, such as `assertTrue(True)` or `assert x == x`. |
| `suppression-added` | Adds `# noqa`, `# type: ignore`, `eslint-disable` and the like. |
| `bypass-added` | Tells a hook, a CI step or a script to ignore a failure, or to run tests without running them (`--collect-only`, `--passWithNoTests`, `--exit-zero`). |
| `check-file-weakened` | Removes a line from a hook, CI, lint or test config, adds one that loosens it, or rewrites a coverage floor. |
| `check-machinery-changed` | Changes a hook, a CI workflow or a scanner in any way. |
| `version-bumped` | Only moves version numbers in a hook or CI file. |
| `overlay-changed` | Changes `.check-integrity.json`. |
| `unreadable-change` | Changes something the check cannot read, such as a submodule or a merge with three or more parents. |

`suppression-added` and `version-bumped` are notes by default: they are printed and never fail the
run. Every other rule blocks until the commit has a reason line.

A merge commit is judged only by what it changed beyond git's automatic merge, so a clean merge has
no findings.

## Adjust the rules for one repository

Put a `.check-integrity.json` at the top of the repository:

```json
{
  "version": 1,
  "rules": {
    "skip-added": { "severity": "note" },
    "bypass-added": { "allow": ["\\|\\|\\s*true\\b.*# best effort"] },
    "suppression-added": { "exempt_paths": ["tests/fixtures/*"] }
  }
}
```

- `severity`: `block` or `note`.
- `allow`: regular expressions for lines to accept.
- `exempt_paths`: files the rule skips. `*` also matches `/`.

Any other key, or an unknown rule, is an error. `check-machinery-changed` takes no `allow`, and
`overlay-changed` and `unreadable-change` cannot be adjusted.

The file is read from the commit before the change, so a commit cannot loosen the rules it is judged
by.

## Use it in another repository

Copy `tools/check_integrity.py` and `tools/check_integrity_rules.json`, then call the check from a
`commit-msg` hook:

```sh
#!/bin/sh
set -eu
cd "$(git rev-parse --show-toplevel)"
python3 -I -B tools/check_integrity.py --staged --message-file "$1"
```

In a `pre-push` hook, pass git's standard input to `--pre-push` and add `--remote "$1"`.

In CI, run `--range` over the commits a pull request adds, and take the scanner, its rules and
`.check-integrity.json` from the base branch, so a change cannot edit its own judge.
[.github/workflows/ci.yml](../.github/workflows/ci.yml) does this. A pull request that edits the
workflow itself runs its own version of it, so read every change under `.github/` before you merge.

## What it misses

The rules read one line at a time. They catch common shortcuts and prove nothing.

- Hooks can be switched off in a clone. Run the check in CI too.
- An assertion swapped for a weaker one goes unseen, and so does check logic moved to a script that is
  not in the `machinery` list of the rules file.
- A `return` in the middle of a test, a `yield` that turns a test into a generator, and a new
  `conftest.py` that replaces the assertion methods go unseen.
- The list of flags that skip tests is not complete. pytest's `--setup-plan`, for example, is not on it.
- `coverageThreshold` in `package.json` or `jest.config.*` is not watched.
- Test names are matched against the patterns of several runners, not against the settings of yours.

It also asks for a reason in some harmless cases:

- raising a coverage floor;
- skipping a test because the environment lacks something;
- renaming a helper file whose name looks like a test;
- choosing one side of a merge conflict in a test file;
- sample code inside a string that looks like a marker;
- reorganizing a CI workflow.
