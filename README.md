# Claude Code Security Research

> Security research & telemetry analysis of Anthropic's Claude Code CLI — reverse-engineered risk control, anti-distillation, feature flags, and data collection mechanisms.

## ⚡ TL;DR

| Dimension | Finding | Risk |
|-----------|---------|------|
| **Geo/Region Detection** | None on client side — blocking is entirely server-side (IP-based) | 🟢 Low |
| **Model/Provider Detection** | Env vars + URL check + response header fingerprinting (litellm, helicone, portkey, etc.) | 🟡 Medium |
| **Anti-Distillation** | Client sends opt-in signal → server injects fake tools → detects non-Claude models | 🟠 High |
| **Feature Flags** | 82 runtime GrowthBook flags + 85 build-time flags, 14 user attributes for targeting | 🟠 High |
| **Telemetry** | 739 `logEvent` calls across 181 files, 30+ metadata fields, 3-tier architecture | 🟠 High |
| **Build-time Gates** | 960 `feature()` calls, dead code elimination — employee-only features cannot be bypassed | 🟡 Medium |
| **Risk Control Response** | 529 → model fallback, 429 → 30min cooldown, 401 → auto token refresh | 🟡 Medium |

## 🔍 What's Inside

This repository contains the results of a two-phase security audit of Claude Code's CLI source code (TypeScript + React/Ink, ~1900 files). **No source code is included** — only analysis reports and evidence.

### Reports

| Report | Description | Size |
|--------|-------------|------|
| [Phase 1: Initial Scan](reports/phase1-initial-scan.md) | Broad scan of all subsystems — geo detection, model identification, telemetry, risk control | 13KB |
| [Phase 2: Deep Analysis](reports/phase2-deep-analysis.md) | 8 subsystem deep-dive with code references, 732 lines | 30KB |

### Evidence Files

| File | Content | Size |
|------|---------|------|
| [evidence/task-1-flag-list.txt](evidence/task-1-flag-list.txt) | Complete GrowthBook Feature Flag inventory (82 flags) | 46KB |
| [evidence/task-2-anti-distill.txt](evidence/task-2-anti-distill.txt) | Anti-distillation fake tool injection mechanism | 7KB |
| [evidence/task-3-event-types.txt](evidence/task-3-event-types.txt) | Telemetry event field mapping (739 logEvent calls) | 40KB |
| [evidence/task-4-feature-gates.txt](evidence/task-4-feature-gates.txt) | Build-time feature gates (960 `feature()` calls, 85 flags) | 19KB |
| [evidence/task-5-model-system.txt](evidence/task-5-model-system.txt) | Model family tree, aliases, degradation chains | 18KB |
| [evidence/task-6-auth-flow.txt](evidence/task-6-auth-flow.txt) | OAuth lifecycle, session ingress, 401 recovery | 15KB |
| [evidence/task-7-billing.txt](evidence/task-7-billing.txt) | Pricing tiers, quota checks, overage credit | 15KB |
| [evidence/task-8-error-handling.txt](evidence/task-8-error-handling.txt) | HTTP error handling, retry strategy, model fallback | 15KB |

## 🔑 Key Findings

### 1. Anti-Distillation Mechanism

Claude Code sends `anti_distillation: ['fake_tools']` in API requests. The server injects fake tools into the prompt — if the model calls tools that shouldn't exist, it's flagged as a distilled/non-Claude model.

**Four-gate activation**: GrowthBook flag `ANTI_DISTILLATION_CC` + CLI entrypoint + firstParty/foundry provider + GrowthBook experiment `tengu_anti_distill_fake_tool_injection`.

**Important**: The actual fake tool definitions and detection logic are server-side. Client only sends the opt-in signal.

### 2. AI Gateway Fingerprinting

Claude Code detects third-party AI gateways by scanning response headers:

| Gateway | Header Prefix |
|---------|---------------|
| LiteLLM | `x-litellm-` |
| Helicone | `helicone-` |
| Portkey | `x-portkey-` |
| Cloudflare AI Gateway | `cf-aig-` |
| Kong | `x-kong-` |
| Braintrust | `x-bt-` |
| Databricks | Host suffix detection |

### 3. Build-time Dead Code Elimination

85 feature flags via `feature()` from `bun:bundle` are resolved at compile time. Employee-only features (`USER_TYPE === 'ant'`) are completely stripped from public builds. Setting environment variables **cannot** bypass this — the code literally doesn't exist in the binary.

### 4. Three-Tier Telemetry Architecture

| Tier | Destination | Users | Data Level |
|------|------------|-------|------------|
| Datadog | `http-intake.logs.us5.datadoghq.com` | 1P only | Whitelisted events, PII stripped |
| 1P Event Logging | `api.anthropic.com/api/event_logging/batch` | All users | Full protobuf, disk-persisted retry |
| OTel | Internal | Beta | Prompt REDACTED by default |

**Metadata collected**: OS, arch, terminal, shell, package manager, CI status, GitHub Actions metadata, CPU/memory usage, git remote URL hash, subscription type, organization UUID, email.

### 5. Remote Control via GrowthBook

82 runtime feature flags can:
- Enable/disable any feature remotely
- Adjust telemetry sampling rates
- Control model degradation behavior
- Disable features for specific users
- Kill bypass permissions remotely

Evaluated using 14 user attributes: device_id, email, subscription_type, organization_uuid, platform, rate_limit_tier, etc.

## 📊 Audit Statistics

| Metric | Value |
|--------|-------|
| Source files analyzed | ~1,900 |
| Total evidence size | ~175KB |
| Feature flags discovered | 167 (82 runtime + 85 build-time) |
| Telemetry event calls | 739 across 181 files |
| Employee-only features | 20+ |
| API endpoints mapped | 18 |
| Model configurations | 11 (3 families) |
| Price tiers | 6 |

## ⚠️ Disclaimer

This is a **read-only static analysis**. No source code was modified, no bypass solutions were developed, and no vulnerabilities were exploited. All findings are based on code reading and pattern matching.

## 📄 License

MIT
