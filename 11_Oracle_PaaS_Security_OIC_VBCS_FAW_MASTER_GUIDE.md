# Oracle PaaS Security: OIC, VBCS, FAW — Master Guide
### Role: Senior OCI Cloud Infrastructure Engineer / Senior OCI Security Engineer / Senior OCI Cloud Admin
*Verified against current Oracle documentation — this is the single source you need for this topic.*

*Note: Topic 4 already covered SSO/identity propagation mechanics for these services in depth (OAuth grant types, VBCS User Assertion). This guide covers the broader security surface — roles, network architecture, and data-level access control — that complements, not repeats, Topic 4.*

---

## 1. OIC (Oracle Integration Cloud) — Roles

### The seven predefined OIC roles (know the complete list)

| Role | What it can do |
|---|---|
| **ServiceAdministrator** | Super user — manages/administers all provisioned features in the OIC instance |
| **ServiceDeveloper** | Builds artifacts — creates integrations, develops features |
| **ServiceMonitor** | View-only — instances, metrics, response times, success/failure tracking; **cannot change anything** |
| **ServiceDeployer** | Publishes developed artifacts — **notably not applicable to the Integrations feature specifically** (a real, specific carve-out worth knowing) |
| **ServiceUser** | Basic functional access — navigate to resource pages, view details, **run** integrations, but cannot edit/modify |
| **ServiceInvoker** | Narrowest role — invokes an integration flow via SOAP/REST API or scheduled trigger **only**; **cannot access the OIC UI or perform any administrative action at all** — this is exactly the role for a service account/external system calling pattern |
| **ServiceViewer** | More restrictive than Monitor — high-level visibility into the integration list without deep payload/activity-stream access |

- Multiple roles can be assigned to the same user or group.
- **ServiceInvoker directly maps to Topic 4's OAuth Client Credentials grant** — a machine-to-machine caller triggering an integration should be scoped to ServiceInvoker, not given broader UI-capable roles it will never use.

### How role assignment actually works in OIC Gen 3 (the important mental model)
```
User  →  OCI (Identity Domain) Group  →  IAM Policy  →  OIC Role  →  Access Granted
```
**OIC roles are not managed directly inside the OIC UI.** A user is added to an OCI group; an IAM policy assigns permissions to that group; OIC maps those permissions to its internal role model; the user gets the corresponding access the next time they log in. This is a direct, practical continuation of Topics 2 and 3 — OIC's entire access model is downstream of OCI IAM group/policy design, not a separate silo.

---

## 2. OIC — Network Security Architecture

