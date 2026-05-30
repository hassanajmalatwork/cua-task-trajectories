# cua-task-trajectories

A small collection of hand-written **trajectories** for everyday developer
tasks - the kind of thing a Computer-Use Agent (CUA) ought to be able to do
end to end without falling on its face.

Each file in `trajectories/` walks through one task from a clean starting
state to a verified finish, command by command, with the *why* spelled out
next to the *what*. The format is deliberately rigid so the files can be
read by humans, used as a training-data shape, or both.

---

## What is a CUA trajectory?

A "Computer-Use Agent" is just an LLM-driven agent that gets to control a
real computer - it can run shell commands, click buttons, edit files, hit
APIs, the whole lot.

A **trajectory** is the full record of that agent solving one task: every
step it took, what it expected to see at each step, and what state the
machine ended up in. Think of it as the difference between

> "set up a Python project"

and

> "ran `mkdir myapp`, `cd myapp`, `python -m venv .venv`, ...
> verified `.venv/bin/python --version` printed `Python 3.12.x`."

The second one is reproducible. A junior dev (or a model in training) could
follow it and reach the same end state. The first one is just vibes.

---

## What makes a good trajectory?

In rough order of importance:

1. **It's reproducible.** Someone with the listed preconditions can follow
   the steps and end up in the listed postconditions. No "and then magic
   happens" gaps.
2. **Every step is verifiable.** After each non-trivial action there's a
   check - either expected stdout, or a follow-up command that confirms the
   change landed.
3. **Failure modes are named.** The realistic ways the step can break are
   spelled out, not hidden. "Permission denied here usually means X" is more
   useful than a clean happy-path script that never explains anything.
4. **It stays on task.** No detours into things the agent didn't need to do.
   Trajectories are not tutorials - they're the minimum line through the
   problem.
5. **It's beginner-readable.** A reader who has never used the tools should
   still be able to *follow* the trajectory, even if they couldn't have
   written it from scratch.

---

## Format

Every file in `trajectories/` uses this shape:

```
# Trajectory NN - <task name>

**Goal:** one sentence, no fluff.

**Preconditions:**
- bullet list of what must already be true (OS, installed tools, network, ...)

**Steps:**
1. Action / command
   - Expected output: ...
   - Verify: ...
2. ...

**Postconditions:**
- bullet list of what is now true that wasn't before

**Common failure modes:**
- "Symptom" -> likely cause / fix
```

See [`TEMPLATE.md`](TEMPLATE.md) for the empty version. If you want to add a
trajectory, copy that file and fill it in.

---

## What's in here

| #  | File                                                                                            | Task                                                              |
|----|-------------------------------------------------------------------------------------------------|-------------------------------------------------------------------|
| 01 | [trajectory_01_file_operations.md](trajectories/trajectory_01_file_operations.md)               | Create a project folder structure for a Python web app            |
| 02 | [trajectory_02_api_call.md](trajectories/trajectory_02_api_call.md)                             | Fetch JSON from a public API and save it to a file                |
| 03 | [trajectory_03_git_workflow.md](trajectories/trajectory_03_git_workflow.md)                     | Init repo, create feature branch, commit, push to remote          |
| 04 | [trajectory_04_python_script.md](trajectories/trajectory_04_python_script.md)                   | Write and run a Python script that averages a CSV column          |
| 05 | [trajectory_05_docker_setup.md](trajectories/trajectory_05_docker_setup.md)                     | Containerize a simple Flask app                                   |
| 06 | [trajectory_06_environment_setup.md](trajectories/trajectory_06_environment_setup.md)           | Set up a Python venv with specific dependencies                   |

All six are written for a Linux or macOS shell. Most of them work on Windows
with minor command swaps (`python` vs `python3`, `\` vs `/`, etc.) - the
trajectory itself flags those spots.

---

## Why does this exist?

Two reasons.

First, when you start training an agent to drive a computer, you very
quickly notice that "the model knows the commands" is not the bottleneck.
The bottleneck is judgement - knowing *when* to verify, *what* a successful
step actually looks like, and *how* to recover when something rattles. The
only way to teach that is to show it, repeatedly, on real tasks.

Second, these trajectories double as a sanity check for humans. If you
can't write the steps down cleanly, you don't actually understand the task
well enough to evaluate an agent doing it.

---

## Contributing

If you want to add a trajectory:

1. Copy [`TEMPLATE.md`](TEMPLATE.md) into `trajectories/` with a new number.
2. Fill it in. Run the steps yourself on a clean machine or container.
3. Don't skip the failure-modes section - it's the most useful part.
4. Open a PR.

A good trajectory takes maybe an hour to write properly. That's normal.

---

## License

Public domain - use it however you like.
