# Segregation of Duties (SOD) & SOX Controls — Master Guide
### Role: Senior OCI Cloud Infrastructure Engineer / Senior OCI Security Engineer / Senior OCI Cloud Admin
*Verified against current Oracle documentation — this is the single source you need for this topic.*

---

## 1. SOX — The Regulatory Foundation

- **Sarbanes-Oxley Act (2002)**, enacted after the Enron/WorldCom accounting scandals, imposes personal accountability and control requirements on public companies' financial reporting.
- **Section 302**: CEO/CFO must **personally certify** the accuracy of financial reports.
- **Section 404**: management must **assess**, and an **independent auditor must attest to**, the effectiveness of **Internal Controls over Financial Reporting (ICFR)** — this is the section that actually drives the IAM/SOD/access-review work covered in this whole guide series.
- **COSO Framework** (the standard reference model auditors assess against) — **five components**: **Control Environment, Risk Assessment, Control Activities, Information & Communication, Monitoring Activities.**
- **ITGC (IT General Controls)** — the four classic domains a SOX IT audit tests, and the direct organizing structure for everything in Topics 1–12 of this series:
  1. **Access to Programs and Data** — logical access controls (exactly what IAM, SOD, Cloud Guard, Vault, and Data Safe cover).
  2. **Program Changes** — change management (dev → test → prod promotion, code review, approval workflow).
  3. **Program Development** — SDLC controls for new systems or major changes.
  4. **Computer Operations** — job scheduling, backup/recovery, incident management.

**Interview-ready framing**: *"Everything we've covered so far — IAM policies, dynamic groups, Cloud Guard, Vault, Data Safe — is really ITGC domain 1, Access to Programs and Data. SOD sits at the center of that domain specifically."*

---

## 2. Segregation of Duties — Core Theory

- **SOD** separates activities like **approving, recording, processing, and reconciling** so that no single person can both commit and conceal an error or fraudulent act.
- SOD policies express **incompatibilities** — they exert **both preventive and detective effects**: preventive by blocking the combined access from being granted in the first place; detective by surfacing it in a periodic review if it slips through.
- SOD conflicts are typically expressed as **constraints between role pairs**, not as a property of any single role in isolation.

---

## 3. Oracle Fusion's Role Hierarchy — The Foundation SOD Is Built On

This is the exact structure SOD policies are defined against — know it precisely, it's genuinely testable:

```
Abstract Role  (e.g., Employee, Manager — enterprise-wide, not job-specific)
     │
Job Role       (e.g., Accounts Payable Manager — "enterprise role")
     │  inherits
Duty Role      (e.g., Payables Invoice Processing Duty — "application role", app-specific)
     │  carries
Privilege      (the most granular entitlement — a specific action on a function/UI element)

Data Role      (cross-cutting: explicitly limits a Job/Abstract role's DATA access to a
                specific dimension, e.g., "Accounts Payable Manager: USA")
```

- **Job role = "enterprise role"**; **Duty role = "application role"** — these terms are used interchangeably in Oracle's own documentation, and knowing both names avoids confusion when reading different Oracle docs or talking to different consultants.
- **Function security** (page/button/screen/flow access) is defined via **function security policies** in **Authorization Policy Manager (APM)**, attached at the duty-role level.
- **Data security** (which actual data rows a role can read/update/delete/manage) is held **only by duty roles explicitly**, then optionally further restricted via a **Data Role**.
- **Critical best practice, stated directly in Oracle's own guidance**: *"Provision data roles, when available, and not the job or abstract roles the data roles inherit."* — i.e., always prefer granting the more tightly-scoped Data Role variant over the broader underlying Job Role, whenever one exists. This is a direct, concrete least-privilege principle specific to the Fusion role model.
- **`ORA_` prefix rule**: Oracle's own predefined/seeded roles use an `ORA_` prefix and **cannot be edited** — you cannot create a custom role using that reserved prefix either. This is the Fusion-wide version of the same "never modify OOTB roles, build your own" principle already flagged for FAW in Topic 11 — now confirmed as a platform-wide convention, not just an analytics-specific quirk.

---

## 4. How SOD Policies Are Actually Expressed

Oracle's SOD policies (managed through **AACG**, Section 5) express incompatibility in **three concrete forms**:

