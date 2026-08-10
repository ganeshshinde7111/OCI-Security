# OCI Vault — Keys & Secrets — Master Guide
### Role: Senior OCI Cloud Infrastructure Engineer / Senior OCI Security Engineer / Senior OCI Cloud Admin
*Verified against current Oracle documentation — this is the single source you need for this topic.*

---

## 1. Core Purpose

**OCI Vault** centrally manages two related but distinct things: **master encryption keys** (cryptographic objects used to encrypt/decrypt data) and **secrets** (sensitive values like passwords, API keys, tokens, certificates). The entire point is eliminating hardcoded credentials in config files, source code, or CI pipeline variables — the single most common root cause behind real-world credential leaks and supply chain compromises.

---

## 2. Vault Types — Four Options, Know the Differences

| Type | Isolation | Key management |
|---|---|---|
| **Default (Virtual) Vault** | Shared, multitenant HSM partition — logically isolated from other tenants | Oracle manages the HSM infrastructure entirely; still FIPS 140-2 Level 3 compliant despite being shared |
| **Virtual Private Vault** | **Dedicated HSM partition**, single-tenant | Higher, more consistent throughput (TPS) for crypto operations; adds **cross-region replication** and **backup/restore of the whole vault**; **1000 key versions included by default** (expandable via limit increase) |
| **OCI Dedicated KMS** | Single-tenant HSM partition **as a service**, customer directly owns/controls the partition | Standard **PKCS#11** interface for crypto ops; HSM Cluster ships with **3 auto-synchronized partitions** by default; **HSM-protected keys only — no software-protected keys supported** |
| **External KMS** | Fully outside OCI | Your own third-party KMS/HSM protects data used by OCI services; you own all administration and availability of that external infrastructure |

- **Vault type is chosen at creation and is permanent** — you cannot convert one type to another later.
- **Practical guidance (a genuinely useful interview soundbite)**: default vaults satisfy the large majority of compliance regimes at minimal cost; Virtual Private Vault is a significant recurring cost that only earns its keep when a regulator/contract explicitly demands dedicated hardware isolation, or crypto operation volume genuinely exceeds shared-vault limits. Don't over-provision Virtual Private Vault "because it sounds more secure."

---

## 3. Key Protection Modes — Independent of Vault Type

| Mode | Storage & processing | Exportable? | Compliance level |
|---|---|---|---|
| **HSM-protected** | Generated, stored, and processed **entirely inside the HSM** | **Never** — cannot leave the HSM in plaintext, ever | FIPS 140-2 **Level 3** |
| **Software-protected** | Stored on a server, encrypted at rest by a root/wrapping key that itself lives on the HSM | **Yes** — can be exported in wrapped form to perform crypto operations locally, then discarded from memory | FIPS 140-2 **Level 1** |

- Every vault includes a built-in **wrapping key** by default — this is what protects software-protected keys at rest.
- **Recommendation**: HSM-protected for production/regulated data; software-protected is acceptable for dev/lower-security workloads or scenarios genuinely needing local/offline crypto operations.

---

## 4. Cryptographic Algorithms

- **Symmetric**: **AES** (AES-GCM) — used for standard encrypt/decrypt.
- **Asymmetric**: **RSA** and **ECDSA** — support both encrypt/decrypt **and sign/verify** use cases (e.g., code/image signing).
- Real workload integrations: Object Storage, Block/Boot Volume, Autonomous Database, Exadata Cloud Service, **Transparent Data Encryption (TDE)** in Oracle databases, OKE secrets, Streaming.

---

## 5. Envelope Encryption — The Underlying Model

Vault uses standard **envelope encryption**: your actual data is encrypted by a **Data Encryption Key (DEK)**, and that DEK is itself encrypted ("wrapped") by the **master encryption key (KEK)** stored in the vault. This is why HSM-protected keys never need to leave the HSM even though huge volumes of data get encrypted — only the small DEK ever goes through the HSM for wrapping/unwrapping, not the bulk data itself.

---

## 6. Keys vs. Secrets — Where Each Actually Lives

This distinction is a favorite interview trap:

| | Keys | Secrets |
|---|---|---|
| Stored in the HSM? | **Yes** (if HSM-protected) | **Never** — secrets are never stored inside the HSM |
| How protected | Directly, per protection mode above | Secret content is **base64-encoded and encrypted by a master encryption key**, then stored outside the HSM |
| Typical consumer | OCI services and platform teams (a bucket, a volume, a database) | Application teams (a microservice reading a DB password at startup) |

---

## 7. Key Rotation

