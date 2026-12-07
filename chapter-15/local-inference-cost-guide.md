# Local inference cost guide

Use this sheet to decide which agent work to move to a local model, point the book's labs at one, and measure the result. It is a quick reference. The reasoning is in the book:

- When local models fit and when they do not: Chapter 16, Section 16.2 and Figure 16.4.
- Why per-agent model choice is the main cost lever: Chapter 10, Section 10.3.
- Where the saving lands in your ROI: Chapter 15, Section 15.7.
- The "PII stays on-premises" routing policy: Chapter 4, Section 4.3.

Notes are as of December 7, 2026. Endpoints and flags change. Each runtime links to its own docs.

## Step 1: Pick the work

Local inference pays off on short, narrow, high-volume calls with an output you can check. In this repository those are:

- Embeddings for memory search (Chapter 9, Section 9.5)
- Memory fact extraction and deduplication (Chapter 9, Section 9.6 lab)
- Failure classification on the slow path (Chapter 11, Section 11.3)
- The fast tier in a tiered router (Chapter 4, Section 4.3, `model_router.py`)
- Documentation and commit-message drafts (Chapter 10, Section 10.3)
- First drafts of unit tests that a hosted model or a person then reviews

It does not pay off where one wrong step costs more than the tokens saved. Keep these on hosted frontier models:

- Long-horizon agent sessions: multi-file features, migrations, agent teams
- Orchestrator and reviewer roles
- Security review and gate decisions (Chapter 11, Section 11.5, and Chapter 12)
- Any agent that needs reliable tool calling over many steps

## Step 2: Measure before you move

Collect these for one week on the hosted model, then for one week on the local model, for the same task set.

| Measure | How to get it |
|---------|---------------|
| Tokens per task | Your provider's usage export (hosted). The `usage` field in each local response (approximate). |
| Tasks per day | Count calls per workload in your own logs. |
| Hardware amortization | Purchase price of the machine or GPU share, divided by its service life in quarters. |
| Power | Watts under load x hours running x your tariff. A shared server runs all day. |
| Operations time | Hours spent installing, updating, and monitoring the server. |
| Quality gap | Pass rate on your own eval set: correct classifications, accepted test drafts, memory facts kept after review. Chapter 15, Section 15.5 covers the KPIs. |

Move a workload only when the quality gap holds within your tolerance. The cost lines go into the ROI worksheet (Step 5 below).

## Step 3: Run a local server

Pick one runtime. Each exposes an OpenAI-compatible API, and each also serves an Anthropic-compatible `/v1/messages` endpoint.

