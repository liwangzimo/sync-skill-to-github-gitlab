---
name: sync-skill-to-github-gitlab
description: Publish or synchronize any local Codex skill directory to GitHub and GitLab remotes. Use when Codex needs to turn a skill folder into a clean standalone git repository, add or update GitHub/GitLab remotes, push the skill to both services, pull online README/LICENSE edits, resolve remote divergence, and verify all remotes point to the intended commit.
---

# Sync Skill To Github Gitlab

## Overview

Use this skill to publish any local Codex skill as a standalone Git repository and keep GitHub and GitLab copies synchronized. Treat the specific repository names, owners, and URLs as inputs; do not assume the skill is `remove-pdf-handwriting` unless the user says so.

## Required Inputs

Before changing files or remotes, determine these values from the user request or local context:

- Source skill directory, such as `C:\path\to\.codex\skills\my-skill`.
- Publish repository directory, usually a sibling or workspace directory named `<skill-name>-publish`.
- GitHub remote URL, usually `https://github.com/<owner>/<repo>.git`.
- GitLab remote URL, such as `http://code.ihep.ac.cn/<namespace>/<repo>.git` or another GitLab instance URL.
- Branch name, defaulting to `main` unless the repo already uses another branch.

If any required value cannot be inferred safely, ask one concise question. Do not push to guessed personal or organization namespaces.

## Publish Directory Rules

Keep the publish repo separate from the source skill directory and from the workspace root. The publish repo should contain only reusable skill files:

- `SKILL.md`
- `agents/` if present
- `scripts/`, `references/`, `assets/`, or `vendor/` if present and required by the skill
- Repository metadata such as `README.md`, `.gitignore`, `.gitattributes`, and `LICENSE`

Do not include task inputs or outputs such as PDFs, preview images, temporary JSON masks, generated clean files, local caches, or unrelated workspace files.

A useful `.gitignore` for skill publish repos:

```gitignore
__pycache__/
*.pyc
*.pyo
*.log
*_preview/
clean_preview/
```

Add extra ignores for project-specific temporary files.

## Initial Publication Workflow

1. Inspect the source skill and publish directory:

```powershell
Get-ChildItem -Force <source-skill-dir>
Test-Path <publish-repo-dir>
```

2. If the publish directory does not exist, create it and copy only the allowed skill files. If it exists, inspect it before overwriting anything.

3. Initialize git if needed:

```powershell
git init
git branch -M main
git add .
git commit -m "Initial commit: <skill-name> skill"
```

4. Configure remotes with stable names:

```powershell
git remote add origin <github-url>
git remote add gitlab <gitlab-url>
```

If the GitLab remote is specifically IHEP or the user prefers that name, `ihep` is an acceptable remote name. If a remote already exists with the wrong URL, use:

```powershell
git remote set-url <remote-name> <url>
```

5. Push to both remotes:

```powershell
git push -u origin main
git push -u gitlab main
```

Use the actual branch and remote names.

## Updating An Existing Published Skill

Before editing, inspect status and remotes:

```powershell
git status --short --branch
git remote -v
git log --oneline --decorate --graph --all -8
```

If the user says they edited files online, pull that remote first:

```powershell
git pull --ff-only <remote> <branch>
```

Use `--ff-only` when there are no local commits. If local commits already exist, use rebase carefully:

```powershell
git pull --rebase <remote> <branch>
```

After local changes are committed and remote edits are integrated, push the same final branch to both services.

## Authentication And Network Notes

- GitHub HTTPS push requires Git Credential Manager, browser/device login, or a personal access token. Password authentication is not supported.
- If GitHub credentials are missing, use Git Credential Manager when available:

```powershell
git credential-manager github login --username <github-user> --device --force
```

- GitLab may use HTTPS, HTTP with redirect to HTTPS, SSH, or instance-specific auth. Prefer the clone URL shown by the GitLab project page.
- Some GitLab SSH servers do not allow port 22 from the current network. If SSH fails with a network or permission error and HTTP(S) is available, switch the remote URL to HTTP(S).
- If sandboxed commands cannot reach GitHub or GitLab, rerun the exact `git fetch`, `git pull`, or `git push` command with escalated network permissions.
- If escalated Git reports dubious ownership, add only the specific publish repo path as safe:

```powershell
git config --global --add safe.directory <absolute-publish-repo-path-with-forward-slashes>
```

## README And LICENSE Handling

- Preserve user-authored online README or LICENSE edits unless explicitly asked to replace them.
- If adding a new README, keep it user-facing and concise: what the skill does, main files, basic usage, and notes.
- If adding a license and the user has not chosen one, propose MIT for general open-source use before committing.
- If a remote already has a LICENSE, inspect it with `git show <remote>/<branch>:LICENSE` before resolving conflicts.
- If PowerShell displays Chinese README text as mojibake, verify the file with UTF-8 reading before assuming corruption:

```powershell
python -c "from pathlib import Path; print(Path('README.md').read_text(encoding='utf-8')[:200])"
```

## Conflict Handling

When GitHub and GitLab diverge:

1. Fetch both remotes:

```powershell
git fetch origin <branch>
git fetch <gitlab-remote> <branch>
```

2. Inspect the graph and conflicting files:

```powershell
git log --oneline --decorate --graph --all -12
git status --short --branch
```

3. Identify the intended content. For conflicts involving remote online edits, inspect both sides:

```powershell
git show origin/<branch>:<file>
git show <gitlab-remote>/<branch>:<file>
```

4. Preserve intentional user edits made through web UIs. Do not overwrite a remote README or LICENSE just because a local generated version exists.

5. If a local commit duplicates a file already added online, consider skipping the duplicate during rebase:

```powershell
git rebase --skip
```

6. If both histories should be preserved, merge and resolve the file to the desired final content:

```powershell
git merge <other-remote>/<branch>
git checkout --ours <file>
# or: git checkout --theirs <file>
git add <file>
git commit -m "Synchronize <file> across remotes"
```

Use `--ours` or `--theirs` only after checking which side has the intended content. During a merge, `--ours` means the current branch; during a rebase conflict, the meaning can be unintuitive, so inspect the file and refs before choosing.

## Verification

Before reporting completion, verify local and remote refs:

```powershell
git fetch origin <branch>
git fetch <gitlab-remote> <branch>
git status --short --branch
git log --oneline --decorate --graph --all -8
```

A healthy synchronized result usually has `HEAD -> <branch>`, `origin/<branch>`, and `<gitlab-remote>/<branch>` on the same commit, with a clean working tree.

In the final response, report:

- Skill name and publish repository path.
- GitHub and GitLab URLs used.
- Latest commit hash and message.
- Whether any README/LICENSE or conflict policy was applied.
- Anything that could not be verified.

## Example From This Project

The `remove-pdf-handwriting` skill was published with these concrete values:

- Source skill: `C:\Users\LG\Desktop\pdf\.codex\skills\remove-pdf-handwriting`
- Publish repo: `C:\Users\LG\Desktop\pdf\remove-pdf-handwriting-publish`
- GitHub: `https://github.com/liwangzimo/remove-pdf-handwriting.git`
- GitLab: `http://code.ihep.ac.cn/lg/remove-pdf-handwriting.git`
- GitLab remote name: `ihep`

During that sync, an online GitLab README edit was pulled locally, and a LICENSE conflict was resolved by preserving the GitLab user-authored `MIT No Attribution` file before pushing the same final commit to GitHub and GitLab.
