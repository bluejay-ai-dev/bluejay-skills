---
name: sdk-observability
description: Add Bluejay observability to the user's codebase with the Bluejay SDK, so every production conversation (transcript, model calls, tool calls, and audio for voice) shows up in Bluejay Logs with its trace. Detects LiveKit, Pipecat, chat/SMS handlers, or a custom voice stack and wires the matching integration in Python or Node.js, then runs a test conversation and checks it arrived. Use when the user wants to monitor, trace, or log their agent's real conversations with Bluejay, "add Bluejay observability", "instrument my agent", or invokes /bluejay:sdk-observability. For tests and simulations from code use /bluejay:sdk-simulations.
---

# Add Bluejay observability

Bluejay monitors AI agents that talk over voice, chat, or SMS. Send every production conversation (transcript, model calls, tool calls, and audio for voice) to Bluejay. Add only observability. Do not add simulations or anything else.

## Checklist

Copy this checklist into your reply and tick each step as you finish it. Do the steps in order. Ask the user only for what you cannot find yourself, and stop for approval only at step 4.

```
- [ ] 1. Explore the code
- [ ] 2. Check the API key and the Bluejay MCP
- [ ] 3. Pick the Bluejay agent
- [ ] 4. Show the plan and get one approval
- [ ] 5. Install the SDK and instrument
- [ ] 6. Document the environment variables
- [ ] 7. Lint, type check, and test
- [ ] 8. Run one test conversation
- [ ] 9. Verify it arrived in Bluejay
- [ ] 10. Report
```

### 1. Explore the code

Find:
- Language and package manager (pyproject.toml / uv.lock, requirements.txt, package.json and its lockfile).
- Which integration path below matches. Decide from the imports in the file that runs the conversation, not from the dependency list.
- The function that handles one conversation or one message, and where a conversation starts and ends.
- Every model call and tool function on that path.
- Any existing Bluejay code. Extend it; do not add a second client.
- Whether the code handles health, payment, or other sensitive data.

If the app has more than one agent or entry point and it is unclear which one to instrument, ask the user.

### 2. Check the API key and the Bluejay MCP

API key: the SDK reads `BLUEJAY_API_KEY`. Check that the name is set in the environment or in the project's `.env`. Check the name only; never print or read the value. If it is missing, ask the user to create a key at https://app.getbluejay.ai/settings/api-keys, in the workspace they want this data in, and to set it themselves. Never ask the user to paste the key into the chat, and never commit it. The key is needed only from step 8, so keep going meanwhile.

MCP: check whether the Bluejay MCP tools (`list_agents`, `get_agent`, `list_conversations`, `get_conversation`, `get_trace`) are available in this session. If they are, use them in steps 3 and 9, and make sure they are signed in to the same workspace as the API key. If they are not, continue without them; step 10 tells the user how to add the MCP.

### 3. Pick the Bluejay agent

Every conversation names its agent with an external ID (`external_agent_id`): the user's own ID for this agent, stored on the Bluejay agent. The code reads it from `BLUEJAY_EXTERNAL_AGENT_ID`. If no Bluejay agent in the API key's workspace has that external ID, Bluejay keeps the traces but builds no conversation, and nothing appears in Logs. So the ID must match a real agent.

With the MCP:
1. If the project already has a value, call `get_agent(agent_id=<value>, id_type="external")`. If it returns the agent, use it.
2. Otherwise call `list_agents` and pick the agent that matches this code by name, or ask the user to choose.
   - Matching agent with no external ID: plan to set one with `update_agent(agent_id=<bluejay id>, external_agent_id=<id>)`.
   - No matching agent: plan to create one with `add_agent(name, system_prompt, goals, mode, external_agent_id=<id>)`, taking the prompt and goals from the code. Use mode TEXT for chat or SMS and VOICE for calls.
   - Pick a short, stable ID such as the service name, e.g. `acme-support-chat`.

Without the MCP: ask the user for the external agent ID of the Bluejay agent this code should report to, and tell them it must match an agent in the same workspace as their API key.

### 4. Show the plan and get one approval

Show the user, in a few lines:
- The integration path and the files you will change.
- The Bluejay agent and its external ID, and any agent you will create or update.
- The environment variables to set.
- Whether you recommend PII redaction, and why.

Wait for one approval. Then do steps 5 to 10 without stopping, unless something blocks you. Make the agent change from step 3 first, if there is one.

### 5. Install the SDK and instrument

Install with the project's package manager so the lockfile updates. Then follow the one integration path below that matches. Change the existing code in place; do not add wrapper layers or new modules.

### 6. Document the environment variables

