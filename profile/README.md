# Cladix

**Cladix is an open-source execution layer for AI agents.**

**Durable. Forkable. Elastic. Secure. Governed.**

A coding agent spends an hour reproducing a build failure. It needs to wait
overnight for review, then try three fixes. An RL trainer might need hundreds
of attempts from the same starting point. Both have a reason to save the work
that got them there.

**Developer preview.** The source repository is currently private. The diagram
shows the execution model we are building toward.

![One task waits for review, branches into three attempts and authorizes only the selected patch for publication. Worker demand changes while the task keeps its history.](https://raw.githubusercontent.com/cladix-os/.github/main/profile/task-lifecycle.svg)

## Where we are headed

- **Durable.** Keep progress when the machine changes.
- **Forkable.** Explore alternatives from a shared starting point.
- **Elastic.** Match compute to demand, from long waits to bursts of rollouts.
- **Secure.** Isolate each attempt and limit its access to data and tools.
- **Governed.** Keep people in control of consequential actions and make their outcomes traceable.

## What works today

The local Docker preview can pause processes, resize memory and fork a
filesystem into independent writable copies. A pause retains memory.
A fork starts fresh processes. Recovering a complete session on another
worker remains a goal.

A checkpoint can restore the workspace. It cannot undo a published patch.
If a worker disappears after publishing, its replacement needs to check what
happened before it retries. That is why the execution history matters as much
as the snapshot.
