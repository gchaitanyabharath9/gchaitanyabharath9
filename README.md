# Chaitanya Bharath Gopu
**Principal Systems & Enterprise Architect** · **IEEE Senior Member** · `Rust` · `Go` · `Python` · `Kubernetes` · `Java (19+ Yrs)`

[![ORCID](https://img.shields.io/badge/ORCID-0009--0004--2511--3850-green.svg)](https://orcid.org/0009-0004-2511-3850)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Chaitanya%20Bharath%20Gopu-blue.svg)](https://www.linkedin.com/in/chaitanya-bharath-gopu-64986416/)
[![Hugging Face](https://img.shields.io/badge/HuggingFace-CHAITANYABHARATHGOPU-yellow.svg)](https://huggingface.co/CHAITANYABHARATHGOPU)

Bridging **60% modern systems & AI infrastructure** (**Rust** data plane, **Go** cloud control plane, **Python** AI evaluation, **Kubernetes/OpenShift/Terraform/OpenTelemetry**) with **40% mission-critical enterprise scale** (**19+ years of Java/Spring Boot** & distributed systems).

## Open-Source Rust (Apache-2.0)

Published on crates.io with tests, CI and reproducible benchmarks. Numbers are measured against a Python baseline; method and hardware are in each article.

| Crate | What it does | Measured |
| :--- | :--- | :--- |
| **[`mcp-guard-cli`](https://github.com/gchaitanyabharath9/mcp-guard-cli)** | Fail-closed policy gate for MCP tool calls (SQL checked on the syntax tree) | ~18-21x faster than a Python (sqlglot) baseline on the SQL checks; ~4 MB binary |
| **[`decimal-ledger-diff`](https://github.com/gchaitanyabharath9/decimal-ledger-diff)** | Order-independent ledger diff with exact `Decimal` math and a SHA-256 fingerprint | 1M rows: 917 ms vs 4,797 ms in Python (5.2x), 1.8x less memory; 0.27 MB binary |
| **[`cf-tail-pii-scrubber`](https://github.com/gchaitanyabharath9/cf-tail-pii-scrubber)** | Secret/PII scrubber for Cloudflare Tail Worker logs (Rust, compiles to WASM) | ~27-36x faster than a comparable Python regex version |

## Early-stage repositories (placeholders, not usable yet)

These are skeletons with a smoke test. They carry no benchmarks or production claims.

`mcp-client-rust` · `ollama-rust-router` · `ruftyi-hybrid-rag` · `x12-edifact-zero` · `rfp-shall-extractor` · `go-cloud-guard` · `py-agentic-eval`

## Writing
Technical articles on Hashnode (canonical), DEV.to and LinkedIn describe the three crates above, including their limits.
