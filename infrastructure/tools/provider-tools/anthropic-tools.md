# Anthropic tool execution

[Official tool overview](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview) · [Handling tool calls](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls) · [Web search](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool)

Claude distinguishes client tools, implemented by the application, from server tools executed by Anthropic. Both participate in structured message content, but their execution owners and result types differ.

## Define a client tool

This illustrative definition belongs in a Messages request's `tools` array:

```json
{
  "name": "get_task",
  "description": "Read a task by its exact key.",
  "input_schema": {
    "type": "object",
    "properties": {"key": {"type": "string"}},
    "required": ["key"],
    "additionalProperties": false
  }
}
```

When Claude returns a `tool_use` block, validate its structured input and execute the corresponding allowlisted handler. Return a `tool_result` with the matching `tool_use_id`. Preserve the assistant's full content before adding the result message.

The `anthropic` SDK supplies the Messages client; the application still owns its credentials, authenticated user context, and function implementation. SDK tool runners can automate dispatch, but do not know the application's object-level permissions.

## Server tools

Anthropic's hosted search and execution capabilities have versioned tool definitions, model compatibility rules, and specific output blocks. Follow the selected tool's guide rather than copying an old type identifier into a new integration.

Some branded tools, including interfaces to application-controlled computers or shells, require local execution. Do not infer hosting from the tool's name.

Handle output limits and tool errors explicitly. A stopped generation, a successful tool invocation, and a successfully completed business operation are separate outcomes.

## Asynchronous client tool results

The December 9, 2026 [Messages async tools release](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools) changes the formerly blocking continuation pattern. The application can acknowledge a custom call before its work finishes, receive additional model turns, and later deliver the final outcome. Check `capabilities.async_tools.supported` in the Claude Models API and the platform-specific availability matrix (Bedrock InvokeModel, for example, is distinct from Converse).

Register the special wait tool from the first request, alongside the ordinary custom tool definitions:

```json
{"type":"wait_20261101","name":"wait","max_wait_seconds":64}
```

For a slow read-only job, return this illustrative first result in the next user message, together with the other results required for that assistant response:

```json
{"type":"tool_result","tool_use_id":"toolu_example","status":"running","content":"Audit job 16 is in progress."}
```

If Claude subsequently requests `wait`, the application waits for a job event, a new user message, or its own deadline, then supplies a normal final result for the wait call and any ready late results for the original calls. The provider does not enforce the wait timeout. A late result retains the original call ID; progress uses `running`, completion uses `completed` (or omits status), and failures use `failed` or `is_error: true`, not both fields. Keep the wait tool and original async tool definitions in subsequent requests and preserve the necessary history. Separate successive results for one call by an assistant response; send no results after its final result.

A model turn ending with `end_turn` can leave jobs open. Store job IDs, tool-use IDs, status, deadlines and idempotency keys independently of the conversation; do not stop the dispatcher until outstanding calls are resolved or explicitly abandoned. Repeated requests for the same work should recover the existing job rather than repeat a side effect. Keep external data in tool-result blocks, and do not interpret a synthetic user message carrying a late result as human authorization. Enforce approvals and prerequisites at the actual handler even when other calls are still running. See [the complete async loop and wire examples](https://platform.claude.com/docs/en/agents-and-tools/tool-use/make-tool-calls-async) and [safe async output handling](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-async-tool-output-safely).
