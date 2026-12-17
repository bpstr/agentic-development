# OpenAI inference hosting

Official documentation: [API quickstart](https://developers.openai.com/api/docs/quickstart), [Model catalog](https://developers.openai.com/api/docs/models), [Pricing](https://developers.openai.com/api/docs/pricing).

OpenAI's direct model APIs host inference on provider infrastructure. The application selects a compatible model and endpoint, sends input, and receives output or streamed events. This hosting role is separate from the managed Agents API harness.

For a basic server-side call, install `openai`, set `OPENAI_API_KEY`, and set `MODEL_ID` to an available model supporting the Responses API:

```python
import os
from openai import OpenAI

client = OpenAI()
response = client.responses.create(
    model=os.environ["MODEL_ID"],
    input="Explain a database transaction in one sentence.",
)
print(response.output_text)
```

A tool-capable model can request application functions, while configured hosted tools execute according to their own API contract. Identify which side runs each tool before designing timeouts, credentials, and callbacks.

Use project-scoped credentials in server infrastructure, record request IDs and usage, and handle rate limits with bounded retries. Select an explicit model or deliberate alias policy so evaluation results remain interpretable after model updates.

Hosted inference avoids operating model hardware, but the application still owns its queue, domain authorization, and business state. Review endpoint-specific retention and storage controls, supported regions, and capacity requirements before deployment. A completion request's latency should be measured separately from queue time, tool execution, and user-interface delivery.


## Service tiers and policy compatibility

[Ultrafast mode](https://developers.openai.com/api/docs/guides/ultrafast-mode) supports a separate `service_tier: "ultrafast"` option in **Responses API** requests for compatible GPT-6.1 Sol and GPT-6 Astra models. It has distinct pricing and rate limits; GPT-6.1 Sol supports US, EU, and global processing, while Astra supports US/global, not EU. For managed Agents API execution, `agent.service_tier` is nested inside the agent configuration instead.

Since October 21, 2026, [OpenAI project and organization tier restrictions](https://developers.openai.com/api/docs/changelog) can reject disallowed tiers. Even an omitted, automatic, or legacy `fast` setting (mapped to Priority) can return a `400` policy error. Validate tier eligibility during deployment, keep residency and tier settings aligned, and do not blindly retry policy denials. Scale Tier, Priority, and Ultrafast have different cost and throughput contracts.

## Organization-level API controls

The [December 4, 2026 Admin API update](https://developers.openai.com/api/docs/changelog) exposes organization profile management through `/v1/organization`, service-tier restrictions through `/v1/organization/service_tier_settings`, and controls over creation of user-owned project keys and service-account keys through `/v1/organization/api_key_settings`. These require an Admin API key, not an ordinary inference key. Supported SDKs, the OpenAI CLI and Terraform provider also expose the management surface. Review the [Admin API reference](https://developers.openai.com/api/reference/resources/admin/subresources/organization/) before changing policy. Keep administrative credentials outside agent tool environments; use read-back verification and approved configuration changes instead of relying on inference failures to discover settings drift.

The [Go SDK 4.0](https://github.com/openai/openai-go/releases/tag/v4.0.0) (December 2) and [Java SDK 5.0](https://github.com/openai/openai-java/releases/tag/v5.0.0) (December 6) remove retired API surfaces. Go also changes serialization and authentication/webhook verification; Java introduces a standalone Responses package and changes runtime dependencies. Pin major versions and re-test serialization, authentication, webhooks and typed Responses handling before upgrading; do not assume REST compatibility implies source compatibility.

On December 15, 2026, the [self-serve fine-tuning API and dashboard shut down](https://developers.openai.com/api/docs/deprecations). Creating training jobs and retrieving their history are no longer available through that interface. Existing accessible fine-tuned model IDs remain usable for inference until their base models retire; list accessible models with `GET /v1/models`. Inventory existing checkpoints and retain previously exported training metadata independently. This is a provider-service retirement, not a change to the fine-tuning technique itself.

The same day's [Admin API changelog](https://developers.openai.com/api/docs/changelog?mw_entry=2026-09-10-f35b72a1a7114c5e) adds organization webhook endpoint and event-type management. Use an Admin API key for configuration. A test event's `success: true` does not mean your receiver accepted the event; inspect the returned HTTP `status_code` and verify downstream processing separately.
