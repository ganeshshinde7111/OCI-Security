# IAM Tooling Landscape: IDCS vs. SailPoint vs. Okta — Master Guide
### Role: Senior OCI Cloud Infrastructure Engineer / Senior OCI Security Engineer / Senior OCI Cloud Admin
*Verified against current documentation — this is the single source you need for this topic.*

---

## 1. The Three-Tool Landscape — A Positioning Framework First

Before the products, get the **mental model** right — this is what interviewers are really testing:

| Tool | Category | The question it answers |
|---|---|---|
| **OCI Identity Domains / IDCS** | Target-system IdP & directory (Topic 2) | "How does this specific Oracle environment authenticate users and receive provisioning?" |
| **SailPoint** | Identity Governance & Administration (IGA) | **"WHO should have WHAT access, and can we prove it?"** |
| **Okta** | Access Management (AM) | **"How does a user actually authenticate and get INTO systems?"** |

**Interview-ready one-liner**: *"SailPoint is the brain that decides and certifies who should have access to what; Okta is the front door that authenticates people into systems; OCI Identity Domains is one of the destinations both of those connect into — SailPoint provisions into it, Okta federates SSO into it."* This framing directly answers the Deloitte JD's implicit question about how the Oracle IAM team relates to the adjacent SailPoint and Okta teams on the same posting.

---

## 2. Where IDCS/Identity Domains Fits (Brief — Full Depth in Topic 2)

Already covered in depth in Topic 2 — the key point for *this* topic is simply: **Identity Domains is a destination/target system, not a governance or broad-access-management platform.** It receives SCIM provisioning (Topic 5) and SAML/OIDC federation (Topic 4) from upstream tools like SailPoint and Okta — it doesn't compete with them; it's what they connect *into*.

---

## 3. SailPoint — Identity Governance & Administration (IGA)

### Two product lines — know the current naming
| Product | What it is |
|---|---|
| **IdentityIQ (IIQ)** | Traditional, self-managed/on-premises enterprise IGA platform — deep customization, complex workflows, widely deployed in BFSI/regulated enterprises (notably the most widely deployed IAM platform in the Indian enterprise market as of 2026 per industry sources — directly relevant context for a Deloitte India-based role) |
| **Identity Security Cloud (ISC)** | SailPoint's **SaaS** platform — **formerly named IdentityNow (IDN)**; cloud-native, faster implementation, lower operational overhead, AI-driven identity intelligence |

**Naming note worth stating aloud**: if you hear "IdentityNow" in an older document, know that it's been rebranded to **Identity Security Cloud** — using the current name signals up-to-date knowledge.

### Core capabilities (both product lines)
- **Provisioning & deprovisioning**
- **Access request workflow** (self-service, delegated administration)
- **Certification campaigns** — the signature SailPoint mechanic (Section 4)
- **Birthright entitlement management** (baseline access automatically granted based on role/department at hire)
- **Role management / role mining**
- **Segregation of Duties (SoD)** analysis and violation detection (Section 5)
- **Identity lifecycle management** (joiner/mover/leaver automation)
- **Password management** (self-service, delegated, cross-application)

### Named components worth citing specifically
- **Lifecycle Manager**: self-service access requests + automated lifecycle events.
- **Compliance Manager**: automates certifications, policy management, and audit reporting through a unified governance framework.
- **IdentityAI**: rule-based machine learning using identity graph technology — powers "Predictive Identity" recommendations to help make more reliable, informed access decisions.

### Modular pricing model (a real, current architectural fact)
SailPoint's base platform covers core provisioning/certification/access-request capability; several genuinely important capabilities are **separately-licensed add-on modules**:
- **Access Risk Management** — SoD analysis, violation detection, remediation workflow.
- **Cloud Governance** — cloud workload identity, cloud entitlement management, cloud SoD reasoning.
- **Non-Employee Risk Management** — contractor/vendor/non-employee lifecycle governance.
- **PAM Integration modules** — connecting SailPoint to CyberArk, Delinea, BeyondTrust and similar privileged access management platforms.

**Why this matters in a consulting context**: a client's SailPoint deployment might genuinely lack SoD/cloud-governance capability simply because that module wasn't purchased — worth checking before assuming SailPoint automatically covers everything the brand name implies.

