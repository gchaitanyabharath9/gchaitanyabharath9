# Chaitanya Bharath Gopu

**Multi-Cloud Architect · OpenShift, AWS, Azure, GCP and OCI · Independent Researcher · IEEE Senior Member · Open-source Rust, Go and Python tools and preprints**

[![Website](https://img.shields.io/badge/Website-gchaitanyabharath9.github.io-0f172a.svg)](https://gchaitanyabharath9.github.io/)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0004--2511--3850-green.svg)](https://orcid.org/0009-0004-2511-3850)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Chaitanya%20Bharath%20Gopu-blue.svg)](https://www.linkedin.com/in/chaitanya-bharath-gopu-64986416/)
[![Hugging Face](https://img.shields.io/badge/HuggingFace-CHAITANYABHARATHGOPU-yellow.svg)](https://huggingface.co/CHAITANYABHARATHGOPU)
[![Writing](https://img.shields.io/badge/Writing-Hashnode-2962ff.svg)](https://chaitanyabharathgopu.hashnode.dev)

I build small, testable components for AI-agent tool calls and edge telemetry, mostly in Rust (plus one Go and one Python project); the policy and redaction tools fail closed. Each repository ships with tests and stated limits, and I publish what they do and where they fall short. The code and Hugging Face items below are Apache-2.0 and the preprints are CC BY 4.0. Every number is measured with the method and hardware stated in the repo or article.

## Start here

- **[`mcp-guard-cli`](https://github.com/gchaitanyabharath9/mcp-guard-cli)** (`cargo install mcp-guard-cli` or `docker run ghcr.io/gchaitanyabharath9/mcp-guard-cli`): Check an MCP `tools/call` JSON-RPC request against a YAML allowlist and read-only SQL policy in one command; see [the fail-closed policy article](https://chaitanyabharathgopu.hashnode.dev/fail-closed-policy-for-mcp-tool-calls-a-deterministic-gate-in-rust-and-the-sql-holes-i-found-writing-it).
- **[`decimal-ledger-diff`](https://github.com/gchaitanyabharath9/decimal-ledger-diff)** (`cargo install decimal-ledger-diff`): Diff two CSV ledgers with exact `Decimal` arithmetic and get an order-independent SHA-256 fingerprint; see [the exact-money article](https://chaitanyabharathgopu.hashnode.dev/exact-money-in-rust-order-independent-ledger-diffs-without-f64-decimal-vs-integer-cents-measured).
- **[`tool-call-eval`](https://github.com/gchaitanyabharath9/tool-call-eval)** (`pip install tool-call-eval`): Run a JSONL suite of agent tool-call cases against a guard and report allow/deny accuracy with CI thresholds.

## Open source

### Rust, with published benchmarks

| Project | What it does | Measured |
| :--- | :--- | :--- |
| **[`mcp-guard-cli`](https://github.com/gchaitanyabharath9/mcp-guard-cli)** | Fail-closed policy checks for Model Context Protocol (MCP) tool calls: tool allowlists, read-only SQL rules (checked on the syntax tree, not with regexes) and tool pinning. Current release 0.4.0; 0.3.0 and 0.3.1 are yanked (advisory [GHSA-j2qx-v39v-r3q9](https://github.com/gchaitanyabharath9/mcp-guard-cli/security/advisories/GHSA-j2qx-v39v-r3q9)). | About 19-21x faster than a Python (sqlglot) baseline on the SQL checks, in-process on one machine; about 5.2 MB binary (Windows x86_64) |
| **[`decimal-ledger-diff`](https://github.com/gchaitanyabharath9/decimal-ledger-diff)** | Order-independent ledger diff using exact `Decimal` arithmetic and a SHA-256 fingerprint. | 1M rows end to end: 1,051 ms vs 4,146 ms in Python (3.9x), 1.8x less peak memory, on one machine |
| **[`cf-tail-pii-scrubber`](https://github.com/gchaitanyabharath9/cf-tail-pii-scrubber)** | Redacts query-string secrets, Bearer tokens and email addresses from Cloudflare Tail Worker logs (Rust, compiles to WASM). Not a general PII detector. | About 24-49x faster than a comparable Python regex version (medians on one machine) |

Each of these repos ships with tests, CI and a security policy, and each publishes a benchmark you can re-run. Install from crates.io: [mcp-guard-cli 0.4.0](https://crates.io/crates/mcp-guard-cli), [decimal-ledger-diff 0.2.0](https://crates.io/crates/decimal-ledger-diff), [cf-tail-pii-scrubber 0.2.1](https://crates.io/crates/cf-tail-pii-scrubber).

### More Rust libraries and CLIs

| Project | What it does | Install |
| :--- | :--- | :--- |
| **[`mcp-client-stdio`](https://github.com/gchaitanyabharath9/mcp-client-stdio)** | A small blocking MCP stdio client library and CLI: spawns a server, negotiates a protocol version, and uses its tools, resources and prompts. Tested against `mcp-guard-cli`'s server. | [crates.io 0.3.0](https://crates.io/crates/mcp-client-stdio) |
| **[`ollama-router`](https://github.com/gchaitanyabharath9/ollama-router)** | Rule-based router that picks a local Ollama model per task, with fallback models and retries. | [crates.io 0.3.0](https://crates.io/crates/ollama-router) |
| **[`hybrid-search`](https://github.com/gchaitanyabharath9/hybrid-search)** | In-memory hybrid retrieval: per-tenant BM25 and cosine vector search fused with Reciprocal Rank Fusion, with save/load and score explanations. | [crates.io 0.3.0](https://crates.io/crates/hybrid-search) |
| **[`x12-edifact-parser`](https://github.com/gchaitanyabharath9/x12-edifact-parser)** | Borrowing tokenizer for ANSI X12 and UN/EDIFACT interchanges, with delimiter detection, envelope checks and a streaming reader. | [crates.io 0.3.0](https://crates.io/crates/x12-edifact-parser) |
| **[`rfp-requirements`](https://github.com/gchaitanyabharath9/rfp-requirements)** | Extracts "shall/must" obligation sentences from plain-text or Markdown RFPs, with exact line and byte citations. | [crates.io 0.3.0](https://crates.io/crates/rfp-requirements) |

### Go and Python

| Project | What it does | Install |
| :--- | :--- | :--- |
| **[`go-telemetry-redact`](https://github.com/gchaitanyabharath9/go-telemetry-redact)** (Go) | Library and CLI that redacts secrets from telemetry text (log lines, span attributes, JSON), plus a `log/slog` handler that scrubs each record, and a minimal mutual-TLS TCP relay. | [Go module v0.3.0](https://pkg.go.dev/github.com/gchaitanyabharath9/go-telemetry-redact) |
| **[`tool-call-eval`](https://github.com/gchaitanyabharath9/tool-call-eval)** (Python) | Evaluation harness that runs JSONL test cases through an agent tool-call check and reports how often it allowed or denied correctly, with CI thresholds and JUnit output. | [PyPI 0.3.1](https://pypi.org/project/tool-call-eval/) |

These have tests, CI on Linux, macOS and Windows, coverage, dependency checks, a security policy and a code of conduct; they publish no performance numbers. Issues labelled *good first issue* are open for contributors, and outside pull requests have already been merged.

## Writing

Technical write-ups, including the limits and the bugs I found:

- [Fail-closed policy for MCP tool calls: a deterministic gate in Rust, and the SQL holes I found writing it](https://chaitanyabharathgopu.hashnode.dev/fail-closed-policy-for-mcp-tool-calls-a-deterministic-gate-in-rust-and-the-sql-holes-i-found-writing-it)
- [Exact money in Rust: order-independent ledger diffs without f64](https://chaitanyabharathgopu.hashnode.dev/exact-money-in-rust-order-independent-ledger-diffs-without-f64-decimal-vs-integer-cents-measured)
- [Scrubbing secrets from edge logs with Cloudflare Tail Workers and Rust/WASM: design, limits and a quadratic bug](https://chaitanyabharathgopu.hashnode.dev/scrubbing-secrets-from-edge-logs-with-cloudflare-tail-workers-and-rust-wasm-design-limits-and-a-quadratic-bug)

## Preprints (Zenodo)

Analytical and simulation studies on distributed-systems reliability. Each record includes the paper and a package of scripts and data that regenerates every table and figure. Every abstract states what is assumed and what was not measured.

- [How Much Do Cells Buy? Blast Radius and Availability Limits of a Four-Plane Reference Architecture](https://doi.org/10.5281/zenodo.24950540) (2026)
- [Fail-Closed Gates, Bounded Holds and Safe Rollback in Staged Modernization](https://doi.org/10.5281/zenodo.24950554) (2026)
- [Error-Biased Tail Sampling When Errors Are Common: Span-Budget Limits, Collector Measurements and Trace-Driven Tests](https://doi.org/10.5281/zenodo.24950556) (2026)
- [Residual Risk of Layered Policy Gates: Bounds on Undetected Violations Under Dependence](https://doi.org/10.5281/zenodo.24950560) (2026)
- [Different Rules, Same Blind Spots: Measured Common-Mode Failure of Infrastructure-as-Code Misconfiguration Detectors](https://doi.org/10.5281/zenodo.25073866) (2026)
- [Bounding Cutover Loss by Cohort Fraction in Strangler-Style Traffic Shifting](https://doi.org/10.5281/zenodo.24950561) (2026)
- [The Resilience Premium as a Control Set-Point: Closed-Form Headroom and the Stability Region of a PI Capacity Controller](https://doi.org/10.5281/zenodo.24950563) (2026)

## Hugging Face (research prototypes, synthetic data)

Smoke-test datasets and one small classifier. These are pipeline demonstrations, not benchmarks, and none is validated for real-world use.

- [`mcp-guard-classifier-onnx`](https://huggingface.co/CHAITANYABHARATHGOPU/mcp-guard-classifier-onnx): TF-IDF + logistic regression exported to ONNX, trained on synthetic template data.
- [`mcp-tool-poisoning-eval`](https://huggingface.co/datasets/CHAITANYABHARATHGOPU/mcp-tool-poisoning-eval): 500 synthetic rows for testing MCP tool-call checks.
- [`mcp-trust-playground`](https://huggingface.co/spaces/CHAITANYABHARATHGOPU/mcp-trust-playground): a rule-based demo Space.

## Clouds, patterns and AI agents (personal lab)

A Java 21 claims platform on made-up data, not yet published, which I use to try things end to end:

- **Clouds:** run end to end on Amazon EKS, Azure AKS, Google GKE Autopilot and an OpenShift sandbox, and moved to a Kubernetes cluster on Oracle Cloud Arm VMs. Short test runs, built and removed with Terraform.
- **Design patterns:** outbox and inbox, saga with compensation, strangler fig, idempotent APIs, circuit breaker, ports and adapters.
- **Security patterns:** OIDC, least-privilege IAM and workload identity, secrets managers, KMS, network policies, WAF.
- **AI patterns:** human-in-the-loop agents (Java and LangGraph), default-deny tool calls, hybrid RAG, a model gateway with fallback and cost limits, evaluation gates, red-team regression tests, PII redaction.

## How I work

- **Fail closed.** Unknown input is denied by default.
- **Measure, then claim.** No performance number without a method and hardware.
- **Document the limits.** Each project says what it does not do.

## Contact

Open an issue on any repo, or reach me through [LinkedIn](https://www.linkedin.com/in/chaitanya-bharath-gopu-64986416/).