### Private Endpoint (Gen 3) — outbound only, know this asymmetry precisely
- A **Private Endpoint** is a private IP address deployed inside a **customer-chosen VCN/subnet**, representing OIC's presence in that network.
- **It secures OUTBOUND traffic only** — OIC reaching *into* a private resource (a database, an API, an ERP system inside a VCN, or an external private resource reachable via Site-to-Site VPN, FastConnect, or Azure/GCP Interconnect).
- **It does NOT secure inbound traffic** — calls originating from *outside* OIC are a separate concern entirely (see Custom Endpoint / Access List below). This exact asymmetry is a strong, specific interview answer if asked "does a Private Endpoint protect inbound calls to OIC?"
- Private Endpoint replaced the older **OIC Connectivity Agent** pattern (a Java-based agent that had to be installed and maintained on a VM behind the customer's firewall in OIC Gen 2) — Gen 3's Private Endpoint removes that operational overhead entirely.
- **Network prerequisites that must all be true simultaneously** for a Private Endpoint to actually work — a favorite real-world troubleshooting scenario:
  - VCN **route tables** must have entries for the target.
  - VCN **Security Lists/NSGs** must allow the traffic — **in both directions**; a documented real incident involved an NSG allowing ingress but blocking egress on specific ports, causing intermittent failures until both directions were checked.
  - VCN **DNS Resolver** must be able to resolve the target FQDN.
  - An **IAM policy** must allow the private endpoint to manage resources in the compartment holding the subnet.

### Custom Endpoint — inbound only, different mechanism entirely
- Lets a customer use their **own DNS name** to access OIC — but **only for the Runtime layer**; design-time/development access always stays on Oracle's own DNS name.
- Requires the customer to **bring and manage their own SSL/TLS certificate** — typically via an **OCI Load Balancer** deployed in a VCN, holding the certificate for the custom domain and acting as an SSL/TLS proxy in front of OIC.
- **Custom Endpoint and Private Endpoint solve opposite-direction problems** — don't conflate them: Custom Endpoint = inbound, your DNS/cert; Private Endpoint = outbound, no DNS/cert involvement.

### Access (Allow) Lists
- OIC instances separately support an **IP allow-list**, configurable from the Console, restricting which source IPs can reach the instance at all.
- Access can also be restricted from the IaaS side by allowing only **specific VCNs** to connect through a **Service Gateway**.

### Why this matters to a client (concrete driver)
Real consulting engagements — explicitly cited in banking, healthcare, and government sectors — require integrations to avoid public internet exposure entirely to satisfy **GDPR, HIPAA, or internal security policy** (a direct callback to Topic 9's compliance framework content, now applied at the integration-network layer).

---

## 3. VBCS (Visual Builder Cloud Service) — Roles (a narrower subset than OIC)

**Not all seven OIC roles carry weight inside Visual Builder** — this is a genuinely strong, specific fact:

- **Roles with NO privileges in VBCS at all**: `ServiceMonitor`, `ServiceDeployer`, `ServiceEndUser`, `ServiceInvoker`, `ServiceViewer`.
- **Roles that actually matter in VBCS**: `ServiceAdministrator`, `ServiceDeveloper`, `ServiceUser`.
- **`ServiceUser` in VBCS specifically**: access is limited to staged/published applications — but this restriction is only *actively enforced* when the **ServiceAdministrator explicitly adjusts security settings** for the whole service instance to restrict runtime app access to ServiceUser-role holders. In other words, this is a deliberate admin toggle, not an always-on default — worth knowing precisely if asked "is ServiceUser access to runtime apps automatically restricted."

*(For VBCS's identity propagation to backend REST APIs via OAuth 2.0 User Assertion, see Topic 4 — that content isn't repeated here.)*

---

## 4. FAW / FDI (Fusion Analytics Warehouse, now rebranded Fusion Data Intelligence) — Data-Level Security

**Naming note worth stating out loud in an interview**: Oracle has rebranded FAW to **Oracle Fusion Data Intelligence (FDI)** — using the current name signals you're not working from stale material.

### The access model — three layers
```
Users  →  Groups  →  Application Roles (Duty Roles + Data Roles)  →  Objects & Row-Level Data
```
- Users are assigned to **Groups**; Groups inherit permissions from whichever **Duty Roles** and **Data Roles** are mapped to them — access is never granted directly to an individual user.
- **Duty roles** govern access to *functional objects* — subject areas, folders/attributes, front-end decks, KPIs, data visualization projects, classic dashboards/analyses.
- **Data roles** govern **row-level access to warehouse table data** — grouping users by a job function *plus* a specific data dimension (e.g., "invoices visible only for the user's own business unit").

### Row-level security setup — the real mechanics (Security Extensibility, since Release 21.R1.P2)
1. Build a **custom security data source** — a table encoding the actual security assignment rules per user.
2. Configure **session variables and initialization blocks** — these fire at login and pull the relevant dimension member values into the user's session, which is what actually restricts row-level access to facts/dimensions downstream.
3. Create **custom Application (Data) Roles** and map them to the appropriate groups/users.
4. In **Semantic Model Extensions**: create a branch, build an InitBlock tied to the session variable, and configure the custom Data Role by selecting which dimensions/facts it secures and the filter expression (based on the session variable).
5. Merge the branch to Main and publish — you can verify the result by inspecting the generated **Physical SQL** for a given user, which literally shows an added `OR` clause reflecting their specific row-level filter.

### Two critical, specific warnings (real interview-differentiator material)
- **Never reuse or modify out-of-the-box (OOTB) seeded data roles** for a custom security implementation — their behavior cannot be altered, and applying the functional-group construct to OOTB roles isn't supported. **Always build dedicated custom roles**, one per unique dimension-security combination.
- **Administrator-level roles bypass row-level restrictions entirely.** A real, documented scenario: a Line Manager data role correctly restricts a user to their direct reports' data — but if that same user is *also* granted an FAW/FDI Administrator-level role, the administrator access **overrides** the row-level restriction completely. This is exactly the kind of privilege-creep gotcha worth flagging proactively if asked to review an FAW security design.

### Additional security layers
- **Authentication/SSO**: leverages the same OCI IAM/Identity Domain federation model from Topic 4 — no separate identity system.
- **Encryption**: supports **Transparent Data Encryption (TDE)** for warehouse data at rest.
- **Data masking/redaction**: FAW/FDI has its own **built-in masking and redaction** capability for anonymizing sensitive data directly within analytics views, based on user role/privilege — a direct parallel to Data Safe's Data Masking (Topic 9), but implemented natively inside the analytics layer itself rather than at the source database.

---

## 5. Common Troubleshooting / Gotchas

1. **"My OIC integration can't reach a private database even with a Private Endpoint configured"** — check all four prerequisites together: route table entries, Security List/NSG rules **in both directions**, DNS resolution, and the IAM policy letting the private endpoint manage resources in that compartment.
2. **"Inbound calls to OIC still hit issues even with a Private Endpoint set up"** — expected; Private Endpoint is outbound-only. Inbound access is governed separately by Custom Endpoint / Access Lists.
3. **"A user with ServiceUser can see more in VBCS runtime apps than expected"** — the ServiceUser restriction to staged/published apps only takes effect once the ServiceAdministrator has explicitly enabled that restriction; it's not automatic.
4. **"Our custom FAW data role isn't restricting a specific user's data"** — check whether that user also holds an Administrator-level role, which silently overrides row-level security.
5. **"We modified an OOTB FAW data role and security behavior became inconsistent"** — expected; OOTB seeded roles aren't meant to be altered for custom implementations — build a dedicated custom role instead.

---

## 6. Anti-Patterns

1. **Granting a service-to-service integration caller a broad UI-capable OIC role** instead of the narrowly-scoped `ServiceInvoker` — unnecessary exposure for something that never touches the console.
2. **Assuming a Private Endpoint secures the whole integration's network posture** — it's outbound-only; inbound needs separate, deliberate design (Custom Endpoint + Access Lists).
3. **Copy-pasting/modifying an OOTB FAW data role** instead of building a dedicated custom role per Oracle's own explicit guidance.
4. **Granting FAW Administrator broadly "to be safe"** without realizing it silently bypasses every row-level security rule in the system.
5. **Treating VBCS's role model as identical to OIC's** — five of OIC's seven roles carry zero weight inside Visual Builder; designing VBCS access as if all seven apply leads to confusion about why certain roles "don't seem to do anything" there.

---

## 7. Worked Example — Extending Acme-Corp

Continuing the running scenario, Acme's Oracle PaaS estate:

1. **OIC roles**: Acme's integration developers get `ServiceDeveloper`; production support gets `ServiceMonitor`; a third-party payroll system calling an OIC-exposed REST endpoint gets a dedicated account scoped to `ServiceInvoker` only — no UI access, matching Topic 4's Client Credentials grant pattern for that same integration.
2. **OIC network security**: a **Private Endpoint** lets OIC reach Acme's on-prem HR database over an existing FastConnect connection (outbound); a **Custom Endpoint** with a Load-Balancer-fronted certificate gives Acme's partners a branded `integrations.acme.com` inbound URL for the runtime layer specifically.
3. **VBCS**: the customer-facing self-service portal restricts runtime access to `ServiceUser`-role holders only, with the ServiceAdministrator having explicitly enabled that restriction (Section 3) — not left on the (looser) default.
4. **FAW/FDI**: a custom Data Role restricts each regional sales manager to their own region's pipeline data via a session-variable-driven row filter; a periodic access review specifically checks that no sales manager has *also* been granted FAW Administrator, which would silently defeat the whole row-level design.

This composite example demonstrates fluency across all three services' distinct security models in one coherent client scenario — a strong answer if asked to "review or design the security posture for Acme's Oracle PaaS estate."

---

## 8. Interview Question Bank

### Theory
- "Name the seven OIC roles." → *ServiceAdministrator, ServiceDeveloper, ServiceMonitor, ServiceDeployer, ServiceUser, ServiceInvoker, ServiceViewer.*
- "Which OIC role is right for a machine-to-machine integration caller with no need for console access?" → *ServiceInvoker.*
- "Does an OIC Private Endpoint secure inbound or outbound traffic?" → *Outbound only — inbound is a separate concern (Custom Endpoint / Access Lists).*
- "Which OIC roles carry no privileges in VBCS?" → *ServiceMonitor, ServiceDeployer, ServiceEndUser, ServiceInvoker, ServiceViewer — only ServiceAdministrator, ServiceDeveloper, and ServiceUser matter there.*

### Practical / scenario
- "How does OIC role assignment actually work under the hood in Gen 3?" → *User → OCI Group → IAM Policy → OIC Role → Access — roles aren't managed directly inside the OIC UI.*
- "A client needs OIC to reach an on-prem database without exposing it publicly — how do you architect it?" → Private Endpoint inside the OIC VCN, with route table/Security List/DNS prerequisites and the necessary IAM policy, connected via FastConnect/VPN to the on-prem network.
- "Design row-level security in FAW so each business unit only sees its own data." → Walk through the five-step Security Extensibility process: custom security data source → session variables/init blocks → custom Data Roles → Semantic Model Extensions filter config → merge/publish and verify via generated Physical SQL.

### Tricky / gotcha
- "If a user has both a restrictive FAW Data Role and an Administrator role, what do they actually see?" → *Everything — Administrator-level access overrides/bypasses row-level security restrictions entirely.*
- "Can you modify an out-of-the-box FAW data role to fit a custom security need?" → *No — OOTB seeded roles can't have their behavior altered; always build a dedicated custom role instead.*
- "Is ServiceUser's restriction to staged/published apps automatic in VBCS?" → *No — it only takes effect once the ServiceAdministrator explicitly configures that restriction at the instance level.*
- "Does ServiceDeployer apply to the Integrations feature in OIC?" → *No — it's explicitly called out as not applicable there, even though it's a valid OIC role generally.*

---

## 9. Rapid-Fire Fact Sheet (final review, 60 seconds before the call)

- **7 OIC roles**: ServiceAdministrator (super user), ServiceDeveloper (builds), ServiceMonitor (view-only), ServiceDeployer (publishes, N/A for Integrations), ServiceUser (basic/run), ServiceInvoker (API/scheduled trigger only, no UI), ServiceViewer (high-level list view only).
- OIC Gen 3 role chain: **User → OCI Group → IAM Policy → OIC Role → Access.**
- **OIC Private Endpoint = outbound only.** **Custom Endpoint = inbound only**, runtime layer, customer's own DNS/cert via a fronting Load Balancer. Different mechanisms, opposite directions.
- Private Endpoint prerequisites: route tables, Security Lists/NSGs (**both directions**), DNS resolution, IAM policy.
- **VBCS meaningful roles**: only ServiceAdministrator, ServiceDeveloper, ServiceUser — the other four OIC roles have zero weight there.
- ServiceUser's VBCS runtime restriction is an **admin-configured toggle**, not automatic.
- **FAW is now FDI (Fusion Data Intelligence)** — use the current name.
- FAW/FDI model: **Users → Groups → Duty Roles (functional objects) + Data Roles (row-level)**.
- Row-level security: custom security table → session variables/init blocks → custom Data Roles → Semantic Model Extensions filter → merge/publish, verifiable via generated Physical SQL.
- **Never modify OOTB FAW data roles** — always build dedicated custom roles.
- **FAW/FDI Administrator role silently bypasses row-level security** — a real privilege-creep risk to flag in any access review.
- FAW/FDI also supports **TDE** (at-rest encryption) and its own **native data masking/redaction**.

---

*You now have everything needed to speak fluently and confidently on OIC, VBCS, and FAW/FDI security — roles, network architecture, and row-level data access — in both interviews, with particular strength for the Deloitte Oracle PaaS Security role.*
