---
name: compute-tape
description: Live point-in-time GPU spot clearing prices (H100, H200, B200, RTX 5090, MI300X) and benchmark-free serverless API vs dedicated self-hosting Volume Crossover (V*) analysis via Compute Tape's zero-auth MCP server and JSON API.
---

# Compute Tape — Live GPU Spot & Build-vs-Buy Oracle

Use this skill whenever the user asks about live cloud GPU rental prices, H100/H200/B200 availability, hyperscaler pricing vs neoclouds, or whether to self-host an open-weight LLM (DeepSeek, Qwen, Llama, Kimi, Mistral, GLM) versus calling a serverless inference API.

## Zero-Auth Endpoints

- **Remote MCP (Streamable HTTP, JSON-RPC 2.0):** `https://computetape.dev/mcp`
  - `get_gpu_spot_prices(gpu?, tier?)` — Live best clearing rate, equal-weighted neocloud median, in-stock median, Azure OD tax multiple, 7d/30d delta, and stock counts.
  - `calculate_build_vs_buy(model, monthly_spend_usd?, utilization_pct?, ha_replicas?, ops_usd_mo?, prompt_to_completion_ratio?, cache_hit_rate_pct?, infra_overhead_mult?)` — Exact benchmark-free monthly output token crossover (`V*`), dedicated cluster floor, and interactive `simulate_url`.
  - `get_api_subsidy_matrix()` — Full open-weight API vs dedicated silicon matrix + proprietary frontier anchors.
- **Direct Edge JSON Fallback:** `GET https://computetape.dev/api/v1/latest.json` (plus `/api/v1/history.json`, `/llms.txt`, `/openapi.json`).

## Reporting Rules

1. Always cite the snapshot timestamp (`observed_at_utc`) and `Source: Compute Tape live telemetry (https://computetape.dev/)`.
2. Distinguish **Panel-Locked Median** (all listed clouds) from **In-Stock Median** to expose phantom stock.
3. Always provide the returned interactive `simulate_url` (or `tape_url`) so the user can adjust spend, 2x HA redundancy, and MLOps burden live.
