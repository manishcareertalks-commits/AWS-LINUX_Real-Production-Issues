# RSA vs Quantum Computing
*Quick revision notes | ManishCareerTalks | 4 December 2026*

Instagram link -
https://www.instagram.com/manishcareertalks/?hl=en

Youtube Link -
https://www.youtube.com/@ManishCareerTalks

## 1. Why is RSA in the news?
Recent reports about AI potentially cracking RSA-2048 remain unconfirmed. Separately, research into post-quantum cryptography has raised theoretical questions, but does not establish a practical attack on deployed ML-KEM or ML-DSA. The long-term quantum threat to RSA is well established. [1, 2]

<img width="667" height="667" alt="image" src="https://github.com/user-attachments/assets/435efd79-2386-4dba-9134-f532bd758060" />


## 2. What is RSA and how does it work?
RSA (Rivest–Shamir–Adleman) is a public-key cryptographic algorithm used for encryption, authentication and digital signatures. Its security relies on the difficulty of factoring a large integer.

**Key generation — simplified example:**

```text
Prime P = 61     Prime Q = 53
        \         /
         N = P × Q = 3233
                |
     Public modulus: 3233
     Secret factors: 61, 53
```

The public key contains the modulus N and a public exponent. The private key is derived using the secret factors and other parameters. P and Q alone are not the complete private key. RSA-2048 uses a 2048-bit modulus (approximately 617 decimal digits).

**RSA encryption flow:**

```text
Sender → Message → Encrypt with recipient's public key
       → Ciphertext → Decrypt with recipient's private key
       → Original message → Recipient
```

Multiplying two primes is easy; recovering the factors of a sufficiently large RSA modulus is computationally infeasible using known classical methods. The small example above is for learning only. Real RSA encryption requires secure padding, such as OAEP. Modern TLS 1.3 does not use RSA key transport; RSA may still be used for signatures.

## 3. How could quantum computing break RSA?
Quantum computers use qubits. A sufficiently powerful, fault-tolerant quantum computer could use **Shor's algorithm** to factor large RSA moduli efficiently.

```text
Public modulus N = 3233
          ↓
Future quantum computer + Shor's algorithm
          ↓
Recover factors P = 61 and Q = 53
          ↓
Reconstruct RSA private key
          ↓
Compromise RSA encryption or forge signatures
```

This is a hypothetical attack at RSA-2048 scale, not a confirmed real-world breakthrough. The toy number 3233 can easily be factored on a classical computer.

**Why worry today? — Harvest Now, Decrypt Later**

```text
Capture quantum-vulnerable encrypted traffic today
          ↓
Store it for years
          ↓
Potentially recover session keys with future quantum hardware
          ↓
Decrypt previously captured data
```

Long-lived financial, government and business secrets are particularly exposed. [3]

## 4. Solution: Post-Quantum Cryptography (PQC)

<img width="670" height="226" alt="image" src="https://github.com/user-attachments/assets/d88d2a25-d4d8-4cf7-9e4a-99e17c2d6e03" />

PQC uses mathematical problems designed to resist known classical and quantum attacks. It runs on ordinary computers. NIST finalized these standards on 13 August 2024. [4]

| Algorithm | Standard | Purpose |
|---|---|---|
| ML-KEM (Kyber-derived) | FIPS 203 | Shared secret establishment |
| ML-DSA (Dilithium-derived) | FIPS 204 | Digital signatures |
| SLH-DSA (SPHINCS+-derived) | FIPS 205 | Hash-based digital signatures |

**A. Secure communication**

```text
Client ←── ML-KEM key establishment ──→ Server
                  ↓
             Shared secret
                  ↓
         Derive symmetric keys
                  ↓
       AES-256 authenticated encryption
```

ML-KEM establishes a shared secret; it does not directly encrypt application traffic. A secure protocol must also authenticate peers. AES-256-GCM is an example of authenticated symmetric encryption.

**B. Digital signatures**

```text
Document / container artifact
          ↓
ML-DSA: Sign with private key
          ↓
Recipient verifies with public key
          ↓
Integrity and authenticity (with a trusted public key)
```

PQC is designed to be quantum-resistant, not guaranteed immune to all future discoveries.

## 5. Why it matters for DevOps, SRE and Cloud engineers
- Inventory cryptography in AWS load balancers, Kubernetes Ingress, service mesh mTLS, SSH, VPNs, PKI and CI/CD artifact signing.
- Identify vulnerable RSA and elliptic-curve algorithms and prioritize long-lived sensitive data.
- Check vendor and protocol support before enabling PQC; evaluate supported hybrid classical/PQC key establishment.
- Test compatibility, certificate sizes, latency and rollback procedures. Build crypto-agility so algorithms can be replaced safely.

**Key takeaway:** RSA-2048 is not publicly verified as broken. Prepare for quantum threats by migrating to supported, standardized PQC rather than assuming all encryption is compromised.

## References
1. [Reuters — RSA encryption rumours and emerging security concerns (30 Nov 2026)](https://www.reuters.com/legal/government/ai-encryption-scare-ebbs-new-security-fears-emerge-2026-11-30/)
2. [UK NCSC — Statement on recent PQC research (Dec 2026)](https://www.ncsc.gov.uk/sites/default/files/2026-12/NCSC-statement-on-recent-post-quantum-cryptography-research.pdf)
3. [NIST — What is Post-Quantum Cryptography?](https://www.nist.gov/cybersecurity-and-privacy/what-post-quantum-cryptography)
4. [NIST — Official PQC standards announcement](https://csrc.nist.gov/news/2024/postquantum-cryptography-fips-approved)
5. [NIST — PQC project and standards](https://csrc.nist.gov/Projects/Post-Quantum-Cryptography)

*Educational notes. News status reflects the date above; future research may change the assessment.*