Add `BLUEJAY_API_KEY` and `BLUEJAY_EXTERNAL_AGENT_ID` to `.env.example` (or the project's equivalent; create `.env.example` if there is none) and to the README. Make sure `.env` is in `.gitignore`.

### 7. Lint, type check, and test

Run the project's lint, type check, and tests. Fix what your change broke. Stop after two fix attempts on the same error and tell the user.

### 8. Run one test conversation

Run the app, its test harness, or a short script through the instrumented path so one real conversation happens. The conversation must end with `end_session` (or the integration's own end, such as LiveKit hang-up); otherwise Bluejay waits an hour of idle time before building it. `end_session` sends buffered spans itself; a script that exits without it must call `flush()` first. Confirm the SDK logged no errors. A bad key or unreachable endpoint does not raise: it shows only as a log line starting `Failed to export`.

### 9. Verify it arrived in Bluejay

Bluejay builds the conversation between about 15 seconds and 4 minutes after it ends.

With the MCP:
1. Get the agent's Bluejay ID with `get_agent(agent_id=<external id>, id_type="external")`, then call `list_conversations(agent_ids=[<bluejay id>], last="1day", page_size=5)`. The test conversation is the newest one. If it is not there yet, wait a minute and look again, for up to 5 minutes.
2. Call `get_conversation(conversation_id)` and check:
   - The transcript has both USER and AGENT turns, with the test's actual text. (With redaction on, turn text is not sent; skip this check.)
   - `trace_ids` is not empty.
3. Call `get_trace(trace_id)` for one of those traces and check:
   - At least one model call span, carrying the model name.
   - A span for each tool the test conversation used.
4. If a check fails, find the cause in the code, fix it, run the test again, and verify again. Stop after two rounds and tell the user what is still missing.

Without the MCP: tell the user to open Logs in Bluejay, find the test conversation, and open its trace.

### 10. Report

Finish with:
- The files you changed.
- The environment variables to set in every environment that runs this code, production included.
- What you verified in step 9, or what the user should check in Logs and Traces.
- If the MCP was not connected: add it with `claude mcp add --transport http bluejay https://api.getbluejay.ai/mcp`, then sign in with `/mcp` in a new session. Other clients: https://docs.getbluejay.ai/mcp/overview

## SDK facts. Use only these APIs. Do not guess others.

Install:
- Python 3.10+: "bluejay-sdk>=0.5.0". LiveKit: "bluejay-sdk[livekit]>=0.5.0". Pipecat (Python 3.11+): "bluejay-sdk[pipecat]>=0.5.0".
- Node.js 22+: package @getbluejay/sdk (preview tarball, not on npm yet). If it is not installed, ask the user for the tarball path.

Configuration:
- The API key comes from the BLUEJAY_API_KEY environment variable. Never hardcode it. BluejayClient() raises at startup if it is missing.
- The agent's external ID comes from BLUEJAY_EXTERNAL_AGENT_ID. Pass it as external_agent_id.

Client:
- Python: from bluejay import BluejayClient, then bluejay = BluejayClient(tracing=True) at module level. It calls the API and sends traces. Create one client per process at startup and reuse it. In the paths below, `bluejay` is this client instance, not the module.
- Python asyncio apps: AsyncBluejayClient(tracing=True). Await its API methods and end_session(). turn(), span(), and session() are not awaited.
- Node.js: import { BluejayClient } from "@getbluejay/sdk"; new BluejayClient({ tracing: true }). API methods return promises.

## Integration paths. Pick the one that matches.

1. LiveKit Agents
   - Python: in the job entrypoint, after creating the AgentSession and before session.start(...), call bluejay.instrument_livekit(ctx, session, external_agent_id=...). It captures turns, spans, and audio, and ends the conversation at hang-up.
   - Node.js: import { instrumentLiveKit } from "@getbluejay/sdk/livekit". Replace session.start(...) with await instrumentLiveKit(client, ctx, session, { externalAgentId }, { room: ctx.room, agent, record: { audio: true } }). FFmpeg must be on the worker's PATH.
2. Pipecat (Python only)
   - tap = bluejay.instrument_pipecat(external_agent_id=...)
   - Put tap in the Pipeline immediately after transport.output() and before the assistant context aggregator. Keep the user and assistant aggregators.
   - Create the worker with PipelineWorker(pipeline, enable_tracing=True, conversation_id=tap.session_id).
3. Chat, SMS, or HTTP message handler
   - Python: decorate the function that handles one message with @bluejay.session(lambda <same args as the function>: <conversation id>, external_agent_id=...). Inside it, call bluejay.turn("USER", text) before generating and bluejay.turn("AGENT", reply) after. For SMS, record the agent turn after the send succeeds.
   - Node.js: wrap the handler body in client.session({ sessionId, externalAgentId }, async () => { ... }) and call client.turn("USER" | "AGENT", text).
   - Use the same conversation ID for every message in one conversation. It must be 1 to 256 characters of A-Z a-z 0-9 . _ : -
   - Wherever the app knows a conversation has ended (a close-chat endpoint, an inactivity timeout, the loop that drives a test chat), call bluejay.end_session(conversation_id, external_agent_id=...) in Python or await client.endSession(conversationId, { external_agent_id }) in Node.js. Otherwise Bluejay builds the conversation after an hour idle.
4. Custom voice stack
   - with bluejay.session(call_id, external_agent_id=...) as conversation: then conversation.turn("USER" or "AGENT", text, start_time=..., end_time=..., interrupted=...) for each finalized line. Use timezone-aware datetimes. Record only finalized caller text and the agent text that actually played.
   - Call conversation.end() at hang-up.

Model and tool calls:
- With tracing on, Python traces OpenAI, Anthropic, Gemini, and Bedrock Converse calls automatically, whatever the import order. Node.js traces OpenAI automatically.
- Model calls made outside any session (for example a script that plays the customer in a test) are still traced, as traces with no conversation. That is harmless; leave them.
- For any other model call: with bluejay.span("generate reply", kind="llm", model=model_name, input=messages) as span: ... then span.set_output(text, input_tokens=..., output_tokens=...).
- Decorate tool functions with @bluejay.observe(kind="tool").

Rules:
- turn() raises outside a session and on empty text. Skip the turn when the text is empty.
- Short-lived scripts must call bluejay.flush() before they exit, unless end_session already ran.
- For sensitive data, turn on redaction: client = BluejayClient(); client.init_tracing(redact_pii=True). With redaction on, turn text is not sent.

## More

For anything these facts do not cover, read the matching page from https://docs.getbluejay.ai/llms.txt (each page there is plain Markdown). If a docs page and the installed SDK disagree, the installed SDK wins.
