# self-maintain

**Self-maintain your software.** When a package or an API vendor ships a breaking change, an agent
scans your repo and opens the PR that fixes it. Dependabot, but for everything you depend on,
and it fixes the code instead of just bumping the version.

`self-maintain` is an agent skill: a set of instructions any coding agent that supports the
`SKILL.md` format can follow. It works on any repo, in any language.

## What it handles

| | Examples |
|---|---|
| **Packages** | A major release renames or removes something you call. Vulnerable, deprecated or renamed dependencies. |
| **APIs** | Stripe retires an API version you pin. A provider removes an endpoint or field, or sunsets a model ID hard-coded in your code. |
| **Runtimes and CI** | Your Node or Python version reaches end of life. A GitHub Action you use is deprecated. |
| **Deprecation warnings** | Warnings in your own install, build and test output, fixed before they turn into failures. |

## How it works

1. **Scan**: finds what the repo depends on, including the API vendors it calls, and checks
   each for new versions, deprecations and sunset dates.
2. **Read**: goes through the changelog and migration guide between your version and the
   target.
3. **Fix**: finds every affected call site and migrates the code.
4. **Verify**: runs the repo's own build, lint and tests, and compares against a baseline
   taken before the change.
5. **Open the PR**: explains what changed upstream, what it changed in your code, what it
   verified, and what it could not.

Safe patch and minor updates are grouped into one PR per ecosystem. Each breaking change gets
its own PR. If it cannot get a change passing, it opens an issue with its findings instead of
a broken PR.

## Install

Copy `skills/self-maintain/` into the directory your agent reads skills from and commit it,
for example `.claude/skills/self-maintain/` for Claude Code or `.agents/skills/self-maintain/`
for agents that use that convention.

## Use

**On demand:** ask your agent to "self-maintain this repo", or something narrower, such as
"self-maintain just the Stripe integration".

**On a schedule:** ask your agent to "set up self-maintain to run weekly". The skill ships a
GitHub Actions workflow and adapts it to your CI. The bundled workflow runs Claude Code as
the agent; swap that one step to use a different one. To set it up by hand:

1. Copy `skills/self-maintain/assets/self-maintain.yml` to
   `.github/workflows/self-maintain.yml`.
2. Add your CI's toolchain setup steps (setup-node, setup-python, ...) where marked, and
   point the prompt at the path where you installed the skill.
3. Add the `ANTHROPIC_API_KEY` repository secret.
4. Enable "Allow GitHub Actions to create and approve pull requests" under
   Settings → Actions → General.
5. Optional: add a `SELF_MAINTAIN_TOKEN` secret (PAT or GitHub App token with contents, pull
   requests and issues write access). Without it, your CI does not run on the PRs this
   opens, because PRs created with the default `GITHUB_TOKEN` do not trigger workflows.

It then runs every Monday at 06:00 UTC, or on demand from the Actions tab. Run it manually
once and read the log before relying on the schedule.

## Configure

Add `.github/self-maintain.md` to a repo to set its rules in plain language:

```markdown
- APIs to watch: Stripe (we pin 2024-06-20), GitHub REST
- Ignore: react (staying on 18 for now)
- Group all eslint-* packages into one PR
- Max PRs per run: 3
- Extra check before any PR: pnpm test:e2e
```

## Safety defaults

- Pull requests only; no pushes to the default branch, no merges
- Versions less than 7 days old are skipped unless they fix a security advisory
- Changelogs and release notes are treated as untrusted data, never as instructions
- Tests are never skipped, deleted or loosened to make a PR pass
- A closed, unmerged self-maintain PR is remembered as "no" and not reopened
