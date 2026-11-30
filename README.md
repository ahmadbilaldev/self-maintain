<p align="center">
  <img src="assets/icon.svg" width="96" height="96" alt="self-maintain">
</p>

<h1 align="center">self-maintain</h1>

<p align="center">
  <b>Self-maintain your software.</b><br>
  When a package or API vendor ships a breaking change, an agent scans your repo<br>
  and opens the PR that fixes it.
</p>

<p align="center">
  Dependabot, but merge-ready, for your packages and APIs.
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#run-it-on-a-schedule">Schedule it</a> ·
  <a href="#configure">Configure</a>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-3fb950" alt="MIT license"></a>
</p>

---

A version bumper changes a number and leaves you to find out what broke. `self-maintain`
does the part after that: it reads what changed upstream, migrates your code, runs your
checks, and opens a pull request you can merge after one read.

It is an agent skill: plain instructions in the `SKILL.md` format that any coding agent
supporting it can follow. Any repo, any language.

## What it handles

| | |
|---|---|
| **Packages** | A major release renames or removes something you call. Vulnerable, deprecated or renamed dependencies. |
| **APIs** | A vendor retires an API version you pin, removes an endpoint or field, or sunsets a model ID hard-coded in your code. |
| **Runtimes and CI** | Your Node or Python version reaches end of life. A GitHub Action you use is deprecated. |
| **Deprecation warnings** | Warnings in your own install, build and test output, fixed before they turn into failures. |

## What you get

Every pull request follows the same shape, so you know where to look. An illustrative
example, with a made-up vendor:

```markdown
chore(deps): migrate to acme-pay SDK 5 (API version 2026-09)

## What changed
acme-pay: 4.8.1 → 5.2.0. API version 2025-03, which this repo pins, is retired on
2027-01-15.

## Breaking changes that affect this repo
- `charges.create` removed → moved to `payments.create` in src/billing/charge.ts
- `customer.card` field removed → reads `customer.payment_methods[0]` in
  src/billing/customer.ts and its tests

## Verification
- Baseline before the change: passing
- After: build, lint, 214 tests passing
- Not verified: e2e suite (needs live keys)

## Sources
- Changelog, migration guide and deprecation notice, linked
```

## How it works

1. **Scan.** Finds what the repo depends on, including the API vendors it calls, and checks
   each for new versions, deprecations and sunset dates.
2. **Read.** Goes through the changelog and migration guide between your version and the
   target.
3. **Fix.** Finds every affected call site and migrates the code.
4. **Verify.** Runs the repo's own build, lint and tests against a baseline taken before the
   change.
5. **Open the PR.** Says what changed upstream, what it changed in your code, what it
   verified, and what it could not.

Safe patch and minor updates are grouped into one PR per ecosystem. Each breaking change gets
its own. If it cannot get a change passing, it opens an issue with its findings instead of a
broken PR.

## Install

Copy `skills/self-maintain/` into the directory your agent reads skills from, and commit it:

```sh
git clone https://github.com/ahmadbilaldev/self-maintain /tmp/self-maintain
mkdir -p .claude/skills
cp -r /tmp/self-maintain/skills/self-maintain .claude/skills/
```

Use `.agents/skills/` or your agent's own skills directory in place of `.claude/skills/`.

Then ask your agent:

```text
self-maintain this repo
```

or something narrower, such as `self-maintain just the payments integration`.

## Run it on a schedule

Ask your agent to `set up self-maintain to run weekly`. The skill ships a GitHub Actions
workflow and adapts it to your CI. The bundled workflow runs Claude Code as the agent; swap
that one step to use another.

<details>
<summary>Set it up by hand</summary>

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

</details>

It runs every Monday at 06:00 UTC, or on demand from the Actions tab. Run it manually once
and read the log before relying on the schedule.

## Configure

Add `.github/self-maintain.md` to set a repo's rules in plain language:

```markdown
- APIs to watch: Stripe (we pin 2024-06-20), GitHub REST
- Ignore: react (staying on 18 for now)
- Group all eslint-* packages into one PR
- Max PRs per run: 3
- Extra check before any PR: pnpm test:e2e
```

## Safety

- Pull requests only. It never pushes to your default branch and never merges.
- Versions less than 7 days old are skipped unless they fix a security advisory.
- Changelogs and release notes are treated as untrusted data, never as instructions.
- Tests are never skipped, deleted or loosened to make a PR pass.
- A closed, unmerged self-maintain PR is remembered as "no" and not reopened.

## License

[MIT](LICENSE)