1. **Role vs. Role**: any privilege in Role A is incompatible with any privilege in Role B.
2. **Privilege vs. Role**: a specific Privilege X is incompatible with any privilege in Role B.
3. **Privilege vs. Privilege**: two specific privileges are directly incompatible with each other.

### Real, citable examples (worth having ready verbatim)
- *"No user should have access to Bank Account Management and Supplier Payments duties."*
- *"An SOD policy prevents a user from entitlement to create both payables invoices and payables payments."*

These are genuinely stronger, more specific answers than a generic "create vendor / approve payment" example — they show you've actually seen how Oracle expresses these constraints, not just the general concept.

---

## 5. AACG — Application Access Controls Governor

- **AACG** is the tool within Oracle's **Governance, Risk and Compliance Controls (GRCC)** suite used to **manage, remediate, and enforce** SOD.
- In AACG, SOD policies are technically called **"access control policies."**
- **Guided remediation simulation** — a genuinely strong, specific feature to cite: AACG lets you **simulate the exact effect of a role or entitlement change before it goes into production**, so you can see whether a proposed access grant would introduce a new SOD conflict *before* actually applying it — not just detect conflicts after the fact.
- Oracle Fusion Applications is **certified to integrate with AACG** specifically to ensure effective SOD — meaning this isn't a bolt-on third-party tool, it's Oracle's own certified GRC control layer for exactly this purpose.

---

## 6. Classic SOD Conflicts by Business Cycle

| Business cycle | Classic conflict pair |
|---|---|
| **Procure-to-Pay (P2P)** | Create/maintain supplier + approve payment; create purchase order + receive goods; create payables invoice + create payables payment (the exact Oracle-documented example from Section 4) |
| **Order-to-Cash (O2C)** | Create customer + write off receivable; create sales order + apply cash receipt |
| **Hire-to-Retire (HR/Payroll)** | Create/maintain employee record + process payroll payment; approve timesheet + approve own timesheet |
| **Treasury/Banking** | **Bank Account Management + Supplier Payments** (the other exact Oracle-documented example) |
| **IT/Systems layer** | Develop code + deploy to production (direct ITGC domain 2 concern, not domain 1 — a good distinction to draw if asked) |

---

## 7. Remediation Approaches

When a genuine SOD conflict is found, there are two standard paths — know when each applies:

1. **Remove the conflicting access** — the cleanest fix when the user doesn't actually need both sides of the conflict for their real job function. Often achieved by reassigning to a narrower Job Role or Data Role rather than the broad original grant (Section 3's "prefer Data Roles" principle applies directly here).
2. **Compensating control** — when removing access isn't practical (e.g., a small team where one person genuinely must perform both functions), document a **compensating control**: typically enhanced monitoring, mandatory dual review/approval on affected transactions, or a periodic detective review specifically targeting that user's activity in the conflicting area. This must be **explicitly documented** — an undocumented "we just trust them" is not an acceptable answer in a SOX audit.

---

## 8. What Auditors Actually Want to See (Audit Evidence)

- A **documented SOD conflict matrix** defining which role/privilege combinations are considered incompatible.
- Evidence the matrix was actually **run against real access grants** (an AACG report, or equivalent), not just a policy document sitting unused.
- **Remediation or compensating-control documentation** for every identified conflict — including sign-off from a control owner.
- **Periodic access review records** — who reviewed access, when, and what changed as a result.
- **Change management evidence** for role/policy modifications (ITGC domain 2) — who approved a change to a duty role or SOD policy, and when.

---

## 9. Cloud Infrastructure-Layer SOX Controls (the OCI-specific angle)

This is where the whole guide series ties together — SOD/SOX isn't just an application-layer (Fusion role) concern; it has a direct OCI infrastructure-layer analog:

