# Trajectory 02 - API call: fetch JSON and save to disk

**Goal:** Hit a public REST endpoint, parse the JSON response, pull out
the fields we care about, and save them to a local file we can re-read
later.

**Preconditions:**
- macOS or Linux shell.
- `curl` installed (almost always preinstalled).
- `jq` installed (`brew install jq` / `apt install jq`). Test with
  `jq --version`.
- Working internet connection.
- Current directory is writable.

The example uses `https://api.github.com/repos/python/cpython` because it's
a stable, unauthenticated endpoint that returns a lot of useful fields.

**Steps:**

1. Make sure both tools are available before doing anything else.

   ```bash
   curl --version | head -n 1
   jq --version
   ```

   - Expected output: a version string for each tool. If either errors out,
     install the missing one before continuing.
   - Verify: both commands exit with status 0. Check with `echo $?`.

2. Send a quick HEAD request to confirm the endpoint is reachable and not
   rate-limited.

   ```bash
   curl -sI https://api.github.com/repos/python/cpython | head -n 1
   ```

   - Expected output: `HTTP/2 200` (or `HTTP/1.1 200 OK`).
   - Verify: a `403` here usually means GitHub is rate-limiting your IP -
     wait a few minutes or use an authenticated request. A `404` means the
     URL is wrong.

3. Fetch the full response, ask `jq` to pretty-print it so you can see the
   shape, and tee it into a raw file in case you need it later.

   ```bash
   curl -s https://api.github.com/repos/python/cpython | tee raw_response.json | jq '.' | head -n 30
   ```

   - Expected output: the first 30 lines of nicely indented JSON, with
     fields like `id`, `name`, `full_name`, `description`, `stargazers_count`.
   - Verify: `ls -lh raw_response.json` shows a file in the tens of KB
     (not 0 bytes, not megabytes).

4. Pull out just the handful of fields we actually want.

   ```bash
   jq '{name, full_name, description, stars: .stargazers_count, forks: .forks_count, language: .language}' raw_response.json
   ```

   - Expected output: a small object with six keys printed to stdout.
   - Verify: every value is non-null. If `language` is `null` that's fine
     for some repos - just sanity-check that the others have real values.

5. Save that trimmed object to a clean file.

   ```bash
   jq '{name, full_name, description, stars: .stargazers_count, forks: .forks_count, language: .language}' raw_response.json > repo_summary.json
   ```

   - Expected output: no output (jq writes silently when redirected).
   - Verify: `cat repo_summary.json` prints the same object you saw in
     step 4. `wc -c repo_summary.json` should be under 1 KB.

6. Confirm the file is valid JSON by parsing it back.

   ```bash
   jq '.' repo_summary.json > /dev/null && echo "valid JSON"
   ```

   - Expected output: `valid JSON`.
   - Verify: a `parse error` line instead means something corrupted the
     file - re-run step 5.

7. Spot-check one specific field programmatically so you have a script-
   friendly path going forward.

   ```bash
   jq -r '.stars' repo_summary.json
   ```

   - Expected output: a number (e.g. `61234`).
   - Verify: it should be the same number you saw in step 4. The `-r` flag
     strips quotes so you can pipe this into another command.

**Postconditions:**
- `raw_response.json` exists in the current directory and contains the full
  unmodified API response.
- `repo_summary.json` exists in the same directory and contains a small,
  flat object with the six chosen fields.
- Both files are valid JSON.

**Common failure modes:**
- `curl: (6) Could not resolve host` -> no network, or DNS is broken. Try
  pinging `api.github.com`.
- `jq: error: ... at line 1, column 1` -> the file you're piping in isn't
  JSON. Re-run step 2 - it's almost always a rate-limit HTML page sneaking
  through where JSON was expected.
- `403 Forbidden` body with a `rate limit exceeded` message -> wait, or use
  `curl -H "Authorization: token $GH_TOKEN" ...`.
- Empty `repo_summary.json` -> step 5's redirection happened *before* curl
  finished, or there's a shell-quoting bug in the `jq` expression.
  Re-paste the command exactly.
- "command not found: jq" -> install it; don't try to fake it with `grep`
  and `sed`. It's worth the 30 seconds.
