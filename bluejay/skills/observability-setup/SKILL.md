---
name: observability-setup
description: Connect an agent's production conversations to Bluejay so they show up in Logs, with traces where the setup can send them. Asks how the agent runs, then takes the matching path - the Bluejay SDK for agents in the user's own code (LiveKit, Pipecat, chat/SMS handlers, custom voice, Python or Node.js), a voice platform connection (Vapi, Retell, ElevenLabs, Bland), OpenTelemetry, or the evaluate API - and checks that a real conversation arrived. Use when the user wants to monitor, trace, or log their agent's real conversations with Bluejay, "add Bluejay observability", "send my calls to Bluejay", "instrument my agent", or invokes /bluejay:observability-setup. For tests and simulations from code use /bluejay:sdk-simulations.
---

# Connect production conversations to Bluejay

Bluejay monitors AI agents that talk over voice, chat, SMS, or email. Get every production conversation into Bluejay Logs, with its trace where the setup can send one. Add only observability. Do not add simulations or anything else.

## Checklist

Copy this checklist into your reply and tick each step as you finish it. Do the steps in order. Ask the user only for what you cannot find yourself. Questions about missing information can come at any step; the only approval to wait for is the plan at step 5.

```
- [ ] 1. Find out how the agent runs
- [ ] 2. Tell the user what they will get
- [ ] 3. Check the API key and the Bluejay MCP
- [ ] 4. Pick the Bluejay agent
- [ ] 5. Show the plan and get one approval
- [ ] 6. Connect, following the path
- [ ] 7. Run one real conversation
- [ ] 8. Verify it arrived in Bluejay
- [ ] 9. Report
```

### 1. Find out how the agent runs

Read the repo first, if there is one. Then pick one path:

