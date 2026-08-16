# SFTP & File-Based Integration Security — Master Guide
### Role: Senior OCI Cloud Infrastructure Engineer / Senior OCI Security Engineer / Senior OCI Cloud Admin
*Verified against current Oracle documentation — this is the single source you need for this topic.*

---

## 1. Why SFTP, Not FTP/FTPS — Protocol Theory

- **SFTP (SSH File Transfer Protocol)** runs as a **subsystem of SSH** over a **single port (22)** — one encrypted channel handles both authentication and the actual file/directory operations.
- Contrast with the legacy alternatives:
  - **Plain FTP**: unencrypted control *and* data channels — credentials and file contents both travel in the clear. Not acceptable for any sensitive B2B/EDI exchange.
  - **FTPS**: FTP wrapped in SSL/TLS — better than plain FTP, but uses **multiple ports** (a control port plus a range of data ports), which is genuinely firewall-unfriendly and operationally messier than SFTP's single-port model.
- This single-port, fully-encrypted, key-auth-friendly design is exactly why **SFTP is the default choice for enterprise B2B/EDI file exchange** (vendor files, payment files, HR feeds) — including the Oracle PaaS context from Topics 4 and 11.

---

## 2. The Key OCI Reality — No Native Managed SFTP PaaS Service

**This is the single most important, most easily-missed fact in this entire topic**: unlike some other clouds that ship a fully-managed "SFTP-as-a-service" product, **OCI itself does not offer a standalone, first-party managed SFTP service.** Real OCI implementations rely on one of four patterns:

1. **OIC's embedded SFTP server** (if you're already using OIC) — covered in depth below.
2. **A self-managed "cloud-native" SFTP architecture** using Compute + Load Balancer + Object Storage, based on Oracle's own published reference architecture.
3. **OCI Functions acting as an SFTP client** to move files between an external SFTP server and Object Storage, orchestrated by OCI Data Integration or API Gateway.
4. **A third-party open-source SFTP server** (e.g., **SFTPGo**) deployed on Compute, using Object Storage as its backend.

Knowing that OCI has **no turnkey native SFTP service** — and being able to name all four real alternatives — is a strong, specific signal of genuine platform depth rather than surface-level familiarity.

---

## 3. Pattern 1 — OIC's Embedded SFTP Server (the Deloitte-relevant default)

- Every OIC instance ships with an integrated SFTP server offering **500 GB of free storage**.
- **Access control**: users are created in the identity domain (OCI IDCS/IAM), and **directory-level permissions are then granted from the OIC console** — a two-layer model (Topic 2/3's identity foundation, plus OIC-specific directory ACLs on top).
- **Multi-tenant vendor pattern**: each trading partner/vendor gets their **own dedicated directory**, with access scoped only to that directory — so Vendor A can never see Vendor B's files, even though they share the same SFTP server.
- **Standard client access**: reachable via any standard SFTP client (WinSCP, etc.) — over the **public internet by default**, unless deliberately network-restricted (see Section 7).
- **Cost/capacity optimization pattern worth knowing**: because 500 GB is a hard limit, a common real design periodically **moves processed files out of OIC's SFTP storage into OCI Object Storage's Archive tier** for long-term retention at much lower cost — with the understood trade-off that files must first be **restored from Archive to Standard tier** before they can be pushed back into OIC's SFTP server for reprocessing (Archive tier isn't instantly readable).

---

## 4. Pattern 2 — Cloud-Native DIY SFTP (Oracle's Reference Architecture)

For scenarios not using OIC at all, Oracle publishes a reference Terraform module for a fully cloud-native SFTP solution:

- **Network Load Balancer** distributing SFTP client sessions across multiple backend servers.
- A set of **Compute instances** running as SFTP server processes.
- An **Object Storage bucket** shared across all the SFTP server instances, mounted via **`s3fs`** using the **S3 Compatibility API** (requiring a Customer Secret Key — Topic 2's credential types) — so all instances read/write the same underlying storage rather than each having its own local disk.
- **OCI Events** integration to trigger downstream processing whenever a file is uploaded, modified, or deleted.
- **Critical, easy-to-miss detail**: because multiple Compute instances sit behind one load balancer presenting as a single logical SFTP endpoint, **all instances must share the same SSH host key** — otherwise SFTP clients will throw host-key-mismatch warnings/errors depending on which backend instance they happen to land on for a given connection.
- Network setup: if using an Oracle Linux image, a **Service Gateway** attached to the SFTP servers' subnet is sufficient (private access to both Object Storage and OCI's regional package mirrors); other Linux distributions typically need a **NAT Gateway** instead, since their package repositories live outside OCI.

