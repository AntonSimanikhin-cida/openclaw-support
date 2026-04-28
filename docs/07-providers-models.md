# OpenClaw Providers & Models Reference

## Model Configuration
> Source: https://docs.openclaw.ai/models/model-providers

### Model Refs Format
`provider/model` — e.g. `anthropic/claude-opus-4-6`, `openai/gpt-5.5`, `google/gemini-3.1-pro-preview`

### Default Model Config
```json
{
  "agents": { "defaults": {
    "model": {
      "primary": "anthropic/claude-sonnet-4-6",
      "fallbacks": ["openai/gpt-5.4"]
    },
    "models": {
      "anthropic/claude-sonnet-4-6": { "alias": "Sonnet" }
    }
  }}
}
```
- `agents.defaults.models` = model catalog + allowlist for `/model` command
- `/model <name>` or `/model <number>` to switch at runtime

### CLI
```bash
openclaw models list                    # all providers
openclaw models list --provider anthropic
openclaw models set <model-ref>         # change default model
openclaw models auth login --provider <id> --set-default
```

---

## All Supported Providers (65+)
> Source: https://docs.openclaw.ai/models/provider-directory

**Major:** Anthropic, OpenAI, Google (Gemini), Ollama, OpenRouter, DeepSeek, Mistral, Groq, Together AI, Amazon Bedrock, Azure OpenAI, Perplexity, xAI

**Self-hosted:** Ollama, vLLM, SGLang, LM Studio, LiteLLM

**Aggregators:** OpenRouter, Cloudflare AI Gateway, Vercel AI Gateway

**Regional:** Alibaba Model Studio, Qianfan, Qwen, MiniMax, Moonshot AI, Volcengine (Doubao), Tencent Cloud

**Specialized:** ComfyUI (images), ElevenLabs (TTS), Deepgram (STT), Azure Speech (TTS/STT), Runway (video), Fal (images)

---

## Anthropic
> Source: https://docs.openclaw.ai/models/anthropic

### Auth Routes
1. **API key** — direct `ANTHROPIC_API_KEY` with usage-based billing
2. **Claude CLI** — reuse existing Claude CLI login on same host

### Setup (API Key)
```bash
openclaw onboard  # choose: Anthropic API key
# or:
openclaw onboard --anthropic-api-key "$ANTHROPIC_API_KEY"
```

### Config
```json
{
  "env": { "ANTHROPIC_API_KEY": "sk-ant-..." },
  "agents": { "defaults": { "model": { "primary": "anthropic/claude-opus-4-6" } } }
}
```

### Key Models
- `anthropic/claude-opus-4-6` — most capable
- `anthropic/claude-sonnet-4-6` — balanced
- `anthropic/claude-haiku-4-5` — fast/cheap

### Features
- Prompt caching supported
- Thinking/reasoning levels configurable
- Claude CLI usage in OpenClaw is officially sanctioned by Anthropic

---

## OpenAI
> Source: https://docs.openclaw.ai/models/openai

### Auth Routes
1. **API key** — `OPENAI_API_KEY` with usage billing (`openai/*` models)
2. **Codex subscription via PI** — ChatGPT/Codex OAuth (`openai-codex/*` models)
3. **Codex app-server harness** — native Codex runtime (`agentRuntime.id: "codex"`)

### Config
```json
{
  "env": { "OPENAI_API_KEY": "sk-..." },
  "agents": { "defaults": { "model": { "primary": "openai/gpt-5.5" } } }
}
```

### Key Models
- `openai/gpt-5.5` — flagship
- `openai/gpt-5.4` — balanced
- `openai/gpt-image-2` — image generation
- `openai/gpt-image-1.5` — transparent backgrounds

### Feature Coverage
Chat, images, video, TTS, STT, streaming speech, realtime voice, embeddings, web search — all supported.

