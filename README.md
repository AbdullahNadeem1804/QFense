# Q-Fense: Post-Quantum Cryptographic Discovery & Threat Hunting

**Q-Fense** is a suite of specialised cybersecurity tools designed to help enterprises passively map legacy cryptographic dependencies and hunt threats during the migration to Post-Quantum Cryptography (PQC).

Because cryptographic discovery spans live server memory, static codebases, and forensic event logs, Q-Fense is modular. Each engine runs natively in its optimal environment.

## The Q-Fense Suite

### 1. [QFense eBPF Agent](https://github.com/AbdullahNadeem1804/QFense-eBPF-Agent) (Linux)
* **Status:** Open Source (MIT)
* **Environment:** Linux (Kernel 6.x)
* **Purpose:** A dynamic live-memory discovery tool. It uses eBPF Uprobes and Kprobes to intercept `libcrypto.so` and `libssl.so`, mapping runtime legacy cryptographic assets into CycloneDX 1.7 CBOMs without requiring source code access.

### 2. [QFense CBOM Scanner](https://github.com/AbdullahNadeem1804/QFense-CBOM-Scanner) (Cross-Platform)
* **Status:** Open Source
* **Environment:** Python 3.x
* **Purpose:** A lightweight, polyglot static analysis engine. It uses robust AST parsing to scan massive proprietary codebases (Python, Java, Go) for vulnerable public-key encryption and exports machine-readable JSON compliance artifacts.

### 3. [QFense Trace](https://github.com/AbdullahNadeem1804/QFense-Trace) (Windows)
* **Status:** Proprietary Evaluation (Commercial License Required for Enterprise Deployment)
* **Environment:** Windows 10/11 / Server (Offline First)
* **Purpose:** A deterministic, offline incident response and forensic triage engine. It correlates raw `.evtx` logs against thousands of Sigma signatures and stateful behavioral heuristics to detect post-quantum threat vectors.

## Getting Started
To explore the architecture, clone this repository with its submodules:
```bash
git clone --recurse-submodules [https://github.com/AbdullahNadeem1804/Q-Fense.git](https://github.com/AbdullahNadeem1804/Q-Fense.git)
```