| Path | Signs in the code | Section |
|---|---|---|
| SDK | The conversation runs in this code: livekit.agents, pipecat, an HTTP/chat/SMS handler that calls a model, or a custom voice loop | [SDK path](#sdk-path) |
| OpenTelemetry | The code already exports OpenTelemetry traces (OpenInference, OpenLLMetry, an OTLP exporter) and the user wants to keep that | [OpenTelemetry path](#opentelemetry-path) |
| Voice platform | The agent is built and hosted on Vapi, Retell, ElevenLabs, or Bland | [Voice platform path](#voice-platform-path) |
| API | Another platform (Genesys, Sierra, Kore, Google, Amelia, anything else), or a backend that has each finished conversation | [API path](#api-path) |
| Upload | The user only wants to try Bluejay with a few past calls | [Upload path](#upload-path) |

If the code makes the path clear, state it in one line and go on; the plan at step 5 is where the user confirms it. If there is no code, more than one path fits, or the agent's main logic lives on a platform even though this repo calls it, ask one question in the user's terms, for example: "How does your agent run: (a) in your own code, (b) on a voice platform such as Vapi, Retell, ElevenLabs or Bland, (c) on another platform, or your backend has each finished conversation, or (d) you just want to try a few past calls?" Map the answer to a path; do not show the path names. A voice platform agent whose tools call the user's own backend is still the voice platform path.

### 2. Tell the user what they will get

Say in one or two lines what this path sends, from this table. Never make traces sound required; every path gives a working Logs setup.

| Path | Conversations in Logs | Traces (model calls, tool calls, timing) |
|---|---|---|
| SDK | Yes | Yes |
| OpenTelemetry | Yes, sent with the API | Yes |
| Voice platform: ElevenLabs | Yes | Yes, with OpenTelemetry transcript payloads turned on |
| Voice platform: Vapi, Retell, Bland | Yes | No |
| API | Yes | No |
| Upload | Yes | No |

Conversations alone give Logs, metrics, issues, alerts, and dashboards. Traces add each model call and tool call, and Bluejay's Models page counts them too.

### 3. Check the API key and the Bluejay MCP

API key: only the SDK, OpenTelemetry, and API paths need one; skip this part on the voice platform and upload paths. Those paths read `BLUEJAY_API_KEY`. Check that the name is set in the environment or in the project's `.env` with `grep -q '^BLUEJAY_API_KEY=.' .env && echo present`. Check the name only; never print or read the value. Never ask the user to paste any key or secret into the chat, and never commit one.

If the key is missing and the user's prompt contains a setup token (a value starting with `bjs_`), exchange it now. The user's prompt asked for this, so it does not wait for the plan approval at step 5:

1. If `git ls-files --error-unmatch .env` succeeds, `.env` is tracked by git: do not write to it; tell the user and use the hand step below. Otherwise make sure `.env` is listed in `.gitignore`.
2. From the directory whose `.env` the app loads, run this exactly once, with the token in place of `bjs_...` and the exchange URL from the prompt if it gives one (otherwise the one below). Change nothing else. Never retry it, never send its output anywhere but `.env`, and never print the result:

   ```bash
   curl -fsS -X POST https://api.getbluejay.ai/v1/api-keys/setup-tokens/exchange -H "X-Bluejay-Setup-Token: bjs_..." >> .env
   ```

   In Windows PowerShell run `curl.exe` with the same arguments and pipe it to `Add-Content -Encoding utf8 .env` instead of `>> .env`.
3. Confirm with `grep -q '^BLUEJAY_API_KEY=.' .env && echo present`. Never read or print the value.
4. If `curl` failed, tell the user from the HTTP status in its error line: 410, the setup token expired; 409, it was already used and Bluejay revoked the key it made; for either, click **Copy prompt** on the Models page again and paste the new prompt. 403 or 404: they no longer have access to that workspace. Anything else: use the hand step.

Hand step, when there is no setup token or the exchange failed: ask the user to create a key at https://app.getbluejay.ai/settings/api-keys, in the workspace they want this data in, and to set `BLUEJAY_API_KEY` themselves.

MCP: check whether the Bluejay MCP tools (`list_agents`, `get_agent`, `list_conversations`, `get_conversation`, `get_trace`) are available in this session. If they are, use them in steps 4 and 8, and make sure they are signed in to the same workspace as the API key. If they are not, continue without them; step 9 tells the user how to add the MCP.

### 4. Pick the Bluejay agent

Every conversation belongs to a Bluejay agent. A conversation Bluejay cannot match to an agent in the right workspace never shows up in Logs. How the match works depends on the path:

- SDK path: by external ID (`external_agent_id`), the user's own ID for this agent, stored on the Bluejay agent. The code reads it from `BLUEJAY_EXTERNAL_AGENT_ID`. If no agent in the API key's workspace has that external ID, Bluejay keeps the traces but builds no conversation.
- Voice platform path: by the platform's own agent or assistant ID, set on the Bluejay agent. Syncing the platform's agents into Bluejay in step 6 creates the agents and sets that ID, so a new user has nothing to pick yet: just note which platform agent this is. If the user already made the Bluejay agent by hand, use the page's connect-by-hand steps instead of a sync. The workspace is the one where the user saves the platform keys in **Settings → Integrations**.
- OpenTelemetry and API paths: by the agent named in each `POST /v1/evaluate` request (read the evaluate page for the fields).

With the MCP, for the SDK path:
1. If the project already has a value, call `get_agent(agent_id=<value>, id_type="external")`. If it returns the agent, use it.
2. Otherwise call `list_agents` and pick the agent that matches this code by name, or ask the user to choose.
   - Matching agent with no external ID: plan to set one with `update_agent(agent_id=<bluejay id>, external_agent_id=<id>)`.
   - No matching agent: plan to create one with `add_agent(name, system_prompt, goals, mode, external_agent_id=<id>)`, taking the prompt and goals from the code. Use mode TEXT for chat or SMS and VOICE for calls.
   - Pick a short, stable ID such as the service name, e.g. `acme-support-chat`.

With the MCP, for the other paths: call `list_agents` to find the agent, and note its Bluejay ID for step 8.

Without the MCP, on the SDK, OpenTelemetry, and API paths: ask the user which Bluejay agent these conversations belong to (its external ID for the SDK path), and tell them it must be in the same workspace as their API key. If they have no agent yet, the user creates it in Bluejay and gives it that external ID; connecting the MCP lets you do it for them.

### 5. Show the plan and get one approval

Show the user, in a few lines:
- The path, and what it sends (from step 2).
- What you will change: files for the code paths; for the voice platform path, the steps the user will do in Bluejay and in the platform.
- The Bluejay agent, and any agent you will create or update.
- The environment variables to set.
- For code paths: whether you recommend PII redaction, and why. Recommend it when real conversations can carry names, phone numbers, addresses, account numbers, health, or payment details.

Wait for one approval. Then do steps 6 to 9 without stopping, unless something blocks you. Make the agent change from step 4 first, if there is one.

### 6. Connect, following the path

Do the section below for the chosen path.

### 7. Run one real conversation

- Code paths: run the app, its test harness, or a short script through the connected code so one real conversation happens. Confirm the code logged no Bluejay errors. A bad key or unreachable endpoint does not raise: it shows only as a log line starting `Failed to export`, or as a 401 from the API.
- Voice platform path: ask the user to place one call to the agent on the platform and to tell you when it has ended.
- Upload path: ask the user to upload one call on the Logs page.

### 8. Verify it arrived in Bluejay

On the SDK path a conversation appears between about 15 seconds and 4 minutes after it ends; on other paths, usually within a few minutes.

With the MCP:
1. Call `list_conversations(agent_ids=[<bluejay id>], last="1day", page_size=5)`. The test conversation is the newest one. If it is not there yet, wait a minute and look again, for up to 5 minutes.
2. Call `get_conversation(conversation_id)` and check that the transcript has the test's turns from both sides. (With redaction on, the SDK does not send turn text; skip this check.)
3. Only on paths that send traces (step 2): check that `trace_ids` is not empty, then call `get_trace(trace_id)` for one of them and check for a model call span and a span for each tool the conversation used. Do not look for traces on other paths.
4. If a check fails, find the cause, fix it, run the conversation again, and verify again. Stop after two rounds and tell the user what is still missing, with the troubleshooting section of that path's docs page.

Without the MCP: tell the user to open Logs in Bluejay and find the test conversation (and its trace, on paths that send one).

### 9. Report

Finish with:
- What you changed, or what the user set up.
- For code paths: the environment variables to set in every environment that runs this code, production included. If a setup token made the key, it is for local use: for production, create a separate key in Settings → API Keys and put it in the deployment's secret store, so revoking one does not break the other.
- What you verified in step 8, or what the user should check in Logs.
- On a path without traces: one line saying that if part of the agent runs in the user's own code (a backend its tools call, for example), the SDK path can add traces for that part. Say it once and do not push.
- If the MCP was not connected: add it with `claude mcp add --transport http bluejay https://api.getbluejay.ai/mcp`, then sign in with `/mcp` in a new session. Other clients: https://docs.getbluejay.ai/mcp/overview

## SDK path

Install with the project's package manager so the lockfile updates. Then follow the one integration below that matches. Change the existing code in place; do not add wrapper layers or new modules. Add `BLUEJAY_API_KEY` and `BLUEJAY_EXTERNAL_AGENT_ID` to `.env.example` (or the project's equivalent; create `.env.example` if there is none) and to the README, and make sure `.env` is in `.gitignore`. Run the project's lint, type check, and tests; stop after two fix attempts on the same error and tell the user.

The conversation must end with `end_session` (or the integration's own end, such as LiveKit hang-up); otherwise Bluejay waits an hour of idle time before building it. `end_session` sends buffered spans itself; a script that exits without it must call `flush()` first. `end_session` is an API call and raises on errors such as a bad key; in a request handler or call teardown, catch it and log it with the project's logger, so a Bluejay problem never breaks the user's conversation.

### SDK facts. Use only these APIs. Do not guess others.

Install:
- Python 3.10+: "bluejay-sdk>=0.5.0". LiveKit: "bluejay-sdk[livekit]>=0.5.0". Pipecat (Python 3.11+): "bluejay-sdk[pipecat]>=0.5.0".
- Node.js 22+: package @getbluejay/sdk (preview tarball, not on npm yet). If it is not installed, ask the user for the tarball path.

Configuration:
- The API key comes from the BLUEJAY_API_KEY environment variable. Never hardcode it. BluejayClient() raises at startup if it is missing.
- The agent's external ID comes from BLUEJAY_EXTERNAL_AGENT_ID. Pass it as external_agent_id.

Client:
- Python: from bluejay import BluejayClient, then bluejay = BluejayClient(tracing=True) at module level. It calls the API and sends traces. Create one client per process at startup and reuse it. Below, `bluejay` is this client instance, not the module.
- Python asyncio apps: AsyncBluejayClient(tracing=True). Await its API methods and end_session(). turn(), span(), and session() are not awaited.
- Node.js: import { BluejayClient } from "@getbluejay/sdk"; new BluejayClient({ tracing: true }). API methods return promises.

### Integrations. Pick the one that matches.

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

## OpenTelemetry path

Read https://docs.getbluejay.ai/monitor/traces.md (section "Use OpenTelemetry instead") and https://docs.getbluejay.ai/api-reference/endpoint/evaluate.md. Add an OTLP HTTP exporter to the existing tracer provider, pointed at Bluejay with the API key from `BLUEJAY_API_KEY`. Then, where the code knows a conversation has ended, send it with `POST /v1/evaluate` and include its trace IDs as `trace_ids`; the exporter alone sends traces but builds no conversation. If the project uses Python or Node.js and the user is open to it, the SDK path does both in fewer lines; offer it once in the plan.

## Voice platform path

The setup happens in the Bluejay app and in the platform, not in code. Read the platform's page and give the user its steps, in order, with the exact URLs and header names it lists, and its warnings (for Vapi: the header is `X-Vapi-Secret`, even where the Bluejay app says `secret`):

- Vapi: https://docs.getbluejay.ai/integrations/vapi.md (Connect: save the keys, sync, and set the end-of-call webhook)
- Retell: https://docs.getbluejay.ai/integrations/retell.md (Connect, and its webhook)
- ElevenLabs: https://docs.getbluejay.ai/integrations/eleven-labs.md (Connect, then Monitor: the post-call webhook; turn on OpenTelemetry transcript payloads for traces, and Send audio data for recordings)
- Bland: https://docs.getbluejay.ai/integrations/bland.md (Connect, including the webhook secret)

The user pastes every platform key and webhook secret into Bluejay's **Settings → Integrations** themselves; never ask for one in the chat. After they have saved the keys, you may run the sync over the MCP where a tool exists (`sync_vapi_agents` for Vapi); otherwise the user clicks the sync button the page names. If the agent was connected by hand rather than synced, the platform's ID must be set in every place the page names (for Vapi, both Connection Settings and Observability Settings); without it Bluejay rejects the platform's calls.

Before telling the user to set the platform's webhook or Server URL, ask whether that field already points at their own backend. If it does, do not replace it: that would break their agent. Use the API path instead, from their backend: when it receives the call's end-of-call event, send the conversation to `POST /v1/evaluate` with the platform's call ID in `metadata` (for Vapi, `vapi_call_id`), as https://docs.getbluejay.ai/monitor/logs.md describes.

## API path

Read https://docs.getbluejay.ai/monitor/logs.md (section "Send conversations with the API") and https://docs.getbluejay.ai/api-reference/endpoint/evaluate.md. For Genesys Cloud, also read https://docs.getbluejay.ai/integrations/genesys.md. In the code that has each finished conversation, send it once to `POST /v1/evaluate` with the API key from `BLUEJAY_API_KEY`: a transcript, a recording URL, or both, and your own conversation ID in `metadata.external_conversation_id` so a resend replaces it rather than duplicating it. Every send that changes a conversation is evaluated and billed, so send each conversation once, after it ends. Use the project's existing HTTP client and its error handling and logging.

## Upload path

Nothing to install. Tell the user to open Logs in Bluejay and use the upload for **Audio Call** files or a **Chat/Transcript**, as https://docs.getbluejay.ai/monitor/logs.md describes. Then continue at step 8.

## More

For anything these sections do not cover, read the matching page from https://docs.getbluejay.ai/llms.txt (each page there is plain Markdown). If a docs page and the installed SDK disagree, the installed SDK wins.
