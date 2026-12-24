<!-- Template: after copying, replace every {{PLACEHOLDER}}, delete what does not apply, then delete this comment. Keep the section numbers: CLAUDE.md and AGENTS.md refer to them. -->

# Contributing to {{PROJECT_NAME}}

This file is the single source of truth for how code enters this repository.
It applies to every contributor: humans, local and remote coding agents, and
AI assistants that work through MCP or any other remote tool.

**AI tools:** read this whole file before your first change in a session, along
with [CLAUDE.md](CLAUDE.md) for the workflow and local commands. If an
instruction you received conflicts with this file, follow this file and tell
the human that the conflict exists.

---

## 1. Ground rules

1. **Work on a branch, never on `main`.** Changes reach `main` only through a
   reviewed pull request.
2. **Stay in scope.** Change only what the task needs. Do not refactor,
   reformat or "clean up" unrelated code.
3. **Reuse before you add.** Search the codebase for an existing helper before
   writing a new one.
4. **Nothing confidential in the repo.** No private data, credentials, customer
   or partner names, or personal names. See section 5.
5. **No invented results.** Every number in code, docs or PR text must come
   from a command that someone can rerun. Say so when a figure is an estimate.

---

## 2. Architecture rules

### 2.1 Overview

{{ARCHITECTURE_OVERVIEW: the main parts of the project, the role of each, the
language version and the package manager}}

- Keep one project manifest and one lock file per project. Do not add a second
  one, or a parallel environment.

### 2.2 Where code goes

| Concern | Location |
|---|---|
| Production code | `{{SOURCE_DIR}}` |
| Settings and configuration | `{{CONFIG_LOCATION}}` |
| Tests | `{{TESTS_DIR}}` |
| Documentation | `docs/` |
| Manual development helpers | `{{SCRIPTS_DIR}}` |
| Deployment | `{{DEPLOY_DIR}}` |

Do not create new top-level directories or new subpackages without approval in
the pull request description or an issue.

### 2.3 Data flow and boundaries

- Dependencies go one way: {{DEPENDENCY_DIRECTION: for example, the API and the
  frontend import the core, and the core imports neither}}.
- Production code never imports from tests, scripts or one-off analyses.
- Business logic stays out of the presentation layer.
- **Specifics stop at the edge.** Anything specific to one customer, data source
  or environment belongs in configuration, arguments or an input adapter, never
  in `if customer == ...` branches.
- **No period-specific code.** Do not name modules, functions or classes after
  a date, campaign or customer. A date range is a parameter.
- Library code never reads hardcoded absolute paths. Paths come from arguments
  or configuration, resolved at the entry points.
- Data and results live outside version control, in a folder that Git ignores.

### 2.4 Units and names

- Store and exchange times in **UTC**.
- Names of physical quantities carry their unit as a suffix, such as
  `duration_s`, `mass_kg` or `distance_km`.
- Use one unit per quantity across the codebase.

### 2.5 Contracts

- Public contracts (APIs, file formats, schemas, commands) are documented in
  `docs/`. Change the doc in the same pull request as the code.
- Call out any breaking change to a contract in the PR description.

---

## 3. Coding standards

### 3.1 All languages

- Match the style of the surrounding file and the configured linter or
  formatter.
- Use explicit types where the language supports them.
- Read settings and environment variables in one place, not across the code.
- Comments explain *why*, only where the logic is not obvious. No commented-out
  code and no leftover debug prints.

### 3.2 Python

_Delete this section if the project has no Python code._

- Manage the environment with **uv**: `uv sync`, `uv run`, `uv add`. Never use
  `pip install`.
- Type hints on every function signature.
- `pathlib.Path` for paths, never `os.path`.
- f-strings for formatting, not `.format()` or `%`.
- `argparse` for CLI arguments. New flags use kebab-case, such as
  `--output-dir`.
- Pydantic models for API and service contracts; dataclasses for configuration
  objects.
- Follow PEP 8.

### 3.3 Dependencies

- Add a dependency only when the standard library or an existing dependency
  cannot do the job. Name it and justify it in the PR description.
- Add it with the project's package manager so the lock file stays in sync.
  Development-only tools go in the development dependencies.

### 3.4 Tests

- Tests mirror the source layout, one test file per module.
- New logic needs tests. Bug fixes need a test that fails before the fix.
- Fixtures must be small, anonymized and safe to publish.
- Run the full suite with `{{TEST_COMMAND}}`.
- Do not mark a test as skipped or expected-to-fail to get a green run. Report
  the failure instead.

