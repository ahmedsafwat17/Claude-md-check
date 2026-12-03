# claudemd-check

A small, dependency-free linter for `CLAUDE.md` files, the project instruction
file that [Claude Code](https://www.anthropic.com/claude-code) reads at the start of a session.

A `CLAUDE.md` that is too long, points at files that no longer exist, or has a
key pasted into it makes Claude less useful or leaks a secret. This tool catches
those problems in a second.

## What it checks

| Code | Level | Meaning |
|------|-------|---------|
| `empty` | error | File has no content |
| `secret` | error | Looks like an API key, token or password |
| `too-long` | warning | More than 200 lines (wastes context) |
| `no-headings` | warning | No `#` headings |
| `placeholder` | warning | `TODO`, `FIXME`, `TBD` left in |
| `missing-path` | warning | A `` `path/file.ext` `` or `@path` reference that does not exist |
| `duplicate` | info | Same long line appears twice |

Paths inside fenced code blocks are not checked.

## Install and use

Needs Python 3.8 or newer. No other packages.

```bash
git clone https://github.com/ahmedsafwat17/Claude-md-check
cd Claude-md-check
pip install .

claudemd-check                 # checks ./CLAUDE.md
claudemd-check path/to/repo    # checks path/to/repo/CLAUDE.md
claudemd-check CLAUDE.md --json
claudemd-check --strict        # warnings also fail (good for CI)
```

Without installing: `python -m claudemd_check examples/CLAUDE.md`

Exit code is `0` when clean and `1` when there is an error (or a warning with `--strict`).

## Example

```
$ claudemd-check examples/CLAUDE.md
claudemd-check 0.1.0: examples/CLAUDE.md
  WARN    line 5    [missing-path] Referenced path not found: src/main.py
  WARN    line 6    [missing-path] Referenced path not found: config/settings.toml
  INFO    line 10   [duplicate] Same line as line 9.
  WARN    line 11   [placeholder] Placeholder text left in the file.
  ERROR   line 14   [secret] Possible secret or API key. Remove it and rotate it.
1 error(s), 3 warning(s), 1 note(s)
```

## Develop

```bash
python -m unittest discover -s tests -v
```

## Honest status

This is a new project (version 0.1.0). It was written with the help of an AI
assistant (Claude) and then reviewed and tested. It is small on purpose. The
checks are simple pattern checks, so expect false positives and misses. It is
not an official Anthropic tool and has no connection to Anthropic.

Ideas for contributors: more checks (for example vague instructions), support for
nested `CLAUDE.md` files, a pre-commit hook, a GitHub Action. Issues and pull requests are welcome.

## License

MIT, see [LICENSE](LICENSE). Replace the name in the license with yours before publishing.
