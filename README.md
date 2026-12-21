# Prloom Scoop Bucket

[Scoop](https://scoop.sh) manifests for [Prloom](https://github.com/LWWZH/prloom),
auto-updated from GitHub Releases by the Excavator workflow.

## Usage

```pwsh
scoop bucket add prloom https://github.com/LWWZH/scoop-bucket
scoop install prloom/prloom
```

Prloom also needs `git`, an authenticated GitHub CLI (`gh auth login`), and
one worker backend CLI (OpenCode by default) on your PATH — Prloom does
not install or authenticate those for you. See the
[Prloom README](https://github.com/LWWZH/prloom#prerequisites).
