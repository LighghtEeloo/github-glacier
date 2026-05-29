# github-glacier

`github-glacier` is a local backup and extraction tool for GitHub repositories.
It is designed for migration: first create complete local mirror backups of the
Git data you can access, then materialize normal editable working copies from
those mirrors when you are ready to inspect or move projects.

The CLI entrypoint is the executable Python script:

```sh
./glacier
```

## Design

Glacier separates archival state from editable state.

- `github-backup/mirrors/OWNER/REPO.git` contains bare `--mirror` clones. These
  are the source of truth for backup and migration.
- `github-worktrees/OWNER/REPO` contains normal editable checkouts created from
  those mirrors. These are convenient working copies and can be recreated.
- `github-backup/manifests/*.json` records what each run saw and did.
- `github-backup/logs/*.log` records command output and failure details.
- `.glacierignore` controls which `OWNER/REPO` names should be skipped.

The backup path intentionally uses GitHub CLI and Git rather than reimplementing
GitHub or Git protocols in Python:

- `gh` discovers the authenticated user, organizations, and repositories.
- `git` creates and updates mirror clones.
- `git lfs` fetches Large File Storage objects.
- Python handles orchestration, manifests, logs, parallelism, and failure
  isolation.

Mirror backups are not intended for direct editing. To edit later, run
`glacier extract` and work in `github-worktrees`.

## Prerequisites

Install and authenticate:

```sh
gh auth login -h github.com
git lfs version
```

Glacier can only back up repositories visible to the authenticated `gh` account.
If an organization requires SSO authorization or additional token scopes, fix
that in GitHub authentication before running a full backup.

## Backup Interface

Run a dry run first:

```sh
./glacier --dry-run
```

Run the backup:

```sh
./glacier
```

`./glacier backup` is also accepted as an explicit backup command:

```sh
./glacier backup --dry-run
./glacier backup
```

Backup options:

```text
--dest PATH              Backup directory. Default: ./github-backup
--dry-run                Discover and plan without cloning or updating.
--jobs N                 Repositories to process in parallel. Default: 2.
--include-archived       Include archived repos. This is the default.
--exclude-archived       Skip archived repos.
--skip-lfs               Skip Git LFS object fetching.
--ignore-file PATH       Ignore file. Default: ./.glacierignore
```

For each repository, Glacier does one of two things:

- Missing mirror: `gh repo clone OWNER/REPO PATH --no-upstream -- --mirror`
- Existing mirror: `git -C PATH remote update --prune`

Unless `--skip-lfs` is set, it then runs:

```sh
git -C PATH lfs fetch --all origin
```

Individual repository failures are recorded in the manifest and log; Glacier
continues processing the remaining repositories.

## Extract Interface

Use extract mode to create normal editable repositories from mirror backups:

```sh
./glacier extract --dry-run
./glacier extract
```

Extract options:

```text
--source PATH            Backup directory containing mirrors/. Default: ./github-backup
--dest PATH              Editable checkout directory. Default: ./github-worktrees
--jobs N                 Repositories to process in parallel. Default: 2.
--dry-run                Discover and plan without cloning or updating.
--skip-lfs               Skip Git LFS fetch and checkout.
--ignore-file PATH       Ignore file. Default: ./.glacierignore
```

For each mirror, Glacier does one of two things:

- Missing worktree: `git clone MIRROR_PATH WORKTREE_PATH`
- Existing worktree: `git -C WORKTREE_PATH fetch --all --tags --prune`

Unless `--skip-lfs` is set, it then runs:

```sh
git -C WORKTREE_PATH lfs fetch --all origin
git -C WORKTREE_PATH lfs checkout
```

If an existing worktree has local changes, Glacier still fetches LFS objects but
skips `git lfs checkout` so it does not overwrite local edits.

Extracted repositories initially have `origin` pointing at the local mirror.
After migration, change a worktree to a new platform with:

```sh
git remote set-url origin NEW_REMOTE_URL
```

## Ignore File

`.glacierignore` uses one glob pattern per line. Patterns match `OWNER/REPO`
names and apply to both backup and extract.

```text
# comments and blank lines are ignored
LighghtEeloo/scratch
hazelgrove/*
*/temporary-repo
```

Patterns are matched case-insensitively. Each active pattern must include a `/`
so it is clear that the pattern targets `OWNER/REPO`.

Use a different ignore file with:

```sh
./glacier --ignore-file ./my-glacierignore --dry-run
./glacier extract --ignore-file ./my-glacierignore --dry-run
```

## Manifests And Logs

Every run writes a timestamped manifest and log.

Backup run:

```text
github-backup/manifests/YYYYMMDD-HHMMSS.json
github-backup/logs/YYYYMMDD-HHMMSS.log
```

Extract run:

```text
github-backup/manifests/YYYYMMDD-HHMMSS-extract.json
github-backup/logs/YYYYMMDD-HHMMSS-extract.log
```

Manifests include counts, destination paths, repository results, errors,
ignored repositories, and the ignore patterns used for the run.

Exit codes:

```text
0  All planned repositories succeeded.
1  Discovery worked, but one or more repositories failed.
2  Setup failed before repository processing started.
```

## Migration

To move a mirror to a new Git host:

```sh
git -C github-backup/mirrors/OWNER/REPO.git push --mirror NEW_REMOTE_URL
git -C github-backup/mirrors/OWNER/REPO.git lfs push --all NEW_REMOTE_URL
```

Glacier backs up Git refs and Git LFS objects. It does not currently export
GitHub-specific metadata such as issues, pull request comments, Releases assets,
Actions history, Packages, Projects, or Discussions.
