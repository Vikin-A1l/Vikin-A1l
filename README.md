<p>
  <img src="./assets/profile.svg" width="100%" alt="Vikin-A1l · AI agent systems and infrastructure · Python, TypeScript, Go and Rust">
</p>

I contribute to MCP gateways, coding agents, memory services and evaluation frameworks.

## Merged contributions

| Project | What changed |
| :--- | :--- |
| [**MCPHub**](https://github.com/samanhappy/mcphub)<br><sub>TypeScript · ★&nbsp;2,947</sub> | [#1965](https://github.com/samanhappy/mcphub/pull/1965) Bridged all four legacy and modern MCP subscription pairings, with an access check before each notification. |
| [**PraisonAI**](https://github.com/MervinPraison/PraisonAI)<br><sub>Python · ★&nbsp;10,624</sub> | [#7770](https://github.com/MervinPraison/PraisonAI/pull/7770) Saved webhook receipts and pending work in one SQLite transaction so accepted requests survive restarts. |
| [**OpenChamber**](https://github.com/openchamber/openchamber)<br><sub>TypeScript · ★&nbsp;14,036</sub> | [#9201](https://github.com/openchamber/openchamber/pull/9201) Moved usage history with sessions across projects.<br>[#9200](https://github.com/openchamber/openchamber/pull/9200) Restored tracker comments for desktop and relay sessions by resolving their public URLs. |
| [**EvalScope**](https://github.com/modelscope/evalscope)<br><sub>Python · ★&nbsp;3,864</sub> | [#2505](https://github.com/modelscope/evalscope/pull/2505) Pooled tool-call counts so splitting data across files no longer changes overall F1. |
| [**duckdb-rs**](https://github.com/duckdb/duckdb-rs)<br><sub>Rust · ★&nbsp;1,001</sub> | [#991](https://github.com/duckdb/duckdb-rs/pull/991) Exposed statement result types so Rust clients can tell a row count from a result set. |
| [**Netcatty**](https://github.com/binaricat/Netcatty)<br><sub>TypeScript · ★&nbsp;8,171</sub> | [#4838](https://github.com/binaricat/Netcatty/pull/4838) Kept summaries within the token budget and stopped archives from reappearing as tool results. |
| [**MCP Memory Service**](https://github.com/doobidoo/mcp-memory-service)<br><sub>Python · ★&nbsp;2,239</sub> | [#2308](https://github.com/doobidoo/mcp-memory-service/pull/2308) Resolved yearless end dates relative to the start date, including year boundaries and leap days. |
| [**Obsidian Annotator**](https://github.com/elias-sundqvist/obsidian-annotator)<br><sub>TypeScript · ★&nbsp;1,797</sub> | [#421](https://github.com/elias-sundqvist/obsidian-annotator/pull/421) Added Simplified and Traditional Chinese OCR for scanned PDFs.<br>[#422](https://github.com/elias-sundqvist/obsidian-annotator/pull/422) Aligned highlights with Chinese text and preserved punctuation. |

<details>
<summary>10 merged PRs across 8 projects · View breakdown</summary>

![Merged PRs by implementation language. TypeScript 6, Python 3, Rust 1.](./assets/contributions.svg)

[![All public merged PRs](https://img.shields.io/github/issues-search?query=is%3Apr%20is%3Amerged%20is%3Apublic%20author%3AVikin-A1l&label=merged%20PRs&color=137667&style=flat-square)](https://github.com/search?q=author%3AVikin-A1l+is%3Apr+is%3Apublic+is%3Amerged&type=pullrequests)
[![All public open PRs](https://img.shields.io/github/issues-search?query=is%3Apr%20is%3Aopen%20is%3Apublic%20author%3AVikin-A1l&label=open%20PRs&color=2f659f&style=flat-square)](https://github.com/search?q=author%3AVikin-A1l+is%3Apr+is%3Apublic+is%3Aopen&type=pullrequests)

Each merged PR above counts once by implementation language. The live counts cover all public PRs.

</details>

## In review

| Pull request | Scope |
| :--- | :--- |
| [**gptme #6643**](https://github.com/gptme/gptme/pull/6643)<br><sub>[Approved](https://github.com/gptme/gptme/pull/6643#pullrequestreview-6490156982) by a project member</sub> | Normalize Bash ANSI-C and locale quoting before guardrails inspect shell commands. |
| [**agentmemory #2071**](https://github.com/rohitg00/agentmemory/pull/2071) | Exclude observation IDs and apply a UTC cutoff so an agent can avoid recalling its own prompt. |
| [**DeepCode #434**](https://github.com/HKUDS/DeepCode/pull/434) | Keep user limits across sessions and overrides, report hook failures and screen nested shell commands. |
| [**Bifrost #11406**](https://github.com/maximhq/bifrost/pull/11406) | Replay Mistral reasoning as native thinking chunks while preserving tool calls and message order. |

<sub>Project stars and review status as of 26 December 2026. Each PR links to the upstream discussion.</sub>

## Research prototype

[**Edge–cloud task decomposition**](https://github.com/Vikin-A1l/edge-cloud-prototype) compares local Qwen inference, cloud inference with DeepSeek, hybrid routing and task decomposition. The [experiment protocol](https://github.com/Vikin-A1l/edge-cloud-prototype/blob/main/EXPERIMENT_PROTOCOL.md) defines how to measure accuracy, end-to-end latency and cloud token use on the same six tasks.

## Technical focus

- **Agent harnesses** · Shell guardrails, context compaction and recovery after restarts.
- **MCP gateways** · Subscription routing, authorization and reconnect handling.
- **Memory and evaluation** · Time-aware retrieval and tool-calling metrics.
- **Systems engineering** · Python, TypeScript, Go and Rust across services, clients and database bindings.
