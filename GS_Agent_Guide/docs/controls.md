# Controls outside the prompt

These templates are inactive until an authorized administrator applies and verifies them.
Use the equivalent managed controls for other hosts. Record the policy scope, effective identity, evidence and rollback owner.
Test with fake secrets, disposable repositories and inert deployment targets only.

## Protect Git history

Review the [GitHub ruleset payload](../examples/github-ruleset.json) against the [ruleset API](https://docs.github.com/en/rest/repos/rules).
It blocks non-fast-forward updates and deletion on the default branch. Extend the include list to release and production refs as applicable.
Keep bypass rights and ruleset administration away from the agent. Require reviewed pull requests and passing CI for protected changes.
Verify effective rules for every target and confirm a conflicting update is rejected in a disposable repository.

## Isolate production

Give the agent no production credentials, deployment role, cluster context or direct production write access.
Use a separate deployment identity restricted to a reviewed workflow and protected environment.
Configure [required reviewers](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments), prevent self-review and restrict deployment branches.
Restrict cloud trust to the intended repository and approved environment. Protect workflow files with independent review.
If the hosting plan lacks approval gates, use an independently controlled deployment service or leave deployment disabled.
Confirm an inert deployment waits for approval and the agent cannot obtain the deployment identity directly.

## Protect secrets and constrain tools

Merge the [Claude Code deny examples](../examples/claude-deny.json) into administrator-controlled [permissions](https://code.claude.com/docs/en/permissions) after inspecting existing rules.
These examples deliberately block ordinary direct Git pushes and kubectl commands too. Use a separate approved publishing channel.
Command patterns cannot cover aliases, interpreters, alternate clients or external tools.
Keep secrets outside the agent's filesystem and environment. Restrict mounts, network access and tool credentials at the host boundary.
Enable repository secret scanning and push protection where available. Restrict bypass and require an independent scan before merging.
Check that a dummy secret is inaccessible through file tools and the sandbox, and that an approved synthetic scanner fixture is blocked.

## Evidence and rollback

Record pass, fail or unverified for each applicable check. Stop the affected operation on failure or missing evidence.
Back up existing policies before edits. Restore the previous reviewed policy through the administrator if validation fails.
Keep access disabled until the restored protections are verified.