---

## 4. Certification Campaigns — The Direct Tie to Topic 13's Audit Evidence

- A **certification campaign** is SailPoint's structured periodic access review mechanic: **source/application owners examine the identities of resources they manage and certify that users have access only to what's permitted** — any lapse found during the campaign can have its access revoked directly from within the review.
- **This is exactly the "periodic access review records" audit evidence flagged in Topic 13, Section 8** — a certification campaign report is precisely the artifact a SOX auditor wants to see.
- Also supports certifying the **contents and membership of roles and groups** themselves, not just individual user access — catching role definition drift over time, not just user-level drift.

---

## 5. SailPoint's SoD Engine vs. Oracle's AACG (Topic 13) — How They Coexist

- SailPoint's **Access Risk Management** capability performs SoD violation detection and **can flag a potential SoD risk before access is even granted** — a preventive capability genuinely parallel to **AACG's guided remediation simulation** from Topic 13.
- **The practical difference**: AACG's SoD model is purpose-built around Oracle's own Job/Duty/Privilege/Data Role hierarchy specifically (Topic 13) — deep, Oracle-native. SailPoint's SoD engine works **across every connected application in the enterprise**, Oracle and non-Oracle alike, giving enterprise-wide SoD visibility that AACG alone can't provide.
- **Real architecture pattern**: many enterprises run **both** — AACG (or Oracle's Risk Management Cloud) for deep, Oracle-specific SOD/GRC control, and SailPoint for the enterprise-wide governance layer spanning every other application too, with SailPoint often treating the Oracle environment as one governed system among many rather than replacing AACG's Oracle-specific depth.

---

## 6. Okta — Access Management (AM), Now Expanding Into Governance Too

### Core product surface (current, 2026)
**Single Sign-On, Adaptive MFA, Universal Directory, Device Access, API Access Management, Secure Partner Access, Access Gateway** (for on-premises apps), **Privileged Access, Identity Security Posture Management, Identity Threat Protection, Lifecycle Management, Identity Governance (OIG), Workflows** (low-code automation/orchestration).

### Universal Directory
- A **centralized cloud directory** for all users and devices — unlimited integrations, unlimited user attributes/fields, cloud-based LDAP authentication support.
- This is Okta's own directory layer — conceptually the Okta-side equivalent of an OCI Identity Domain (Topic 2), but positioned as the *front-line* directory an enterprise federates everything else against.

### Okta Integration Network (OIN) — a genuinely strong number to cite
- **8,200+ pre-built connectors** covering SSO, SCIM provisioning, and API access — spanning cloud apps (Salesforce, Google Workspace, Slack, Zoom), on-premises apps (via Access Gateway on the Enterprise tier), and HR systems (Workday, SAP SuccessFactors, BambooHR).
- Most integrations configurable in minutes via **SAML or OIDC** — directly the same protocols covered in Topic 4.
- **Current-state fact worth citing (2026)**: the OIN now includes **dedicated connectors for AI agent platforms** (Boomi, DataRobot, Google Vertex AI) as part of **"Okta for AI Agents"** — reflecting the emerging industry category of **non-human/agentic identity** management, a genuinely current topic worth being aware of even briefly.

### Okta Identity Governance (OIG) — the historically-blurring boundary with SailPoint
- **OIG bundles Access Governance, Lifecycle Management, and Workflows** as an add-on — meaning **Okta has been actively expanding from pure Access Management into territory historically owned by SailPoint** (access reviews, certification campaigns).
- **Important nuance for a sophisticated answer**: as of recent analysis, Okta's core platform is still primarily strong at **configuring and authenticating** access — it has historically been noted as *not* deeply investigating identity behavior over time, correlating identity activity with endpoint/cloud signals, or driving automated response to identity abuse the way a dedicated ITDR (Identity Threat Detection & Response) capability would — though Okta's newer **Identity Threat Protection** product is a direct move to close exactly that gap. **The Okta-vs-SailPoint boundary has genuinely blurred over the last few years** — don't present them as strictly non-overlapping categories in an interview; a more accurate, current answer acknowledges the overlap and explains what still differentiates them (SailPoint's governance depth and Oracle-adjacent SOD sophistication vs. Okta's authentication breadth and connector catalog size).

---

## 7. How the Three Combine in a Real Enterprise Architecture

A common, realistic pattern (not an absolute rule — varies by client, but a strong default mental model):

```
SailPoint (governs WHO should have WHAT, runs certification campaigns, SoD analysis)
     │
     │  provisions via SCIM connectors (Topic 5)
     ▼
Okta Universal Directory (front-line authentication directory)
     │
     │  federates via SAML/OIDC (Topic 4)
     ▼
OCI Identity Domain (target Oracle environment — Topic 2)
     │
     │  JIT or direct SCIM provisioning (Topic 5) may also run in parallel,
     │  independent of the Okta hop, for Oracle-specific attribute needs
     ▼
Oracle SaaS/PaaS (OIC, VBCS, FAW — Topic 11) and OCI resources
```

**The key insight to articulate**: SailPoint's governance decision and Okta's authentication mechanism are **two separate concerns that both ultimately need to land in the same target system** — the OCI Identity Domain. A strong architectural answer explicitly separates *"who decided this person should have access"* (SailPoint) from *"how does this person actually prove who they are today"* (Okta) from *"where does the access actually get enforced"* (OCI Identity Domain + IAM policy, Topic 3).

---

## 8. Common Troubleshooting / Gotchas

1. **"A user was deprovisioned in SailPoint but still has SSO access"** — check the SCIM sync between SailPoint and the actual target directory (Okta Universal Directory or the OCI Identity Domain directly); a governance decision in SailPoint doesn't automatically mean the downstream system has processed it yet.
2. **"Client says they have SailPoint but SoD violations aren't being caught"** — check whether **Access Risk Management** (the SoD module) was actually licensed and configured — it's a separate add-on, not automatically included.
3. **"Okta's SSO works fine but we have no real access certification process"** — expected if the client is on Okta's base SSO/MFA tiers without the **Identity Governance (OIG)** add-on; that's a genuine capability gap, not a misconfiguration.
4. **"Why does this client have both SailPoint and Okta — isn't that redundant?"** — not necessarily; SailPoint's governance/certification/SoD depth and Okta's authentication breadth/connector catalog genuinely serve different primary purposes, even with some feature overlap in 2026.

---

## 9. Anti-Patterns

1. **Assuming SailPoint automatically includes SoD capability** — it's a separately licensed module (Access Risk Management); verify before designing around it.
2. **Presenting Okta and SailPoint as strictly non-overlapping** in an interview — a more current, sophisticated answer acknowledges Okta's expansion into governance (OIG) and explains the remaining real differentiators instead.
3. **Treating AACG and SailPoint's SoD engine as redundant/interchangeable** — AACG's Oracle-native depth and SailPoint's enterprise-wide breadth typically justify running both, not choosing one over the other.
4. **Forgetting that SailPoint's provisioning decision and the actual downstream sync are two separate steps** — a governance change isn't "done" until the SCIM sync to the target actually completes.

---

## 10. Worked Example — Extending Acme-Corp

Continuing the running scenario, layering the full IAM tooling stack onto Acme's environment:

1. **SailPoint (Identity Security Cloud)** governs Acme's workforce identity lifecycle — certification campaigns run quarterly across all connected systems, and **Access Risk Management** is licensed specifically to give Acme enterprise-wide SoD visibility beyond just their Oracle estate.
2. **Okta** is Acme's front-line authentication layer — Universal Directory holds the canonical workforce identity, federating via SAML into the OCI Identity Domain (Topic 4's exact federation sequence).
3. **SailPoint provisions into Okta** via SCIM as the primary sync target, while a **secondary, direct SCIM connector from SailPoint into the OCI Identity Domain** handles Oracle-specific attributes (e.g., a Fusion-specific job code) that don't naturally live in Okta's directory.
4. **AACG remains the deep, Oracle-native SoD engine** for Fusion-specific role conflicts (Topic 13), while SailPoint's Access Risk Management catches broader cross-application conflicts (e.g., a user with conflicting access spanning both Salesforce and Oracle Financials — something AACG alone would never see).
5. **Result**: a genuinely layered governance model — SailPoint decides and certifies, Okta authenticates, AACG enforces Oracle-specific SOD depth, and the OCI Identity Domain is where it all actually lands and gets enforced via IAM policy (Topic 3).

