# HyprNote: Add Azure OpenAI STT Support

## Repo
- **Fork from:** https://github.com/fastrepl/hyprnote
- **Branch name suggestion:** `feat/azure-openai-stt`

## Objective

Add Azure OpenAI as a speech-to-text provider in HyprNote, specifically to support the `gpt-4o-mini-transcribe` and `gpt-4o-transcribe` models deployed on Azure OpenAI (not regular Azure Speech Services).

HyprNote already has an OpenAI STT provider. Azure OpenAI uses the same models and response format, but differs in two ways:
1. **Authentication:** Azure uses `api-key: <key>` header instead of `Authorization: Bearer <key>`
2. **URL format:** Azure uses `https://<resource>.openai.azure.com/openai/deployments/<deployment>/audio/transcriptions?api-version=<version>` instead of `https://api.openai.com/v1/audio/transcriptions`

The API request body and response schema are identical between OpenAI and Azure OpenAI for transcription.

## Architecture Overview

HyprNote is a Tauri desktop app (Rust backend + React/TypeScript frontend). The relevant pieces are:

### Backend (Rust)
- **`crates/openai/src/lib.rs`** — Generic OpenAI HTTP client. Uses `Bearer` auth and appends paths to a `api_base` URL. This is used for LLM chat completions, not directly for STT.
- **`crates/transcribe-openai/src/lib.rs`** — OpenAI transcription service (currently a skeleton with empty `start_transcription`). Uses `async-openai` crate with `realtime` feature for WebSocket-based streaming transcription.
- **`crates/transcribe-azure/src/lib.rs`** — Azure Speech Services transcription (NOT Azure OpenAI). Also a skeleton. Don't confuse this with what we're building.
- **`plugins/listener/`** — The listener plugin manages audio capture and routes to STT providers via an actor system.

### Frontend (TypeScript/React)
- **`apps/desktop/src/components/settings/ai/stt/shared.tsx`** — Defines the `PROVIDERS` array with all available STT providers, their IDs, display names, icons, default base URLs, supported models, and required config fields.
- **`apps/desktop/src/components/settings/ai/stt/configure.tsx`** — The settings UI that renders provider cards with config forms (API key, base URL, etc.)
- **`apps/desktop/src/components/settings/ai/shared/index.tsx`** — Shared `NonHyprProviderCard` component that renders config fields (API key, base URL) based on the provider's `requirements` array.

### Settings Storage
- Settings are stored as a flat JSON file via `plugins/settings/`. Provider configs are stored as `{ type, base_url, api_key }` objects keyed by provider ID.

## The Plan

### Step 1: Add "Azure OpenAI" provider to the frontend

**File:** `apps/desktop/src/components/settings/ai/stt/shared.tsx`

Add a new provider entry to the `_PROVIDERS` array:

```typescript
{
  disabled: false,
  id: "azure-openai",
  displayName: "Azure OpenAI",
  badge: "Beta",
  icon: <Icon icon="simple-icons:microsoftazure" className="size-4" />,
  baseUrl: undefined,  // user must provide their own endpoint
  models: ["gpt-4o-transcribe", "gpt-4o-mini-transcribe"],
  requirements: [
    { kind: "requires_config", fields: ["base_url", "api_key"] },
  ],
},
```

The `base_url` field will hold the full Azure OpenAI endpoint URL (e.g., `https://kk-mbcejr8h-eastus2.openai.azure.com`).

The `api_key` field will hold the Azure OpenAI API key.

**Also update the `ProviderContext` component** in `configure.tsx` to add a description:

