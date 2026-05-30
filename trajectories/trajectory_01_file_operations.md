# Trajectory 01 - File operations: scaffold a Python web app

**Goal:** Create a clean, conventional folder layout for a small Python web
app, ready for code to be dropped in.

**Preconditions:**
- macOS or Linux shell (bash/zsh). Windows users can follow along in Git
  Bash or WSL.
- `mkdir`, `touch`, `ls`, `tree` (optional) on PATH.
- You're in your usual projects directory (`~/projects` or similar).
- No folder named `webapp` already in the current directory.

**Steps:**

1. Confirm where you are before creating anything.

   ```bash
   pwd
   ls
   ```

   - Expected output: the absolute path of your projects directory, then a
     listing that does **not** include a `webapp` entry.
   - Verify: if you see `webapp` already, stop and pick a different name -
     the rest of the trajectory assumes a clean slate.

2. Create the top-level project directory and step into it.

   ```bash
   mkdir webapp
   cd webapp
   ```

   - Expected output: no output on success.
   - Verify: `pwd` should now end in `/webapp`.

3. Create the source package.

   ```bash
   mkdir -p app
   touch app/__init__.py
   ```

   - Expected output: no output.
   - Verify: `ls app` shows `__init__.py`.

4. Add the three Python modules the app will eventually need.

   ```bash
   touch app/main.py app/routes.py app/models.py
   ```

   - Expected output: no output.
   - Verify: `ls app` lists `__init__.py`, `main.py`, `models.py`,
     `routes.py`.

5. Create directories for static assets and HTML templates.

   ```bash
   mkdir -p app/static app/templates
   ```

   - Expected output: no output.
   - Verify: `ls app` now includes `static/` and `templates/`.

6. Create the tests directory and an empty starter test file.

   ```bash
   mkdir tests
   touch tests/__init__.py tests/test_routes.py
   ```

   - Expected output: no output.
   - Verify: `ls tests` shows the two files.

7. Add the standard top-level files every Python project should have.

   ```bash
   touch README.md requirements.txt .gitignore .env.example
   ```

   - Expected output: no output.
   - Verify: `ls -A` shows all four files at the project root.

8. Seed `.gitignore` with the bare minimum so the next git operation
   doesn't accidentally commit junk.

   ```bash
   cat > .gitignore <<'EOF'
   __pycache__/
   *.pyc
   .venv/
   .env
   .DS_Store
   EOF
   ```

   - Expected output: no output.
   - Verify: `cat .gitignore` prints those five lines.

9. Seed `.env.example` so the next developer knows which secrets to set.

   ```bash
   cat > .env.example <<'EOF'
   DATABASE_URL=
   SECRET_KEY=
   DEBUG=true
   EOF
   ```

   - Expected output: no output.
   - Verify: `cat .env.example` prints the three keys.

10. Look at the final tree to confirm the layout is what you wanted.

    ```bash
    tree -a -I '.git' || ls -RA
    ```

    - Expected output: a tree rooted at `webapp/` with `app/`, `tests/`,
      and the four top-level files. The `tree` command may not be installed
      on every system - the fallback `ls -RA` works everywhere.
    - Verify: read the output and make sure nothing's missing.

**Postconditions:**
- A directory called `webapp/` exists in the current parent directory.
- Inside it: `app/` (package with `__init__.py`, `main.py`, `routes.py`,
  `models.py`, `static/`, `templates/`), `tests/` (package with a starter
  test file), and `README.md`, `requirements.txt`, `.gitignore`,
  `.env.example` at the root.
- `.gitignore` and `.env.example` have sensible starting contents.
- No code has been written yet - this is structure only.

**Common failure modes:**
- `mkdir: webapp: File exists` -> a folder named `webapp` already exists in
  the current directory. Either remove it (after checking it's not needed)
  or pick a different name and re-run from step 2.
- `Permission denied` -> you're trying to write somewhere you don't own
  (e.g. `/opt/`). `cd` into your home or projects directory first.
- `cat > .gitignore` produces a file with the wrong content -> you probably
  pasted the heredoc with stray indentation. The `EOF` marker must be at
  column zero with no leading whitespace.
- Forgot `__init__.py` -> Python won't recognise `app/` and `tests/` as
  packages, and imports will mysteriously fail later. Add them now, not
  later.
