# Trajectory 06 - Environment setup: Python venv with pinned dependencies

**Goal:** Create a clean, isolated Python environment for a project,
install a specific set of dependencies into it, and verify the environment
is wired up correctly.

**Preconditions:**
- Python 3.10+ on PATH (`python3 --version`).
- A project directory to work in (we'll use `~/projects/sample-app`).
- Internet access for `pip`.
- No existing `.venv/` in the project directory (or you're okay nuking it).

**Steps:**

1. Move into the project directory and confirm the Python version that
   will own the virtual environment.

   ```bash
   cd ~/projects/sample-app
   python3 --version
   which python3
   ```

   - Expected output: a `Python 3.10.x` (or newer) line and an absolute
     path to the binary.
   - Verify: if you have multiple Python versions installed (pyenv, asdf,
     conda) make sure the right one is fronting `python3` *before* you
     build the venv. The venv will inherit this Python forever.

2. If a stale `.venv` already exists, get rid of it. Skip this step if you
   know there isn't one.

   ```bash
   [ -d .venv ] && rm -rf .venv && echo "removed old venv"
   ```

   - Expected output: `removed old venv` (or nothing, which means there
     was nothing to remove).
   - Verify: `ls -A` should not list `.venv`.

3. Create the virtual environment. The convention is to put it in `.venv`
   inside the project so it's easy to find and gitignore.

   ```bash
   python3 -m venv .venv
   ```

   - Expected output: no output.
   - Verify: `ls .venv` lists `bin/` (or `Scripts/` on Windows), `lib/`,
     and `pyvenv.cfg`.

4. Activate the environment. After this, `python` and `pip` resolve to the
   ones inside `.venv/`, not your system ones.

   ```bash
   source .venv/bin/activate          # macOS / Linux
   # .venv\Scripts\activate           # Windows PowerShell / cmd
   ```

   - Expected output: your shell prompt now starts with `(.venv)`.
   - Verify: `which python` (`where python` on Windows) prints a path
     inside `.venv/`, not `/usr/bin/python` or similar.

5. Upgrade the in-venv pip first. Fresh venvs often ship with an old pip,
   and that causes weird install errors later.

   ```bash
   python -m pip install --upgrade pip
   ```

   - Expected output: a `Successfully installed pip-X.Y.Z` line.
   - Verify: `pip --version` shows the new version *and* a path inside
     `.venv/`.

6. Write a `requirements.txt` with pinned versions. Pinning is what makes
   the environment reproducible.

   ```bash
   cat > requirements.txt <<'EOF'
   requests==2.32.3
   python-dotenv==1.0.1
   rich==13.7.1
   EOF
   ```

   - Expected output: no output.
   - Verify: `cat requirements.txt` prints the three lines.

7. Install everything in one shot.

   ```bash
   pip install -r requirements.txt
   ```

   - Expected output: pip downloads each package and prints
     `Successfully installed requests-2.32.3 python-dotenv-1.0.1 rich-13.7.1`
     plus any transitive deps (charset-normalizer, idna, markdown-it-py,
     etc.).
   - Verify: no `ERROR:` lines. A `WARNING:` about pip's cache is fine.

8. List what's actually installed and freeze the full set of versions for
   a fully reproducible lockfile.

   ```bash
   pip list
   pip freeze > requirements.lock
   ```

   - Expected output: `pip list` shows your three packages plus their
     transitive dependencies. `requirements.lock` exists.
   - Verify: `cat requirements.lock` shows pinned versions for every
     installed package - that's what you'd commit alongside
     `requirements.txt` for true reproducibility.

9. Smoke-test the installed packages by importing each one. If any of
   them is broken (wrong arch, partial download) this catches it now
   instead of later.

   ```bash
   python - <<'EOF'
   import requests
   import dotenv
   import rich

   print("requests:", requests.__version__)
   print("dotenv  :", dotenv.__version__ if hasattr(dotenv, "__version__") else "(no version attr)")
   print("rich    :", rich.__version__)
   EOF
   ```

   - Expected output:

     ```
     requests: 2.32.3
     dotenv  : 1.0.1
     rich    : 13.7.1
     ```

   - Verify: no `ImportError`. Versions match what you pinned.

10. (Recommended) Add `.venv/` to `.gitignore` so the environment isn't
    committed. Even one-off virtual envs end up dragging hundreds of MB
    into a repo if you forget this.

    ```bash
    grep -qxF '.venv/' .gitignore 2>/dev/null || echo '.venv/' >> .gitignore
    ```

    - Expected output: no output.
    - Verify: `cat .gitignore` includes a line `.venv/`.

11. When you're done working, deactivate to return to your normal shell.

    ```bash
    deactivate
    ```

    - Expected output: no output. Prompt loses the `(.venv)` prefix.
    - Verify: `which python` is back to the system Python.

**Postconditions:**
- A `.venv/` directory exists in the project and holds an isolated Python
  interpreter plus the installed packages.
- `requirements.txt` lists the top-level deps with pinned versions.
- `requirements.lock` lists every installed package (top-level +
  transitive) with pinned versions.
- `.gitignore` excludes `.venv/`.
- The current shell is back to using the system Python (after step 11).

**Common failure modes:**
- `python3: command not found` -> Python isn't installed, or it's only
  available as `python`. Try `python --version`; if that prints 3.x,
  substitute `python` for `python3` in every step.
- `Error: Command '['.../python', '-m', 'ensurepip', ...]' returned non-zero exit status` ->
  on some Linux distros the `venv` module isn't bundled. Install
  `python3-venv` (Debian/Ubuntu) and retry.
- `pip install` hangs or times out -> network or proxy issue. Try
  `pip install --timeout 30 -r requirements.txt -v` to see what's going on.
- `Could not find a version that satisfies the requirement X==Y` -> the
  version you pinned doesn't exist on PyPI. Check the spelling or pick a
  real version with `pip index versions X`.
- Activation appears to work but `which python` still shows the system
  one -> you sourced the wrong activate script, or you're in a different
  shell than you think. On Windows, the path is `.venv\Scripts\activate`,
  not `.venv/bin/activate`.
- Installed everything globally by accident -> you forgot to activate.
  `pip uninstall` the packages from your system Python, activate the
  venv, and re-run step 7.
