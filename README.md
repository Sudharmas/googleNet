# Pretrainedfinetuning

This repository contains a simple GoogleNet fine-tuning example using PyTorch.

## Contents
- `main.ipynb`: Jupyter notebook with the training/validation workflow.
- `archive/`: Dataset CSVs and image files (paths used inside the notebook).

## Troubleshooting: `git push` rejected with "fetch first"
If you see an error like:

```
! [rejected]        main -> main (fetch first)
error: failed to push some refs
hint: Updates were rejected because the remote contains work that you do not have locally.
```

It means the remote branch (e.g., `origin/main`) has commits that are not in your local branch. To resolve safely:

### Option A: Rebase your local branch on the remote (recommended)
1. Ensure you are on the correct branch:
   ```bash
   git checkout main
   ```
2. Fetch the latest remote refs:
   ```bash
   git fetch origin
   ```
3. Rebase your local work on top of the remote branch:
   ```bash
   git pull --rebase origin main
   ```
   - If there are conflicts, Git will pause. Open the conflicting files, resolve conflicts, then continue:
     ```bash
     git add <resolved-files>
     git rebase --continue
     ```
   - To abort the rebase:
     ```bash
     git rebase --abort
     ```
4. Push after successful rebase:
   ```bash
   git push -u origin main
   ```

### Option B: Merge the remote branch into your local branch
1. Fetch and merge:
   ```bash
   git fetch origin
   git merge origin/main
   ```
2. Resolve any conflicts, commit the merge, then push:
   ```bash
   git push -u origin main
   ```

### First-time push with unrelated histories
If this is the first push and the remote was initialized with a README or other files, you can pull allowing unrelated histories, then push:
```bash
git pull --rebase --allow-unrelated-histories origin main
# resolve any conflicts
git push -u origin main
```

### Avoid force pushes unless you know the impact
You can overwrite the remote with:
```bash
git push --force-with-lease
```
But do this only if you fully understand the consequences and have coordinated with collaborators. `--force-with-lease` is safer than `--force` because it protects others' work.

## Helper script: scripts/git-sync.sh
A convenience script is provided to automate a safe fetch + rebase + push workflow while stashing uncommitted changes if necessary.

Usage:
```bash
bash scripts/git-sync.sh                # uses current branch
bash scripts/git-sync.sh main           # explicit branch
```

What it does:
- Verifies the current Git repo and branch
- `git fetch origin`
- If the branch exists on the remote, `git pull --rebase origin <branch>`
- Temporarily stashes uncommitted changes before the rebase and pops them afterward
- Pushes with `git push -u origin <branch>`

If conflicts occur during rebase, follow Git’s guidance in your terminal, resolve files, and run `git rebase --continue`. When finished, re-run the script or push manually.
# googleNet