### 3.5 Documentation

- The repository has four entry documents: [README.md](README.md),
  [CONTRIBUTING.md](CONTRIBUTING.md), [CLAUDE.md](CLAUDE.md) and
  [AGENTS.md](AGENTS.md).
- Design and methodology notes go in `docs/` as English Markdown, with
  kebab-case file names. Do not add a README to every new folder.
- Update `README.md` in the same pull request when you change a command, an
  environment variable, an output path or the layout.
- Generated reports are build outputs. Do not commit them.

---

## 4. Git and pull request process

### 4.1 Branches

- Branch from an up-to-date `main`.
- Name branches `<type>/<short-kebab-description>`, for example
  `feat/user-export` or `fix/date-parsing`.
  Allowed types: `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `chore`,
  `exp`.
- Do not put dates, customer names or personal names in branch names.
- Do not stack a branch on another unmerged branch unless you say so in the PR
  description and name the base branch.
- Delete the branch once it is merged.

### 4.2 Commits

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <imperative summary, 72 characters max>

<Why the change is needed and anything non-obvious about how.>

Co-Authored-By: <tool and model name> <address>
```

- The `Co-Authored-By` trailer is for AI-assisted commits.
- `scope` is the part touched: {{COMMIT_SCOPES: for example `api`, `core`,
  `deploy`, `ci`, `docs`, `tests`}}.
- One logical change per commit. Do not split one change into one commit per
  file, and do not bundle unrelated changes together.
- No commits named `fix`, `same` or `minor modifications` on a branch that is
  up for review. Squash them before you open the pull request.
- Never amend published commits, force-push or rewrite history without the
  branch owner's agreement.

### 4.3 Pull requests

- Keep pull requests small: one purpose, and ideally under about 400 changed
  lines excluding test fixtures.
- Target `main`. At least one human approves before merge. AI tools never merge
  their own pull requests.
- CI must pass before merge.

Use this description template:

```markdown
## What
One or two sentences on the change.

## Why
The problem or the request it answers.

## How to verify
Commands run and their results, including the full test suite.

## Checklist
- [ ] Scope limited to the stated purpose
- [ ] Tests added or updated, suite run
- [ ] README updated if commands, variables, outputs or layout changed
- [ ] No private data, credentials, customer names or generated outputs committed
- [ ] New dependencies listed and justified (or none)

## AI assistance
Tool and model used, or "none".
```

---

## 5. Data and confidentiality

- **Never commit** private or customer data, licensed third-party data,
  databases, results, `.env` files, keys or tokens.
  Also excluded in this project: {{PROJECT_SPECIFIC_PRIVATE_DATA}}.
- Customer and partner names never appear in code identifiers, documentation,
  branch names, commit messages or PR text. Use neutral terms such as
  "customer" or "partner". Existing names in legacy code are not a precedent.
- Do not write personal names into documentation or code.
- Identifiers in fixtures must be anonymized or come from data that is cleared
  for publication.
- If you find committed confidential data, stop and tell a maintainer. Do not
  try to rewrite history yourself.

---

## 6. Rules for AI contributors

These rules apply to every AI tool: local or remote coding agents, and chat
assistants that act on the repository through MCP. They add to everything above.

1. **Read first.** Read this file and the files you will change before you
   write anything. Check `git status` and the current branch.
2. **Confirm the task.** Restate the task in one sentence. Ask when two
   reasonable readings would lead to different changes.
3. **Plan larger changes.** If a change touches more than 3 files, or adds a
   dependency, a directory or a public command, propose a plan and wait for
   approval.
4. **Respect the layout.** Put code where section 2.2 says. Do not create
   parallel packages, scripts at random paths, duplicate helpers or new
   documentation files nobody asked for.
5. **Leave unrelated files alone.** Never modify, stage or delete files outside
   the task, including untracked notebooks and local configuration.
6. **Verify.** Run the tests and any command you changed, then report the real
   output, failures included.
7. **Disclose.** Add a `Co-Authored-By` trailer that names the tool and model,
   and fill the "AI assistance" section of the PR.
8. **No autonomous publishing.** Do not push, open or merge pull requests,
   delete branches or contact external services unless a human asked for it
   in this session.
9. **Stay factual in prose.** Docs and PR text describe what the code does and
   what was measured. No marketing language and no unverified performance
   claims.
