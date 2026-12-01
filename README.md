<div align="center">

# Post-Quantum Cryptography (PQC)
### ML-KEM & ML-DSA — From Mathematical Foundations to Python Implementation

[![Read the Project Report](https://img.shields.io/badge/Read-Project%20Report-285b8e?style=for-the-badge)](https://limnesh.github.io/PQC-PostQuantumCryptography/)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/limnesh/PQC-PostQuantumCryptography/blob/main/PQCNotebook_v1.0.ipynb)

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![NIST FIPS 203](https://img.shields.io/badge/NIST-FIPS%20203-285b8e)](https://doi.org/10.6028/NIST.FIPS.203)
[![NIST FIPS 204](https://img.shields.io/badge/NIST-FIPS%20204-285b8e)](https://doi.org/10.6028/NIST.FIPS.204)

**Limnesh Augustine | Bahrain**  
Independent educational study · Quantum communications and cryptography

</div>

## Overview

This project explores the mathematics and practical operation of post-quantum cryptography through two NIST-standardized lattice-based algorithms: **ML-KEM (based on CRYSTALS-Kyber)** for key establishment and **ML-DSA (based on CRYSTALS-Dilithium)** for digital signatures.

Rather than treating a cryptographic library as a black box, the companion Jupyter notebook develops the algorithms from modular arithmetic, noisy linear equations and polynomial rings to full-size educational Python implementations. Small numerical examples build intuition before introducing standardized parameter sets, key encodings, ciphertexts, signatures and verification.

The accompanying HTML report explains the algorithms, variables, mathematical reasoning, protocol flows, experiments and limitations. It also examines the quantum threat to conventional public-key cryptography and compares PQC with quantum key distribution (QKD).

## Read the report and run the notebook

| Resource | Link |
| --- | --- |
| **Complete interactive project report** | [Open GitHub Pages report](https://limnesh.github.io/PQC-PostQuantumCryptography/) |
| Jupyter notebook | [View notebook on GitHub](PQCNotebook_v1.0.ipynb) |
| Run online | [Open in Google Colab](https://colab.research.google.com/github/limnesh/PQC-PostQuantumCryptography/blob/main/PQCNotebook_v1.0.ipynb) |
| Download notebook | [Download raw .ipynb](https://raw.githubusercontent.com/limnesh/PQC-PostQuantumCryptography/main/PQCNotebook_v1.0.ipynb) |

The report includes a searchable table of contents, mathematical equations, protocol illustrations, worked calculations and expandable Python labs. Start with the report for theory, then execute the notebook cells in sequence to reproduce the examples.

## What this project covers

- **Quantum threat:** Shor's algorithm, Grover's algorithm and harvest-now, decrypt-later risk.
- **Mathematical foundations:** modular arithmetic, lattices, Learning With Errors (LWE), Module-LWE, negacyclic polynomial multiplication and the Number Theoretic Transform (NTT).
- **ML-KEM:** key generation, encapsulation, decapsulation, sampling, compression, byte encoding and implicit rejection.
- **ML-DSA:** key generation, signing, verification, challenge polynomials, rejection sampling, rounding and hints.
- **Experiments:** shared-secret agreement, modified ciphertexts, invalid signatures, context binding and optional independent OpenSSL interoperability checks.
- **Practical composition:** ML-KEM, ML-DSA, HKDF and AES-256-GCM in an illustrative data-center communication example.
- **Alternative approaches:** introductory SLH-DSA hash-tree and HQC code-based demonstrations, plus a comparison with QKD.

## NIST post-quantum algorithms

| Algorithm | Original candidate | Purpose | Standard / scope |
| --- | --- | --- | --- |
| ML-KEM | CRYSTALS-Kyber | Key establishment | [FIPS 203](https://doi.org/10.6028/NIST.FIPS.203) — main implementation |
| ML-DSA | CRYSTALS-Dilithium | Digital signatures | [FIPS 204](https://doi.org/10.6028/NIST.FIPS.204) — main implementation |
| SLH-DSA | SPHINCS+ | Hash-based signatures | [FIPS 205](https://doi.org/10.6028/NIST.FIPS.205) — supplementary examples |
| HQC | Hamming Quasi-Cyclic | Code-based key establishment | [NIST project status](https://csrc.nist.gov/projects/post-quantum-cryptography) — conceptual and toy demonstration only |

### ML-KEM: establishing a shared secret

```mermaid
sequenceDiagram
    participant A as Alice (receiver)
    participant B as Bob (encapsulator)
    Note over A: KeyGen → ek, dk
    A->>B: Encapsulation key ek
    Note over B: Encaps(ek) → K_B, c
    B->>A: Ciphertext c
    Note over A: Decaps(dk, c) → K_A
    Note over A,B: Matching 32-byte secrets for valid exchange
```

The shared secret is not sent over the network. The receiver retains the decapsulation key privately. The public encapsulation key must be authenticated by the surrounding protocol to prevent key substitution.

| Parameter set | NIST category | Encapsulation key (bytes) | Decapsulation key (bytes) | Ciphertext (bytes) | Shared secret (bytes) |
| --- | ---: | ---: | ---: | ---: | ---: |
| ML-KEM-512 | 1 | 800 | 1,632 | 768 | 32 |
| ML-KEM-768 | 3 | 1,184 | 2,400 | 1,088 | 32 |
| ML-KEM-1024 | 5 | 1,568 | 3,168 | 1,568 | 32 |

Decapsulation key sizes refer to the expanded representation. NIST security categories are comparative attack-cost targets, not exact bit-security guarantees.

### ML-DSA: signing and verifying messages

```mermaid
sequenceDiagram
    participant A as Signer
    participant B as Verifier
    Note over A: KeyGen → pk, sk
    A->>B: Public verification key pk
    Note over A: Sign(sk, M) → signature
    A->>B: Message M and signature
    Note over B: Verify(pk, M, signature)
    Note over B: Accept or reject
```

A signature protects integrity and supports authentication when the verification key is trusted. It does not conceal the message.

| Parameter set | NIST category | Public key (bytes) | Private key (bytes) | Signature (bytes) |
| --- | ---: | ---: | ---: | ---: |
| ML-DSA-44 | 2 | 1,312 | 2,560 | 2,420 |
| ML-DSA-65 | 3 | 1,952 | 4,032 | 3,309 |
| ML-DSA-87 | 5 | 2,592 | 4,896 | 4,627 |

## Why post-quantum cryptography?

A sufficiently powerful fault-tolerant quantum computer could use Shor's algorithm against the factoring and discrete-logarithm assumptions used by RSA and ECC. ML-KEM and ML-DSA instead rely on structured lattice problems for which no efficient quantum solution is currently known at the standardized parameters. This is computational resistance, not unconditional security or a guarantee against future cryptanalysis.

Unlike QKD, PQC operates over conventional communication networks without a dedicated quantum optical channel. Both approaches need appropriate authentication, endpoint protection and key management.

## Getting started locally

Clone this repository and create a virtual environment:

```bash
git clone https://github.com/limnesh/PQC-PostQuantumCryptography.git
cd PQC-PostQuantumCryptography
python -m venv .venv
```

Activate the environment:

**Windows PowerShell**

```powershell
.venv\Scripts\Activate.ps1
```

**Linux / macOS**

```bash
source .venv/bin/activate
```

Install Jupyter and the optional symmetric-cryptography dependency:

```bash
python -m pip install jupyter cryptography
python -m notebook PQCNotebook_v1.0.ipynb
```

Run all cells from the beginning. Core mathematical routines use Python's standard library. The `cryptography` package is used for the optional HKDF/AES-GCM integration exercise.

### Optional OpenSSL interoperability tests

For native PQC cross-checks, install a supported OpenSSL release with ML-KEM and ML-DSA support (OpenSSL 3.5 or later). Verify the executable available on your PATH:

```bash
openssl version
openssl list -kem-algorithms
openssl list -signature-algorithms
```

See the [official OpenSSL project](https://openssl-library.org/) for releases and installation information. Older releases such as OpenSSL 1.1.1 do not support these commands or the standardized PQC algorithms. OpenSSL is not needed for the handwritten ML-KEM and ML-DSA exercises.

## Recorded experimental results

The published report documents the following selected results; these are educational functional tests, not fresh benchmarks or certification results.

| Experiment | Recorded outcome |
| --- | --- |
| ML-KEM-512 / 768 / 1024 | Matching shared secrets |
| Modified ML-KEM ciphertext | Implicit rejection demonstrated |
| ML-DSA-44 / 65 / 87 | Successful signature verification |
| Modified message, signature or context | Verification rejects modifications |
| ML-KEM-768 and ML-DSA-65 | Bidirectional interoperability with OpenSSL 3.5.5 |
| HKDF and AES-256-GCM | Payload recovered; altered authentication tag rejected |
| SLH-DSA-SHA2-128s | Optional native signing and verification |
| HQC-inspired toy example | Illustrative binary error correction |

Randomized keys, signatures and timings may differ between runs. See the report for the exact experimental scope and recorded output.

## Repository structure

```text
PQC-PostQuantumCryptography/
├── README.md                   # Project overview and quick start
├── index.html                  # Published technical report
├── PQCNotebook_v1.0.ipynb        # Companion Python notebook
└── report-assets/
    └── iit-delhi-logo.png       # Report masthead asset
```

## About the author

**Limnesh Augustine** is an electronics and communication engineer and project manager at Gulf Business Machines (GBM), Bahrain, with more than two decades of IT experience. His interests include quantum computing, quantum communication, QKD, free-space optics, cybersecurity and artificial intelligence, with postgraduate study at IIT Delhi.

He is also an international 3D anamorphic artist, Guinness World Record holder and EASA private pilot. For the full biography, see the [author section of the project report](https://limnesh.github.io/PQC-PostQuantumCryptography/).

[GitHub profile](https://github.com/limnesh) · [Email](mailto:limnesh@gmail.com)

## Related projects

| Project | Description | Link |
| --- | --- | --- |
| DIY BB84 QKD using ESP32 | Educational optical hardware, polarization calibration and QBER experiments | [Project website](https://limnesh.github.io/QKDDevicesDIY/) |
| DPS-QKD over FSO channels | Numerical modeling, atmospheric turbulence, ML-assisted optimization and satellite scenarios | [Project report](https://limnesh.github.io/QuantumKeyDistribution-DPS/DPS_QKD_FSO_Project_Report_v1.0.html) |
| QKD over free-space optical communication | Free-space quantum communication study | [Project report](https://limnesh.github.io/QuantumKeyDistribution-FSO/QKD_FSO_Project_Report-v1.0.html) |
| MeetICT & BITEX — Quantum Security 101 | Workshop resources | [Repository](https://github.com/limnesh/bitex) |
| 3D Couple | International anamorphic art projects | [Website](https://3dcouple.com/) |
| ATCSpeak | Aviation communication learning | [Website](https://www.atcspeak.com/) |

## Official references

1. [NIST FIPS 203 — Module-Lattice-Based Key-Encapsulation Mechanism Standard](https://doi.org/10.6028/NIST.FIPS.203)
2. [NIST FIPS 204 — Module-Lattice-Based Digital Signature Standard](https://doi.org/10.6028/NIST.FIPS.204)
3. [NIST FIPS 205 — Stateless Hash-Based Digital Signature Standard](https://doi.org/10.6028/NIST.FIPS.205)
4. [NIST Post-Quantum Cryptography Project](https://csrc.nist.gov/projects/post-quantum-cryptography)
5. [OpenSSL 3.5 pkeyutl documentation](https://docs.openssl.org/3.5/man1/openssl-pkeyutl/)

## Educational use and limitations

This is an independent learning project, not an official IIT Delhi submission or endorsement. The handwritten implementations are not constant-time, independently security-audited or FIPS-validated and **must not be used to protect production secrets**. The integration exercise is not a complete authenticated TLS or IPsec protocol. SLH-DSA and HQC are supplemental topics, not full handwritten implementations. Consult the normative standards and their errata and use supported, vetted cryptographic libraries for operational systems.

Generative AI assisted the development of the notebook and its explanatory documentation. The NIST standards remain the normative references.

---

<div align="center">

**[Read the full project report](https://limnesh.github.io/PQC-PostQuantumCryptography/) · [Explore the notebook](PQCNotebook_v1.0.ipynb)**

</div>
