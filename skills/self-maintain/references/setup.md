# Setting up self-maintain in a repo

Follow this when a user asks you to install self-maintain, or to make it run on a schedule.
The goal is that the user asks once and ends up with a working scheduled run, having done by
hand only the things that genuinely need them: choosing how to pay for the model, entering a
secret, and approving changes to repo settings.

Do everything else yourself. Do not hand the user a list of manual steps you could have run.

## 1. Look before changing anything

Work out and tell the user in a few lines:

- The repo and its default branch (`gh repo view --json nameWithOwner,defaultBranchRef`), and
  whether you can administer it (`viewerPermission`). Without admin rights you cannot change
  settings or secrets; say so up front and continue with the parts you can do.
- Where this agent reads skills from in the repo (`.claude/skills/`, `.agents/skills/`, or
  the agent's own convention). Use the directory that already exists; ask only if there are
  several or none.
- How CI sets up its toolchain: read `.github/workflows/` for setup actions, versions,
  package manager, caches and service containers.
- Whether Dependabot or Renovate is already configured, since that changes what self-maintain
  should focus on.
- Whether a self-maintain workflow already exists. If so, update it instead of adding one.

## 2. Ask the two questions only the user can answer

Ask them together, before making changes:

1. **How should scheduled runs pay for the model?** The bundled workflow runs Claude Code.
   Options: an Anthropic API key (`ANTHROPIC_API_KEY`), a Claude subscription token
   (`CLAUDE_CODE_OAUTH_TOKEN`, created with `claude setup-token`), or a different agent the
   user already runs in CI, in which case replace the agent step with that agent's action
   and keep the rest of the workflow.
2. **When should it run?** Default: weekly, Monday 06:00 UTC.

## 3. Add the files, as a pull request

On a branch named `self-maintain/setup`:

1. Put the skill in the repo's skills directory. The CI runner only sees what is committed,
   so a copy in the user's home directory is not enough. If the skill is not on disk, fetch
   it from `https://github.com/ahmadbilaldev/self-maintain` (`skills/self-maintain/`).
2. Copy `assets/self-maintain.yml` to `.github/workflows/self-maintain.yml`, then adapt it:
   - add the toolchain setup steps from the repo's CI where the template marks the spot,
     with the same versions, so the run installs, builds and tests the way CI does;
   - point the prompt at the path where the skill was committed;
   - set the cron schedule;
   - switch the credential input if the user chose the subscription token (the template has
     the line ready, commented out).
3. Add a starter `.github/self-maintain.md` with what you learned in step 1: the API vendors
   the code calls, anything pinned on purpose, and a note if another bot handles routine
   bumps. Keep it short; maintainers will edit it.
4. Check the workflow parses (`actionlint` if available, otherwise a YAML parser).
5. Open the PR. In the body, list what the workflow will do, the repo settings it relies on
   (step 4), and the residual risk: the job runs third-party code alongside a push-capable
   token and the model credential.

Pushing a workflow file needs the `workflow` scope on the user's own credentials. If the
push is rejected for that reason, ask the user to run `gh auth refresh -s workflow` and
retry.

This is the one case where the skill creates a workflow file, and only because the user
asked. In unattended runs the rule against editing workflows, permissions and secrets still
holds.

## 4. Configure the repo

These change how the repo behaves for everyone, so show the user the list and get one
confirmation before applying them. Then apply them yourself with `gh`.

- **Label.** `gh label create self-maintain --description "Opened by self-maintain" --force`.
  No confirmation needed.
- **Let Actions open pull requests.** Read the current setting first and keep its
  `default_workflow_permissions` value unchanged:
  `gh api repos/{owner}/{repo}/actions/permissions/workflow`, then
  `gh api -X PUT repos/{owner}/{repo}/actions/permissions/workflow -f default_workflow_permissions=<current> -F can_approve_pull_request_reviews=true`.
  In an organization this can be locked at the org level; if the call is refused, tell the
  user which org setting to ask for.
- **Default branch protection.** Check for existing protection or rulesets
  (`gh api repos/{owner}/{repo}/branches/<default>/protection`, `gh api repos/{owner}/{repo}/rulesets`).
  If changes already require a pull request, do nothing. If not, explain that the job's
  token can push branches, so this rule is what guarantees nothing lands without review,
  and offer to add a ruleset requiring pull requests on the default branch. Do not add it
  without a clear yes: it changes how every contributor works.
- **The model credential.** Never ask the user to paste a key into the conversation, and do
  not read one from files or the environment. Have the user run the command themselves so
  the value goes straight from their keyboard to GitHub:
  `gh secret set ANTHROPIC_API_KEY` (or `CLAUDE_CODE_OAUTH_TOKEN`). Recommend a dedicated
  key with a spend limit. Confirm afterwards with `gh secret list`, which shows names only.
- **Optional: `SELF_MAINTAIN_TOKEN`.** A fine-grained PAT or GitHub App token with write
  access to Contents, Pull requests, Issues and Workflows. Explain what it buys: CI runs on
  self-maintain PRs (PRs opened with the default token trigger no workflows), and GitHub
  Actions updates arrive as PRs instead of issues. The user creates it and sets it the same
  way as the model credential. Fine to skip at first.

## 5. Prove it works

After the setup PR is merged (the user merges it, not you):

1. Start a run: `gh workflow run self-maintain.yml`, then follow it with `gh run watch`.
2. Read the result. A good first run ends with PRs, issues, or a one-line "nothing to do" in
   the run summary.
3. If it fails, read the log (`gh run view --log-failed`) and fix the cause. Common ones:
   - the agent step cannot authenticate to GitHub: the `github_token` input is missing;
   - `git push` or `gh` is denied: adjust the `--allowedTools` line;
   - install or build fails: the toolchain steps do not match CI;
   - the run stops early: raise `timeout-minutes` or `--max-turns`, or lower the PR cap.
4. Tell the user what the first run produced and when the next one is scheduled.

## What to report at the end

What was installed and where, which settings were changed, what the user still has to do (if
anything), the result of the first run, and how to change the rules
(`.github/self-maintain.md`).
