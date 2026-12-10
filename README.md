# Chaitanya Bharath Gopu

**Enterprise & cloud architect · IEEE Senior Member** · Rust, Go, Python, Kubernetes · 19+ years of Java/Spring Boot and distributed systems

[![ORCID](https://img.shields.io/badge/ORCID-0009--0004--2511--3850-green.svg)](https://orcid.org/0009-0004-2511-3850)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Chaitanya%20Bharath%20Gopu-blue.svg)](https://www.linkedin.com/in/chaitanya-bharath-gopu-64986416/)
[![Hugging Face](https://img.shields.io/badge/HuggingFace-CHAITANYABHARATHGOPU-yellow.svg)](https://huggingface.co/CHAITANYABHARATHGOPU)
[![Writing](https://img.shields.io/badge/Writing-Hashnode-2962ff.svg)](https://chaitanyabharathgopu.hashnode.dev)

I build small, testable components, mostly in Rust (plus one Go and one Python project), for the edge and for AI-agent infrastructure, and I publish what they do and where they fall short. The code and Hugging Face items below are Apache-2.0 and the preprints are CC BY 4.0. Every number is measured with the method and hardware stated in the repo or article.

## Open source

### Rust, with published benchmarks

| Project | What it does | Measured |
| :--- | :--- | :--- |
| **[`mcp-guard-cli`](https://github.com/gchaitanyabharath9/mcp-guard-cli)** | Fail-closed policy checks for Model Context Protocol (MCP) tool calls: tool allowlists, read-only SQL rules (checked on the syntax tree, not with regexes) and tool pinning. Current release 0.4.0; 0.3.0 and 0.3.1 are yanked (advisory [GHSA-j2qx-v39v-r3q9](https://github.com/gchaitanyabharath9/mcp-guard-cli/security/advisories/GHSA-j2qx-v39v-r3q9)). | About 19-21x faster than a Python (sqlglot) baseline on the SQL checks, in-process on one machine; about 5.2 MB binary (Windows x86_64) |
| **[`decimal-ledger-diff`](https://github.com/gchaitanyabharath9/decimal-ledger-diff)** | Order-independent ledger diff using exact `Decimal` arithmetic and a SHA-256 fingerprint. | 1M rows end to end: 1,051 ms vs 4,146 ms in Python (3.9x), 1.8x less peak memory, on one machine |
| **[`cf-tail-pii-scrubber`](https://github.com/gchaitanyabharath9/cf-tail-pii-scrubber)** | Redacts query-string secrets, Bearer tokens and email addresses from Cloudflare Tail Worker logs (Rust, compiles to WASM). Not a general PII detector. | About 24-49x faster than a comparable Python regex version (medians on one machine) |

Each of these repos ships with tests, CI and a security policy, and each publishes a benchmark you can re-run.

### More Rust libraries and CLIs

| Project | What it does |
| :--- | :--- |
| **[`mcp-client-rust`](https://github.com/gchaitanyabharath9/mcp-client-rust)** | A small blocking MCP stdio client library and CLI: spawns a server, negotiates a protocol version, and uses its tools, resources and prompts. Tested against `mcp-guard-cli`'s server. |
| **[`ollama-rust-router`](https://github.com/gchaitanyabharath9/ollama-rust-router)** | Rule-based router that picks a local Ollama model per task, with fallback models and retries. |
| **[`ruftyi-hybrid-rag`](https://github.com/gchaitanyabharath9/ruftyi-hybrid-rag)** | In-memory hybrid retrieval: per-tenant BM25 and cosine vector search fused with Reciprocal Rank Fusion, with save/load and score explanations. |
| **[`x12-edifact-zero`](https://github.com/gchaitanyabharath9/x12-edifact-zero)** | Borrowing tokenizer for ANSI X12 and UN/EDIFACT interchanges, with delimiter detection, envelope checks and a streaming reader. |
| **[`rfp-shall-extractor`](https://github.com/gchaitanyabharath9/rfp-shall-extractor)** | Extracts "shall/must" obligation sentences from plain-text or Markdown RFPs, with exact line and byte citations. |

### Go and Python

| Project | What it does |
| :--- | :--- |
| **[`go-cloud-guard`](https://github.com/gchaitanyabharath9/go-cloud-guard)** (Go) | Library and CLI that redacts secrets from telemetry text (log lines, span attributes, JSON), plus a minimal mutual-TLS TCP relay. |
| **[`py-agentic-eval`](https://github.com/gchaitanyabharath9/py-agentic-eval)** (Python) | Evaluation harness that runs JSONL test cases through an agent tool-call check and reports how often it allowed or denied correctly, with CI thresholds and JUnit output. |

These have tests, CI, a security policy and a code of conduct; they publish no performance numbers. Issues and pull requests are welcome.

## Writing

Technical write-ups, including the limits and the bugs I found:

- [Fail-closed policy for MCP tool calls: a deterministic gate in Rust, and the SQL holes I found writing it](https://chaitanyabharathgopu.hashnode.dev/fail-closed-policy-for-mcp-tool-calls-a-deterministic-gate-in-rust-and-the-sql-holes-i-found-writing-it)
- [Exact money in Rust: order-independent ledger diffs without f64](https://chaitanyabharathgopu.hashnode.dev/exact-money-in-rust-order-independent-ledger-diffs-without-f64-decimal-vs-integer-cents-measured)
- [Scrubbing secrets from edge logs with Cloudflare Tail Workers and Rust/WASM: design, limits and a quadratic bug](https://chaitanyabharathgopu.hashnode.dev/scrubbing-secrets-from-edge-logs-with-cloudflare-tail-workers-and-rust-wasm-design-limits-and-a-quadratic-bug)

## Preprints (Zenodo)

Analytical and simulation studies on distributed-systems reliability. Each record includes the paper and a package of scripts and data that regenerates every table and figure. Every abstract states what is assumed and what was not measured.

- [How Much Do Cells Buy? Blast Radius and Availability Limits of a Four-Plane Reference Architecture](https://doi.org/10.5281/zenodo.24950540) (2026)
- [Fail-Closed Gates and Unblockable Rollback for Staged Modernization: Two State Machines Proved and Checked Exhaustively on Small Models](https://doi.org/10.5281/zenodo.24950554) (2026)
- [Recall, Storage and Budget Limits of Error-Biased Tail Sampling: Analysis, Collector Measurements and a Public-Trace Check](https://doi.org/10.5281/zenodo.24950556) (2026)
- [Residual Risk of Layered Policy Gates: Bounds on Undetected Violations Under Dependence](https://doi.org/10.5281/zenodo.24950559) (2026)
- [Bounding Cutover Loss by Cohort Fraction in Strangler-Style Traffic Shifting](https://doi.org/10.5281/zenodo.24950561) (2026)
- [The Resilience Premium as a Control Set-Point: Closed-Form Headroom and the Stability Region of a PI Capacity Controller](https://doi.org/10.5281/zenodo.24950563) (2026)

## Hugging Face (research prototypes, synthetic data)

Smoke-test datasets and one small classifier. These are pipeline demonstrations, not benchmarks, and none is validated for real-world use.

- [`mcp-guard-classifier-onnx`](https://huggingface.co/CHAITANYABHARATHGOPU/mcp-guard-classifier-onnx): TF-IDF + logistic regression exported to ONNX, trained on synthetic template data.
- [`mcp-tool-poisoning-eval`](https://huggingface.co/datasets/CHAITANYABHARATHGOPU/mcp-tool-poisoning-eval): 500 synthetic rows for testing MCP tool-call checks.
- [`mcp-trust-playground`](https://huggingface.co/spaces/CHAITANYABHARATHGOPU/mcp-trust-playground): a rule-based demo Space.

## How I work

- **Fail closed.** Unknown input is denied by default.
- **Measure, then claim.** No performance number without a method and hardware.
- **Document the limits.** Each project says what it does not do.

## Contact

Open an issue on any repo, or reach me through [LinkedIn](https://www.linkedin.com/in/chaitanya-bharath-gopu-64986416/).