- **Dev/Prod separation via compartments** (Topic 1) — the infrastructure-layer version of "develop code + deploy to production" segregation.
- **IAM policy change control** (Topic 3) — who can modify a policy is itself a SOD-relevant question; the `manage` verb requirement on policies specifically (not just `use`) is directly relevant here.
- **Identity propagation** (Topic 4) — without it, shared service-account activity can't be attributed to a real individual, which directly undermines SOD auditability at the infrastructure layer, exactly as flagged in that guide.
- **Data Safe's SOD support** (Topic 9) — Security Assessment and User Assessment directly surface access risk at the database layer, complementing AACG's application-layer view.
- **SCIM deprovisioning speed** (Topic 5) — a slow or JIT-only offboarding process is itself an ITGC finding (access provisioning/deprovisioning is explicitly one of the ITGC controls auditors test).

**Interview-ready synthesis**: *"SOD at the Fusion application layer, via AACG and the role hierarchy, is only half the picture — a SOX auditor also wants to see that the underlying OCI infrastructure has its own equivalent controls: compartment-based dev/prod separation, tightly scoped IAM policy management rights, real identity propagation so audit trails show actual individuals, and fast, reliable deprovisioning."*

---

## 10. Common Troubleshooting / Gotchas

1. **"We removed a user's conflicting Job Role but they still have the conflicting access"** — check whether they're also independently provisioned a **Data Role or Duty Role** carrying the same privilege through a different path in the hierarchy; role inheritance means conflicts can persist through more than one route.
2. **"Our compensating control documentation keeps getting flagged in audit"** — generic language ("we monitor this") is a common audit finding; compensating controls need to be **specific, evidenced, and tied to an actual control owner and cadence**.
3. **"A custom role we built still shows as an SOD conflict even though we thought we scoped it narrowly"** — verify it doesn't inherit a broader duty role somewhere in its hierarchy that reintroduces the conflicting privilege.
4. **"We tried to edit a seeded Oracle role to remove a duty and it won't save"** — expected; `ORA_`-prefixed roles are Oracle-owned and not editable — clone/build a custom role instead (same principle as Topic 11's FAW warning).

---

## 11. Anti-Patterns

1. **Granting the broader Job Role when a narrower Data Role variant already exists** — directly contradicts Oracle's own stated best practice.
2. **Treating SOD as purely an application-layer (Fusion role) concern** — missing the OCI infrastructure-layer analogs from Section 9 leaves a real ITGC gap.
3. **Using vague, undocumented "trust" as a compensating control** — won't survive a real SOX audit; needs specificity and evidence.
4. **Modifying seeded (`ORA_`-prefixed) roles directly** instead of building dedicated custom roles.
5. **Running the SOD conflict matrix once at go-live and never again** — SOD is a continuous control, not a one-time project checkbox; new roles, custom roles, and access changes all need to flow back through the matrix.
6. **Only detecting SOD conflicts after they're granted** — AACG's guided simulation capability exists specifically so conflicts can be caught *before* going to production; not using it wastes a genuinely strong preventive capability.

---

## 12. Worked Example — Extending Acme-Corp

Continuing the running scenario, applying SOD/SOX discipline to Acme's Fusion + OCI estate:

1. **Conflict matrix**: Acme's compliance team, supported by AACG, defines "Payables Invoice Processing Duty" and "Payables Payment Duty" as an incompatible pair — directly matching the exact Oracle-documented example.
2. **Prevention via simulation**: before promoting a new custom "AP Supervisor" role to production, Acme runs AACG's guided simulation and discovers it would inadvertently inherit both conflicting duties through a shared parent role — caught and fixed pre-deployment, not after.
3. **Remediation path chosen**: rather than removing access outright (the AP Supervisor genuinely needs invoice-processing visibility), Acme narrows the grant to a **Data Role** scoped to the AP Supervisor's specific business unit (Section 3's preference principle), and documents a **compensating control** — a monthly detective review of any payment the same individual both processed and approved, run by a separate compliance analyst.
4. **Infrastructure-layer tie-in**: at the OCI level, `Acme-Dev` and `Acme-Prod` compartments (Topic 1) enforce the infrastructure equivalent of SOD for "develop vs. deploy"; IAM policy changes affecting the AP Supervisor's underlying dynamic-group/service permissions require `manage`-level approval (Topic 3), logged to Acme's SIEM pipeline (Topic 10) for audit evidence.

This composite example demonstrates fluency across both the Fusion application-layer SOD mechanics (role hierarchy, AACG, remediation choice) and the OCI infrastructure-layer controls that complete the SOX picture — a strong answer if asked to "walk through how you'd ensure SOD compliance for a new client's Oracle Cloud environment end to end."

