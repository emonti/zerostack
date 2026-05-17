# Add AWS Bedrock provider support to zerostack

## Context

zerostack is built on the `rig` crate (Cargo.toml:25), which has a feature-gated `bedrock` integration via `rig-bedrock` → `aws-sdk-bedrockruntime`. Cargo.lock shows `rig-bedrock 0.4.6` is resolved transitively, but **the `bedrock` feature is not enabled** in `Cargo.toml`, so the AWS code is not actually compiled in. zerostack's own provider layer (`src/provider.rs`) only wires OpenRouter, OpenAI, Anthropic, Gemini, Ollama, and a Custom OpenAI-compatible variant.

This plan adds Bedrock as a first-class provider so users with AWS credentials (corporate accounts, AWS-hosted Claude/Llama, etc.) can run zerostack against Bedrock-hosted models. Outcome: `zerostack --provider bedrock --model anthropic.claude-3-5-sonnet-20241022-v2:0` works using the standard AWS credential chain (`AWS_PROFILE`, `AWS_REGION`, IAM role, etc.).

## Approach

Introduce a `ProviderKind::Bedrock` variant and thread it through the existing `AnyClient` / `AnyModel` / `AnyAgent` enums. Bedrock differs from the existing providers in two ways:

1. **No static API key.** Auth uses the AWS SDK credential chain. Treat it like `Ollama` does today (return empty string from `resolve_api_key`).
2. **Region + optional profile, not base_url.** Source region from `AWS_REGION` / `AWS_DEFAULT_REGION` (standard AWS env vars, honored by `aws_config::load_from_env()`), with an optional `aws_profile` config knob mapping to `rig::bedrock::client::Client::with_profile_name`.

`rig::bedrock::client::Client::from_env()` is synchronous and returns a `Client` whose AWS SDK config is loaded lazily on first call, so we don't need to make `create_client` async.

## Files to modify

### 1. `Cargo.toml:25` — enable the rig feature

```toml
rig = { version = "0.37", features = ["rmcp", "bedrock"] }
```

This pulls `rig-bedrock` and the AWS SDK stack into the actual build (it's already in the lock file's resolution graph; this just turns on the cfg). Expect a measurable binary-size increase from the AWS SDK — call this out in the README/CHANGELOG.

### 2. `src/provider.rs` — add the variant end-to-end

All edits are mechanical extensions of the existing per-provider matches. Reuse the patterns already there:

- **Line 23** — add `Bedrock` to `ProviderKind`.
- **Line 32** — add `"bedrock" | "aws-bedrock" => Some(ProviderKind::Bedrock)` to `parse_provider`.
- **Line 70** — `provider_env_var`: return `"AWS_REGION"` for `Bedrock` (not used for auth, but keeps the function total; resolve_api_key short-circuits before this matters).
- **Line 81** — `resolve_api_key`: add `if kind == ProviderKind::Bedrock { return Ok(String::new()); }` next to the Ollama branch (line 104). Bedrock doesn't have an API key — auth flows through the AWS SDK chain.
- **Line 119** — add `Bedrock(rig::bedrock::client::Client)` to `AnyClient`. Use `#[cfg(feature = "...")]` only if we choose to make Bedrock optional; default plan is unconditional since the rig feature is enabled at the crate root.
- **Line 129, 168, 229, 238** — extend `AnyClient::completion_model`, `summarize_with_model`, `AnyModel`, and `AnyAgent` with the new variant. Use `rig::bedrock::completion::CompletionModel` as the model type. The bounds in `runner::run_print` / `runner::spawn_agent` (`CompletionModel: 'static`) are satisfied by `rig-bedrock` (verified: `Client` is `Arc<OnceCell<...>>` and the model is `Clone + 'static`).
- **Line 248** — extend `AnyAgent::run_print` and `spawn_runner` matches.
- **Line 272** — `create_client`: add a `ProviderKind::Bedrock` arm:

