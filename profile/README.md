![Cladix Agent OS target architecture for long-running agents and RL rollout bursts. The design covers orchestration, branching, elastic scheduling, execution environments, security, governance and observability.](https://raw.githubusercontent.com/cladix-os/.github/main/profile/agent-os.svg?v=2)

**What should an operating system preserve when compute comes and goes?** A coding agent may wait overnight for a reviewer. A reinforcement learning trainer may need hundreds of attempts at once. Both need a way to pick up from a known state without carrying over another attempt's changes.

**How do you compare two attempts?** Our design links each run’s trajectory to its parent and the step where it branched. That gives an external evaluator a common starting point for comparing outcomes. The trainer decides how to score the attempts and update the model.

**What works today?** Our local prototype can pause a running process, resize its memory limit, and fork a filesystem into 1–32 independent copies. Each copy starts fresh processes. We test trajectory export separately with sample runs.
