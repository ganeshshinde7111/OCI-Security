# SCIM Provisioning — Master Guide
### Role: Senior OCI Cloud Infrastructure Engineer / Senior OCI Security Engineer / Senior OCI Cloud Admin
*Verified against current Oracle documentation — this is the single source you need for this topic.*

---

## 1. SCIM Theory

**SCIM (System for Cross-domain Identity Management)** is an **IETF standard protocol** (RFC 7642, 7643, 7644) for automating user and group provisioning **across** identity systems — a REST API with a predefined JSON schema for common attributes (username, name, emails, group membership, active status).

- Purpose: eliminate manual, one-off user creation in every downstream system by giving identity systems a **common, standardized** way to create/update/deactivate accounts.
- Built on plain REST + JSON — `POST` to create, `GET` to search/read, `PATCH` (or `PUT`) to update, `DELETE` to remove.
- Every SCIM resource declares its **schema URN**, e.g. `urn:ietf:params:scim:schemas:core:2.0:User` — this is what makes SCIM interoperable: any SCIM-compliant client can talk to any SCIM-compliant service without custom integration work.
- SCIM and federation (SAML/OIDC) **solve different halves of the same problem**: federation handles *authentication* (proving who someone is at login time), SCIM handles *provisioning* (making sure the account and group membership already exist correctly, independent of any login event).

---

## 2. Two Directions — Critical Distinction

OCI Identity Domains can act as **either side** of a SCIM relationship, and interviewers often test whether you know which is which:

| Direction | What's happening | Example |
|---|---|---|
| **OCI as SCIM Service Provider (receiving)** | An external IdP pushes provisioning data **into** the OCI identity domain | Federated users from Okta or another Oracle Identity Cloud Service instance get provisioned into OCI via SCIM |
| **OCI as SCIM Client (sending)** | The OCI identity domain pushes provisioning data **out to** a downstream SaaS app | Identity domain provisions users into a third-party app (e.g., a security tool) via that app's SCIM endpoint, configured through **Integrated Applications** in the Console |

**One-liner for the interview**: *"SCIM isn't one-directional — the same identity domain can be a SCIM service provider for inbound federated-user provisioning, and a SCIM client pushing users out to downstream SaaS apps, often at the same time for different integrations."*

---

## 3. OCI Identity Domain SCIM REST API — Exact Mechanics

