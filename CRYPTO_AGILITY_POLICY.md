# Crypto-Agility Policy

_Status: active — introduced as PQC Readiness Phase 1 ("Can Do Now")._

This repository is Apicurio Registry CI/testing tooling. A cryptographically
relevant quantum computer does not yet exist, so there is no immediate
post-quantum (PQC) algorithm to adopt here. The actionable step today is
**crypto agility**: no cryptographic algorithm, key size, key type, or
checksum should be hardcoded where it can instead be made configurable.

## Policy: no new hardcoded crypto parameters

When adding or modifying code/scripts that generate keys, certificates, or
checksums, or that configure TLS/keystores:

1. **Do not hardcode** key algorithm, key size, elliptic curve, certificate
   key type, TLS protocol version, or keystore/truststore type as a literal.
   Read it from an environment variable (shell) or system property /
   environment (Java) with a sensible default.
2. **Defaults must preserve current behavior** so existing test runs are
   unaffected, while an operator can override toward stronger or
   PQC/hybrid algorithms without editing source.
3. **Prefer modern checksums.** Use SHA-256/SHA-512 for integrity
   comparisons; do not introduce MD5 or SHA-1 integrity checks.
4. When a PQC-capable runtime/library becomes available (see
   `PQC_READINESS_REPORT.md` → Migration Roadmap Phases 2–3), the same
   configuration hooks should be used to enable hybrid key exchange
   (e.g. `X25519MLKEM768`) and ML-DSA — no further code restructuring
   should be required.

## Configuration hooks introduced

| Area | Script / File | Variable(s) | Default |
|------|---------------|-------------|---------|
| Self-signed cert key (scenario-3) | `migration-testing/scenario-3/scripts/generate-certs.sh` | `CERT_KEY_ALGORITHM`, `CERT_KEY_SIZE`, `CERT_KEY_EC_CURVE` | `RSA`, `2048`, `prime256v1` |
| Self-signed cert key (scenario-4) | `migration-testing/scenario-4/scripts/generate-certs.sh` | `CERT_KEY_ALGORITHM`, `CERT_KEY_SIZE`, `CERT_KEY_EC_CURVE` | `RSA`, `2048`, `prime256v1` |
| Let's Encrypt leaf key | `install-tls-cert.sh` | `CERT_KEY_TYPE`, `CERT_RSA_KEY_SIZE`, `CERT_ELLIPTIC_CURVE` | `rsa`, `2048`, `secp256r1` |
| Java client truststore (scenario-4 Kafka producer/consumer v2 & v3) | `migration-testing/scenario-4/clients/kafka-*/.../*.java` | `TRUSTSTORE_PATH`, `TRUSTSTORE_PASSWORD`, `TRUSTSTORE_TYPE` | env, `registry123`, `JKS` |

Defaults reproduce the historical (pre-quantum) behavior exactly; they are
the configuration surface for future PQC adoption, not a PQC implementation.
