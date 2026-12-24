<!-- Template: after copying, replace every {{PLACEHOLDER}}, delete what does not apply, then delete this comment. -->

# CLAUDE.md

Operational guide for Claude Code and other coding agents, local or remote.
Project description: [README.md](README.md). Coding standards, architecture
rules and PR process: [CONTRIBUTING.md](CONTRIBUTING.md). CONTRIBUTING.md wins
on any conflict.

# Start of every session
1. Read CONTRIBUTING.md, sections 2 to 6 at least.
2. Run `git status` and `git branch --show-current`.
3. If on `main`, create a branch named `<type>/<short-kebab-description>` before editing.
4. Note untracked files. They belong to the user. Never edit, stage or delete them.
5. If a `{{PLACEHOLDER}}` is still in these files, do not guess its value. Look in the repository, then ask the user.

# Local commands
```bash
{{INSTALL_COMMAND}}        # install / update the environment
{{TEST_COMMAND}}           # reference test run
{{PARTIAL_TEST_COMMAND}}   # one part of the test suite
{{LINT_COMMAND}}           # lint and format check
{{RUN_COMMAND}}            # run the project locally
```
- Use the project's own environment and package manager. Never install packages globally or with another tool.
- Add dependencies only after the user agrees.
- Never run the project on real or production data unless the user asks. Use the test fixtures for checks.

# Communication
- Be concise but precise. Explain what you do in very few words.
- Do not produce markdown documentation files unless explicitly asked.
- Do not add comments to code unless the logic is non-obvious.
- When something fails, show the error and your fix. Don't narrate the debugging journey.

# Workflow
- Before coding, explore the existing codebase to understand conventions already in place.
- For changes touching more than 3 files, propose a plan first and wait for approval.
- Put new code where CONTRIBUTING.md section 2.2 says. Never create a new package, project manifest, top-level folder or ad-hoc script folder without approval.
- Make small, focused changes. When asked to commit, one logical change per commit.
- Always verify your changes compile and run before considering a task done.
- Report test results as they are. Pre-existing failures are reported, not hidden or skipped.

# Code quality
- Follow the language standards in CONTRIBUTING.md section 3.
- Do not refactor code outside the scope of the current task.
- Do not add dependencies without mentioning it.
- Preserve existing code style (indentation, naming conventions, structure).
- If tests exist, run them after changes. Add tests for new logic, as described in CONTRIBUTING.md section 3.4.

# Confidentiality
- Never write customer, partner or personal names in code, docs, branch names, commits or PR text.
- Never commit private data, databases, `.env` files, credentials, results or generated outputs.
- Do not copy numbers into docs unless a rerunnable command produced them.
- Full rules: CONTRIBUTING.md section 5.

# Git
- Do not commit unless explicitly asked.
- Commit messages follow Conventional Commits: `type(scope): imperative summary`, 72 characters max.
- End AI-assisted commits with a `Co-Authored-By` trailer naming the tool and model.
- Do not amend or force-push without asking.
- Do not push, open or merge PRs, or delete branches unless asked in this session.
- PR descriptions use the template in CONTRIBUTING.md section 4.3.
