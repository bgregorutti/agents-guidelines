# agents-guidelines

Generic guidelines that help AI agents and humans contribute to a project in
the same way. Copy them into a repository, then adapt them to it.

| File | Content | To adapt |
|---|---|---|
| [AGENTS.md](AGENTS.md) | Entry point for AI agents: what to read, in which order | Nothing |
| [CLAUDE.md](CLAUDE.md) | Agent workflow, local commands and behavior | Commands |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Architecture, coding standards, Git, pull requests, confidentiality. Wins on any conflict | Project details |

This README is not part of the template. Do not copy it.

## Use in another project

1. Copy all three files together, because they refer to each other. The project
   also needs its own `README.md`.
2. Replace each `{{PLACEHOLDER}}` in `CLAUDE.md` and `CONTRIBUTING.md`, then
   delete the template note on the first line.
3. Delete section 3.2 of `CONTRIBUTING.md` if the project has no Python, but
   keep the other section numbers as they are.
4. Check the result (see below), then commit the files on a branch.

### Copy the files

From the root of the target project, on a new branch. This overwrites files
with the same names: if the project already has some, merge them by hand.

```bash
for f in AGENTS.md CLAUDE.md CONTRIBUTING.md; do
  curl -fsSLO "https://raw.githubusercontent.com/bgregorutti/agents-guidelines/main/$f"
done
```

### Placeholders

| Placeholder | File | Python example |
|---|---|---|
| `INSTALL_COMMAND` | CLAUDE.md | `uv sync` |
| `TEST_COMMAND` | CLAUDE.md, CONTRIBUTING.md | `uv run pytest` |
| `PARTIAL_TEST_COMMAND` | CLAUDE.md | `uv run pytest tests/api -q` |
| `LINT_COMMAND` | CLAUDE.md | `uv run ruff check` |
| `RUN_COMMAND` | CLAUDE.md | `uv run my-project --help` |
| `PROJECT_NAME` | CONTRIBUTING.md | `my-project` |
| `ARCHITECTURE_OVERVIEW` | CONTRIBUTING.md, 2.1 | Main parts, language version, package manager |
| `SOURCE_DIR` | CONTRIBUTING.md, 2.2 | `src/my_project/` |
| `CONFIG_LOCATION` | CONTRIBUTING.md, 2.2 | `src/my_project/config.py` |
| `TESTS_DIR` | CONTRIBUTING.md, 2.2 | `tests/` |
| `SCRIPTS_DIR` | CONTRIBUTING.md, 2.2 | `scripts/` |
| `DEPLOY_DIR` | CONTRIBUTING.md, 2.2 | `deploy/` |
| `DEPENDENCY_DIRECTION` | CONTRIBUTING.md, 2.3 | `api` imports `core`, never the reverse |
| `COMMIT_SCOPES` | CONTRIBUTING.md, 4.2 | `api`, `core`, `ci`, `docs` |
| `PROJECT_SPECIFIC_PRIVATE_DATA` | CONTRIBUTING.md, 5 | Customer exports, trained models |

Delete the lines that do not apply, such as the deployment row.

### Let an agent fill them in

After copying the files, you can give this prompt to an agent in the target
project:

```text
AGENTS.md, CLAUDE.md and CONTRIBUTING.md were just copied from a template.
Adapt them to this repository: replace each {{PLACEHOLDER}} with what you find
in the code, manifests and CI, and run each command before you write it down.
Delete what does not apply and the template note on the first line. Keep the
section numbers. Do not change the other rules. Ask me about anything you
cannot find. Do not commit: show me the changes first.
```

### Check the result

```bash
grep -n '{{' AGENTS.md CLAUDE.md CONTRIBUTING.md
```

Only one line should remain: the rule in `CLAUDE.md` that tells agents not to
guess the value of a `{{PLACEHOLDER}}`. You can delete that rule too.

- Every command in `CLAUDE.md` runs.
- The folders in section 2.2 exist.
- The rules match the project: `main` as the default branch, a CI, one human
  approval per pull request, and the 400-line guideline.
- `.gitignore` covers `.env`, data and generated outputs.

## Keep the copies up to date

Copies do not follow changes made here. To update a project, compare its files
with this repository and carry the changes over by hand, so that its own values
are kept. If a rule improved in a project is useful everywhere, bring it back
here without any project, customer or personal name.
