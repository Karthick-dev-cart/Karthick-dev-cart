<p align="center">
  <img src="./assets/hero.svg" alt="Karthick Dhanapal" width="100%" />
</p>

# Karthick Dhanapal

**I build debugging tools for AI coding agents.**

Full-stack engineer in Chennai, about 10 years in. These days I work on agentic
systems and MCP, and I write the tools I wish I had when an agent run goes
wrong: where it went differently, where the tokens went, and whether its tool
calls still match their schemas.

[Portfolio](https://karthickdhanapal.com) · [LinkedIn](https://linkedin.com/in/karthick-lakshmidhanapal-bab76324b)

---

## Start here: session-replay

Find the exact step where two agent runs of the same task went different ways.

```
$ session-replay diff examples/transcript_a.jsonl examples/transcript_b.jsonl
Divergence found at step index 5
tool_name differs ('fetch_url' vs 'read_local_file')
```

- Offline and deterministic: no model calls, no API key, nothing leaves your machine
- Step through a run, jump to the state at any step, diff two runs
- **Next:** reads Claude Code and Codex session logs directly, one-line install

[Read more →](https://github.com/Karthick-dev-cart/session-replay)

---

## Other agent and MCP tools

| Repo | What it does |
|---|---|
| [tool-contract](https://github.com/Karthick-dev-cart/tool-contract) | Checks logged tool calls against their MCP or Claude tool schemas and reports where they have drifted |
| [triagekit-mcp](https://github.com/Karthick-dev-cart/triagekit-mcp) | Small, focused MCP servers that let an agent reason over CI, Kubernetes and pipeline state |
| [llmlens](https://github.com/Karthick-dev-cart/llmlens) | Drop-in SDK and dashboard for OpenAI and Anthropic cost and usage, with no added latency |
| [horizon](https://github.com/Karthick-dev-cart/horizon) | Keeps a long agent conversation inside a token budget without dropping pinned turns |
| [agent-graph](https://github.com/Karthick-dev-cart/agent-graph) | Rebuilds a multi-agent call tree from a transcript and shows where the tokens went |

<details>
<summary>More LLM tools: cost, RAG quality and prompt testing</summary>

| Repo | What it does |
|---|---|
| [tokendiff](https://github.com/Karthick-dev-cart/tokendiff) | Fails CI when a prompt template's token cost grows past a threshold |
| [cache-yield](https://github.com/Karthick-dev-cart/cache-yield) | Estimates what prompt caching would have saved on a request log |
| [model-arbitrage](https://github.com/Karthick-dev-cart/model-arbitrage) | Compares Anthropic, OpenAI and Google pricing for a fixed workload |
| [groundcheck](https://github.com/Karthick-dev-cart/groundcheck) | Flags answer sentences that the retrieved context doesn't support |
| [retrieval-arena](https://github.com/Karthick-dev-cart/retrieval-arena) | Benchmarks BM25, dense and hybrid retrieval on the same eval set |
| [prompt-regress](https://github.com/Karthick-dev-cart/prompt-regress) | Catches semantic drift and format breaks in prompt templates |
| [workflow-profiler](https://github.com/Karthick-dev-cart/workflow-profiler) | Flame-graph view of time and token cost per agent step |

</details>

---

## How I work

Every claim gets a way to check it. My
[chess engine](https://github.com/Karthick-dev-cart/chess) is verified against
published perft counts, and the same test-first habit goes into the agent tools:
each README shows a command and its real output.

Also: [Tic-Tac-Toe](https://github.com/Karthick-dev-cart/tictactoe) with an AI
proven unbeatable by exhaustive test, and
[Tetris](https://github.com/Karthick-dev-cart/tetris) with a 7-bag randomizer.

---

## Say hello

Open an issue on any repo, or reach me on
[LinkedIn](https://linkedin.com/in/karthick-lakshmidhanapal-bab76324b).
