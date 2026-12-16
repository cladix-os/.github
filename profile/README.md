![Cladix Agent OS design. Long-running agents and bursts of reinforcement learning rollouts share five OS responsibilities. Continuity preserves work, elasticity adjusts compute, isolation separates branches, permissions govern actions, and learning connects each outcome to its starting state.](https://raw.githubusercontent.com/cladix-os/.github/main/profile/agent-os.svg)

**What should an operating system preserve when compute comes and goes?** A coding agent may wait overnight for a reviewer. A reinforcement learning trainer may need hundreds of attempts at once. Both need a way to pick up from a known state without carrying over another attempt's changes.

We’re building Cladix around these workloads. Our local prototype can pause a running process, resize its memory limit, and fork a filesystem into 1–32 independent copies. Forks share a starting point on disk. Each starts fresh processes.
