# GitHub Upload & Check Guide

This page is a quick reference for uploading and checking the
**Predictive Wireless Relay Deployment** project.

## Repository

-   GitHub:
    https://github.com/Sruti2402/Wireless-Predictive-Relay-Deployement
-   Branch: `main`
-   Local project folder (Windows):

``` powershell
C:\Users\Admin\Downloads\proj\wireless_relay comm\predictive-relay-deployment
```

## 1. Open the project folder

Open PowerShell and run:

``` powershell
cd "C:\Users\Admin\Downloads\proj\wireless_relay comm\predictive-relay-deployment"
```

Check that you are in the right repository:

``` powershell
git status
git remote -v
git branch --show-current
```

Expected branch: `main`. The remote should point to:

``` text
https://github.com/Sruti2402/Wireless-Predictive-Relay-Deployement.git
```

## 2. Upload new changes next time

After editing code, the README, dashboard, or other project files:

``` powershell
git status
git add -A
git status
git commit -m "Describe what changed"
git push
```

**Before committing:** read the second `git status` output. Make sure
you are not adding virtual environments, Python cache files, secrets, or
huge generated files.

If Git says `nothing to commit`, there are no staged changes to commit.

## 3. Check whether GitHub has the latest commit

Run:

``` powershell
git log -1 --oneline
git rev-parse HEAD
git ls-remote origin refs/heads/main
```

The hash from `git rev-parse HEAD` should match the hash returned by
`git ls-remote origin refs/heads/main`. If they match, the local `HEAD`
commit is the same commit currently advertised for GitHub's `main`
branch.

You can also open the repository in your browser and refresh:

https://github.com/Sruti2402/Wireless-Predictive-Relay-Deployement

## 4. If GitHub has changes you do not have locally

Before pushing, check:

``` powershell
git status
git pull --rebase origin main
```

If Git reports a conflict, stop and resolve it carefully before pushing.
Do not use `git push --force` as a routine fix.

## 5. If a push times out (HTTP 408)

First, check whether the push actually reached GitHub:

``` powershell
git rev-parse HEAD
git ls-remote origin refs/heads/main
```

If the hashes match, the commit is already on GitHub; no retry is
needed.

If they do not match, retry with these connection settings:

``` powershell
git config --local http.timeout 300
git config --local http.lowSpeedLimit 1000
git config --local http.lowSpeedTime 600
git -c http.version=HTTP/1.1 push -u origin main
```

Read the final output. A successful push normally reports that `main`
was updated and is tracking `origin/main`.

## 6. Large files and ignored files

This project intentionally excludes some large generated CSV files from
Git. The files remain on your computer, but excluding them means they
are not backed up in this GitHub repository.

To see why a file is ignored:

``` powershell
git check-ignore -v "data/processed/script29/two_stage_oof_predictions.csv"
```

To check whether any currently tracked file is larger than 90 MB:

``` powershell
git ls-files | ForEach-Object {
    $file = Get-Item -LiteralPath $_ -ErrorAction SilentlyContinue
    if ($file -and $file.Length -gt 90MB) {
        Write-Host "$($_) — $([math]::Round($file.Length / 1MB, 2)) MB"
    }
}
```

If a very large file appears, do not push immediately. Decide whether it
belongs in Git, should be ignored, or needs Git LFS. Do not delete local
research data just to make a push work.

## 7. Add this guide to the repository

Save this page as `GITHUB_UPLOAD_GUIDE.md` in the project root, next to
`README.md`. Then run:

``` powershell
git add GITHUB_UPLOAD_GUIDE.md
git commit -m "Add GitHub upload and verification guide"
git push
```

## Quick checklist

-   [ ] I am in the correct project folder.
-   [ ] `git branch --show-current` says `main`.
-   [ ] `git remote -v` shows the correct GitHub repository.
-   [ ] I reviewed `git status` before staging and committing.
-   [ ] I did not accidentally add secrets, `.venv`, `__pycache__`, or
    huge generated files.
-   [ ] `git push` succeeded, or I checked the remote hash before
    retrying.
-   [ ] I refreshed GitHub and confirmed the expected files are visible.

**Safety reminder:** Never upload passwords, API keys, access tokens,
private credentials, or personal data to a public repository.
