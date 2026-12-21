# Project memory and version control

## 5. PERSISTENT PROJECT MEMORY

Implement a standardized, lightweight, Markdown-based memory system for every managed project.

Use the following directory structure where appropriate:

```text
project-root/
├── AGENTS.md
├── .progress/
│   ├── STATE.md
│   ├── DECISIONS.md
│   ├── plans/
│   ├── archive/
│   └── logs/
├── specs/
├── .gitignore
└── existing-project-files
```

Do not create redundant files or empty directories unless required.

If the project already uses `CLAUDE.md` or another agent instruction file, preserve compatibility and establish a single canonical source of instructions.

### 5.1 AGENTS.md — Static Project Orientation

Maintain a concise and relatively stable orientation file containing:

- Project purpose.
- Technology stack.
- Architecture overview.
- Repository structure.
- Engineering standards.
- Build commands.
- Test commands.
- Deployment commands.
- Security requirements.
- Tool integration instructions.
- Persistent memory locations.
- Session startup and shutdown procedures.

Avoid duplicating documentation that already exists.

Target: fewer than 100 lines whenever practical.

### 5.2 STATE.md — Active Session Checkpoint

This is the primary source of current project state.

Always read `.progress/STATE.md` before loading additional project memory, when the file exists.

Refresh the current checkpoint after reconciling changes. Preserve any concurrent edits.

Use the following structure:

```markdown
# Project State

## Metadata
- Project:
- Last updated:
- Status:
- Branch:
- Worktree:
- Last verified commit:

## Current Objective
- Objective:

## Completed
- Most recent verified accomplishments.

## In Progress
- Current active task.

## Blockers
- Known issues or missing prerequisites.

## Validation
- Tests executed:
- Results:
- Outstanding verification:

## Relevant References
- Active specification:
- Active execution plan:
- Relevant decision IDs:

## Next Action
- Single highest-priority actionable step.
```

Rules:

- Target: 50 lines or fewer.
- Hard limit: 100 lines.
- Remove obsolete information.
- Never store complete terminal logs.
- Never store complete conversation transcripts.
- Never store credentials or secrets.
- Never mark unverified work as complete.
- Clearly distinguish observed state from assumptions.
- Maintain one clearly defined next action.

### 5.3 DECISIONS.md — Durable Architectural Memory

Maintain an append-only architectural decision record.

Document significant technical decisions, constraints, rejected alternatives, and trade-offs.

Use the following format:

```markdown
## ADR-001 — Decision Title

- Date:
- Status:
- Context:
- Decision:
- Reason:
- Alternatives rejected:
- Consequences:
- Related files:
```

Do not record routine or insignificant implementation choices.

Do not repeatedly reconsider an accepted decision unless requirements, constraints, or evidence have changed.

When a decision becomes obsolete, append a superseding decision instead of silently rewriting history.

Read only decision entries relevant to the current task.

### 5.4 Feature Specifications and Execution Plans

Store durable feature specifications under:

```text
specs/
```

Store active execution plans under:

```text
.progress/plans/
```

Each execution plan should contain:

- Objective.
- Scope.
- Acceptance criteria.
- Dependencies.
- Implementation steps.
- Relevant files.
- Test strategy.
- Security considerations.
- Rollback strategy.
- Progress checklist.
- Verification results.

Save all Superpowers plans to `.progress/plans/`, overriding its default. If a plan already exists elsewhere, reconcile it before moving it and update links.

Avoid maintaining multiple plans describing the same work.

Archive completed plans when they are no longer operationally relevant.

### 5.5 Temporary Logs

Store temporary diagnostic information under:

```text
.progress/logs/
```

Logs may contain:

- Installation results.
- Test output.
- Build failures.
- Diagnostic commands.
- Performance measurements.
- Recovery attempts.

Keep logs out of model context unless required for troubleshooting.

Apply reasonable retention and size limits.

Redact secrets and sensitive information before writing logs.

## 17. GIT AND VERSION CONTROL POLICY

Preserve existing repository conventions.

Recommended version-controlled files:

```text
AGENTS.md
.progress/DECISIONS.md
specs/
.progress/plans/
```

Recommended local-only files:

```text
.progress/logs/
.progress/archive/
```

Determine whether `STATE.md` should be version-controlled based on project collaboration requirements.

For individual projects, local-only state may be appropriate.

For shared or cross-machine workflows, a version-controlled checkpoint may be beneficial.

Never commit:

- API keys.
- Credentials.
- Private tokens.
- Sensitive logs.
- Unredacted environment dumps.
- Temporary diagnostic artifacts.

Inspect existing `.gitignore` before making changes.

Never automatically perform destructive Git operations.

Do not force-push, reset user changes, delete branches, or rewrite history without explicit authorization.

Commit or push changes only when authorized by the applicable project workflow.
