# Trajectory NN - <short task name>

**Goal:** One sentence. What does success look like, in plain language.

**Preconditions:**
- OS / shell assumed (e.g. "macOS or Linux, bash or zsh").
- Tools that must already be installed and on PATH.
- Network / credentials / external accounts required, if any.
- Starting directory and any files that must already exist.

**Steps:**

1. Short description of the action.

   ```bash
   the-command --with-flags
   ```

   - Expected output: what you should see if it worked. Quote it if it's
     short, paraphrase if it's long.
   - Verify: a follow-up command (or visual check) that confirms the step
     actually did what it claims. If the command above is its own check,
     just say "(self-verifying)".

2. Next action.

   ```bash
   ...
   ```

   - Expected output: ...
   - Verify: ...

(Keep going. Every step gets the same three sub-bullets unless the action
is genuinely too trivial to need them, in which case say so out loud.)

**Postconditions:**
- What is now true that wasn't true before.
- New files, new directories, new running processes, new remote state, etc.
- If the trajectory leaves something running (a server, a container), say
  so here.

**Common failure modes:**
- "Some recognizable symptom" -> what it usually means and how to recover.
- ...

---

Notes for the writer (delete this section before committing):

- Run the trajectory end-to-end on a clean environment before saving.
- If a command is platform-specific, flag it inline rather than forking the
  whole trajectory.
- Don't paste 500 lines of expected output. Show enough to recognise
  success.
- If a step has no good verification, that's a smell - either it's not
  important enough to include, or the trajectory is missing context.
