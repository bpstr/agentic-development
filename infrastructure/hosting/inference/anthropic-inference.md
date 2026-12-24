# Anthropic inference hosting

Official documentation: [API overview](https://platform.claude.com/docs/en/api/overview), [Messages API](https://platform.claude.com/docs/en/api/messages), [Pricing](https://platform.claude.com/docs/en/about-claude/pricing).

Anthropic's direct API hosts Claude inference and returns typed message content. Its Messages API is the model-access surface for application-owned loops; Claude Managed Agents supplies a different, managed execution lifecycle.

Install `anthropic`, set `ANTHROPIC_API_KEY`, and choose an available `MODEL_ID`:

```python
import os
from anthropic import Anthropic

message = Anthropic().messages.create(
    model=os.environ["MODEL_ID"],
    max_tokens=256,
    messages=[{"role": "user", "content":
               "Explain optimistic locking in one sentence."}],
)
for block in message.content:
    if block.type == "text":
        print(block.text)
```

Treat the result as content blocks rather than assuming every response is one text string. A tool-use block proposes work that may need application execution; hosted tools have their own execution and billing contract.

Record stop reasons, usage, model identity, and provider request IDs. Bounded retry policies should distinguish invalid input, authentication failures, rate limits, and transient service errors. Replaying a model request is separate from repeating a tool mutation.

Claude can also be accessed through cloud platforms with different credentials, endpoint shapes, regions, and available features. Specify the actual serving surface in the deployment design rather than treating every Claude endpoint as operationally identical. Keep application state, user authorization, and artifact storage under explicit product ownership.

## Anthropic-managed Claude on Google Cloud

On October 22, 2026 Anthropic introduced [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/anthropic-managed). Unlike the **Google-managed Vertex AI** Claude offering, Anthropic operates this Claude API and Google Cloud IAM governs access while Cloud Marketplace bills usage. Setup activates an Anthropic organization associated with a Google Cloud project; do not assume it shares workspaces, quotas, retention settings, or identity with an existing Anthropic organization.

Enable `claude.googleapis.com` and the Marketplace subscription service, grant `roles/claude.user` (or a suitably limited role) to the service account, and configure project **and** Anthropic workspace IDs. The Python SDK exposes `AnthropicGoogleCloud` via `anthropic[google_cloud]`. Requests use Google access tokens, not an `x-api-key`, and route through a project/location/workspace-scoped base URL. Check available regions and models in the selected offering; the label 'Claude on Google Cloud' alone does not establish which operator, data boundary, API version, or billing contract applies.

## Linked billing for embedded Claude API integrations

Anthropic's [November 17, 2026 release notes](https://platform.claude.com/docs/en/release-notes/overview) introduce **Linked billing** in beta under `user-profiles-billing-2026-10-01`. A customer can link its own directly billed Claude organization and set an application-specific spend cap; the application's `/v1/messages` or `/v1/chat/completions` requests can then specify `billing_policy` to select who pays. The customer can unlink the app. This is not equivalent to an API-key resale agreement or an agent-level spend-control mechanism.

Gate the feature on availability and the explicit customer link. Resolve the authenticated tenant and billing agreement in trusted application state; never let model-generated content, an arbitrary workspace ID or unverified request body choose the payer. Handle revoked links, cap exhaustion, denied billing and retries without silently shifting charges to another organization. Track billed organization, request and application run separately so cost attribution survives a model or provider switch. Check the official beta contract before constructing SDK parameters.

For Amazon Bedrock deployments, [the December 23, 2026 service history](https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-ug-doc-history.html) adds EU geographic cross-Region inference profiles `eu.anthropic.claude-fable-5-2` and `eu.anthropic.claude-mythos-5-2`. Inference is processed within the EU, but may be routed among EU Regions. Verify entitlement, permitted source and destination Regions, data retention and other service components separately; geographic inference is not a blanket residency guarantee for every artifact or integration.