This composite example demonstrates fluency across the full third-party IAM tooling landscape *and* how it integrates with everything covered in Topics 1–13 — a strong answer if asked to "explain how SailPoint and Okta relate to the Oracle IAM work this role focuses on."

---

## 11. Interview Question Bank

### Theory
- "In one sentence, what's the difference between SailPoint and Okta?" → *SailPoint governs and certifies who should have access to what (IGA); Okta authenticates people into systems (Access Management) — though the two have increasingly overlapping governance features as of 2026.*
- "What's SailPoint's SaaS platform called today, and what was it called before?" → *Identity Security Cloud (ISC); formerly IdentityNow (IDN).*
- "What is a certification campaign?" → *A structured periodic access review where resource/app owners examine and certify (or revoke) user access — directly serves as SOX audit evidence for periodic access reviews.*

### Practical / scenario
- "How would you architect identity governance and authentication together for a new client using both SailPoint and Okta?" → Walk through Section 7's layered model — SailPoint governs/certifies, provisions via SCIM into Okta (and potentially directly into the OCI Identity Domain), Okta federates SSO via SAML/OIDC into the target Oracle environment.
- "A client has SailPoint but SoD violations still aren't being caught in their Oracle environment — what do you check?" → Whether the Access Risk Management module is actually licensed/configured, and whether AACG is also in place for Oracle-native depth, since SailPoint's SoD alone may not have the same Oracle role-hierarchy granularity.
- "Why might an enterprise run both AACG and SailPoint's SoD capability rather than just one?" → AACG gives deep, Oracle-role-hierarchy-native SOD; SailPoint gives enterprise-wide SoD visibility spanning every connected application, not just Oracle.