| Runtime | Start | OpenAI base URL | Anthropic base URL | Docs |
|---------|-------|-----------------|--------------------|------|
| Ollama | `ollama pull <model>`. If the server is not running, start it with `ollama serve`. | `http://localhost:11434/v1` | `http://localhost:11434` | [OpenAI](https://docs.ollama.com/api/openai-compatibility), [Anthropic](https://docs.ollama.com/api/anthropic-compatibility) |
| llama.cpp | `llama-server -hf <user>/<model>`. Tool use needs the Jinja template engine, which is on by default. | `http://localhost:9931/v1` | `http://localhost:9931` | [server README](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md) |
| vLLM | `vllm serve <model>` | `http://localhost:8000/v1` | `http://localhost:8000` | [online serving](https://docs.vllm.ai/en/latest/serving/online_serving/) |
| LM Studio | `lms server start` (the docs assume port 1234; the command reuses the last port unless you pass `--port`) | `http://localhost:1234/v1` | `http://localhost:1234` | [OpenAI](https://lmstudio.ai/docs/developer/openai-compat), [Anthropic](https://lmstudio.ai/docs/developer/anthropic-compat) |

Local servers ignore the API key. Most clients still require one. Pass a placeholder such as `ollama`.

Check the server before you point a lab at it:

```bash
curl http://localhost:11434/v1/models
```

For embeddings with llama.cpp, start a separate `llama-server` with `--embedding` and a dedicated embedding model. For tool calling with vLLM, add `--enable-auto-tool-choice` and the `--tool-call-parser` your model needs ([tool calling](https://docs.vllm.ai/en/latest/features/tool_calling/)).

## Step 4: Point the book's labs at it

| Lab | Change | Where |
|-----|--------|-------|
| Chapter 4 router | Bind the `fast-*` slots to a local endpoint in the code that calls the selected model. Set the slot's cost to `0`. | [chapter-04 README](../chapter-04/README.md) |
| Chapter 9 DevMemory | Mem0 `llm` and `embedder` blocks with `"provider": "ollama"` | [chapter-09 hands-on lab](../chapter-09/hands-on-lab/README.md) |
| Chapter 10 agent team | Point the Anthropic client at the local server and set the three `*_AGENT_MODEL` values. The lab README has the steps. | [chapter-10 hands-on lab](../chapter-10/hands-on-lab/README.md) |
| Chapter 11 self-healing | Replace the body of the `_llm_classify` stub with a chat call to the local endpoint | [chapter-11 code examples](../chapter-11/code-examples/README.md) |

Switching embedders changes vector dimensions. Start from an empty store. The Chapter 9 lab README shows the error and the reset.

## Step 5: What each Part II tool supports

| Tool | Local or self-hosted model path | What the vendor documents |
|------|-------------------------------|---------------------------|
| Claude Code | `ANTHROPIC_BASE_URL` to an LLM gateway | Anthropic supports gateways that serve Claude models. It "doesn't support routing Claude Code to non-Claude models through any gateway." Ollama and LM Studio publish their own Claude Code setup. Treat that as an experiment. It is not a lab path in this repository. The cost lever inside Claude Code is the `model` field on each sub-agent (Chapter 10, Section 10.3). [LLM gateways](https://code.claude.com/docs/en/llm-gateway) |
| GitHub Copilot in VS Code | **Chat: Manage Language Models** > **Add Models**, or the Ollama extension (`Ollama.ollama`, VS Code 1.127 or later) | Local models work in chat. They do not serve inline suggestions. Agents need a model with tool calling. Business and Enterprise admins control this with the Bring Your Own Language Model Key in VS Code policy. Sign-in-free use is tied to the Local harness, which VS Code removes in February 2027. [Add model providers and local models](https://code.visualstudio.com/docs/agent-customization/model-providers), [Ollama extension](https://marketplace.visualstudio.com/items?itemName=Ollama.ollama) |
| Cursor | None documented | Your own keys cover OpenAI, Anthropic, Google, Azure OpenAI, and AWS Bedrock. All requests still route through the vendor's servers for prompt building. Tab uses the built-in models. [Bring your own API key](https://docs.grok.com/build/agents-window/help/models-and-usage/api-keys.md) |
| Kiro | None documented | Open-weight models appear in the model picker as hosted models served through Amazon Bedrock. [Available models](https://kiro.dev/docs/models/available-models.md) |
| Antigravity | Python SDK only: `LocalOpenAIAgentConfig(base_url=...)` for an OpenAI-compatible server, or `LiteRTAgentConfig` on the device | The SDK is the only first-party local-model path. The CLI accepts custom Gemini-compatible endpoints only. The App and IDE have no custom endpoint. [Local models](https://antigravity.google/docs/sdk/local-models/) |

## Step 6: Measure the saving

Use Step 6 of [roi-worksheet.md](./roi-worksheet.md#step-6-the-local-offload-check). Fill one row per moved workload with the Step 2 numbers. Keep a workload local only when its quality check holds.

## Caveats

- **Hardware.** Model size sets the memory you need. A laptop fits completion-class and narrow models. Larger open-weight models need a workstation GPU or a shared server.
- **Quality.** Small models extract worse memories and follow JSON instructions less reliably. Check the output, not only the cost.
- **Tool calling.** Local tool calling depends on the model and on runtime flags. Test it with the tools your agent uses before you rely on it.
- **Context.** Local runtimes default to a short context. Raise it before you run an agent. Ollama sets the default by VRAM and takes `OLLAMA_CONTEXT_LENGTH` at start or `num_ctx` per request. Its Claude Code page recommends 64k or more for coding work. [Context length](https://docs.ollama.com/context-length)
- **Token counts.** Local token counts are approximations. Do not reuse them as hosted-cost estimates.
- **Data residency.** Inference stays on your hardware. This is the "PII stays on-premises" routing policy from Chapter 4, Section 4.3. Check the model license before production use (Chapter 16, Section 16.2).
- **Operations.** A shared local server is infrastructure your team runs: updates, monitoring, and capacity. Count that time in the ROI worksheet.