- **Manual rotation**: create a new key version at any time; old versions remain available to **decrypt** data encrypted under them, even after a new version becomes current for new encryption operations.
- **Automatic rotation**: schedule a rotation frequency and start date. **Interval range: 60 to 365 days.** Supported for **both HSM and software-protected keys**, and for **both symmetric and asymmetric keys**.
- **A key must be in the `ENABLED` state to configure automatic rotation.**
- **Gotcha**: if a key is scheduled for deletion, its **auto-rotation is temporarily suspended (not disabled)** — if the deletion is later canceled and the key returns to `ACTIVE`, its prior auto-rotation configuration is **automatically restored**.

---

## 8. Key Lifecycle States & Deletion

**Full state list**: `CREATING`, `ENABLED`, `ENABLING`, `DISABLED`, `DISABLING`, `SCHEDULING_DELETION`, `PENDING_DELETION`, `CANCELLING_DELETION`, `DELETING`, `DELETED`, `RESTORING`, `BACKUP_IN_PROGRESS`, `UPDATING`.

- **Deleting a key is deliberately hard to do accidentally.** You must schedule it with a **wait period of 7 to 30 days** (default **30 days** if unspecified) — a mandatory safety net, since deleted keys can make data permanently unrecoverable.
- **Recommendation**: back up the key before scheduling deletion, so it can still be restored if needed.
- **Deleting a Vault cascades**: it deletes **all keys inside it too**. If cross-region replication is configured, deleting the source-region vault **also deletes the replica vault and its keys in the destination region.**

```bash
# Schedule key deletion, 14-day wait period
oci kms management key schedule-deletion \
  --key-id <key_ocid> \
  --time-of-deletion "2026-08-24T00:00:00Z"
```

---

## 9. Secrets — Structure & the Three-Stage Rotation Model

- Hierarchy: **Secret** → **Secret Version** → **Secret Bundle** (the actual retrievable content + metadata for a specific version).
- **Secret versions move through three rotation stages** — this is the exact mechanism that enables **zero-downtime credential rotation**:

| Stage | Meaning |
|---|---|
| **CURRENT** | The version applications normally read; actively in use (this is the default stage for any new secret) |
| **PENDING** | A newly staged value — available for use, but not yet promoted to active/current |
| **PREVIOUS** | The just-superseded value — kept temporarily so any client caught mid-rotation can still authenticate successfully |

