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
     the line ready, commented out);
   - add the repo's exact install, build and test commands to the `--allowedTools` list as
     narrow rules, such as `Bash(npm ci)` and `Bash(npm test)`. The action runs in auto
     mode, where a safety review decides any command no rule covers and broad rules such as
     a bare `Bash` or `Bash(npm:*)` are ignored, so only exact commands are guaranteed to
     run. Do not add rules for `git`: the action handles add, commit and push through its
     own guarded commands.
   - leave both actions pinned to the commits in the template. If you update a pin, use a
     release at least 7 days old and keep the version comment beside it.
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
- **Default branch protection.** Check what applies to the default branch with
  `gh api repos/{owner}/{repo}/rules/branches/<default>` (rulesets) and
  `gh api repos/{owner}/{repo}/branches/<default>/protection` (classic protection; a 404
  means none). What is needed is a pull request with at least one approving review.
  Requiring a pull request with zero approvals is not enough: the job's token can open a
  PR and merge it. If the rule is missing or has zero approvals, explain that this is what
  guarantees a person reviews every change, and offer to add a ruleset. Do not add it
  without a clear yes: it changes how every contributor works, and a solo maintainer may
  need a bypass for their own PRs.
- **The model credential.** Never ask the user to paste a key into the conversation, and do
  not read one from files or the environment. Have the user run the command themselves so
  the value goes straight from their keyboard to GitHub:
  `gh secret set ANTHROPIC_API_KEY` (or `CLAUDE_CODE_OAUTH_TOKEN`). Recommend a dedicated
  API key with a spend limit, and say why: the job runs third-party code that can read the
  credential, and a subscription token is long-lived with no spend limit. Confirm
  afterwards with `gh secret list`, which shows names only.
- **Optional: `SELF_MAINTAIN_TOKEN`.** Do not set this up by default; describe it and let
  the user decide. It is a token with write access to Contents, Pull requests, Issues and
  Workflows, used in place of the default one. What it buys: CI runs on self-maintain PRs
  (PRs opened with the default token trigger no workflows), and GitHub Actions updates
  arrive as PRs instead of issues. What it costs:
  - a token that can write workflow files can add a workflow that reads every secret in
    the repo, from any branch, which default-branch protection does not prevent;
  - a personal access token does not expire with the job, so recommend a GitHub App
    installation token instead;
  - the job then holds two identities, and one could approve a PR the other opened. If
    the user adds the token, reduce the workflow's `permissions:` to `contents: read`.
  The user creates the token and sets it the same way as the model credential.

## 5. Prove it works

After the setup PR is merged (the user merges it, not you):

1. Start a run: `gh workflow run self-maintain.yml`, then follow it with `gh run watch`.
2. Read the result. A good first run ends with PRs, issues, or a one-line "nothing to do" in
   the run summary.
3. If it fails, read the log (`gh run view --log-failed`) and fix the cause. Common ones:
   - the agent step cannot authenticate to GitHub: the `github_token` input is missing;
   - a command was blocked: the run summary names it. If it is one the skill needs every
     run, add it to `--allowedTools` as an exact rule; a broader rule will be ignored. Do
     not switch off the safety review (`--permission-mode`) to get past it without telling
     the user what that removes;
   - "Workflow initiated by non-human actor": on a schedule the actor is whoever last
     changed the workflow file, and the action refuses bots. Have a person make the next
     edit to the file, or add the bot to the action's `allowed_bots` input;
   - install or build fails: the toolchain steps do not match CI;
   - the run is marked failed although PRs were opened: it ran out of turns or time, which
     the action reports as a failure. Lower the PR cap in `.github/self-maintain.md`
     before raising `timeout-minutes` or `--max-turns`.
4. Tell the user what the first run produced and when the next one is scheduled.

## What to report at the end

What was installed and where, which settings were changed, what the user still has to do (if
anything), the result of the first run, and how to change the rules
(`.github/self-maintain.md`).
