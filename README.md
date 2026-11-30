# self-maintain

A Claude Code skill that keeps a repo up to date on its own. Like Dependabot, except it does
the part after the version bump: it reads what changed upstream, migrates your code, runs
your checks, and opens a pull request that explains what it did.

It scans four things:

- **Packages**: outdated, vulnerable, deprecated or renamed dependencies
- **Deprecation warnings** from your own install, build and test output
- **Runtimes and CI**: end-of-life language versions and outdated GitHub Actions
- **External APIs**: sunset dates and removed endpoints, fields or model IDs your code uses

Safe patch and minor updates are grouped into one PR per ecosystem. Each breaking change gets
its own PR with the migration. If it cannot get a change green, it opens an issue with its
findings instead of a broken PR. It never pushes to your default branch and never merges.

## Install

Copy `skills/self-maintain/` into your repo at `.claude/skills/self-maintain/` and commit it.

## Use

**On demand:** run `/self-maintain` in Claude Code, or ask for something narrower, such as
"self-maintain just the Stripe SDK".

**On a schedule (GitHub Action):** ask Claude Code to "set up self-maintain to run weekly".
The skill installs its bundled workflow and adapts it to your CI. To do it by hand:

1. Copy `.claude/skills/self-maintain/assets/self-maintain.yml` to
   `.github/workflows/self-maintain.yml`.
2. Add your CI's toolchain setup steps (setup-node, setup-python, ...) where marked.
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
- Ignore: react (staying on 18 for now)
- Group all eslint-* packages into one PR
- Max PRs per run: 3
- Extra check before any PR: pnpm test:e2e
- APIs to watch: Stripe (we pin 2024-06-20), GitHub REST
```

## Safety defaults

- Pull requests only; no pushes to the default branch, no merges
- Versions less than 7 days old are skipped unless they fix a security advisory
- Changelogs and release notes are treated as untrusted data, never as instructions
- Tests are never skipped, deleted or loosened to make a PR pass
- A closed, unmerged self-maintain PR is remembered as "no" and not reopened
