# Scan commands by ecosystem

Use the package manager the lockfile points to. These are starting points; when a command is
missing or fails, fall back to the registry's API or the package's releases page.

| Ecosystem | Detect | Outdated | Advisories | Update |
|---|---|---|---|---|
| npm | `package-lock.json` | `npm outdated --json` | `npm audit --json` | `npm install <pkg>@<ver>` |
| pnpm | `pnpm-lock.yaml` | `pnpm outdated -r --format json` | `pnpm audit --json` | `pnpm up <pkg>@<ver>` (`-r` in workspaces) |
| Yarn | `yarn.lock` | `yarn outdated` (v1) / `yarn upgrade-interactive` is interactive, use `yarn npm info` (berry) | `yarn npm audit` (berry) / `yarn audit` (v1) | `yarn up <pkg>@<ver>` (berry) / `yarn upgrade <pkg>@<ver>` (v1) |
| Bun | `bun.lock`, `bun.lockb` | `bun outdated` | `bun audit` | `bun add <pkg>@<ver>` |
| Python (uv) | `uv.lock` | `uv tree --outdated` | `uvx pip-audit` | `uv lock --upgrade-package <pkg>` |
| Python (pip) | `requirements*.txt` | `pip list --outdated --format json` | `pip-audit` | edit the pin, reinstall |
| Python (Poetry) | `poetry.lock` | `poetry show --outdated` | `pip-audit` | `poetry add <pkg>@<ver>` |
| Go | `go.mod` | `go list -m -u -json all` | `govulncheck ./...` | `go get <mod>@<ver> && go mod tidy` |
| Rust | `Cargo.toml` | `cargo outdated` (if installed) or `cargo update --dry-run` | `cargo audit` | `cargo update -p <crate>` / edit `Cargo.toml` |
| Ruby | `Gemfile.lock` | `bundle outdated --parseable` | `bundle audit` | `bundle update <gem>` |
| PHP | `composer.lock` | `composer outdated --direct --format json` | `composer audit` | `composer require <pkg>:<ver>` |
| .NET | `*.csproj` | `dotnet list package --outdated` | `dotnet list package --vulnerable` | `dotnet add package <pkg> --version <ver>` |
| Java (Maven) | `pom.xml` | `mvn versions:display-dependency-updates` | - | edit `pom.xml` |
| Java (Gradle) | `build.gradle*` | version catalog / `dependencyUpdates` plugin if present | - | edit the catalog or build file |

Notes on the table:

- **No lockfile.** A manifest with no lockfile still counts: pick the package manager from
  the manifest (`packageManager` field, docs, scripts), defaulting to the ecosystem's
  standard one. Audit commands usually need a lockfile (`npm audit` fails with `ENOLOCK`
  without one), so generate a temporary one (`npm install --package-lock-only`), run the
  audit, and delete it again. Do not commit it.
- **Read the output, not just the exit code.** A failed command can still print JSON, with
  an `error` key and no findings. An audit that errored is not a clean audit.
- **Transitive dependencies.** Audit tools cover the whole tree when a lockfile exists. When
  querying OSV by hand, check the resolved transitive packages too, not only the direct ones.
- **Update commands follow the tool's defaults, not the repo's style.** `npm install
  <pkg>@<ver>` writes a `^` range and may reformat `package.json`. On a repo that pins exact
  versions, add `--save-exact` (pnpm: `--save-exact`, yarn: `--exact`, bun: `--exact`), and
  check the manifest diff afterwards.
- **A non-zero exit is often a finding, not a failure.** `npm outdated`, `npm audit`,
  `pnpm audit`, `bundle outdated`, `composer outdated` and others exit non-zero when they
  find something. Read the output before deciding the command failed.
- **Audit tools are often not installed.** `pip-audit`, `bundle audit`, `cargo audit`,
  `cargo outdated` and `govulncheck` are separate installs. Use them if available; do not
  add them to the project.
- **Fallback for any ecosystem**, including Maven and Gradle: `osv-scanner` against the
  lockfile or directory if it is installed, otherwise the OSV API
  (`POST https://api.osv.dev/v1/query` with the package name, ecosystem and version).

## Release age (the 7-day rule)

- npm registry: `npm view <pkg> time --json` gives a publish time per version.
- PyPI: `https://pypi.org/pypi/<pkg>/json` → `releases[<ver>][0].upload_time_iso_8601`.
- crates.io: `https://crates.io/api/v1/crates/<crate>/versions` → `created_at`.
- Go: `go list -m -json <mod>@<ver>` → `Time`.
- RubyGems: `https://rubygems.org/api/v1/versions/<gem>.json` → `created_at`.
- Packagist: `https://repo.packagist.org/p2/<vendor>/<package>.json` → `time` per version.
- NuGet: the package's registration index,
  `https://api.nuget.org/v3/registration5-gz-semver2/<lowercase-id>/index.json` →
  `catalogEntry.published`.
- Maven Central:
  `https://search.maven.org/solrsearch/select?q=g:<group>+AND+a:<artifact>&core=gav&wt=json`
  → `timestamp` (milliseconds) per version.
- GitHub-released projects: `gh release view <tag> --repo <owner>/<repo> --json publishedAt`.

If no publish date can be found for a version, treat it as too new and skip it.

## Finding the changelog

In order: the `CHANGELOG.md` in the package's repo, GitHub releases
(`gh release list --repo <owner>/<repo>`), a migration or upgrade guide in the docs site, then
the compare view between the two tags. Read every entry between the installed and target
versions, not only the newest one.

## Runtimes and CI

- End-of-life dates: `https://endoflife.date/api/<product>.json` (nodejs, python, go, ruby,
  php, dotnet, ...).
- Runtime pins live in: `.nvmrc`, `.node-version`, `.python-version`, `.tool-versions`,
  `engines` in `package.json`, `requires-python`, the `go` line in `go.mod`,
  `rust-toolchain.toml`, Dockerfile `FROM` lines, and CI matrices. Change them together, and
  remember that raising a library's minimum runtime is a breaking change for its users: put
  it in its own PR and say so.
- GitHub Actions: list `uses:` lines under `.github/workflows/`, compare each to the action's
  latest major (`gh release list --repo <owner>/<action>`). Keep the repo's pinning style
  (tag vs. commit SHA with a version comment).

## External APIs

Signals that the repo depends on a remote API contract:

- SDK packages for a service (their major versions usually track API versions).
- Pinned API versions: date-style headers or constructor options, `/v1/`-style path segments.
- Hard-coded identifiers that providers retire: model names, region names, runtime names,
  image tags.
- Raw HTTP calls to a third-party host.

For each provider, look for a changelog, a "deprecations" or "sunset" page, and `Deprecation`
/ `Sunset` response headers documented in their API reference. Report only what this repo
actually uses, with the date it stops working.
