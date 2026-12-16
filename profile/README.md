# What should an operating system for agents preserve?

An agent can change models, lose a machine, wait a week for a decision and try three different solutions. **What makes that one task?** Our answer is a durable history of the goal, the attempts made so far and the actions that changed the outside world.

![Cladix design proposal. A task survives an idle interval with no compute, forks into three isolated attempts, and publishes only the approved patch. The OS tracks tasks, attempts, resource leases and external actions.](https://raw.githubusercontent.com/cladix-os/.github/main/profile/task-lifecycle.svg)

## Three rules for an Agent OS

**Work outlives compute.** A task owns its history and checkpoints. A worker borrows them for a limited time. Waiting for a reviewer can take zero workers. Exploring a hundred alternatives can take a hundred. The task keeps the same identity through both.

**A fork inherits a past, not a budget or a permission.** Each attempt gets its own writable state. The parent sets a shared spending limit and delegates only the access each attempt needs. A hundred reinforcement learning rollouts can start from the same checkpoint without multiplying the budget a hundredfold.

**Restoring a checkpoint cannot undo an external action.** Imagine a worker publishes a patch and crashes before it records the result. The next worker needs the original operation ID and a way to check what happened. If it cannot establish the outcome, it must surface that uncertainty before trying again.

The agent chooses what to try. A person or evaluator decides which result is useful. Cladix should make it possible to tell which attempt ran, what it could do and what it actually changed.

## Where we are today

This is a design proposal. Our local Docker prototype can pause processes, resize memory and fork a filesystem into 1–32 independent copies. Pausing retains memory. Forks start fresh processes. We test trajectory export separately with sample runs. End-to-end recovery, shared budgets and authorization across forks remain design goals.
