# OpenAIAnthropicMathExtensions-Backup

Recovery-only archive of [OpenAIAnthropicMathExtensions](https://github.com/WillyNilsson/OpenAIAnthropicMathExtensions). Research work stays in the source repository. This repository does not run research code or merge research branches.

## Automatic snapshots

The [backup workflow](.github/workflows/research-backup.yml) is scheduled every three hours, at 02:47, 05:47, 08:47, 11:47, 14:47, 17:47, 20:47 and 23:47 UTC, and can be run manually from Actions. It fetches all Git branch and tag references, creates a self-contained Git bundle, restores it in a fresh bare repository, checks the restored object database and compares every reference. A new [release](https://github.com/WillyNilsson/OpenAIAnthropicMathExtensions-Backup/releases) is created only when the source reference list changes. Each snapshot uses the SHA-256 of that list as its tag. No older releases are overwritten or deleted by the workflow.

Each completed release contains:

- `research.bundle`: Git objects and all captured branch/tag history.
- `refs.txt`: exact branch/tag names and object IDs.
- `SHA256SUMS`: integrity hashes.

## Check freshness and scheduling separately

Read the latest successful run in [Actions](https://github.com/WillyNilsson/OpenAIAnthropicMathExtensions-Backup/actions/workflows/research-backup.yml). Its summary records the UTC check time, trigger, run attempt, source main, reference digest and recovery snapshot. A successful check can reuse an existing release when all source refs are unchanged. On that path the workflow checks the required asset names; it does not perform a new restore test. The age of the newest release alone therefore does not measure backup health.

A push-triggered or manually rerun job demonstrates execution, not recurring scheduling. Confirm a successful run with event `schedule` before marking a scheduling incident resolved. GitHub may delay or drop scheduled jobs, so preserve the observation time and distinguish a missed nominal opportunity from a diagnosed cause.

On 2026-12-14, four scheduled opportunities had no visible run. The existing job was rerun successfully and its newly uploaded archive was independently downloaded, checksum-checked and restored: [recovery snapshot](https://github.com/WillyNilsson/OpenAIAnthropicMathExtensions-Backup/releases/tag/snapshot-0dc4e0bf167b8e8e349d87790ba64a5f6a620970be8d6ce1c880a2808460cfec), containing 24 branches and 45 tags. The cron was changed while preserving the three-hour cadence, following GitHub's [documented schedule restart procedure](https://docs.github.com/en/actions/how-tos/troubleshoot-workflows#scheduled-workflow-stopped-running). The original cause was not established. An actual successful scheduled run is still required to verify recurrence after this repair; consult Actions for later evidence.

Maintain this repository through a dedicated dated branch and reviewed pull request. Preserve all earlier snapshots and branches, the three-hour cadence, manual trigger, repository guard, serialized runs and restore checks. Never force-push recovery history or run research source files as part of a backup. Technical work is performed by ChatGPT under Willy Nilsson's research direction and orchestration.

## Restore without modifying the source

Download all three files from a completed release into a new local directory. From Git Bash or a Linux shell:

```sh
sha256sum -c SHA256SUMS
git init --bare recovered.git
git -C recovered.git bundle verify "$(pwd)/research.bundle"
git -C recovered.git fetch --no-tags "$(pwd)/research.bundle" '+refs/heads/*:refs/heads/*' '+refs/tags/*:refs/tags/*'
git -C recovered.git symbolic-ref HEAD refs/heads/main
git -C recovered.git fsck --full --no-reflogs
git -C recovered.git for-each-ref --format='%(objectname) %(refname)' refs/heads refs/tags | LC_ALL=C sort > restored-refs.txt
cmp refs.txt restored-refs.txt
git clone recovered.git recovered-worktree
```

Recover into a new directory or new repository first. Do not force-push to an active research branch.

## Scope and limitations

Snapshots preserve committed Git content and history reachable from fetched branches and tags. They do not capture uncommitted local work, Git LFS objects stored separately, GitHub Actions artifacts, issues, pull request discussions, release assets, repository settings, or credentials. The backup repository is public, as is the source. GitHub scheduled workflows can be delayed or disabled after inactivity; check Actions periodically. For protection against loss of the GitHub account itself, download a verified bundle to separate storage.