### Azure OpenAI
```json
{
  "models": { "providers": { "openai": {
    "baseUrl": "https://<resource>.openai.azure.com/openai",
    "apiKey": "...",
    "apiVersion": "2025-04-01-preview"
  }}}
}
```
Model names = deployment names in Azure.

---

## Google (Gemini)
> Source: https://docs.openclaw.ai/models/google

### Auth
- `GEMINI_API_KEY` or `GOOGLE_API_KEY`
- Or Gemini CLI OAuth: `openclaw models auth login --provider google-gemini-cli`

### Config
```json
{
  "env": { "GEMINI_API_KEY": "..." },
  "agents": { "defaults": { "model": { "primary": "google/gemini-3.1-pro-preview" } } }
}
```

### Capabilities
Chat, image generation, video generation, music generation, TTS, realtime voice, media understanding, web search (Gemini Grounding).

---

## Ollama (Local/Self-Hosted)
> Source: https://docs.openclaw.ai/models/ollama

### Modes
- **Cloud + Local** — local Ollama host + cloud models
- **Cloud only** — `https://ollama.com`
- **Local only** — local models

### Config
```json
{
  "models": { "providers": { "ollama": {
    "baseUrl": "http://localhost:11434"
  }}},
  "agents": { "defaults": { "model": { "primary": "ollama/qwen3.5:27b" } } }
}
```

### Key Rules
- Use native Ollama API URL (`http://host:11434`), NOT `/v1` URL (breaks tool calling)
- Local/LAN hosts don't need real auth token
- Remote/cloud hosts need `OLLAMA_API_KEY`
- `baseUrl` is canonical key (not `baseURL`)

### Memory Embeddings
```json
{
  "agents": { "defaults": { "memorySearch": {
    "provider": "ollama", "model": "nomic-embed-text"
  }}}
}
```

---

## OpenRouter (Aggregator)
> Source: https://docs.openclaw.ai/models/openrouter

Unified API routing to many models behind single endpoint.

### Config
```json
{
  "env": { "OPENROUTER_API_KEY": "sk-or-..." },
  "agents": { "defaults": { "model": { "primary": "openrouter/auto" } } }
}
```

### Model Refs
`openrouter/<provider>/<model>` — e.g. `openrouter/moonshotai/kimi-k2.6`

### Features
Chat, image generation (via chat completions image API), TTS (OpenAI-compatible `/audio/speech`).

---

## Model Failover
> Source: https://docs.openclaw.ai/concepts/model-failover

Configure fallback models for automatic failover:
```json
{
  "agents": { "defaults": { "model": {
    "primary": "anthropic/claude-opus-4-6",
    "fallbacks": ["openai/gpt-5.5", "google/gemini-3.1-pro-preview"]
  }}}
}
```

Failover triggers: rate limits (429), server errors (5xx), timeout.

---

## Provider Quick Reference
| Provider | Env Var | Model Example |
|----------|---------|---------------|
| Anthropic | `ANTHROPIC_API_KEY` | `anthropic/claude-opus-4-6` |
| OpenAI | `OPENAI_API_KEY` | `openai/gpt-5.5` |
| Google | `GEMINI_API_KEY` | `google/gemini-3.1-pro-preview` |
| Ollama | `OLLAMA_API_KEY` (cloud) | `ollama/qwen3.5:27b` |
| OpenRouter | `OPENROUTER_API_KEY` | `openrouter/auto` |
| DeepSeek | `DEEPSEEK_API_KEY` | `deepseek/deepseek-r1` |
| Mistral | `MISTRAL_API_KEY` | `mistral/mistral-large` |
| Groq | `GROQ_API_KEY` | `groq/llama-4-scout` |
| Together | `TOGETHER_API_KEY` | `together/meta-llama/...` |
| xAI | `XAI_API_KEY` | `xai/grok-4-1` |
| DeepInfra | `DEEPINFRA_API_KEY` | `deepinfra/...` |
| Perplexity | `PERPLEXITY_API_KEY` | `perplexity/sonar-pro` |
