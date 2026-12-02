# Q-Fense: Post-Quantum Cryptographic Discovery & Threat Hunting

**Q-Fense** is a suite of specialised cybersecurity tools designed to help enterprises passively map legacy cryptographic dependencies and hunt threats during the migration to Post-Quantum Cryptography (PQC).

Because cryptographic discovery spans live server memory, static codebases, and forensic event logs, Q-Fense is modular. Each engine runs natively in its optimal environment.

## The Q-Fense Suite

### 1. [QFense eBPF Agent](https://github.com/AbdullahNadeem1804/QFense-eBPF-Agent) (Linux)
* **Status:** Open Source (MIT) — the release evaluated in the paper
* **Environment:** Linux x86_64, kernel 5.15 validated (CO-RE)
* **Purpose:** A dynamic live-memory discovery tool. It uses eBPF Uprobes and Kprobes to intercept `libcrypto.so` and `libssl.so`, mapping runtime legacy cryptographic assets into CycloneDX 1.7 CBOMs without requiring source code access.

### 2. [QFense CBOM Scanner](https://github.com/AbdullahNadeem1804/QFense-CBOM-Scanner) (Cross-Platform)
* **Status:** Open Source
* **Environment:** Python 3.x
* **Purpose:** A lightweight, polyglot static analysis engine. It uses robust AST parsing to scan massive proprietary codebases (Python, Java, Go) for vulnerable public-key encryption and exports machine-readable JSON compliance artifacts.

### 3. [QFense Trace](https://github.com/AbdullahNadeem1804/QFense-Trace) (Windows)
* **Status:** Proprietary Evaluation (Commercial License Required for Enterprise Deployment)
* **Environment:** Windows 10/11 / Server (Offline First)
* **Purpose:** A deterministic, offline incident response and forensic triage engine. It correlates raw `.evtx` logs against thousands of Sigma signatures and stateful behavioral heuristics to detect post-quantum threat vectors.

## Licensing

- **QFense eBPF Agent** — MIT. This is the component described in the paper.
- **QFense CBOM Scanner** — open source.
- **QFense Trace** — commercial; a paid licence is required for enterprise
  use. It is not part of the evaluated artifact.

## Getting Started
```bash
git clone --recurse-submodules https://github.com/AbdullahNadeem1804/QFense.git
cd QFense
git submodule update --init --recursive
```

The eBPF Agent pointer is bumped to the latest `main` automatically by
`.github/workflows/bump-submodules.yml`, and can be refreshed by hand with:

```bash
git submodule update --remote eBPF-Agent
git add eBPF-Agent && git commit -m "chore: bump eBPF-Agent"
```
