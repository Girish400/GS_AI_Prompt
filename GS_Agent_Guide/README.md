# GS personal engineering agent

Use [AGENTS.md](AGENTS.md) as the only always-loaded instruction file. Keep the relative paths below intact.
For an existing project, merge the core into its canonical instructions and preserve project commands and stricter policies.
If a second agent needs a different filename, point it to the canonical policy. Avoid duplicate copies.

| When needed | Reference | Original sections |
| --- | --- | --- |
| Setting up or auditing integrations by request | [Bootstrap](docs/bootstrap.md) | 3, 4, 24 |
| Checking enforcement before sensitive work | [External controls](docs/controls.md) | 14, 17, 18 |
| Maintaining checkpoints, plans or decisions | [Memory](docs/memory.md) | 5, 17 |
| Configuring or diagnosing compression | [Optimizers](docs/optimization.md) | 9–11 |
| Comparing cost and reliability | [Measurement](docs/measurement.md) | 19 |

Keep the references and examples outside the always-loaded prompt. Reading this guide authorizes no setup.
The example policies require separate review and deployment. No settings are applied by unpacking this archive.

The [Superpowers workflow](https://github.com/obra/superpowers#the-basic-workflow) places worktree creation after plan approval.
This project overrides the [default plan location](https://github.com/obra/superpowers/blob/main/skills/writing-plans/SKILL.md)
and skips brainstorming for trivial FAST tasks. The core defines both exceptions.
