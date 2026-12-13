# OpenAIAnthropicMathExtensions-Backup

Recovery-only archive of [OpenAIAnthropicMathExtensions](https://github.com/WillyNilsson/OpenAIAnthropicMathExtensions). Research work stays in the source repository. This repository does not run research code or merge research branches.

## Automatic snapshots

The [backup workflow](.github/workflows/research-backup.yml) checks the source every three hours, and can be run manually from Actions. It fetches all Git branch and tag references, creates a self-contained Git bundle, restores it in a fresh bare repository, checks the restored object database and compares every reference. A new [release](https://github.com/WillyNilsson/OpenAIAnthropicMathExtensions-Backup/releases) is created only when the source reference list changes. Each snapshot uses the SHA-256 of that list as its tag. No older releases are overwritten or deleted by the workflow.

Each completed release contains:
- `research.bundle`: Git objects and all captured branch/tag history.
- `refs.txt`: exact branch/tag names and object IDs.
- `SHA256SUMS`: integrity hashes.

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