---

## 5. Pattern 3 — OCI Functions as an SFTP Client

A very different pattern — instead of hosting an SFTP *server*, an **OCI Function acts as the SFTP client**, pulling or pushing files between an external SFTP server and OCI Object Storage.

- The SFTP **private key is stored as a secret in OCI Vault** (direct callback to Topic 8) — the function retrieves the secret OCID at invocation time rather than embedding any credential.
- Commonly invoked via an **OCI Data Integration REST Task**, letting file transfer become one step in a broader orchestrated data pipeline.
- **Timeout constraint worth knowing precisely**: **OCI Functions have a 5-minute execution limit**, while **OCI Data Integration REST Task synchronous calls have only a 60-second timeout** — a mismatch that matters for any non-trivial file transfer. The fix: invoke the function in **detached (asynchronous) mode**, by setting the `fn-invoke-type=detached` header on the REST Task call, so the caller doesn't block on the full transfer duration.

---

## 6. Pattern 4 — Third-Party Open Source (SFTPGo)

- **SFTPGo** is a fully-featured, open-source SFTP server supporting multiple storage backends — including **local filesystem, encrypted local filesystem, and Object Storage** (via the S3 Compatibility API) — plus optional HTTP/S, FTP/S, and WebDAV support if broader protocol flexibility is needed beyond pure SFTP.
- A legitimate, real answer if asked "how would you stand up SFTP quickly on OCI without using OIC and without building the full cloud-native reference architecture yourself" — it's a genuinely faster path than Pattern 2 for teams that don't need the full load-balanced, multi-instance design.

---

## 7. SSH Key-Based Authentication — Best Practice, Regardless of Pattern

- **Always prefer key-based authentication over passwords** for SFTP — this is true across every pattern above (OIC's embedded server, a self-hosted instance, or a third-party server).
- **Store private keys in Vault** (Topic 8), never on local disk in plaintext, and never embedded in application/integration code.
- **Rotate SSH keys on a defined cadence**, same governance principle as Vault's key rotation content (Topic 8) — a stale, long-lived SFTP key is exactly the kind of credential sprawl the whole Vault/dynamic-group philosophy (Topics 2, 8) exists to prevent.
- **Host key verification matters too, not just client keys** — a client silently accepting any host key defeats protection against a man-in-the-middle substitution; `known_hosts` pinning (or the shared-host-key discipline from Pattern 2) is what actually enforces this.
- **Disable password authentication entirely** where the SFTP implementation allows it — key-only auth removes an entire class of brute-force/credential-stuffing risk.

---

## 8. Defense in Depth — File-Level Encryption on Top of Transport Encryption

- SFTP encrypts the **transport** (the connection itself) — it does **not** automatically encrypt the **file's contents** at rest once it lands in storage, unless the underlying storage layer separately encrypts it (Object Storage's default encryption, or Vault-backed customer-managed keys, per Topic 8).
- For genuinely sensitive B2B/EDI exchanges (financial payment files, healthcare X12/HIPAA data), a common **defense-in-depth** pattern layers **PGP/GPG file-level encryption on top of SFTP** — the file's actual content is encrypted with the recipient's public PGP key *before* it's ever placed on the SFTP share. Even if the SFTP layer, the storage layer, or an intermediate hop were somehow compromised, the file content itself remains unreadable without the recipient's private PGP key.
- **This is worth proposing proactively** in an interview if asked to design file exchange for a specifically sensitive data type (payroll, healthcare, payment files) — it demonstrates thinking beyond "SFTP is encrypted, so we're done."

---

## 9. Network Security for SFTP

