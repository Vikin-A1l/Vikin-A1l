<p>
  <img src="./assets/profile.svg" width="100%" alt="Vikin-A1l · LLM routing and agent infrastructure · Python, TypeScript, Go and Rust">
</p>

**15 merged PRs across 11 projects**, from vLLM Semantic Router to AgentMemory and MCPHub.

## Merged contributions

| Project | What changed |
| :--- | :--- |
| [**vLLM Semantic Router**](https://github.com/vllm-project/semantic-router)<br><sub>Go + Python · ★&nbsp;6,971</sub> | [#10164](https://github.com/vllm-project/semantic-router/pull/10164) Refreshed cached `sr-bench` costs after usage corrections without flushing the full 2,000-run cache.<br>[#10169](https://github.com/vllm-project/semantic-router/pull/10169) Made CI check the Replay PostgreSQL test inventory even when filenames omit `postgres`. |
| [**AgentMemory**](https://github.com/rohitg00/agentmemory)<br><sub>TypeScript · ★&nbsp;31,155</sub> | [#2071](https://github.com/rohitg00/agentmemory/pull/2071) Added ID and time filters so agents can exclude the current prompt from keyword, vector and graph search. |
| [**OpenChamber**](https://github.com/openchamber/openchamber)<br><sub>TypeScript · ★&nbsp;14,086</sub> | [#9201](https://github.com/openchamber/openchamber/pull/9201) Moved usage history with sessions across projects.<br>[#9200](https://github.com/openchamber/openchamber/pull/9200) Restored tracker comments for desktop and relay sessions by resolving their public URLs. |
| [**PraisonAI**](https://github.com/MervinPraison/PraisonAI)<br><sub>Python · ★&nbsp;10,637</sub> | [#7770](https://github.com/MervinPraison/PraisonAI/pull/7770) Saved webhook receipts and pending work in one SQLite transaction so accepted requests survive restarts. |
| [**Netcatty**](https://github.com/binaricat/Netcatty)<br><sub>TypeScript · ★&nbsp;8,192</sub> | [#4838](https://github.com/binaricat/Netcatty/pull/4838) Kept summaries within the token budget and stopped archives from reappearing as tool results. |
| [**gptme**](https://github.com/gptme/gptme)<br><sub>Python · ★&nbsp;4,599</sub> | [#6643](https://github.com/gptme/gptme/pull/6643) Decoded ANSI-C escapes and handled locale quotes before shell guardrails inspect Bash commands. |
| [**EvalScope**](https://github.com/modelscope/evalscope)<br><sub>Python · ★&nbsp;3,869</sub> | [#2505](https://github.com/modelscope/evalscope/pull/2505) Pooled tool-call counts so splitting data across files no longer changes overall F1. |
| [**MCPHub**](https://github.com/samanhappy/mcphub)<br><sub>TypeScript · ★&nbsp;2,954</sub> | [#1965](https://github.com/samanhappy/mcphub/pull/1965) Bridged all four legacy and modern MCP subscription pairings, with an access check before each notification.<br>[#2043](https://github.com/samanhappy/mcphub/pull/2043) Added opt-in `resource.updated` events via SEP-3415 and rechecked permissions on delivery and retry. |
| [**MCP Memory Service**](https://github.com/doobidoo/mcp-memory-service)<br><sub>Python · ★&nbsp;2,242</sub> | [#2308](https://github.com/doobidoo/mcp-memory-service/pull/2308) Resolved yearless end dates relative to the start date, including year boundaries and leap days. |
| [**Obsidian Annotator**](https://github.com/elias-sundqvist/obsidian-annotator)<br><sub>TypeScript · ★&nbsp;1,799</sub> | [#421](https://github.com/elias-sundqvist/obsidian-annotator/pull/421) Added Simplified and Traditional Chinese OCR for scanned PDFs.<br>[#422](https://github.com/elias-sundqvist/obsidian-annotator/pull/422) Aligned highlights with Chinese text and preserved punctuation. |
| [**duckdb-rs**](https://github.com/duckdb/duckdb-rs)<br><sub>Rust · ★&nbsp;1,001</sub> | [#991](https://github.com/duckdb/duckdb-rs/pull/991) Exposed statement result types so Rust clients can tell a row count from a result set. |

<details>
<summary>Language breakdown and live PR counts</summary>

![15 merged PRs by language. TypeScript 8, Python 5, Go 1, Rust 1.](./assets/contributions.svg)

Each PR counts once. For vLLM Semantic Router, I counted the dashboard cache fix under Go and the CI rule change under Python for its regression tests.

[![All public merged PRs](https://img.shields.io/github/issues-search?query=is%3Apr%20is%3Amerged%20is%3Apublic%20author%3AVikin-A1l&label=merged%20PRs&color=137667&style=flat-square)](https://github.com/search?q=author%3AVikin-A1l+is%3Apr+is%3Apublic+is%3Amerged&type=pullrequests)
[![All public open PRs](https://img.shields.io/github/issues-search?query=is%3Apr%20is%3Aopen%20is%3Apublic%20author%3AVikin-A1l&label=open%20PRs&color=2f659f&style=flat-square)](https://github.com/search?q=author%3AVikin-A1l+is%3Apr+is%3Apublic+is%3Aopen&type=pullrequests)

</details>

## In review

| Pull request | Scope |
| :--- | :--- |
| [**OpenCLI #3134**](https://github.com/jackwener/OpenCLI/pull/3134)<br><sub>TypeScript · ★&nbsp;33,878</sub> | Detect hidden browser tabs before input times out and suggest which tab to select. |
| [**AgentMemory #2101**](https://github.com/rohitg00/agentmemory/pull/2101)<br><sub>TypeScript · ★&nbsp;31,155</sub> | Wait for active graph writes before reporting the index as unavailable. |
| [**AgentMemory #2102**](https://github.com/rohitg00/agentmemory/pull/2102)<br><sub>TypeScript · ★&nbsp;31,155</sub> | Rebuild large graph snapshots without rewriting auxiliary indexes. |
| [**MCPHub #2044**](https://github.com/samanhappy/mcphub/pull/2044)<br><sub>TypeScript · ★&nbsp;2,954</sub> | Let dashboard users browse resource templates, expand RFC 6570 URIs and read the results. |
| [**DeepCode #434**](https://github.com/HKUDS/DeepCode/pull/434)<br><sub>Python · ★&nbsp;16,956</sub> | Preserve user limits across sessions and overrides, report hook failures and screen nested shell commands. |
| [**Bifrost #11406**](https://github.com/maximhq/bifrost/pull/11406)<br><sub>Go · ★&nbsp;10,711</sub> | Replay Mistral reasoning as native thinking chunks while preserving tool calls and message order. |

<sub>Stars and PR status verified on 2026-12-28. Live counts include all public PRs.</sub>

## Research prototype

[**Edge–cloud task decomposition**](https://github.com/Vikin-A1l/edge-cloud-prototype) compares local Qwen inference, cloud inference with DeepSeek, hybrid routing and task decomposition. The [experiment protocol](https://github.com/Vikin-A1l/edge-cloud-prototype/blob/main/EXPERIMENT_PROTOCOL.md) defines how to measure accuracy, end-to-end latency and cloud token use on the same six tasks.

## Technical focus

- **Agent harnesses** · Shell guardrails, context compaction and recovery after restarts.
- **MCP gateways** · Subscription routing, authorization and reconnect handling.
- **Memory and evaluation** · Time-aware retrieval and tool-calling metrics.
- **Systems engineering** · Python, TypeScript, Go and Rust across services, clients and database bindings.