---

## 13. Interview Question Bank

### Theory
- "What are SOX Sections 302 and 404, in one sentence each?" → *302: CEO/CFO personally certify financial report accuracy. 404: management assesses, and an independent auditor attests to, the effectiveness of internal controls over financial reporting.*
- "Name the four ITGC domains." → *Access to Programs and Data, Program Changes, Program Development, Computer Operations.*
- "What are the three ways an Oracle SOD policy can express an incompatibility?" → *Role vs. role, privilege vs. role, privilege vs. privilege.*
- "What's the difference between a job role and a duty role in Oracle Fusion?" → *Job role ("enterprise role") describes a user's job function and spans applications; duty role ("application role") describes a specific task and is application-specific — job roles inherit duty roles.*

### Practical / scenario
- "How would you identify and remediate an SOD conflict for a client?" → Build/apply the conflict matrix via AACG → identify the conflicting pair → choose remove-access or documented compensating control (Section 7) → verify via simulation before redeploying.
- "A client wants to prevent SOD conflicts before they ever reach production — how?" → AACG's guided remediation simulation, evaluating a proposed role/entitlement change's effect before deployment.
- "How does SOD extend beyond the Fusion application layer into OCI infrastructure?" → Walk through Section 9's synthesis: compartment-based dev/prod separation, IAM policy management scoping, identity propagation for real audit attribution, and deprovisioning speed.

### Tricky / gotcha
- "If you remove a user's Job Role to fix an SOD conflict, is the conflict definitely gone?" → *Not necessarily — check whether a Data Role or other inherited path still carries the same conflicting privilege through a different branch of the role hierarchy.*
- "Can you edit an Oracle-seeded (`ORA_`-prefixed) role to remove a conflicting duty?" → *No — seeded roles can't be edited; build a dedicated custom role instead.*
- "Is 'we trust this employee' an acceptable compensating control for a SOX audit?" → *No — compensating controls need to be specific, evidenced, tied to a control owner, and run on a defined cadence.*
- "Should you provision the Job Role or the Data Role when both exist for the same access need?" → *The Data Role — Oracle's own guidance explicitly recommends provisioning data roles over the broader job/abstract roles they inherit, whenever a data role variant is available.*

---

## 14. Rapid-Fire Fact Sheet (final review, 60 seconds before the call)

- SOX **Section 302** = CEO/CFO certification. **Section 404** = management assessment + auditor attestation of ICFR.
- **COSO 5 components**: Control Environment, Risk Assessment, Control Activities, Information & Communication, Monitoring.
- **4 ITGC domains**: Access to Programs and Data, Program Changes, Program Development, Computer Operations.
- Oracle Fusion role hierarchy: **Abstract Role → Job Role → Duty Role → Privilege**, with **Data Role** cutting across to restrict data dimension.
- **Job role = "enterprise role"; Duty role = "application role"** — interchangeable terms in Oracle docs.
- **Prefer provisioning Data Roles over the broader Job/Abstract roles they inherit** — Oracle's own stated best practice.
- **`ORA_`-prefixed roles are Oracle-seeded and cannot be edited** — build custom roles instead.
- SOD incompatibilities expressed 3 ways: **role-role, privilege-role, privilege-privilege.**
- Real Oracle-documented SOD examples: **"Bank Account Management + Supplier Payments"**; **"create payables invoice + create payables payment."**
- **AACG (Application Access Controls Governor)**, part of the **GRCC suite**, manages/remediates/enforces SOD — includes **guided pre-production simulation.**
- Remediation = **remove access** or a **documented, specific compensating control** — vague "trust" doesn't pass audit.
- **SOD extends into OCI infrastructure**: compartment dev/prod separation (Topic 1), IAM policy `manage` scoping (Topic 3), identity propagation for real attribution (Topic 4), Data Safe assessments (Topic 9), fast SCIM deprovisioning (Topic 5).

---

*You now have everything needed to speak fluently and confidently on Segregation of Duties and SOX controls — from Fusion's exact role hierarchy and AACG mechanics to the OCI infrastructure-layer analogs — in both interviews, with particular strength for the Deloitte Cyber Risk role.*
