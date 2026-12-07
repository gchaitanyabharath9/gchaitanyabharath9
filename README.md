# Chaitanya Bharath Gopu

**Systems & security engineer · IEEE Senior Member** · Rust, Go, Python, Kubernetes · 19+ years of Java/Spring Boot and distributed systems

[![ORCID](https://img.shields.io/badge/ORCID-0009--0004--2511--3850-green.svg)](https://orcid.org/0009-0004-2511-3850)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Chaitanya%20Bharath%20Gopu-blue.svg)](https://www.linkedin.com/in/chaitanya-bharath-gopu-64986416/)
[![Hugging Face](https://img.shields.io/badge/HuggingFace-CHAITANYABHARATHGOPU-yellow.svg)](https://huggingface.co/CHAITANYABHARATHGOPU)
[![Writing](https://img.shields.io/badge/Writing-Hashnode-2962ff.svg)](https://chaitanyabharathgopu.hashnode.dev)

I build small, testable Rust components for the edge and for AI-agent infrastructure, and I publish what they do and where they fall short. Everything below is open source (Apache-2.0), and every number is measured with the method and hardware stated in the repo or article.

## Open-source Rust

| Project | What it does | Measured |
| :--- | :--- | :--- |
| **[`mcp-guard-cli`](https://github.com/gchaitanyabharath9/mcp-guard-cli)** | Fail-closed policy gate for Model Context Protocol (MCP) tool calls. SQL is checked on the syntax tree, not with regexes. | About 18-21x faster than a Python (sqlglot) baseline on the SQL checks; roughly 4 MB binary |
| **[`decimal-ledger-diff`](https://github.com/gchaitanyabharath9/decimal-ledger-diff)** | Order-independent ledger diff using exact `Decimal` arithmetic and a SHA-256 fingerprint. | 1M rows: 917 ms vs 4,797 ms in Python (5.2x), 1.8x less memory |
| **[`cf-tail-pii-scrubber`](https://github.com/gchaitanyabharath9/cf-tail-pii-scrubber)** | Secret and PII scrubber for Cloudflare Tail Worker logs (Rust, compiles to WASM). | About 27-36x faster than a comparable Python regex version |

Each repo ships with tests, CI, a security policy and a benchmark you can re-run.

## Writing

Technical write-ups, including the limits and the bugs I found:

- [Fail-closed policy for MCP tool calls: a deterministic gate in Rust, and the SQL holes I found writing it](https://chaitanyabharathgopu.hashnode.dev/fail-closed-policy-for-mcp-tool-calls-a-deterministic-gate-in-rust-and-the-sql-holes-i-found-writing-it)
- [Exact money in Rust: order-independent ledger diffs without f64](https://chaitanyabharathgopu.hashnode.dev/exact-money-in-rust-order-independent-ledger-diffs-without-f64-decimal-vs-integer-cents-measured)
- [Scrubbing secrets from edge logs with Cloudflare Tail Workers and Rust/WASM: design, limits and a quadratic bug](https://chaitanyabharathgopu.hashnode.dev/scrubbing-secrets-from-edge-logs-with-cloudflare-tail-workers-and-rust-wasm-design-limits-and-a-quadratic-bug)

## Preprints (Zenodo, not peer reviewed)

Analytical and simulation studies on distributed-systems reliability. Each record includes the paper and a package of scripts and data that regenerates every table and figure. Every abstract states what is assumed and what was not measured.

- [How Much Do Cells Buy? Blast Radius and Availability Limits of a Four-Plane Reference Architecture](https://doi.org/10.5281/zenodo.24950541) (2026)
- [Fail-Closed Gates and Unblockable Rollback for Staged Modernization: Two State Machines Proved and Checked Exhaustively on Small Models](https://doi.org/10.5281/zenodo.24950555) (2026)
- [Recall, Storage and Budget Limits of Error-Biased Tail Sampling: Analysis, Simulation and a Public-Trace Check](https://doi.org/10.5281/zenodo.24950557) (2026)
- [Residual Risk of Layered Policy Gates: Bounds on Undetected Violations Under Dependence](https://doi.org/10.5281/zenodo.24950560) (2026)
- [Bounding Cutover Loss by Cohort Fraction in Strangler-Style Traffic Shifting](https://doi.org/10.5281/zenodo.24950562) (2026)
- [The Resilience Premium as a Control Set-Point: Closed-Form Headroom and the Stability Region of a PI Capacity Controller](https://doi.org/10.5281/zenodo.24950564) (2026)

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