**This three-stage model is the answer to "how do you rotate a database password with zero downtime"** (a question flagged all the way back in Topic 1's SFTP/security note): stage the new credential as PENDING, update the target system, promote PENDING → CURRENT, and keep the old value briefly as PREVIOUS so any in-flight client doesn't get an auth failure mid-cutover.

- **Automatic secret generation**: Vault can generate secret content for you — supports **passwords, SSH keys, and random bytes** — removing humans from the password-creation process entirely.
- **Automatic secret rotation**: interval **1 to 12 months via Console**; as low as **24 hours via CLI/REST API**. Driven by a **rotation function** — custom OCI Functions code that updates the credential at the actual target (a database, a third-party API) and then promotes the new secret version. Oracle ships **pre-built rotation functions for Database secrets** (with and without wallet-based auth).
- **Real IAM policy pattern for a rotation function** (a strong, concrete answer if asked to design this):
```
Allow dynamic-group VaultSecretRotateDyn to use fn-invocation in tenancy
Allow dynamic-group VaultSecretRotateDyn to read fn-function in tenancy
Allow dynamic-group VaultSecretRotateDyn to manage secret-family in tenancy
```

---

## 10. Secret Deletion — Different Window Than Keys

- **Retention on deletion: 24 hours to 30 days** — **not** the same 7–30 day range as keys; a genuinely easy detail to mix up under interview pressure.
- Deletion can be canceled during the retention window.

---

## 11. IAM Policy for Vault — Resource-Types & the `key-delegate` Pattern

| Resource-type | Covers |
|---|---|
| `vaults` | Managing the vault container itself |
| `keys` | Managing/using master encryption keys directly |
| `secret-family` | Aggregate covering `secrets`, `secret-versions`, `secret-bundles` |
| `key-delegate` | A special, more restrictive permission (see below) |
| `ekms-private-endpoints` | Managing External KMS private endpoints specifically |

### The `key-delegate` pattern — genuinely sophisticated, worth understanding deeply
Most of the time, you **don't** want a human user or application dynamic-group to have raw `use keys` rights — that would let them perform arbitrary encrypt/decrypt operations directly. Instead, the standard least-privilege pattern is:

1. Grant the user/dynamic-group `key-delegate` on the specific key — this lets them **associate** a resource (a volume, a bucket) with that key, **without** giving them the ability to use the key for arbitrary crypto operations themselves.
2. Separately grant the **OCI service itself** (`service objectstorage`, `service blockstorage`, etc.) `use keys` rights on that same key — this is what actually lets the service perform encryption/decryption **on the user's behalf**.

```
# Let a dynamic group of volumes associate with (delegate to) a specific key —
# they can't use the key directly themselves
Allow dynamic-group VolumeWriters to use key-delegate in compartment ABC where target.key.id = '<key_OCID>'

# Companion policy: let the actual OCI service use the key to perform the real crypto work
Allow service objectstorage to use keys in compartment ABC where target.key.id = '<key_OCID>'
```

**Object Storage is regional** — when writing a service policy for it, you must specify the **regional service principal name** (e.g., `objectstorage-us-ashburn-1`) for each region where you're using Vault-encrypted buckets, not a single global name.

**HSM-protected keys still cannot be exported even with full `manage keys` rights** — exporting is only ever possible for software-protected keys, and export policy is a separate, additional grant on top of basic key management rights.

---

## 12. BYOK — Bring Your Own Key (Brief)

OCI supports importing externally-generated key material into a vault ("Bring Your Own Key") for organizations with existing key-generation ceremonies or compliance requirements around key provenance — a real option to mention if a client's compliance program mandates control over key origin, distinct from simply using External KMS for full external management.

---

## 13. Common Troubleshooting / Gotchas

1. **"Secret bundle returns old content after rotation"** — classic root cause: the consumer cached a **specific secret version OCID** instead of requesting the `CURRENT` stage by name — always retrieve by stage (`CURRENT`), not a pinned version, unless you have a deliberate reason to pin.
2. **"A key is unexpectedly `PENDING_DELETION`"** — someone scheduled its deletion; the mandatory 7–30 day wait is by design as a safety net, not a bug — check who scheduled it and why, and cancel if it was accidental.
3. **"My service can't use the key even though the user has `manage keys`"** — likely missing the **companion service policy** (`service <name> to use keys`) — user-level key rights alone don't cover the OCI service performing the operation on the user's behalf.
4. **"I can't export this key"** — confirm it's software-protected; HSM-protected keys are architecturally non-exportable, no policy grant changes that.
5. **"Deleting my vault didn't just delete the vault"** — expected; vault deletion cascades to every key inside it, and to any cross-region replica vault and its keys too.

---

## 14. Anti-Patterns

1. **Granting broad `use keys` or `manage keys` to application dynamic-groups instead of the `key-delegate` pattern** — unnecessarily lets an application perform arbitrary crypto operations rather than just associating a resource with an already-approved key.
2. **Defaulting to Virtual Private Vault "to be safe"** — usually unnecessary cost; default vault already meets FIPS 140-2 Level 3 and most compliance regimes.
3. **Pinning application code to a specific secret version OCID** — breaks the entire point of the CURRENT/PENDING/PREVIOUS rotation model; always fetch by stage.
4. **Treating software-protected keys as "just as good" for regulated production data** — FIPS 140-2 Level 1 vs. Level 3 is a real compliance-relevant distinction, not just a cost lever.
5. **Not backing up a key before scheduling deletion** — the 7–30 day window is a safety net for the *decision*, not a substitute for a backup if the key turns out to still be needed.

---

## 15. Worked Example — Extending Acme-Corp

Continuing the running scenario (Topics 1–7), inside `Acme-Corp:Acme-Shared:Acme-Shared-Security`:

- **Vault**: Default (Virtual) Vault — Acme doesn't have a regulatory requirement for dedicated HSM isolation, so no need to pay for Virtual Private Vault.
- **Master key**: AES, **HSM-protected**, used to encrypt Object Storage buckets and Block Volumes in `Acme-Prod`.
- **Automatic key rotation**: enabled, 90-day interval.
- **Database credentials**: stored as a **Secret**, auto-rotated every 30 days via a **rotation function** (Oracle's pre-built Database rotation function), using the CURRENT/PENDING/PREVIOUS model so the app tier never experiences an auth failure during cutover.
- **Access pattern**: `AcmeAppInstances` dynamic group (Topic 2) has `use secret-family` (Topic 3's policy set) to read the DB credential secret; the app instances themselves use `key-delegate` association for volume encryption, while `service blockstorage` holds the actual `use keys` grant to perform the crypto work.

This demonstrates the full Vault story end to end — vault type choice, protection mode choice, rotation strategy for both keys and secrets, and the correct least-privilege `key-delegate` access pattern — a strong composite answer if asked to "design encryption and secrets management for a new client."

---

## 16. Interview Question Bank

### Theory
- "What's the difference between a key and a secret in OCI Vault?" → *Keys are cryptographic objects, stored in the HSM if HSM-protected. Secrets are sensitive values (passwords, tokens) — never stored in the HSM; instead encrypted by a master key and stored outside it.*
- "HSM-protected vs. software-protected keys — what's the real difference?" → *HSM-protected never leaves the HSM, FIPS 140-2 Level 3, non-exportable. Software-protected is stored on a server encrypted by a wrapping key, exportable, FIPS 140-2 Level 1.*
- "What is envelope encryption?" → *Data is encrypted by a Data Encryption Key (DEK); the DEK itself is encrypted ("wrapped") by the master key (KEK) in the vault — only the small DEK touches the HSM, not the bulk data.*
- "What are the three secret rotation stages?" → *CURRENT (active), PENDING (staged, not yet promoted), PREVIOUS (just-superseded, kept briefly for in-flight clients).*

### Practical / scenario
- "How would you rotate a database password with zero downtime?" → Walk through the CURRENT/PENDING/PREVIOUS model and a rotation function updating the target DB before promotion.
- "A team wants their application to encrypt volumes using a specific key, without being able to use that key for anything else — how do you scope that?" → The `key-delegate` pattern: delegate association rights to the dynamic group, `use keys` rights to the actual OCI service.
- "Design vault/key strategy for a new client with no special compliance mandate." → Default vault, HSM-protected keys for production, automatic rotation on a sensible interval (e.g., 90 days), secrets rotated via a Functions-based rotation function.

### Tricky / gotcha
- "Can you export an HSM-protected key if you have full `manage keys` permission?" → *No — HSM-protected keys are architecturally non-exportable regardless of IAM permission level; only software-protected keys can ever be exported.*
- "If you cancel a key's scheduled deletion, does its automatic rotation configuration come back?" → *Yes — rotation is only suspended (not disabled) during PENDING_DELETION, and is automatically restored if the key returns to ACTIVE.*
- "What's the deletion retention window for a secret vs. a key?" → *Secret: 24 hours to 30 days. Key: 7 to 30 days. Different ranges — easy to mix up.*
- "If you delete a vault with cross-region replication configured, what happens to the replica?" → *It's deleted too — vault deletion cascades to the replica vault and its keys in the destination region, not just the source.*

---

## 17. Rapid-Fire Fact Sheet (final review, 60 seconds before the call)

- Four vault options: **Default (Virtual) Vault**, **Virtual Private Vault** (dedicated HSM, replication, backup/restore, 1000 key versions default), **Dedicated KMS** (customer-owned HSM partition, PKCS#11, HSM-only), **External KMS** (fully external).
- Vault type is **permanent** once chosen.
- Key protection: **HSM** (never exportable, FIPS 140-2 L3) vs. **Software** (exportable, FIPS 140-2 L1, wrapped by a built-in wrapping key).
- Algorithms: **AES** (symmetric); **RSA, ECDSA** (asymmetric, encrypt/decrypt + sign/verify).
- **Envelope encryption**: DEK encrypts data, KEK (master key) wraps the DEK.
- **Secrets are never stored in the HSM** — only their encryption-by-master-key happens, storage is outside the HSM.
- Automatic key rotation: **60–365 day interval**, key must be **ENABLED**, **suspended (not disabled)** during PENDING_DELETION and auto-restored if canceled.
- **Key deletion: 7–30 days** (default 30). **Secret deletion: 24 hours–30 days.** Different ranges.
- Vault deletion **cascades** to all keys inside it, and to any **cross-region replica** too.
- Secret rotation stages: **CURRENT → PENDING → PREVIOUS** — the mechanism behind zero-downtime rotation.
- Auto secret generation types: **password, SSH key, random bytes.**
- Auto secret rotation interval: **1–12 months (Console)**, down to **24 hours (CLI/API)**, driven by a **rotation function** in OCI Functions.
- Key IAM resource-types: `vaults`, `keys`, `secret-family`, **`key-delegate`** (delegate association without direct key-use rights), `ekms-private-endpoints`.
- **`key-delegate` pattern**: delegate to the user/dynamic-group + companion `service <name> to use keys` grant to the actual OCI service — least-privilege standard.
- Object Storage is **regional** — service policies need the regional service principal name.

---

*You now have everything needed to speak fluently and confidently on OCI Vault — key management, secrets management, rotation, and access control — in both interviews.*
