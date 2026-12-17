# Claude Managed Agents

Official documentation: [overview](https://platform.claude.com/docs/en/managed-agents/overview), [quickstart](https://platform.claude.com/docs/en/managed-agents/quickstart), [sessions](https://platform.claude.com/docs/en/managed-agents/sessions), [GitHub integration](https://platform.claude.com/docs/en/managed-agents/github).

Claude Managed Agents is Anthropic's stateful asynchronous agent harness, offered both as a hosted service and in a separately distributed, access-gated self-hosted service configuration. An agent supplies behavior and tools, an environment supplies execution configuration, and a session records an instance of work. It is distinct from Messages inference, the [Claude Code cloud product and routines](../../../development/coding-agents/tools/claude-code.md), and an Agent SDK process that you host yourself.

A self-hosted sandbox changes where commands execute while the harness remains Anthropic-managed; self-hosting the **entire service** is a distinct deployment. Neither that choice nor a consumer subscription automatically establishes the developer API's repository permissions, billing, or data-retention contract.

## Create the agent and environment

Configure a Claude Platform API key as `ANTHROPIC_API_KEY`. The managed endpoints use the `managed-agents-2026-04-01` beta; their SDK methods add the header. Pin the SDK/CLI versions used in production and test schema changes before upgrading. These examples create provider resources and paid work when executed, not offline agents.

Install the CLI and SDK. Create the sample configuration files in a scratch directory, not inside the repository being audited:

```bash
brew install anthropics/tap/ant
python -m pip install anthropic
```

Save `audit-agent.md` with this frontmatter and instruction body:

```markdown
---
name: Repository audit
model: claude-opus-5-5
tools:
  - type: agent_toolset_20260401
    default_config:
      enabled: false
    configs:
      - name: bash
        enabled: true
      - name: read
        enabled: true
      - name: write
        enabled: true
---
Read the supplied repository and its instructions.
Report documentation gaps with exact file references.
Do not edit repository files, perform web research, push, open PRs, or merge.
Write the requested report outside the repository.
```

Only the named tools are enabled. This is not an enforced read-only filesystem: Bash can write even without a dedicated write tool. Apply [permission policies](https://platform.claude.com/docs/en/managed-agents/permission-policies) and execution boundaries for stricter tasks. Hosted web search/fetch execute outside the sandbox but ARE now also constrained by the cloud environment network allowlist when networking is `limited`. Configure the tools' own `allowed_domains` as well; domains outside `allowed_hosts` cause validation errors, and allowed hosts may still receive data through shell tools. [Web tool restrictions](https://platform.claude.com/docs/en/managed-agents/tools-web-restrictions). [Tool configuration](https://platform.claude.com/docs/en/managed-agents/tools)

Save `audit-environment.yaml`:

```yaml
name: repository-audit
config:
  type: cloud
  networking:
    type: limited
    allowed_hosts:
      - github.com
    allow_mcp_servers: false
    allow_package_managers: false
```

This example needs no application packages. For an application, configure its locked dependencies and test services deliberately. Limited networking with package installation requires the corresponding package-manager setting; do not make networking unrestricted merely to hide setup errors. Reusing an environment creates separate per-session sandboxes, not a shared working directory. [Environments](https://platform.claude.com/docs/en/managed-agents/environments)

Apply the configurations and save the resulting IDs as `CLAUDE_AGENT_ID` and `CLAUDE_ENVIRONMENT_ID`:

```bash
: "${ANTHROPIC_API_KEY:?Set a Claude Platform API key}"
ant apply audit-agent.md
ant apply audit-environment.yaml
```

The `ant apply` workflow keeps local resource mappings in `claude-lock.json`; preserve them with your integration configuration outside the audited repository. [Configuration workflow](https://platform.claude.com/docs/en/managed-agents/quickstart)

## Mount a repository and start a bounded run

Export `GITHUB_READ_TOKEN` with read access to the selected repository and `REPO_SHA` as the full existing commit to inspect. The repository resource requires an authorization token and a URL without a `.git` suffix. Use a narrowly scoped GitHub App installation token or fine-grained token; the API key does not supply GitHub authorization. [Repository resources](https://platform.claude.com/docs/en/managed-agents/github)

```python
import os
import re
import tempfile
from pathlib import Path
from anthropic import Anthropic

required = (
    "ANTHROPIC_API_KEY", "CLAUDE_AGENT_ID", "CLAUDE_ENVIRONMENT_ID",
    "GITHUB_READ_TOKEN", "REPO_SHA",
)
missing = [name for name in required if not os.environ.get(name)]
if missing:
    raise SystemExit(f"Missing variables: {', '.join(missing)}")
if not re.fullmatch(r"[0-9a-fA-F]{40}", os.environ["REPO_SHA"]):
    raise SystemExit("REPO_SHA must be a full 40-character commit SHA")

client = Anthropic(max_retries=0)
session = client.beta.sessions.create(
    agent=os.environ["CLAUDE_AGENT_ID"],
    environment_id=os.environ["CLAUDE_ENVIRONMENT_ID"],
    title="Cloud documentation audit",
    resources=[{
        "type": "github_repository",
        "url": "https://github.com/bpstr/agentic-development",
        "mount_path": "/workspace/repo",
        "authorization_token": os.environ["GITHUB_READ_TOKEN"],
        "checkout": {"type": "commit", "sha": os.environ["REPO_SHA"]},
    }],
    budget={
        "type": "limit",
        "max_list_cost": {"amount": "500", "currency": "USD"},
    },
)
run_dir = Path(tempfile.mkdtemp(prefix="claude-audit-"))
(run_dir / "session-id.txt").write_text(session.id + "\n", encoding="utf-8")
print(f"Session {session.id}; recovery record: {run_dir}", flush=True)

interrupted = False
observed_idle = False
with client.beta.sessions.events.stream(session.id) as stream:
    client.beta.sessions.events.send(session.id, events=[{
        "type": "user.message",
        "content": [{"type": "text", "text": (
            "Audit /workspace/repo for cloud coding and managed-agent coverage. "
            "Read AGENTS.md. Write /mnt/session/outputs/cloud-audit.md with the "
            "inspected SHA, file references, and proposed gaps. "
            "Do not edit repository files or perform external research."
        )}],
    }])
    for event in stream:
        print(event, flush=True)
        if event.type == "user.interrupt":
            interrupted = True
        if event.type == "session.status_idle":
            observed_idle = True
            reason = event.stop_reason.type if event.stop_reason else "unknown"
            if reason != "end_turn" or interrupted:
                raise SystemExit(f"Run needs inspection: {reason}; interrupted={interrupted}")
            break
if not observed_idle:
    raise SystemExit("Stream ended without idle; recover the saved session")
print("Turn ended. Retrieve and verify the report before accepting the result.")
```

Persist the session ID in your application database before submitting work. The snippet disables SDK retries so an ambiguous create/send failure is not blindly repeated. Recover the existing session and event history before retrying a mutation; HTTP acceptance is not task completion. [Python SDK](https://github.com/anthropics/anthropic-sdk-python), [session operations](https://platform.claude.com/docs/en/managed-agents/session-operations)

## Pauses, approvals, and interruption

At session-level idle, inspect `stop_reason.type`. `requires_action` needs a custom-tool result or tool confirmation; `budget_reached` is a spending pause. `end_turn` is also used after interruption, so track interrupt events and verify outputs rather than using it as a universal success flag. A disconnected client must resume observation, not submit the task again. [Event stream](https://platform.claude.com/docs/en/managed-agents/events-and-streaming)

For a pending confirmation, resolve its tool-use event ID, validate the user/session/action, and send `user.tool_confirmation` with `tool_use_id` and `result: "allow"` or `"deny"`. Never approve every pending call automatically. The tool-policy decision and the task's business authorization are separate checks. [Permission policies](https://platform.claude.com/docs/en/managed-agents/permission-policies)

A deliberate interrupt uses an existing session ID:

```python
import os
from anthropic import Anthropic

client = Anthropic(max_retries=0)
client.beta.sessions.events.send(
    os.environ["CLAUDE_SESSION_ID"],
    events=[{"type": "user.interrupt"}],
)
```

An interrupt is not rollback or proof that every in-flight effect stopped. To continue an ordinary idle session, send a new `user.message` on the same session. Budget exhaustion follows different rules: changing its budget can resume paused work automatically, so increasing a limit is itself a spending authorization. [Run control](https://platform.claude.com/docs/en/managed-agents/events-and-streaming)

## Download the report

Claude's managed output directory is `/mnt/session/outputs/`, not OpenAI's `/workspace/outputs`. Files can appear shortly after idle; use bounded polling in production. Filtering Files API results by session requires the explicit managed-agents beta header even though session SDK methods add it automatically. [Session files](https://platform.claude.com/docs/en/managed-agents/files)

Restore the saved ID as `CLAUDE_SESSION_ID`. This example refuses ambiguous matches and writes to a fixed local destination:

```python
import os
from pathlib import Path
from anthropic import Anthropic

client = Anthropic()
files = client.beta.files.list(
    scope_id=os.environ["CLAUDE_SESSION_ID"],
    betas=["managed-agents-2026-04-01"],
)
matches = [file for file in files if file.filename == "cloud-audit.md"]
if len(matches) != 1:
    raise SystemExit("Expected one report; inspect the file list or retry its listing")
destination = Path("cloud-audit.md")
if destination.exists():
    raise SystemExit("Refusing to overwrite a local report")
client.files.download(matches[0].id).write_to_file(destination)
print(destination)
```

For repeated revisions, use unique output names and record the selected file ID. Export deliverables before relying on sandbox persistence: session history and sandbox state have different lifetimes. The current sandbox checkpoint window is 30 days from creation, not a sliding window extended by activity. [Session persistence](https://platform.claude.com/docs/en/managed-agents/events-and-streaming)

## Budgets and billing

The creation example's `"500"` is a whole-number string in **US cents**, so the limit is $5, not $500. Set a budget at creation; it cannot be attached later to an unbudgeted session. Enforcement stops new model requests rather than cutting an admitted request short, allowing an in-flight overshoot per thread. Use the session-level usage and stop reason, including when other threads await approval. Do not automatically remove or increase limits. [Budget semantics](https://platform.claude.com/docs/en/managed-agents/budgets)

On September 21, 2026, Managed Agents bills model tokens plus $0.08 per active session-hour, excluding idle time. This replaces rather than adds a separate code-execution container-hour charge. Standard `claude-opus-5` rates are $5 per million input tokens, $0.50 cached input, and $25 output, with separate cache-write and other modifiers. An illustrative 200,000 uncached input tokens, 20,000 output tokens, and 30 active minutes total $1.54 before additional tools/modifiers. These are accumulated run tokens, not just the original prompt, and this is not a measured task price. [Pricing](https://platform.claude.com/docs/en/about-claude/pricing)

Repository mounting is not permission to publish. Use read-scoped checkout credentials and a separately controlled publisher for branches/PRs. Plan token renewal for long runs, keep API keys out of sandbox environment variables, preserve evidence outside transient sandboxes, and apply the [cloud lifecycle and failure tests](../../../development/coding-agents/cloud-coding-agents.md).

## Dynamic workflows and independent run lifecycle (beta)

[Dynamic workflows](https://platform.claude.com/docs/en/managed-agents/workflow-runs) let the primary managed agent write an execution program that fans out to other agents and aggregates their results across phases. Enable the documented `multiagent` workflow configuration under the existing `managed-agents-2026-04-01` beta contract. A workflow run is a background execution distinct from the visible conversation, ordinary subagent turn, and session idle status. Only the primary agent can start a run; run threads cannot nest new workflow runs.

Track every run by `workflow_run_id` and replay the session event history after reconnecting. `workflow_run.created`, `status_running`, `status_idle`, phase events, and `status_ended` report its lifecycle, with a default 24-hour lifetime even while paused. A `completed` run result does **not** certify that every subthread succeeded. Verify the run's thread outcomes, artifacts, and any changes to external systems. Wait for all observed runs to end and a subsequent session `end_turn` before reporting the user request completed. Runs add thread, cost, budget, and duplicate side-effect concerns: use idempotent operations and explicit approvals.

## Web tool network boundary

For cloud environments with `networking.type: limited`, the [Managed Agents web restrictions](https://platform.claude.com/docs/en/managed-agents/tools-web-restrictions) now apply environment `allowed_hosts` to Anthropic-hosted `web_search` and `web_fetch` as well as to sandbox networking. Configure per-tool `allowed_domains` or `blocked_domains` separately; the allowed tool domains must fit within the environment host allowlist. Search omits blocked-host results and fetch returns `url_not_allowed`; a narrow shell host allowlist alone does not prevent all requests to an allowed host. Recheck old sessions after tightening an environment, since already-running sessions can retain previous limits.

Starting December 15, 2026, Anthropic is enforcing additional [Claude API restrictions inside limited cloud sandboxes](https://platform.claude.com/docs/en/managed-agents/limited-sandbox-api-calls), even if `api.anthropic.com` is allowlisted. Cross-organization credentials and certain control-plane operations (including memory-store mutations) can fail with 400, 403 or 404 during a staged rollout. Move affected calls to a trusted external backend with the original authorized identity rather than swapping keys to bypass policy. Mounted memory-store access is distinct from direct API mutations. Verify affected call classes and test policy-denial handling.

## Self-hosted Managed Agents service

Anthropic [introduced self-hosted Claude Managed Agents on November 12, 2026](https://platform.claude.com/docs/en/release-notes/overview). Unlike self-hosted **sandboxes** alone, this option runs both the agent-service API/loop and isolated execution sandboxes on your infrastructure. Your PostgreSQL database stores agents, sessions, and session history. Model inference still runs at Anthropic or a configured supported provider; it does not self-host Claude weights. This is an access-gated distribution: contact the Anthropic account team to obtain release artifacts.

The [self-hosted overview](https://platform.claude.com/docs/en/managed-agents/self-hosted) separates operator responsibilities, supported inference paths, and service-specific feature differences. SDK and `ant` CLI calls can target the self-hosted service using its base URL, but do **not** assume every hosted-only feature is present. The [Docker Compose quickstart](https://platform.claude.com/docs/en/managed-agents/self-hosted/quickstart) is intended for **local development**, with server, PostgreSQL, workers, and per-session sandbox containers. It serves plain HTTP; never expose it unprotected. Anthropic documents Kubernetes Helm deployment for production; review access controls, secrets, database durability/backups, isolation, network egress, upgrades, session recovery and worker capacity.

Choose the whole self-hosted service when session data and the control plane must remain on your infrastructure, not merely when shell execution requires a private network. A private service is not itself zero data retention at the inference provider: review model-hosting data policies independently.

## Amazon Bedrock deployment (beta)

On December 1, 2026, [Claude Managed Agents for Amazon Bedrock](https://platform.claude.com/docs/en/managed-agents/amazon-bedrock) became available in beta. AWS operates the service, bills usage, and authorizes requests through IAM. Built-in tool execution runs in the customer's AWS account or on its own machine; AgentCore Runtime provides a per-session container, AgentCore Gateway mediates MCP access, and EventBridge can supply scheduled triggers.

Use the SDK's `AnthropicBedrock` client with `AWS_REGION` and the AWS credential chain (unset `AWS_BEARER_TOKEN_BEDROCK` for signed requests), targeting the Bedrock regional `/anthropic` endpoint. The SDK exposes `client.beta.agents`, `client.beta.sessions`, and `client.beta.memory_stores`; agent creation requires an `execution_identity` and platform-specific model identifiers. This is not the Bedrock Mantle inference client or the direct Anthropic-hosted Managed Agents deployment. Check AWS regional availability, feature differences, billing, and IAM policies before migrating.

The platform defaults toolsets without an explicit permission policy to `auto` where available or `always_ask` otherwise. Persist explicit policy and review resolved tool configurations; a policy default is not a substitute for application and IAM authorization. For Opus 4.8, remove fast mode from saved model configurations or migrate to Opus 5.5: the November 30 retirement also affects Managed Agents, and model updates create new agent versions.

## Async session tools and custom-tool policies

On December 9, 2026, Claude Managed Agents added [async tools in beta](https://platform.claude.com/docs/en/managed-agents/async-tools). Enable them at session creation with `async_tools: {"type":"enabled"}` and follow the session event contract, not the Messages API's wait-tool loop. The managed harness runs scripts that invoke built-in, custom and MCP tools; their interleaved call events still need correlation. The hosted feature is beta on the Claude API and Anthropic-managed AWS/Google Cloud surfaces; check the supported model matrix and retention exclusions. Work and conversation can continue during a pending call, including an approval. React to the specific tool-use event rather than waiting for session idle, which might never arrive while other work continues.

[Permission policies](https://platform.claude.com/docs/en/managed-agents/permission-policies) now cover custom tools as well. In the Claude API, omitting a custom-tool policy resolves to `always_allow`; set `auto` for provider evaluation or `always_ask` when a person must review each invocation. On tool-use events, inspect `evaluated_permission` and `evaluation`; dispatch only allowed custom calls and correlate confirmation with the event ID. A provider denial cannot be overridden by a confirmation. Older events and some Bedrock/self-hosted configurations may omit those fields; handle the exact platform contract and fail closed for consequential actions. Update the `ant` CLI before applying older configurations. Existing sessions retain their own tool settings unless explicitly updated.

## Agent-owned MCP authorization

[Workload authorization grants](https://platform.claude.com/docs/en/managed-agents/workload-authorization-grants) became an access-gated beta on December 8, 2026, and the [self-hosted variant](https://platform.claude.com/docs/en/managed-agents/self-hosted/workload-authorization-grants) followed on December 9. A vault credential of type `wag` identifies the target MCP server; register the issuer with that server's authorization service. For a call, the agent service signs a short-lived grant identifying the workload, exchanges it for an OAuth access token, and uses that token for MCP. The authorization server must support the draft WAG mechanism and enforce its own trust, audience, tenant and scope checks.

This is appropriate for a service agent acting in its own name, not a substitute for delegated user authorization. Shared vaults do not imply shared agent identities. The hosted beta is not ZDR or HIPAA eligible. In self-hosted deployments, pausing an agent can interrupt active sessions and reject new work, but some existing work can continue; consult [pause behavior](https://platform.claude.com/docs/en/managed-agents/self-hosted/pause-an-agent) before treating a pause as a security containment guarantee.
