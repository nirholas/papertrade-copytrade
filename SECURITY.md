# Security

papertrade-copytrade can submit real trades on a leveraged exchange, so security reports matter.

## Reporting

Use GitHub private vulnerability reporting: https://github.com/nirholas/papertrade-copytrade/security/advisories/new. Do not open a public issue for a vulnerability.

## Key handling

- `PAPERTRADE_WALLET_KEY` is read only in `--live` mode, only to sign one session-key registration, and is never written to disk or logged. Every log line passes through a redactor that removes known secrets.
- The session key it registers can open and close positions and cannot withdraw. It is stored in the state file (mode 0600) so a restart can reuse it. Treat that file as a secret.
- Dry run signs with a throwaway in-memory key and never submits.
- The website never asks for a key. It only builds a command.

## Scope

In scope: key leakage, guardrail bypass, state-file corruption that causes unintended trades, injection through API strings. Out of scope: Papertrade protocol or relayer issues (report those to Papertrade), losses from leverage or from a leader's trades.

<!-- pq-crypto:start -->
## Cryptography and post-quantum readiness

Reviewed 2026-12-10 against NIST FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) and FIPS 205 (SLH-DSA), NIST IR 8547 and NSA CNSA 2.0.

| Area | What this repository uses | Quantum status |
|---|---|---|
| Transport (Node.js) | TLS comes from the OpenSSL bundled with Node. `engines.node` is `^22.20.0 \|\| >=24.5.0`. | Node 22.20+ and 24.5+ bundle OpenSSL 3.5, which offers the hybrid X25519MLKEM768 key exchange (X25519 plus ML-KEM-768, FIPS 203) by default. Node 18 and 20 are end of life and bundle OpenSSL 3.0, which cannot negotiate it. |
| EVM keys | EVM accounts and transactions are signed with secp256k1 ECDSA. | Quantum-vulnerable, on the same IR 8547 dates as ECDSA. Only an Ethereum protocol change (for example account abstraction with a post-quantum verifier) can move account keys. |

Dates that apply: NIST IR 8547 (final, October 2026) deprecates quantum-vulnerable signatures and key establishment (RSA, ECDSA, EdDSA, ECDH) after 2030 and disallows them after 2035, and disallows 112-bit symmetric ciphers in 2030. CNSA 2.0 requires quantum-resistant algorithms in new US National Security System acquisitions from 2027-01-01. AES-256 and SHA-256 or stronger keep their security margin against quantum search.

Report a weakness in this section the same way as any other vulnerability. To re-run the scan: `node scripts/pq-scan.mjs <path-to-this-repo>` from [nirholas/three.ws](https://github.com/nirholas/three.ws).
<!-- pq-crypto:end -->