```rust
ProviderKind::Bedrock => {
    use rig::bedrock::client::Client as BedrockClient;
    let client = match std::env::var("AWS_PROFILE").ok() {
        Some(p) if !p.is_empty() => BedrockClient::with_profile_name(&p),
        _ => BedrockClient::from_env()
            .map_err(|e| anyhow::anyhow!("Failed to init Bedrock client: {e}"))?,
    };
    // Region is picked up lazily from AWS_REGION / AWS_DEFAULT_REGION via aws_config::load_from_env().
    Ok(AnyClient::Bedrock(client))
}
```

- **Line 339** — `build_agent`: extend the match with `AnyModel::Bedrock(m) => AnyAgent::Bedrock(builder::build_agent_inner(...))`.
- **Line 279** — update the "Unknown provider" error message to include `bedrock`.

### 3. `src/config/mod.rs` — optional region/profile knobs

The standard AWS env vars (`AWS_REGION`, `AWS_PROFILE`) are sufficient for most users, but adding two optional config fields lets users pin them per-project:

```rust
pub aws_region: Option<String>,
pub aws_profile: Option<String>,
```

If set, `provider.rs:create_client` should set them via `unsafe { std::env::set_var(...) }` before constructing the Bedrock client — or, cleaner, branch to `ClientBuilder::default().region(&region).build().await` when `aws_region` is configured. The async build means `create_client` becomes `async fn` — check call sites (one in `provider.rs` itself; ripgrep `create_client` confirms scope). **Recommendation: skip the config fields in v1** and rely solely on AWS env vars to keep the diff minimal and `create_client` synchronous. Document the env vars in CONFIG.md instead.

### 4. `CONFIG.md` and `README.md` — documentation

- `CONFIG.md:60` — add `bedrock` to the list of built-in providers.
- `CONFIG.md` — add a short subsection: Bedrock auth uses the standard AWS credential chain (`AWS_PROFILE`, `AWS_REGION`, IAM role, SSO, etc.); no `BEDROCK_API_KEY`. Model IDs are Bedrock model IDs (e.g. `anthropic.claude-3-5-sonnet-20241022-v2:0`, `meta.llama3-1-70b-instruct-v1:0`).
- `README.md:213-218` — add Bedrock to the supported-providers list.

## Existing code to reuse

- `src/provider.rs:81` `resolve_api_key` already has the Ollama no-key pattern at line 104 — Bedrock follows the same shape.
- `src/agent/builder.rs:20` `build_agent_inner` is generic over `M: CompletionModel + 'static` and works unchanged for the Bedrock model.
- `src/agent/runner.rs:42,124` `run_print` / `spawn_agent` are also generic — no changes needed there.

## What we are *not* doing

- No new CLI flag for region/profile — standard AWS env vars cover this and adding flags would balloon the diff.
- No support for Bedrock embeddings or image generation — zerostack only uses completion/streaming.
- No custom-provider-style aliasing for Bedrock. The custom-provider path is OpenAI-shaped (base_url + api_key) and doesn't fit Bedrock's auth model.

## Verification

1. `cargo build --release` — confirm the build succeeds with the `bedrock` feature enabled. Note the new binary size for the README claim.
2. `cargo build --no-default-features --features loop,git-worktree,mcp` — confirm Bedrock is unconditionally on (or, if we gate it, that disabling works).
3. Set `AWS_REGION=us-east-1` and `AWS_PROFILE=<profile-with-bedrock-access>`, then:
   ```
   zerostack --provider bedrock --model anthropic.claude-3-5-sonnet-20241022-v2:0 -p "Say hello"
   ```
   Expect a streamed response. Then exercise tool calls: `-p "List files in this directory"` and confirm the Bash/ListDir tools fire.
4. Negative test: unset `AWS_REGION` and run — confirm the failure mode is a clear AWS-SDK error, not a panic.
5. `cargo test` — existing tests should still pass; no new tests needed since the change is plumbing across enum variants.
6. Sanity-check that `--provider openrouter` (default) still works to confirm we didn't break the existing match arms.