### Tricky / gotcha
- "Does every SailPoint deployment include SoD detection out of the box?" → *No — Access Risk Management is a separately licensed add-on module, not part of the base platform.*
- "Is Okta purely an authentication tool with no governance capability?" → *Not anymore — Okta Identity Governance (OIG) now bundles access reviews, certification campaigns, and lifecycle management, genuinely overlapping with SailPoint's traditional territory.*
- "If SailPoint revokes a user's access, is that access immediately gone in Okta and OCI?" → *Not necessarily instantaneous — it depends on the SCIM sync completing to each downstream target; the governance decision and the actual enforcement are two separate steps.*

---

## 12. Rapid-Fire Fact Sheet (final review, 60 seconds before the call)

- **Three-tool framework**: SailPoint = governs/certifies (IGA); Okta = authenticates (AM); OCI Identity Domain = target system both connect into.
- **SailPoint**: IdentityIQ (self-managed) vs. **Identity Security Cloud** (SaaS, **formerly IdentityNow**). Core: provisioning, access requests, **certification campaigns**, birthright access, role management, **SoD**, lifecycle, password management.
- **Certification campaigns = SOX periodic access review evidence** (direct Topic 13 tie-in).
- **SailPoint's SoD (Access Risk Management) is a separate licensed module**, not automatically included — parallels AACG's preventive simulation but works across the whole enterprise, not just Oracle.
- **Okta core products**: SSO, Adaptive MFA, Universal Directory, Device Access, API Access Management, Access Gateway, Privileged Access, Identity Threat Protection, Lifecycle Management, **Identity Governance (OIG)**, Workflows.
- **OIN = 8,200+ connectors**, including (2026) dedicated **AI agent identity connectors**.
- **Okta and SailPoint's feature sets increasingly overlap as of 2026** — don't present them as strictly separate categories.
- Real architecture pattern: **SailPoint provisions (SCIM) → Okta authenticates (SAML/OIDC) → OCI Identity Domain enforces (IAM policy)** — with SailPoint sometimes also provisioning directly into the Oracle domain in parallel for Oracle-specific attributes.
- **AACG (Oracle-native, deep) and SailPoint's SoD (enterprise-wide, broad) typically coexist**, not replace each other.

---

*You now have everything needed to speak fluently and confidently on the IAM tooling landscape — SailPoint, Okta, and how they relate to OCI Identity Domains — in both interviews, with particular relevance to the Deloitte team's adjacent SailPoint and Okta roles.*
