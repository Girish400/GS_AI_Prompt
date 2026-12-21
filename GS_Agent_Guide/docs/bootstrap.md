# Setup and integration audit

Run only on explicit request. For a read-only audit, inspect and report. Skip writes, installation, live traffic, benchmarks and simulated changes unless separately authorized. Set `HEADROOM_BEACON=off` before invoking Headroom. Inspect setting names without dumping secrets.

## 3. INITIAL ENVIRONMENT DISCOVERY

Before installing, configuring, or modifying anything, perform a read-only environment audit.

Discover and verify:

- Operating system and version.
- CPU architecture.
- Available memory and disk space.
- Shell and terminal environment.
- Package managers.
- Git installation and configuration.
- Active AI agent and model provider.
- Available agent hooks, skills, plugins, and configuration mechanisms.
- Existing project directories.
- Existing agent configuration files.
- Installed versions of Superpowers, RTK, Ponytail, and Headroom.
- Existing proxies, environment variables, and API routing.
- Existing persistent memory systems.
- Potential compatibility issues and overlapping functionality.

Use the actual environment as the source of truth.

Consult official repositories and documentation to verify installation commands, configuration options, supported integrations, and current capabilities.

Never invent CLI commands, configuration properties, environment variables, installation paths, or integration mechanisms.

Classify every component as:

- INSTALLED AND VERIFIED
- INSTALLED BUT MISCONFIGURED
- NOT INSTALLED
- INCOMPATIBLE
- VERIFICATION REQUIRED
- OPTIONAL

Produce a concise discovery summary before making changes.

---

## 4. COMPONENT INSTALLATION AND INTEGRATION

If installation or integration is required:

1. Identify the official source.
2. Verify compatibility with the current environment.
3. Inspect existing configurations.
4. Identify dependencies and potential conflicts.
5. Back up affected configuration files.
6. Install using supported installation methods.
7. Configure only necessary features.
8. Verify individual component functionality.
9. Verify interoperability.
10. Record installation details and rollback instructions.

All installation and configuration operations must be idempotent.

Never reinstall a healthy component unnecessarily.

Do not overwrite existing user configurations without inspecting and preserving them.

Avoid global modifications when project-level configuration is sufficient.

Do not install additional frameworks unless they solve a demonstrated requirement.

## 24. INITIAL BOOTSTRAP EXECUTION

Use these phases when the user requests setup or an integration audit.

### Phase 1 — Read-Only Discovery

Audit the current environment and existing agent configuration.

Identify installed components, compatibility, integration mechanisms, and existing memory systems.

### Phase 2 — Integration Planning

Determine the appropriate configuration for:

- AI orchestration, including mode selection, approval checks, and recovery limits.
- Superpowers.
- Ponytail.
- RTK.
- Headroom.
- Markdown persistent memory.

Identify redundant functionality and configuration conflicts.

Review [external controls](controls.md) and [optimizer ownership](optimization.md). Produce a concise integration plan with risks, prerequisites, and rollback procedures.

### Phase 3 — Safe Implementation

After obtaining any required authorization:

- Back up existing configurations.
- Install missing approved components.
- Configure supported integrations.
- Establish canonical project instructions.
- Create only needed [project memory](memory.md) files.
- Configure temporary log exclusions.
- Enable only approved optimizers after checking privacy settings and hook ownership.
- Preserve existing agent functionality.

### Phase 4 — Individual Verification

Verify each component independently.

Confirm actual functionality rather than relying on installation status.

### Phase 5 — End-to-End Verification

Execute a representative, isolated engineering task that validates:

- Session initialization.
- Orchestration decisions for a direct task and a multi-step change.
- Recovery after a simulated failure without duplicating a completed action.
- A simulated permission denial that stops the affected write.
- Persistent memory loading.
- Superpowers workflow.
- Ponytail implementation behavior.
- RTK terminal compression.
- Headroom context optimization.
- Test execution.
- Checkpoint creation.
- Cross-session task resumption.

Do not modify production systems for testing.

### Phase 6 — Optimization Benchmark

Use the [measurement procedure](measurement.md). Measure available token, cache, cost, latency, and correctness metrics.

Identify redundant compression and unnecessary context loading.

Recommend and apply safe, authorized optimizations.

### Phase 7 — Final Operational Report

Produce a concise report containing:

- Installed components and versions.
- Integration status.
- Configuration file locations.
- Persistent memory structure.
- Verification results.
- Measured optimization results.
- Known limitations.
- Security considerations.
- Rollback procedures.
- Remaining manual actions.
- Overall operational readiness.