- **Port 22 exposure**: whichever pattern is used, minimize the exposed network surface — **IP allow-listing** for known trading partners is the standard control (directly reusing the same allow-list concept from Topic 11's OIC Access Lists).
- **Fronting with a Load Balancer** (Pattern 2's architecture, or an equivalent design layered onto OIC/SFTPGo) centralizes both the allow-list enforcement and the TLS/host-key presentation in one place, rather than managing firewall rules per backend instance.
- **Placement discipline**: SFTP endpoints intended only for known external trading partners should sit in a network segment that's easy to isolate/monitor independently from the rest of the environment — consistent with the Security Zones "no public internet" philosophy (Topic 7) wherever the sensitivity of the data justifies that level of control.

---

## 10. Monitoring & Audit

- SFTP session activity (logins, file uploads/downloads, directory access) should feed into the same **logging/SIEM pipeline** covered in Topic 10 — an unexpected SFTP login pattern (unusual source IP, off-hours activity, a partner suddenly pulling files they've never accessed before) is exactly the kind of signal worth alerting on, the same way Topic 10 recommended prioritizing IAM changes and failed sign-ins.
- **OCI Events** (used natively in Pattern 2's architecture) can trigger downstream processing or notification the moment a file lands — useful both operationally (kick off processing immediately) and security-wise (immediate visibility into new file activity rather than periodic polling).

---

## 11. Common Troubleshooting / Gotchas

1. **"SFTP clients get intermittent host-key warnings"** — in a load-balanced multi-instance design (Pattern 2), confirm every backend instance is genuinely sharing the **same SSH host key** — a per-instance-generated key is the classic root cause.
2. **"My Functions-based SFTP transfer times out"** — check whether the call was made **synchronously** through a Data Integration REST Task (60-second limit) instead of using **detached/async invocation** — the function itself can run up to 5 minutes, but the caller needs to not be waiting on it.
3. **"OIC's SFTP storage is filling up"** — expected at scale, given the 500 GB ceiling; the standard mitigation is periodically archiving processed files to Object Storage Archive tier, understanding the restore-before-reuse trade-off.
4. **"A file arrived but its contents are unexpectedly readable to more people than intended"** — SFTP's transport encryption says nothing about who can read the file once it's landed in shared storage; this is exactly the gap PGP/GPG file-level encryption (Section 8) is meant to close for sensitive content.

---

## 12. Anti-Patterns

1. **Assuming OCI has a native "SFTP service" the way some other clouds do** — it doesn't; the correct answer always names one of the four real patterns.
2. **Leaving password authentication enabled** on any SFTP implementation when key-based auth is available.
3. **Treating SFTP's transport encryption as sufficient for highly sensitive file content** — no additional file-level (PGP/GPG) protection, no defense in depth if the storage layer itself is ever compromised.
4. **Generating a unique SSH host key per Compute instance** in a load-balanced cloud-native SFTP design — breaks client trust expectations and causes exactly the intermittent warning/error behavior described in Section 11.
5. **Making a long-running Functions-based file transfer a synchronous call** from Data Integration — guarantees timeout failures once file sizes or transfer times grow past 60 seconds.
6. **Not routing SFTP activity into the same logging/SIEM pipeline as everything else** — creates a blind spot exactly where sensitive external-partner data movement happens.

---

## 13. Worked Example — Extending Acme-Corp

Continuing the running scenario:

1. **Vendor file exchange via OIC** (Acme already uses OIC per Topics 4/11): each of Acme's three payroll vendors gets a **dedicated SFTP directory** on OIC's embedded server, with directory-level permissions scoped per vendor from the OIC console, keyed to identities provisioned through the same identity domain as everything else.
2. **Key management**: each vendor authenticates with an **SSH key pair**; the corresponding private key material Acme controls (for any Acme-initiated pulls) is stored in **Vault** (Topic 8), never embedded in integration code.
3. **Defense in depth**: because payroll files contain sensitive PII, files are additionally **PGP-encrypted** by the vendor before upload — so even Acme's own OIC storage layer never holds plaintext payroll data at rest.
4. **Capacity management**: processed files older than 30 days are moved to **Object Storage Archive tier** to stay under OIC's 500 GB SFTP storage ceiling, with a documented restore step for the rare reprocessing need.
5. **Monitoring**: SFTP session logs feed into the same **Splunk pipeline** built in Topic 10, with a specific alert rule for any login from a source IP outside the known vendor allow-list.

This composite example demonstrates the full stack — platform choice, identity, key management, defense-in-depth encryption, capacity/cost management, and monitoring — in one coherent scenario, a strong answer if asked to "design secure vendor file exchange for a new client."

---

## 14. Interview Question Bank

### Theory
- "Why is SFTP generally preferred over FTP or FTPS for enterprise file exchange?" → *Single port (22), fully encrypted control and data channel via SSH, and strong native support for key-based authentication — versus FTP's unencrypted channels or FTPS's multi-port, firewall-unfriendly model.*
- "Does OCI have a native, first-party managed SFTP service?" → *No — real implementations use one of four patterns: OIC's embedded SFTP server, a self-managed cloud-native architecture (Compute + Load Balancer + Object Storage), OCI Functions acting as an SFTP client, or a third-party option like SFTPGo.*
- "Does SFTP's encryption protect a file once it's sitting in storage?" → *No — SFTP only encrypts the transport/connection; file-content-at-rest protection needs the storage layer's own encryption (Object Storage, Vault-backed keys) or an additional layer like PGP/GPG for genuinely sensitive content.*

### Practical / scenario
- "Design secure SFTP-based file exchange for multiple external vendors using OIC." → Dedicated per-vendor directories, key-based auth, Vault-stored keys for any Acme-initiated pulls, and PGP for defense in depth on sensitive content (Section 13's worked example).
- "Your load-balanced, self-hosted SFTP cluster is throwing intermittent host-key warnings for clients — what do you check first?" → *Whether every backend Compute instance is sharing the same SSH host key, rather than each generating its own.*
- "A Functions-based SFTP transfer keeps timing out when triggered from Data Integration — why, and what's the fix?" → *The 60-second synchronous REST Task timeout is shorter than the transfer needs; invoke the function in detached/async mode instead, since the function itself can run up to 5 minutes.*

### Tricky / gotcha
- "If a file is encrypted in transit via SFTP, is it automatically encrypted at rest too?" → *No — those are two separate concerns; at-rest protection depends on the storage layer's own encryption or an added file-level encryption step.*
- "OIC's SFTP server is filling up — what's the standard mitigation, and what's the trade-off?" → *Archive processed files to Object Storage Archive tier; the trade-off is needing to restore from Archive to Standard tier before the file can be pushed back into OIC's SFTP storage for any reprocessing.*
- "Can multiple Compute instances behind a load balancer each generate their own SSH host key safely?" → *No — they must share the same host key, or SFTP clients will see host-key-mismatch behavior depending on which instance they connect to.*

---

## 15. Rapid-Fire Fact Sheet (final review, 60 seconds before the call)

- **SFTP = single port (22), fully encrypted via SSH** — preferred over FTP (unencrypted) and FTPS (multi-port, firewall-unfriendly).
- **OCI has no native, first-party managed SFTP service.** Four real patterns: **OIC embedded SFTP**, **cloud-native DIY** (LB + Compute + Object Storage via s3fs), **OCI Functions as SFTP client**, **third-party (SFTPGo)**.
- **OIC embedded SFTP**: 500 GB free per instance, IDCS/IAM identity + OIC-console directory ACLs, per-vendor directory isolation, Archive-tier cost optimization (with restore-before-reuse trade-off).
- **Cloud-native DIY pattern**: NLB + Compute instances + shared Object Storage bucket (via `s3fs`/S3-Compat API) + Events on file changes. **All instances must share one SSH host key.**
- **Functions-as-SFTP-client pattern**: private key in **Vault**; **Functions = 5 min max execution**, **Data Integration sync REST Task = 60 sec max** — use **detached/async invocation** (`fn-invoke-type=detached`) to bridge the gap.
- **SFTPGo**: open-source SFTP server, Object Storage-backed, fast path to stand up SFTP without building the full cloud-native reference architecture.
- Always prefer **key-based auth over passwords**; store private keys in **Vault**; rotate on a defined cadence; enforce **host key verification**.
- **SFTP encrypts transport only** — file-content-at-rest protection needs storage-layer encryption or an added **PGP/GPG** layer for genuinely sensitive data (defense in depth).
- Network security: **IP allow-listing**, Load-Balancer-fronted enforcement, isolate sensitive SFTP endpoints consistent with Security Zones philosophy (Topic 7).
- Route SFTP session activity into the same **logging/SIEM pipeline** as everything else (Topic 10) — don't leave it as a blind spot.

---

*You now have everything needed to speak fluently and confidently on SFTP and file-based integration security — including the important fact that OCI has no native SFTP service, and all four real implementation patterns — in both interviews.*
