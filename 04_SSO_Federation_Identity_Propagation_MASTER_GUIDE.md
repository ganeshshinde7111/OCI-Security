# SSO / Federation & Identity Propagation — Master Guide
### Role: Senior OCI Cloud Infrastructure Engineer / Senior OCI Security Engineer / Senior OCI Cloud Admin
*Verified against current Oracle documentation — this is the single source you need for this topic.*

---

## 1. Federation Theory — The Foundation

**Federation** lets a user authenticate once with a trusted **Identity Provider (IdP)** and use that single authentication to access multiple **Service Providers (SPs)** — that's the entire mechanic behind Single Sign-On. Two protocols dominate:

| | SAML 2.0 | OIDC (OpenID Connect) |
|---|---|---|
| Format | XML-based "assertions" | JSON Web Tokens (JWT) |
| Built on | Its own XML protocol | Built **on top of** OAuth 2.0 |
| Typical use | Browser-based enterprise SSO (classic) | Modern web/mobile apps, API-first architectures |
| Core artifact | SAML assertion (signed XML) | ID Token + Access Token (+ optional Refresh Token) |

**Both solve the same core problem** — proving identity across a trust boundary — but OIDC is generally the better fit for API/microservice-style architectures (like Oracle PaaS services calling each other's REST APIs), while SAML remains extremely common for classic browser-based enterprise SSO into the OCI Console itself.

---

## 2. OCI Identity Domain Federation — Mechanics

OCI supports federation with **Oracle Identity Cloud Service, Microsoft AD (via AD FS), Azure AD (Entra ID), Okta, and any other SAML 2.0-compliant IdP**.

### Setup sequence (the pattern is the same regardless of which IdP)
1. **Export SP metadata** from the OCI identity domain (an XML file describing the domain as a SAML Service Provider).
2. **Import that SP metadata** into the external IdP (Okta, Azure AD, AD FS, etc.), creating an application/enterprise app representing OCI.
3. **Export IdP metadata** from the external IdP.
4. **Import that IdP metadata** into the OCI identity domain (Add SAML IdP), establishing the trust relationship.
5. **Map user identity and groups**: configure how the IdP's user attributes map to OCI IAM group membership — external IdP groups map to specific OCI groups, which is what ultimately drives what a federated user can do once authenticated.
6. **Test SSO** end-to-end before rolling out broadly.

This exact sequence is what you'd describe if asked to "architect SSO for a client onboarding onto Oracle Cloud."

### User provisioning approaches (choose one per engagement)
| Approach | How it works |
|---|---|
| **Manual/pre-provisioned sync** | Users are pre-created in the identity domain via SCIM REST API, flat-file import, an AD Bridge, or a catalog provisioning app — *before* they ever federate in |
| **Just-In-Time (JIT) Provisioning** | Users are created automatically **the first time they successfully federate in** — no pre-provisioning step needed at all |

---

## 3. Just-In-Time (JIT) Provisioning — Deep Dive

JIT is a genuinely strong topic to speak fluently on, since it directly answers "how do you onboard a large client workforce onto Oracle Cloud without a manual user-creation project."

### Theory
JIT automates account creation **at the moment of first successful SSO** — the SAML assertion sent by the IdP contains enough user attribute data (name, email, group memberships) for the identity domain to build the account on the fly. This eliminates the need to separately provision every user ahead of time.

### Practical configuration facts
- JIT is configured **per SAML identity provider**, with two behavior modes:
  - **Create a new identity domain user** (if the user doesn't exist yet)
  - **Update the existing identity domain user** (merge/overwrite user data from the mapped IdP on every login)
- Beyond just creating the account, JIT can also **grant and revoke group memberships as part of provisioning** — meaning a user's OCI group membership can stay continuously in sync with their IdP group membership, every time they log in.
- Group mapping for JIT typically works by reading a specific **group membership claim/attribute** sent in the SAML assertion (e.g., a claim URI from Azure AD/Entra ID) and mapping specific IdP group values to specific OCI identity domain groups.
- Full SAML JIT configuration is available in the Console for common flows, but some advanced attribute-mapping scenarios are only configurable via the **Identity Domains REST API** (`/admin/v1/IdentityProviders`).

**Interview-ready one-liner**: *"JIT provisioning means we don't run a separate user-migration project before go-live — the first successful login creates the account and syncs group membership straight from the assertion, and it keeps syncing group membership on every subsequent login too."*

---

## 4. SAML Flow Mechanics

- **SP-initiated flow** (most common): user hits an OCI/Oracle SaaS resource directly → gets redirected to the IdP to authenticate → IdP posts a signed SAML assertion back to the SP → SP validates the assertion's signature and establishes the session.
- **IdP-initiated flow**: user starts at the IdP's app portal, clicks a tile for the OCI/Oracle resource, and the IdP pushes the assertion straight to the SP without an initial redirect.
- The assertion is **cryptographically signed** by the IdP using a certificate — this is exactly what the metadata exchange in Section 2 sets up trust for. If the IdP rotates its signing certificate without updating the SP side, federation silently breaks — a very common real-world (and interview) troubleshooting scenario.

---

## 5. Identity Propagation — The Core Mechanic (this is the Deloitte-critical section)

**Identity propagation** means the *actual end user's identity* — not a shared service account — flows through every hop of a multi-service call chain, so that access control and audit logging reflect who really did something.

### The OAuth 2.0 grant types that show up constantly in Oracle PaaS security work

| Grant type | Carries real user identity? | Typical use |
|---|---|---|
| **Client Credentials** | **No** — machine-to-machine only | System-to-system integration with no human context (e.g., a nightly batch job) |
| **Resource Owner Password Credentials (ROPC)** | Yes, but via a stored username/password, not live propagation | Doesn't require the caller and target to be in the same identity domain — more flexible, but weaker security posture than User Assertion |
| **Authorization Code** | Yes, via interactive browser redirect | Used when a live, interactive user-context flow is needed (also produces a refresh token) |
| **User Assertion (JWT Bearer)** | **Yes — this is true identity propagation** | Carries the actual calling user's identity forward as a signed JWT in the Authorization header; **requires the calling and target services to be in the same identity domain** |

**This table is the single most important artifact in this whole topic** — if asked "how does identity propagation actually work," walk through this table.

---

## 6. VBCS Identity Propagation — Exact Mechanics

- VBCS backend connections support **Basic Authentication** (simple, not recommended for production) or **OAuth 2.0**, with OAuth supporting Resource Owner Password Credentials, Client Credentials, and **User Assertion**.
- **True identity propagation in VBCS specifically uses OAuth 2.0 User Assertion** — the logged-in VBCS user's identity is carried forward as a JWT token added to the Authorization HTTP header of the outbound REST call.
- **Hard requirement**: User Assertion **only works when VBCS and the target backend service are provisioned in the same identity domain** ("IDCS stripe" in older terminology). If they're in different domains, you either need a **cross-domain OAuth Federation** setup (requires an Oracle Support Service Request) or you fall back to a **Fixed Credential** method — a shared service credential, which means you lose per-user identity propagation and the audit trail reverts to showing the shared account instead of the real user.
- **Real-world chained example** (a strong interview answer): a VB application invokes an **OIC orchestration using OAuth 2.0 User Assertion**, and that OIC orchestration then passes the calling user's identity onward to **Fusion Applications** or an **OCI Function** — the identity survives multiple hops as long as every hop in the chain is configured for User Assertion rather than falling back to a shared credential anywhere in the middle.

**Why this matters for SOX/SOD (ties back to Topic 3's Deloitte content)**: if any hop in that chain drops back to a shared service credential, the downstream audit trail shows the service account, not the real user — breaking the auditability that SOD/SOX controls depend on. This is the exact mechanism behind the "identity propagation matters for compliance, not just convenience" point from earlier guides — now you have the precise technical reason why.

---

## 7. OIC (Oracle Integration Cloud) Connection Security

- REST connections in OIC support **Basic Authentication** or **OAuth 2.0** as the security policy.
- OAuth grant types available in OIC connections:
  - **Client Credentials** — machine-to-machine, no human user context (system-to-system integration)
  - **Resource Owner Password Credentials** — token-based but tied to a stored user/password
  - **Authorization Code** — interactive, browser-redirect based, used when live user-context access is genuinely needed (common for SOAP adapters, which historically lag REST adapters on native identity propagation support)
  - **JWT User Assertion** — the true identity-propagation grant, same underlying mechanism as VBCS
- The identity domain (IDCS) acts as the **Authorization Server**; OIC acts as the **Resource Server**; the calling application is the **OAuth Client**.
- **OIC REST APIs cannot use OCI API Key/Signature authentication** — OAuth is mandatory for securing OIC endpoints, partly driven by OCI's broader MFA-for-login requirements not translating cleanly to API-key-based auth for this service.
- **Embedded SFTP server**: every OIC instance ships with an embedded SFTP server (commonly cited around 500GB free). Securing it:
  - **Authentication**: Basic Auth or SSH key-based auth for direct SFTP client access; OAuth is an option specifically for REST-based access instead.
  - **Access scoping**: per-user folders/directories, so one trading partner can't see another's files.
  - **Network restriction**: standard OIC network access controls (public vs. restricted) don't automatically apply to the embedded SFTP path — you separately restrict it by fronting it with an **OCI Load Balancer allow-list**, or by putting REST-based access behind an **API Gateway**.

---

## 8. FAW (Fusion Analytics Warehouse) — Brief Note

FAW rides on the same underlying **Fusion/Identity Domain security model** as the rest of the Oracle SaaS/PaaS estate — access is governed by the same federated identity and OAuth mechanisms described above, layered with **row-level/data-level security** so a user's FAW analytics view only ever shows data they're already authorized to see in the source Fusion application. The practical takeaway for an interview: **FAW access should never be more permissive than the underlying Fusion data access it's reporting on** — if that sync breaks (e.g., after an IAM change), a user can end up seeing analytics for data they can't actually open directly in the source app, which is exactly the "PaaS-layer access drifting out of sync with the underlying identity model" failure mode flagged in earlier guides.

---

## 9. Common Troubleshooting / Gotchas

1. **Certificate rotation breaking federation silently** — if the IdP rotates its SAML signing certificate and the SP side isn't updated with new metadata, assertions start failing signature validation. Always have a certificate-rotation runbook, not just an initial setup doc.
2. **Clock skew** — SAML assertions carry validity windows (`NotBefore`/`NotOnOrAfter`); if IdP and SP clocks drift too far apart, valid assertions get rejected as expired or not-yet-valid.
3. **Attribute/claim mapping mismatches** — a JIT or group-mapping configuration pointing at the wrong claim name silently fails to provision the right groups, producing a user who can log in but has zero effective access.
4. **Assuming User Assertion "just works" across domains** — it doesn't; different identity domains require explicit cross-domain OAuth Federation setup (and an Oracle SR), not just a config toggle.
5. **Falling back to Fixed Credential mid-chain "just to get it working"** — silently breaks identity propagation and the audit trail for that entire downstream chain, even if every other hop is correctly configured.
6. **SFTP treated as covered by OIC's general network access settings** — it isn't; it needs to be separately locked down via Load Balancer allow-listing or API Gateway.

---

## 10. Anti-Patterns

1. Using **Basic Authentication in production** OIC/VBCS connections instead of OAuth — fine for a quick POC, not for a real client environment.
2. Skipping **JIT group-sync verification** after go-live — a user provisioned correctly on day one can silently drift out of sync if group-mapping attributes aren't kept aligned with IdP-side changes.
3. Designing a multi-hop integration chain (VB → OIC → Fusion) without confirming **every single hop** is on User Assertion — one broken link degrades the whole chain's auditability.
4. Treating SSO setup as "done" after the first successful test login, without a **certificate-rotation and clock-sync monitoring plan**.

---

## 11. Worked Example — Client Federation Design (Acme-Corp, continuing the running scenario)

**Scenario**: Acme-Corp uses Azure AD (Entra ID) as their corporate IdP and wants SSO into their new OCI/Oracle PaaS estate, plus a VBCS app that needs to call OIC, which in turn calls Fusion Applications — all while preserving per-user auditability.

1. **Federation setup**: Export SP metadata from Acme's Premium identity domain → import into Azure AD as an enterprise application → export Azure AD's IdP metadata → import into the identity domain → map Azure AD security groups to `AcmeDevEngineers` / `AcmeProdSupport` (from Topic 2/3's group design).
2. **JIT provisioning enabled**: new Acme employees get an identity domain account automatically on first login, with group membership synced from a specific Azure AD group-membership claim on every login — no manual user-creation project needed.
3. **VBCS → OIC**: VBCS backend connection configured with **OAuth 2.0 User Assertion**, both services provisioned in the same identity domain, so the logged-in VBCS user's JWT flows straight through.
4. **OIC → Fusion Applications**: the OIC orchestration itself uses **User Assertion** onward to Fusion, preserving the same end-user identity for the entire chain.
5. **Result**: Data Safe / Activity Auditing on the Fusion side (Topic 1's guide) shows the *actual employee*, not a shared integration account — which is exactly what SOD/SOX auditors need to see (Topic 3's guide).

This worked example is a genuinely strong, complete answer if asked to "design SSO and identity propagation end to end for a new client."

---

## 12. Interview Question Bank

### Theory
- "What's the core difference between SAML and OIDC?" → *SAML is XML-based assertions, classic enterprise browser SSO; OIDC is JWT-based and built on OAuth 2.0, better suited to API-first/modern app architectures. Both solve the same underlying trust problem.*
- "What is Just-In-Time provisioning and why would you use it?" → *Automatic account (and group membership) creation on first successful SSO login, eliminating a separate manual user-provisioning project.*
- "What OAuth grant type actually propagates a real user's identity, and which ones don't?" → *User Assertion (JWT Bearer) does; Client Credentials never carries user identity (machine-to-machine only); ROPC and Authorization Code carry identity but through different mechanisms and trust models.*

### Practical / scenario
- "Design SSO for a new client using Azure AD as their corporate IdP." → Walk through the metadata exchange + group mapping + JIT sequence from Sections 2–3.
- "A VBCS app needs to call a Fusion API and preserve the calling user's identity — how do you configure it?" → OAuth 2.0 User Assertion, confirm both services share an identity domain, otherwise cross-domain OAuth Federation (with an Oracle SR) or accept the Fixed Credential trade-off.
- "How would you secure the OIC embedded SFTP server?" → Per-user folder scoping, SSH key or Basic Auth for direct SFTP, OAuth for REST-based access, and separately lock down network access via Load Balancer allow-list or API Gateway since general OIC network settings don't cover SFTP automatically.
- "SSO worked in testing but broke in production three months later — first thing you check?" → Certificate rotation on the IdP side not reflected in SP metadata, or clock skew between IdP and SP.

### Tricky / gotcha
- "If VBCS and the target service are in different identity domains, does User Assertion still work out of the box?" → *No — it requires the same identity domain; cross-domain requires explicit OAuth Federation setup and typically an Oracle Support SR.*
- "Does Client Credentials grant ever carry a real user's identity?" → *No — by design it's machine-to-machine only, with no human user context at all.*
- "If one hop in a multi-service chain falls back to a shared/Fixed Credential, what happens to the rest of the chain's audit trail?" → *That hop (and everything downstream of it, unless somehow re-established) loses per-user attribution — the audit trail shows the shared account instead of the real end user.*

---

## 13. Rapid-Fire Fact Sheet (final review, 60 seconds before the call)

- SAML = XML assertions, classic browser SSO. OIDC = JWT, built on OAuth 2.0, better for API-first architectures.
- Federation setup = **mutual metadata exchange** (SP metadata → IdP, IdP metadata → SP) + **group mapping**.
- **JIT provisioning**: creates (and can continuously re-sync group membership for) a user on first successful SSO — no manual pre-provisioning needed.
- OAuth grant types to know: **Client Credentials** (no identity, M2M only), **ROPC** (identity via stored credential), **Authorization Code** (interactive, produces refresh token), **User Assertion/JWT Bearer** (**true identity propagation**).
- **VBCS User Assertion requires same identity domain** as the target service — different domains need cross-domain OAuth Federation (Oracle SR required).
- Real chain: **VB → OIC → Fusion Apps**, all via User Assertion, preserves the real end user across every hop.
- **OIC REST APIs require OAuth** — cannot use OCI API Key/Signature auth.
- OIC embedded SFTP: Basic Auth/SSH for direct clients, OAuth for REST access, network locked down separately via Load Balancer allow-list or API Gateway.
- **Certificate rotation and clock skew** are the two most common real-world SSO breakage causes.
- A **Fixed Credential fallback anywhere in a chain kills identity propagation and audit attribution** for that hop onward — directly undermines SOD/SOX auditability.

---

*You now have everything needed to speak fluently and confidently on SSO, Federation, and Identity Propagation — including the exact Deloitte-relevant VBCS/OIC mechanics — in both interviews.*
