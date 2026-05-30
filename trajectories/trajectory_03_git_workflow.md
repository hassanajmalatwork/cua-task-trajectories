# Trajectory 03 - Git workflow: init, branch, commit, push

**Goal:** Take a fresh local folder all the way from "not a repo" to "first
commit on a feature branch, pushed to a brand new GitHub remote".

**Preconditions:**
- `git` installed (`git --version`).
- `gh` (GitHub CLI) installed and authenticated (`gh auth status` returns
  "Logged in to github.com"). If you'd rather create the remote in the
  browser, step 7 explains how.
- A directory you want to make into a repo (we'll use `~/projects/notes-app`
  in this trajectory; substitute your own).
- `git config --global user.name` and `user.email` already set.

**Steps:**

1. Move into the directory you want to turn into a repo, and confirm it's
   the right one.

   ```bash
   cd ~/projects/notes-app
   pwd
   ls -A
   ```

   - Expected output: the absolute path, and a listing of whatever files
     you intend to commit. **No** `.git` folder yet.
   - Verify: if `.git` is listed, this directory is already a repo - skip
     to step 3 or start fresh somewhere else.

2. Initialise the repo. Use `main` as the default branch.

   ```bash
   git init -b main
   ```

   - Expected output: `Initialized empty Git repository in .../notes-app/.git/`.
   - Verify: `ls -A` now shows a `.git/` directory.
     `git status` runs without error and reports "No commits yet".

3. Stage everything currently in the directory and create the very first
   commit on `main`. This commit is the baseline - the feature branch will
   diverge from here.

   ```bash
   git add .
   git commit -m "initial project skeleton"
   ```

   - Expected output: a summary like `[main (root-commit) abc1234]`
     followed by a count of files changed.
   - Verify: `git log --oneline` shows exactly one commit.

4. Create and switch to a feature branch in one shot.

   ```bash
   git switch -c add-readme
   ```

   - Expected output: `Switched to a new branch 'add-readme'`.
   - Verify: `git branch --show-current` prints `add-readme`.

5. Make a change so there's something real to commit. (If you already had
   uncommitted work, skip the heredoc and just `git add` what you want.)

   ```bash
   cat > README.md <<'EOF'
   # notes-app

   A small notes application. Work in progress.
   EOF
   ```

   - Expected output: no output.
   - Verify: `cat README.md` shows the file. `git status` lists `README.md`
     as either modified or untracked.

6. Stage and commit the change with a descriptive message.

   ```bash
   git add README.md
   git commit -m "add README with project description"
   ```

   - Expected output: `[add-readme def5678] add README with project description`
     and a `1 file changed` line.
   - Verify: `git log --oneline` shows two commits, the newer one on top.

7. Create a remote on GitHub and push the branch.

   Path A - using `gh` (recommended, fewer steps):

   ```bash
   gh repo create notes-app --private --source=. --remote=origin --push
   ```

   - Expected output: a URL like `https://github.com/<you>/notes-app`,
     followed by git push output ending in
     `branch 'add-readme' set up to track 'origin/add-readme'`.

   Path B - if you'd rather use the GitHub UI:

   ```bash
   # 1. Go to https://github.com/new and create an empty repo named notes-app.
   # 2. Copy the HTTPS URL it shows you.
   # 3. Then locally:
   git remote add origin https://github.com/<you>/notes-app.git
   git push -u origin add-readme
   ```

   - Expected output: the push reports `* [new branch] add-readme -> add-readme`.

   - Verify: `git remote -v` shows `origin` set to your repo's URL.
     `git branch -vv` shows `add-readme` tracking `origin/add-readme`.

8. (Optional but recommended) push `main` too, so the default branch on
   GitHub exists and is the same as locally.

   ```bash
   git push origin main
   ```

   - Expected output: a normal push summary.
   - Verify: on GitHub, the repo's branch dropdown shows both `main` and
     `add-readme`. The "default branch" is whichever you set it to (often
     `main`).

**Postconditions:**
- The directory is a git repo with two commits on `main` and one extra
  commit on `add-readme`.
- A GitHub remote called `origin` exists and matches `https://github.com/<you>/notes-app`.
- The `add-readme` branch is on the remote and tracked locally.
- `main` is also on the remote (if step 8 was done).

**Common failure modes:**
- `Author identity unknown` on the first commit -> set
  `git config --global user.name "Your Name"` and
  `git config --global user.email "you@example.com"`, then retry.
- `fatal: remote origin already exists` in path B -> a previous run left an
  origin remote. Run `git remote remove origin` and add it again.
- `Permission denied (publickey)` on push -> you're authenticating with
  SSH but don't have a key registered. Either switch the remote to HTTPS
  (`git remote set-url origin https://...`) and re-push, or add an SSH key
  to GitHub.
- `error: failed to push some refs ... non-fast-forward` -> someone (maybe
  past-you) already pushed to that branch. Run `git pull --rebase` first,
  resolve conflicts, then push again.
- Pushed to the wrong account -> check `gh auth status`. You may be logged
  in under a different user than you expect.
