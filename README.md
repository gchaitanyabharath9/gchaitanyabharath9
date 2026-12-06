# Chaitanya Bharath Gopu
**IEEE Senior Member** · Principal Java & Enterprise Middleware Architect (19+ Yrs) · Open-Source Rust & Edge AI Contributor

[![ORCID](https://img.shields.io/badge/ORCID-0009--0004--2511--3850-green.svg)](https://orcid.org/0009-0004-2511-3850)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Chaitanya%20Bharath%20Gopu-blue.svg)](https://www.linkedin.com/in/chaitanya-bharath-gopu-64986416/)
[![Hugging Face](https://img.shields.io/badge/HuggingFace-CHAITANYABHARATHGOPU-yellow.svg)](https://huggingface.co/CHAITANYABHARATHGOPU)

Principal Enterprise Architect specializing in **Java, Enterprise Middleware, Distributed Systems**, and **zero-Python, deterministic Rust & WebAssembly (`wasm32`)** open-source primitives for MCP security, Edge AI, and zero-drift FinOps.

## Open-Source Contributions (Apache-2.0)

| Crate | Technical Contribution | Verified Benchmarks |
| :--- | :--- | :--- |
| **[`mcp-guard-cli`](https://github.com/gchaitanyabharath9/mcp-guard-cli)** | Deterministic MCP prompt-injection & tool firewall | **`< 2 ms`** latency · **`~8 MB`** RAM |
| **[`mcp-client-rust`](https://github.com/gchaitanyabharath9/mcp-client-rust)** | Zero-bloat MCP JSON-RPC 2.0 client | **`< 1 ms`** · **`~4 MB`** RAM |
| **[`ollama-rust-router`](https://github.com/gchaitanyabharath9/ollama-rust-router)** | Zero-egress local Ollama prompt router (`127.0.0.1:11434`) | **`< 5 ms`** routing · 0 cloud egress |
| **[`ruftyi-hybrid-rag`](https://github.com/gchaitanyabharath9/ruftyi-hybrid-rag)** | Pure-Rust BM25 + Vector RRF hybrid retrieval | **`< 3 ms`** · strict `tenant_id` isolation |
| **[`cf-tail-pii-scrubber`](https://github.com/gchaitanyabharath9/cf-tail-pii-scrubber)** | Edge PII/secret scrubber for Cloudflare Tail Workers | **`1 ms`** Worker startup · `$0.00` extra FinOps |
| **[`x12-edifact-zero`](https://github.com/gchaitanyabharath9/x12-edifact-zero)** | Zero-copy ANSI X12 (`850`/`856`/`837`/`835`) & EDIFACT parser | **`< 1 ms`** · 17/17 tests |
| **[`decimal-ledger-diff`](https://github.com/gchaitanyabharath9/decimal-ledger-diff)** | Zero-drift `Decimal` multi-source ledger reconciler | **`0.0000`** `f64` drift · 19/19 tests |
| **[`rfp-shall-extractor`](https://github.com/gchaitanyabharath9/rfp-shall-extractor)** | Deterministic RFP/ITN clause & citation extractor | **`< 2 ms`** · 20/20 tests |

## Hugging Face & Independent Research
- **Models, Parquet Datasets & Playground:** [huggingface.co/CHAITANYABHARATHGOPU](https://huggingface.co/CHAITANYABHARATHGOPU)
- **Forthcoming Peer-Reviewed Manuscripts:** Deterministic Multi-Cloud Control Planes (*IEEE TCC*), Sub-2ms MCP Security Gateways (*IEEE TDSC*), Outbound-Only mTLS/QUIC Relays (*ACM TOIT*), and Sovereign Edge Semantic Routing (*IEEE/ACM UCC*).

### Multi-Language Ecosystem (Go & Python)
| Repo | Language | Focus |
| :--- | :---: | :--- |
| **[`go-cloud-guard`](https://github.com/gchaitanyabharath9/go-cloud-guard)** | Go 1.22+ | OpenTelemetry PII scrubber (`pkg/otelscrub`) & outbound-only mTLS relay (`pkg/mtlsrelay`) |
| **[`py-agentic-eval`](https://github.com/gchaitanyabharath9/py-agentic-eval)** | Python 3.10+ | LangChain/LangGraph MCP security evaluation & Rust vs. Python benchmark suite |