- Core endpoints: **`/admin/v1/Users`**, **`/admin/v1/Groups`**, plus **`/admin/v1/Apps`** (managing the app/connector definitions themselves — also SCIM-compliant).
- Authentication to the SCIM endpoint: a **Bearer access token**, typically obtained via the **OAuth 2.0 Client Credentials grant** — machine-to-machine, no human login involved (ties back to Topic 4's grant-type table: Client Credentials never carries user identity, which is exactly appropriate here since SCIM calls are system-to-system by design).
- Requests use `Content-Type: application/scim+json`.
- **Search/list operations paginate by default — commonly up to 50 users per page** — automation that assumes it gets everything in one call will silently miss records on any tenancy with more than a page's worth of users.
- Provisioned users get a real, unique **OCID** and can subsequently hold API keys and other service-specific credentials, exactly like any other user (Topic 2).

### Example: creating a user via the SCIM API
```json
POST /admin/v1/Users
Content-Type: application/scim+json
Authorization: Bearer <access_token>

{
  "schemas": ["urn:ietf:params:scim:schemas:core:2.0:User"],
  "name": { "givenName": "Jane", "familyName": "Doe" },
  "userName": "jane.doe@acme.com",
  "emails": [
    { "value": "jane.doe@acme.com", "type": "work", "primary": true }
  ]
}
```

### Example: creating a group (note the Oracle extension schema alongside the core one)
```json
POST /admin/v1/Groups
Content-Type: application/scim+json

{
  "displayName": "AcmeProdSupport",
  "schemas": [
    "urn:ietf:params:scim:schemas:core:2.0:Group",
    "urn:ietf:params:scim:schemas:oracle:idcs:extension:group:Group"
  ]
}
```

### Updating a user (PATCH, not a full replace)
```
PATCH /admin/v1/Users/<user_id>
Content-Type: application/scim+json
```
Using `PATCH` lets you change specific attributes (e.g., deactivate the account by setting `active: false`) without resending the entire user object — this is the standard mechanism for **deprovisioning**: flip `active` to `false` rather than deleting the record outright, preserving audit history.

---

## 4. The Full Provisioning Method Landscape

Beyond plain SCIM, Oracle Identity Domains support several provisioning mechanisms — know when each applies:

| Method | Best for |
|---|---|
| **SCIM** | Modern SaaS-to-SaaS or IdP-to-OCI provisioning where both sides speak SCIM natively |
| **Active Directory (AD) Bridge** | Syncing users/groups from an on-premises Microsoft AD instance — a purpose-built connector, not generic SCIM |
| **Provisioning Bridge** | On-premises apps that *aren't* AD (Oracle Internet Directory, OpenLDAP, Oracle E-Business Suite) |
| **Manual / bulk import** | Small environments, initial one-time loads, POC/sandbox scenarios |

### Active Directory Bridge — theory & practical
- A dedicated Oracle software connector that synchronizes users and groups **bidirectionally** between on-prem AD and the identity domain — creates, updates, and deletes in AD propagate into the identity domain automatically, keeping record state in sync on both sides.
- This is the right answer when a client's authoritative source is specifically Microsoft AD — don't reach for generic SCIM scripting when a purpose-built bridge already exists.

### Provisioning Bridge — theory & practical
- Links **non-AD on-premises directories/apps** (Oracle Internet Directory, OpenLDAP, Oracle E-Business Suite) to the identity domain.
- Technically works via **Identity Connector Framework (ICF) connectors** — the bridge polls the on-prem app for changes and synchronizes them into the identity domain, and can also push provisioning actions **out** to those apps (create, modify, deactivate, activate, remove — full lifecycle, not just read-sync).
- Requires installing a **client component inside the customer's own network** (Windows or a generic Java 8 + Bash-capable machine), because the on-prem app sits behind the customer's firewall and the identity domain can't reach it directly.
- Must be **explicitly enabled by Oracle** for the tenancy before use, and — tying back to Topic 2's domain type table — this is one of the enterprise features **not included in External User domains**, since it's built for workforce/employee scenarios, not consumer-facing populations.

---

## 5. App Gateway — Identity Propagation for Legacy Apps (Not SCIM, but Directly Related)

Worth understanding alongside SCIM because it solves the adjacent problem: **what do you do with an application too old to speak SAML, OIDC, or SCIM at all?**

- **App Gateway** is an **Nginx-based reverse proxy appliance** deployed inside the customer's own infrastructure (cloud, on-prem, or hybrid) — it sits in front of the legacy application.
- Flow: intercepts every HTTP request to the protected app → checks whether the user is already authenticated with the identity domain → if not, redirects to the identity domain's sign-in page → once authenticated, **adds HTTP header variables carrying the authenticated user's identity** → forwards the request to the legacy application, which trusts those headers.
- This is a **fundamentally different identity propagation mechanism than the OAuth/JWT approach from Topic 4** — App Gateway propagates identity via **trusted HTTP headers**, not a signed bearer token, because the legacy app itself has no concept of OAuth or SAML at all.
- Real-world targets: **PeopleSoft, EPM System, Oracle Analytics Server**, and similar legacy web UIs.
- Requires an **Oracle Apps Premium** (or higher) license tier — another concrete callback to Topic 2's domain-type feature table.
- Security-critical detail: the channel between App Gateway and the protected application **must itself be secured**, because if that internal link isn't trusted/protected, someone could inject forged identity headers directly and impersonate any user — App Gateway's entire security model depends on the app only being reachable *through* the gateway, never directly.

**Interview-ready contrast**: *"OAuth/JWT identity propagation (Topic 4) works when every hop understands OAuth. App Gateway solves the same underlying problem — carrying real user identity forward — for legacy apps that predate all of that, by doing it at the HTTP header level instead, with a reverse proxy taking on the trust boundary."*

---

## 6. SCIM vs. JIT Provisioning — Don't Confuse These

| | SCIM | JIT (Topic 4) |
|---|---|---|
| Trigger | Proactive/continuous — driven by changes in the source system, independent of any login | Reactive — happens **at the moment of first successful SSO login** |
| Typical timing | Scheduled sync, or real-time push on change | Only when the user actually logs in |
| Deprovisioning speed | As fast as the sync interval/push trigger | Can't deprovision faster than the next login attempt reveals a problem — **JIT alone doesn't proactively remove access when someone leaves** |

**This is a genuinely important nuance**: JIT is excellent for *onboarding* (frictionless account creation at first login) but weak for *offboarding* on its own, since it only reacts on login. **SCIM (or an AD/Provisioning Bridge) is what actually enforces timely deprovisioning**, because it syncs proactively from the authoritative source regardless of whether the terminated user ever tries to log in again. A mature design typically uses **both**: JIT for smooth onboarding, SCIM/bridge sync for reliable, timely offboarding.

---

## 7. Deprovisioning Speed — Why This Is the Metric Auditors Actually Test

- The real-world control test in a SOX/SOC 2 audit is rarely "can this person log in" — it's **"how long after termination did their access actually disappear."**
- Deprovisioning via SCIM/PATCH (setting `active: false`) should be near-real-time if the sync is event-driven from the HR/source-of-truth system, or bounded by a known, documented sync interval if scheduled.
- **Deactivating (not deleting) is the standard pattern** — it preserves the historical record for audit purposes while immediately cutting off access, which is exactly why `PATCH .../active=false` is the workhorse operation rather than a hard `DELETE`.

---

## 8. Common Anti-Patterns

1. **Relying on JIT alone and assuming offboarding is handled** — it isn't; JIT only fires on login, so a terminated user's access can linger indefinitely if nothing else revokes it.
2. **Hard-deleting users instead of deactivating** — destroys audit history that a SOX/SOC 2 review will specifically want to see.
3. **Assuming SCIM search returns everything in one call** — forgetting the ~50-record default pagination and silently processing an incomplete user list in automation.
4. **Reaching for generic SCIM scripting when a purpose-built AD Bridge or Provisioning Bridge already exists** — reinventing a wheel Oracle already ships, with worse reliability.
5. **Treating App Gateway's header-based trust model casually** — if the App Gateway-to-application channel isn't itself locked down, the entire identity propagation model can be defeated by header injection.
6. **Forgetting Provisioning Bridge / App Gateway require specific domain license tiers** — designing a solution around them for a client on a Free or External User domain that doesn't support those features.

---

## 9. Worked Example — Extending Acme-Corp

Continuing the running scenario: Acme-Corp has (a) a workforce identity domain federated with Azure AD (Topic 4), (b) a legacy on-premises PeopleSoft HR system, and (c) needs to push provisioned users into a third-party security tool.

1. **Inbound to OCI**: Azure AD federation handles authentication (Topic 4); **JIT** creates accounts on first login for smooth onboarding.
2. **Offboarding safety net**: since JIT alone won't catch terminations, Acme's HR system triggers **SCIM PATCH** calls (via their HR-to-IdP sync, or directly against `/admin/v1/Users`) to set `active: false` the moment someone is terminated in HR — closing the gap JIT leaves open.
3. **Legacy PeopleSoft access**: fronted by **App Gateway**, so PeopleSoft (which has no native SAML/OIDC support) still gets centralized identity domain authentication and header-based identity propagation, without needing PeopleSoft itself to change.
4. **Outbound to a third-party tool**: the identity domain acts as a **SCIM client**, configured via Integrated Applications with a **Client Credentials** OAuth grant, pushing user/group changes out to the vendor tool's own SCIM endpoint.

This is a strong, complete answer if asked to "design end-to-end identity lifecycle management for a client with a mix of modern and legacy systems" — it demonstrates fluency across JIT, SCIM, bridges, and App Gateway rather than treating them as interchangeable.

---

## 10. Interview Question Bank

### Theory
- "What problem does SCIM solve that federation/SSO doesn't?" → *Federation proves who someone is at login; SCIM proactively keeps the account and group membership itself correct and in sync, independent of any login event.*
- "Can an OCI identity domain be both a SCIM client and a SCIM service provider?" → *Yes — simultaneously, for different integrations (e.g., receiving federated users from Okta while pushing users out to a third-party SaaS tool).*
- "What's the difference between the AD Bridge and the Provisioning Bridge?" → *AD Bridge is purpose-built specifically for Microsoft Active Directory; Provisioning Bridge covers other on-prem directories/apps like Oracle Internet Directory, OpenLDAP, and E-Business Suite, via ICF connectors.*

### Practical / scenario
- "How would you ensure a terminated employee's access is revoked quickly, given SSO is JIT-based?" → *JIT alone won't catch it — pair it with SCIM-driven deprovisioning (PATCH active=false) triggered from the HR source of truth, not reliant on the user's next login attempt.*
- "A legacy app has no SAML/OIDC/SCIM support at all — how do you bring it into centralized identity management?" → *App Gateway — reverse proxy, header-based identity propagation, no changes required to the legacy app itself.*
- "Your automation script that lists all SCIM users seems to be missing some — why?" → *Default pagination (commonly ~50 per page) — the script likely isn't following the pagination and only processed the first page.*

### Tricky / gotcha
- "Does deleting a SCIM user via DELETE preserve audit history?" → *No — the standard pattern is PATCH to set `active: false`, not a hard delete, specifically to preserve the historical record.*
- "Is App Gateway's identity propagation the same mechanism as VBCS's OAuth User Assertion?" → *No — App Gateway propagates identity via trusted HTTP headers to legacy apps; User Assertion propagates identity via a signed JWT bearer token for OAuth-aware services. Different mechanisms for different generations of application.*
- "Can you use Provisioning Bridge or App Gateway on any identity domain type?" → *No — these are enterprise features tied to specific license tiers (e.g., Oracle Apps Premium and above); not available on Free or External User domains.*

---

## 11. Rapid-Fire Fact Sheet (final review, 60 seconds before the call)

- SCIM = IETF standard (RFC 7642/7643/7644), REST + JSON, schema-driven (`urn:ietf:params:scim:schemas:core:2.0:User`/`Group`).
- OCI identity domains can be **both** a SCIM service provider (receiving) and a SCIM client (sending) — often simultaneously, for different integrations.
- Core endpoints: `/admin/v1/Users`, `/admin/v1/Groups`, `/admin/v1/Apps`.
- Auth to SCIM endpoint: **OAuth 2.0 Client Credentials** bearer token — machine-to-machine, no human identity carried (correctly, per Topic 4's grant-type logic).
- Search/list operations **paginate by default (~50/page)** — don't assume one call returns everything.
- **Deprovisioning = PATCH `active:false`**, not a hard delete — preserves audit history.
- **JIT handles onboarding; it does NOT handle offboarding** — pair it with SCIM/bridge sync for real deprovisioning speed, which is the actual metric auditors test.
- **AD Bridge** = purpose-built for Microsoft AD. **Provisioning Bridge** = other on-prem apps (OID, OpenLDAP, E-Business Suite) via ICF connectors, requires a client installed inside the customer's network.
- **App Gateway** = reverse proxy for legacy apps with zero SAML/OIDC/SCIM support; propagates identity via **HTTP headers**, not JWT — a different mechanism from Topic 4's OAuth-based propagation.
- Provisioning Bridge and App Gateway both require **specific license tiers** (Oracle Apps Premium+) and are **not available on Free or External User domains**.

---

*You now have everything needed to speak fluently and confidently on SCIM Provisioning — including how it fits alongside JIT, AD Bridge, Provisioning Bridge, and App Gateway — in both interviews.*
