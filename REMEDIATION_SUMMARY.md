# PQC Remediation Summary

_Applied 2026-05-18, based on `PQC_READINESS_REPORT.md` → Migration Roadmap
Phase 1 ("Can Do Now") and Priority: High recommended changes with no external
blocker._

Scope: crypto-agility only. No PQC algorithm is introduced (no
runtime/library in this repo supports ML-KEM/ML-DSA/hybrid TLS — Java 11
toolchain, pinned images). All defaults preserve the existing pre-quantum
behavior so test runs are unaffected; the new configuration surface is the
prerequisite for later PQC adoption (Phases 2–3).

## Changes Applied

### 1. Parameterized TLS private-key algorithm/size — scenario-3 cert script
- **File:** `migration-testing/scenario-3/scripts/generate-certs.sh`
- **What:** Replaced the hardcoded `openssl genrsa -out … 2048` with a
  `generate_private_key()` helper driven by new env vars
  `CERT_KEY_ALGORITHM` (default `RSA`), `CERT_KEY_SIZE` (default `2048`),
  `CERT_KEY_EC_CURVE` (default `prime256v1`). Added the chosen algorithm to
  the printed certificate details.
- **Why:** Report Phase 1 / Recommended High #1 — the `2048` literal was a
  crypto-agility gap (no override). Defaults reproduce RSA-2048 exactly.

### 2. Parameterized TLS private-key algorithm/size — scenario-4 cert script
- **File:** `migration-testing/scenario-4/scripts/generate-certs.sh`
- **What:** Same `generate_private_key()` helper + env vars as above; applied
  to all three key generations (registry, keycloak, kafka — previously three
  hardcoded `openssl genrsa … 2048` calls). Added algorithm to the banner.
- **Why:** Report Phase 1 / Recommended High #1 (inventory rows 1–3, 5).
  Self-signed cert signature algorithm now follows the configured key type
  transitively (RSA→RSA, EC→ECDSA), addressing the agility part of row 4/6
  without changing default output.

### 3. Explicit, configurable certbot key type/size — Let's Encrypt script
- **File:** `install-tls-cert.sh`
- **What:** Added env vars `CERT_KEY_TYPE` (default `rsa`),
  `CERT_RSA_KEY_SIZE` (default `2048`), `CERT_ELLIPTIC_CURVE` (default
  `secp256r1`); build explicit `--key-type` plus `--rsa-key-size` or
  `--elliptic-curve` arguments and pass them to the `certbot certonly`
  command (previously no `--key-type`, relying on certbot's implicit
  default).
- **Why:** Report Phase 1 / Recommended High #1 (inventory row 7). Makes the
  most externally-exposed leaf key explicit and configurable. Default `rsa` +
  `--rsa-key-size 2048` reproduces the documented current behavior.

### 4. Externalized truststore type — scenario-4 Kafka clients
- **Files:**
  - `migration-testing/scenario-4/clients/kafka-producer-v2/.../ProducerApp.java`
  - `migration-testing/scenario-4/clients/kafka-producer-v3/.../ProducerApp.java`
  - `migration-testing/scenario-4/clients/kafka-consumer-v2/.../ConsumerApp.java`
  - `migration-testing/scenario-4/clients/kafka-consumer-v3/.../ConsumerApp.java`
- **What:** Added a `TRUSTSTORE_TYPE` env var (default `JKS`) and set
  `javax.net.ssl.trustStoreType` alongside the existing trustStore/password
  system properties. In consumer-v3 the hardcoded
  `SerdeConfig.TLS_TRUSTSTORE_TYPE = "JKS"` literal was replaced with the
  variable.
- **Why:** Report Phase 1 — the truststore *type* was pinned to JKS, an
  agility gap (inventory rows 10–11). Path/password were already env-driven;
  default `JKS` preserves behavior, but the store type is now swappable
  (e.g. PKCS12) without code changes.

### 5. MD5 → SHA-256 integrity comparison — MRRC artifact check
- **File:** `test-artifacts-are-in-mrrc.sh`
- **What:** The checksum-content comparison branch now matches
  `*.sha256`/`*.sha512` sidecars (SHA-256/512) instead of `*.md5`. `.md5`
  files are still presence-checked via the generic path; only the
  content-equality check moved off MD5. Network/perf profile unchanged
  (still a small text GET).
- **Why:** Report Phase 1 / Recommended Low #7 — removes the classically
  broken MD5 from the integrity check (non-quantum hardening).

### 6. Crypto-agility policy document (new)
- **File:** `CRYPTO_AGILITY_POLICY.md` (new)
- **What:** Documents the "no new hardcoded crypto parameters" policy and the
  configuration hooks introduced above.
- **Why:** Report Phase 1 — "Add a tracking issue/policy: no new hardcoded
  crypto parameters". A policy doc was used because git/PR/issue creation is
  out of scope for this task (handled by the orchestrator).

## Skipped Items (with reasons)

| Report item | Reason skipped |
|-------------|----------------|
| Recommended High #2 — enable hybrid key exchange `X25519MLKEM768` | Blocked on external runtime: requires JDK 25+ (JEP 527) or OpenSSL 3.5+/cert-manager front end. Roadmap Phase 2/3. The agility hooks added in changes 1–4 are the prerequisite. |
| Recommended Medium #3 — Keycloak `rsa-generated` → ML-DSA token signing | Blocked: needs a Keycloak image + JDK with an ML-DSA provider, and coordinated client upgrade (`realm.json` is consumed by the pinned `keycloak:23.0.7` image). Roadmap Phase 3. |
| Recommended Medium #4 — ML-DSA X.509 self-signed cert signatures | Blocked on external standards/tooling: ML-DSA X.509 not yet in the system OpenSSL/`keytool`. Roadmap Phase 3. (Signature algorithm now follows the configurable key type, which is the doable agility portion.) |
| Recommended Low #5 — ES256 WebAuthn policy (`realm.json`) | Test-realm only; tied to the blocked Keycloak signature upgrade. Roadmap Phase 3. `realm.json` not modified (consumed by pinned Keycloak image). |
| Recommended Low #6 — Java client SSLContext/named-group hook; validator-v3 `trustStoreJks(...)` typed API | Partially addressed for the Kafka clients (truststore type now configurable). The `RegistryClientOptions.trustStoreJks(path, password)` call in `scenario-3`/`scenario-4` `artifact-validator-v3/.../ArtifactValidatorApp.java` was left unchanged: path & password are already externalized via `javax.net.ssl.*` system properties, and the SDK exposes only the JKS-typed convenience method — swapping to a generic SSLContext/named-group hook needs SDK + PQC-capable JDK changes (report defers this to a PQC JDK). Changing it could break compilation and is not safely verifiable here. |
| Phase 2 — raise Maven `source/target` 11 → 21/25; upgrade pinned images & Apicurio/Kafka SDKs | Explicitly "Requires Library/Runtime Updates". Out of scope per task rules; the structural Java 11 blocker is not a minimal/safe edit. |
| Phase 3 — ML-DSA certs, ACME PQC profiles | "Blocked on External Standards" — forward-looking, not yet implementable. |

## Verification

- All four modified shell scripts pass `bash -n` syntax checks.
- Java edits are additive (new local `String` + `System.setProperty` /
  existing `props.put` call), no new imports, no API signature changes;
  defaults (`JKS`) keep behavior identical.
- `PQC_READINESS_REPORT.md` and `pqc-findings.json` were not modified.
