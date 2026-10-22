\# Q-Fense: Runtime Post-Quantum Cryptographic Discovery



\*\*Q-Fense\*\* passively maps legacy cryptographic dependencies in live enterprise environments without requiring source code access or causing network disruption. 



Enterprises cannot migrate to Post-Quantum Cryptography (PQC) because they suffer from cryptographic blind spots. Static Application Security Testing (SAST) completely misses runtime execution, ephemeral key generation, and closed-source vendor binaries. 



Q-Fense solves this by hooking into the Linux kernel to audit live cryptographic usage, outputting standardized CycloneDX 1.7 Cryptographic Bill of Materials (CBOMs).



\## Architecture

Q-Fense operates through three unified modules:

1\. \*\*\[eBPF-Agent](./eBPF-Agent):\*\* A 100% passive, low-overhead agent that intercepts OpenSSL (libcrypto.so) runtime memory via Uprobes.

2\. \*\*\[CBOM-Scanner](./CBOM-Scanner):\*\* Parses intercepted telemetry into standardized JSON CycloneDX 1.7 formats.

3\. \*\*\[Trace-Engine](./Trace-Engine):\*\* An AST-compiled Sigma matcher and stateful Complex Event Processor for advanced threat hunting and anomaly detection.



\## Quick Start (Docker)

```bash

git clone --recurse-submodules \[https://github.com/AbdullahNadeem1804/Q-Fense.git](https://github.com/AbdullahNadeem1804/Q-Fense.git)

cd Q-Fense

docker-compose up -d

```

Note: Requires a Linux kernel with eBPF support enabled.



Benchmarks \& Overhead

CPU Impact: < 1% overhead under standard load.



Latency: Negligible impact on cypher suite negotiation.



Research \& Academic Background

The Q-Fense architecture evolved alongside research into Multi-Agent Intrusion Detection Systems (MA-IDS) for healthcare IoMT networks, enforcing PQC across constrained architectures.

