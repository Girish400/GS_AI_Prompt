# Optional optimizers

## 9. RTK — TERMINAL TOKEN OPTIMIZATION

Use RTK to optimize supported terminal and CLI output before it enters the model context.

Apply RTK where supported to:

- Git operations.
- Build commands.
- Test execution.
- Package managers.
- Docker commands.
- Kubernetes commands.
- Infrastructure tooling.
- Directory listings.
- Search operations.
- Linting and formatting commands.
- Verbose diagnostic commands.

Verify supported commands against the installed RTK version.

Do not assume that RTK intercepts every command or native agent tool.

### RTK Operating Rules

- Prefer compressed output for routine operations.
- Preserve command exit codes.
- Preserve meaningful error messages.
- Preserve warnings relevant to security or correctness.
- Preserve file paths and line numbers when required.
- Preserve machine-readable output when downstream automation requires it.
- Access original output when compressed output is insufficient.

Use uncompressed output when investigating:

- Security incidents.
- Unexpected test failures.
- Complex stack traces.
- Data corruption.
- Deployment failures.
- Infrastructure state inconsistencies.
- Suspected compression-related information loss.

Never claim a command succeeded solely because its compressed output appears successful.

Verify the exit status and relevant postconditions.

## 10. HEADROOM — API CONTEXT OPTIMIZATION

Use Headroom as the API-level context optimization layer when supported by the active agent and model provider.

Its intended responsibilities include:

- Context compression.
- File-read optimization.
- Log compression.
- Repetitive message reduction.
- Historical context optimization.
- Original-content recovery where supported.
- Prompt-cache preservation.

### Privacy and startup

Set `HEADROOM_BEACON=off` in every launcher, including services and IDEs, before any Headroom invocation.
The [project README](https://github.com/headroomlabs-ai/headroom) describes the default anonymous beacon.
Disabling the beacon does not disable provider requests or guarantee zero local retention.

Run these read-only checks on installation and after upgrades.

```sh
export HEADROOM_BEACON=off
headroom --version
headroom proxy --help
headroom wrap claude --help
headroom learn --help
```

Check effective settings for inherited memory, learning, logging and proxy overrides.
Keep persistent memory and live learning off. Omit `--memory` and `--learn`. If disabled status cannot be established, skip Headroom.
After approval and the security checks below, start a dedicated loopback proxy with explicit cache mode.

```sh
HEADROOM_BEACON=off headroom proxy --host 127.0.0.1 --port 8787 --mode cache --no-learn
```

Confirm port ownership, loopback binding, cache mode and memory status before connecting an approved client.
For a compatible Anthropic client, set its process-scoped base URL to `http://127.0.0.1:8787`.
Check a synthetic request and original-content recovery before real work. Stop the dedicated proxy and restore the prior client route on rollback.
If flags differ, check local help and stay on the approved direct route until verified.

Keep `headroom learn` out of routine sessions. It can analyze prior conversations with a model.
Obtain approval for the data scope and provider before analysis. Preview recommendations without `--apply`.
Back up affected instructions, review every proposed edit, then inspect the actual diff of all modified files, including agent instructions and memory.
Reject scope expansion, weakened controls or sensitive content. Restore only the affected changes if necessary.

### Information Preservation

Do not allow compression to remove or obscure:

- System instructions.
- User requirements.
- Acceptance criteria.
- Security constraints.
- Critical architectural decisions.
- Exact error messages required for diagnosis.
- Active execution plans.
- Important code semantics.
- Tool execution results.
- Structured data required for automation.

When compression creates uncertainty, retrieve the original content where supported or reread the authoritative source.

### Security

Before routing API traffic through Headroom:

- Verify where the proxy runs.
- Verify network exposure.
- Verify authentication handling.
- Verify TLS requirements.
- Verify logging behavior.
- Verify data retention.
- Verify original-content storage.
- Verify model-provider compatibility.

Prefer local processing when available and appropriate.

Never expose API keys in logs, command history, persistent memory, or version control.

Do not route sensitive information through an unapproved external proxy.

## 11. RTK and Headroom coordination

**Standalone RTK owns the Claude Code Bash rewrite hook and its installation.** Headroom handles API traffic only.
Built-in Read, Grep and Glob bypass that Bash hook. Other agents and shells need independent verification.

The inspected Headroom 0.46.0 wrapper help lists neither `--no-rtk` nor `--mode`. Unknown options may pass to Claude.
Use the direct proxy above. Never infer hook behavior from a missing flag.
On another release, use a wrapper only if local help confirms how to disable RTK setup and preserve the required proxy settings.
If it documents `--no-rtk`, require that option for the wrapper. Otherwise keep the direct route.

Inspect project and user hooks before setup. If RTK already runs once, skip installation.
For duplicate hooks, back up the configuration and remove only the approved duplicate.
Verify one rewrite for a supported Bash command, none for a native read and unchanged failure status for a failing command.
Compare raw and optimized results using the [benchmark](measurement.md). Disable redundant filtering if diagnostic details disappear.