```typescript
: providerId === "azure-openai"
  ? `Use [Azure OpenAI](https://azure.microsoft.com/en-us/products/ai-services/openai-service) for transcriptions. Enter your Azure OpenAI endpoint and API key. You must have a gpt-4o-transcribe or gpt-4o-mini-transcribe deployment in your Azure resource.`
```

### Step 2: Add Azure OpenAI config fields to the settings UI

The existing `NonHyprProviderCard` already renders `api_key` and `base_url` fields based on `requirements`. For Azure OpenAI, we also need:
- **Deployment Name** — the name of the deployed model in Azure AI Foundry
- **API Version** — defaults to `2025-03-01-preview`

**Option A (simpler):** Encode deployment name into the base URL. The user enters: `https://<resource>.openai.azure.com/openai/deployments/<deployment-name>` as the base URL. API version can be hardcoded or added as an optional field.

**Option B (cleaner):** Extend the provider config schema to support additional fields like `deployment_name` and `api_version`. This requires changes to the `AIProvider` type in `@hypr/store` and the settings form.

**Recommendation:** Go with Option A for speed. The user provides the full deployment URL as the base URL. Document it clearly in the provider description.

### Step 3: Modify the backend to support Azure OpenAI auth

The key backend change: when the STT provider is `azure-openai`, the HTTP client must:

1. **Use `api-key` header** instead of `Authorization: Bearer`
2. **Construct the URL** as: `{base_url}/audio/transcriptions?api-version=2025-03-01-preview`

**Where to make this change depends on how the transcription pipeline works:**

- If it goes through `crates/openai/src/lib.rs` -> modify the `OpenAIClientBuilder` to accept a `provider_type` or `auth_mode` parameter that switches between Bearer and api-key auth
- If it uses `async-openai` crate directly -> the `async-openai` crate has Azure support built in via `async-openai::config::AzureConfig`. Check if the listener plugin can be configured to use `AzureConfig` instead of `OpenAIConfig`.

**The `async-openai` crate approach is likely the cleanest.** The crate already supports:
```rust
use async_openai::config::AzureConfig;

let config = AzureConfig::new()
    .with_api_base("https://<resource>.openai.azure.com")
    .with_api_key("<key>")
    .with_deployment_id("<deployment>")
    .with_api_version("2025-03-01-preview");
```

This handles the URL construction and auth headers automatically.

### Step 4: Wire it into the listener plugin's actor system

**Directory:** `plugins/listener/src/actors/`

Find where the STT provider is selected based on the settings (provider ID). Add a branch for `"azure-openai"` that initializes the transcription client with `AzureConfig` instead of the default OpenAI config.

### Step 5: Build and test

```bash
# Prerequisites (on macOS)
# - Xcode Command Line Tools
# - Rust toolchain (rustup)
# - Node.js + bun (HyprNote uses bun)
# - Apple Developer certificate

# Clone your fork
git clone https://github.com/<your-fork>/hyprnote.git
cd hyprnote

# Install JS dependencies
bun install

# Build the Tauri app
cargo tauri build

# The .app will be in target/release/bundle/macos/
```

## Azure OpenAI Setup (Prerequisites)

Before using this in HyprNote, you need a deployed transcription model in Azure:

1. Go to [Azure AI Foundry](https://ai.azure.com)
2. Navigate to your Azure OpenAI resource (e.g., `kk-mbcejr8h-eastus2`)
3. Deploy `gpt-4o-mini-transcribe` (available in East US 2)
4. Note the deployment name you choose
5. Your endpoint will be: `https://kk-mbcejr8h-eastus2.openai.azure.com`
6. Your API key is the same one used for other Azure OpenAI models

## Test Credentials

- **Endpoint:** `https://kk-mbcejr8h-eastus2.openai.azure.com`
- **API Key:** (use the existing Azure OpenAI key)
- **Deployment Name:** (whatever you name the gpt-4o-mini-transcribe deployment)
- **API Version:** `2025-03-01-preview`

## Key Files to Modify

| File | Change |
|------|--------|
| `apps/desktop/src/components/settings/ai/stt/shared.tsx` | Add Azure OpenAI provider to `_PROVIDERS` array |
| `apps/desktop/src/components/settings/ai/stt/configure.tsx` | Add provider description text |
| `crates/transcribe-openai/src/lib.rs` OR new `crates/transcribe-azure-openai/src/lib.rs` | Azure auth + URL logic |
| `plugins/listener/src/actors/` (find the STT routing logic) | Route `azure-openai` provider to the Azure-configured client |
| `crates/openai/src/lib.rs` | Optionally add `auth_mode` to support both Bearer and api-key |

## Important Notes

- The `async-openai` Rust crate (already a dependency) has built-in Azure support via `AzureConfig` — use it instead of rolling your own HTTP auth logic.
- The transcription REST API request/response format is identical between OpenAI and Azure OpenAI. Only auth and URL routing differ.
- For WebSocket/Realtime streaming transcription, Azure OpenAI uses a different WebSocket URL format: `wss://<resource>.openai.azure.com/openai/realtime?api-version=2025-03-01-preview&deployment=<name>`. The `async-openai` crate should handle this with `AzureConfig`.
- Don't touch `crates/transcribe-azure/` — that's for Azure Speech Services (a completely different API).
