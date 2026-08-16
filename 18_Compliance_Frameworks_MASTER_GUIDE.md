# Compliance Frameworks — Master Guide
### Role: Senior OCI Cloud Infrastructure Engineer / Senior OCI Security Engineer / Senior OCI Cloud Admin
*Verified against current documentation and 2026 regulatory timelines — this is the single source you need for this topic.*

*This is the single most central topic for the Workstreet interview — their entire business model is compliance automation.*

---

## 1. SOC 2 — Deep Dive

- Developed by the **AICPA** (American Institute of Certified Public Accountants); applies to service organizations handling customer data.
- **Five Trust Services Criteria (TSC)**: **Security** (the only mandatory one — every SOC 2 audit includes it), **Availability, Processing Integrity, Confidentiality, Privacy**. Current standard: TSP Section 100, the **2017 criteria with Revised Points of Focus (2022)** — the 2022 revision updated *guidance*, not the criteria themselves; the five categories have been stable since 2017.
- **Control volume**: Security alone has **33 core requirements**; the other four criteria combined add **28 additional controls** — total control count in practice ranges **70–150** depending on how many criteria a company includes.
- **Critical, precise fact**: **there is no "SOC 2 certification."** The audit produces an **attestation report** — the auditor's opinion, issued by a **licensed CPA firm** — not a certificate. Confusing "certified" and "attested" language with a client is a real, avoidable credibility mistake.
- **Type I** = controls suitably *designed*, evaluated at a single point in time. **Type II** = controls *operating effectively*, evaluated over a defined period (typically **6–12 months**). Type II is the far more commonly requested/valuable report for enterprise sales.
- More commonly requested/recognized in **North America**.

---

## 2. ISO 27001 — Deep Dive

- International standard (ISO/IEC) defining requirements for an **Information Security Management System (ISMS)** — a broader, more formal management-system approach than SOC 2's criteria-based model.
- **Current version: ISO/IEC 27001:2022** — Annex A has **93 controls** (down from 114 in the prior 2013 version — a concrete, current-vs-prior fact worth citing).
- **Four control themes** (the 2022 reorganization): **Organizational, People, Physical, Technological.**
- Controls aren't all mandatory — organizations run a **formal risk assessment**, then document which controls apply (and justify any exclusions) in a **Statement of Applicability (SoA)**.
- **Certification process**: a genuine **two-stage audit** — **Stage 1** (readiness/preliminary ISMS review: documentation and scope) and **Stage 2** (comprehensive review testing whether implemented controls are actually effective). After certification: **annual surveillance audits**, plus full **recertification every 3 years**.
- **Results in an actual certificate** from an accredited certification body — the direct contrast with SOC 2's attestation-report-only model.
- More globally recognized (Europe, Asia); often the standard non-US enterprise customers specifically require contractually.

---

## 3. SOC 2 vs. ISO 27001 — Quick Comparison

| | SOC 2 | ISO 27001 |
|---|---|---|
| Output | **Attestation report** (auditor opinion) | **Certificate** |
| Issued by | Licensed CPA firm | Accredited certification body |
| Structure | 5 flexible Trust Services Criteria, tailor which apply | 93 mandatory-unless-justified Annex A controls, 4 themes |
| Recognition | Strongest in North America | Strongest internationally |
| Recurrence | Type II report re-issued periodically (commonly annually) | Annual surveillance + full recert every 3 years |

---

## 4. NIST 800-53 — The Federal "Master Catalog"

- The **"grandaddy" of federal frameworks** — a comprehensive catalog of security and privacy controls for federal information systems (excluding national security systems).
- **Massive scope**: **over 1,000 controls across 20 control families**, as of **Revision 5** — deliberately broad because it has to cover every kind of federal system regardless of function or data type.
- **No formal certification program of its own.** Compliance is validated through the **Risk Management Framework (RMF)**, defined in **NIST SP 800-37 Rev. 2** — a seven-step lifecycle culminating in an agency-issued **Authority to Operate (ATO)**. Cloud providers instead go through **FedRAMP** (Section 7), which is itself based on 800-53.

---

## 5. NIST 800-171 — CUI on Non-Federal Systems

- A **subset of NIST 800-53**, purpose-built to protect **Controlled Unclassified Information (CUI)** specifically when it lives on **non-federal** (contractor) networks.
- **110 controls** (Revision 2) — mandated for defense contractors via **DFARS 252.204-7012**.
- **NIST 800-172** defines **enhanced** security requirements building on top of 800-171, for higher-sensitivity CUI scenarios — currently a **Final Public Draft as of March 2026**, worth citing as a genuinely current, not-yet-finalized standard.

---

## 6. CMMC 2.0 — The Single Most Time-Sensitive Fact in This Whole Guide

**This is worth leading with in an interview if compliance timelines come up** — it's a live, current regulatory shift, not settled history:

- **CMMC (Cybersecurity Maturity Model Certification)** has **three levels**. **Level 2 maps directly to NIST 800-171 Rev 2's 110 requirements.** **Level 3 extends further via NIST 800-172.**
- Enforcement: **DFARS 252.204-7021** enforces CMMC certification itself, layered on top of **DFARS 252.204-7012**, which separately mandates NIST 800-171 compliance.
- **The DFARS final rule implementing CMMC took effect November 10, 2025** — this **ended nearly a decade** during which defense contractors could **self-attest** to 800-171 compliance with no external verification at all.
- **Phased rollout** (four phases): **Phase 1** (Nov 2025 – Nov 2026): self-assessments, at the Contracting Officer's discretion. **Phase 2** (beginning **November 10, 2026**): mandates **third-party C3PAO certification** for applicable CUI-handling contracts.
- **C3PAO** = Certified Third-Party Assessment Organization, accredited by the **Cyber AB**, performs Level 2 and 3 assessments; **Level 3 additionally requires a government-led assessment by DIBCAC** (Defense Industrial Base Cybersecurity Assessment Center).
- **Ongoing cadence**: formal reassessment every **3 years**, with an **annual self-affirmation** in between.
- **Real-world stakes, worth citing**: treating CMMC and 800-171 as loosely related rather than a direct verification-layered-on-a-standard relationship has already led to **False Claims Act exposure** for contractors — this is not an abstract compliance nicety, it's active legal/contractual risk once Phase 2 lands.

---

## 7. FedRAMP — Deep Dive

- **FedRAMP (Federal Risk and Authorization Management Program)** governs cloud services sold to federal agencies — built on a **tailored subset of NIST 800-53 controls**, mapped to three **impact levels: Low, Moderate, High**.
- Assessment performed by an accredited **3PAO** (Third-Party Assessment Organization); output is an **Authority to Operate (ATO)**, typically valid **3 years**, maintained via **annual assessment of a control subset** plus continuous monitoring in between.
- Two authorization paths: **Agency ATO** or **JAB (Joint Authorization Board)** authorization.
- **Legal foundation, worth citing precisely**: the **FedRAMP Authorization Act** and **OMB M-24-15** establish FedRAMP as the **government-wide standard** for cloud security authorization.
- **Critical, precise, client-facing fact**: **a SOC 2 report does NOT substitute for verified FedRAMP status** during federal procurement — a real and common misconception worth correcting proactively with a client evaluating whether their existing SOC 2 is "enough" to sell to a federal agency.

### FedRAMP 20x — the current modernization initiative (genuinely current, 2026-specific)
- FedRAMP is actively **shifting away from Rev5's prescriptive, control-by-control 800-53 model** toward an **outcome-based approach built on Key Security Indicators (KSIs)**, under an initiative called **FedRAMP 20x**.
- **As of current status**: FedRAMP 20x is in a **limited Phase 2 pilot** — the **Rev. 5-based authorization path remains the only active production process** for now. State this precisely: 20x is real and underway, but hasn't replaced the production process yet — overclaiming that 20x is already the standard path would be a stale/wrong answer.

### CMMC vs. FedRAMP — the relationship, precisely
- **Not competing frameworks — both trace back to NIST**, just via different paths: CMMC → 800-171 (→ 800-172 at Level 3); FedRAMP → 800-53 directly.
- **No automatic one-to-one reciprocity** between the two, even though CMMC conceptually "builds on" the same NIST foundation FedRAMP does.
- **Cloud services handling CUI must meet FedRAMP Moderate authorization (or an equivalency) under both frameworks** — a specific, practically important cross-reference for any client selling cloud services into the defense supply chain.

---

## 8. HIPAA — Brief

- **Privacy Rule** governs the use/disclosure of Protected Health Information (PHI); **Security Rule** specifically covers administrative, physical, and technical safeguards for **electronic** PHI (ePHI).
- **Covered Entities** (healthcare providers, health plans, clearinghouses) vs. **Business Associates** (vendors handling PHI on a covered entity's behalf) — any relationship between the two requires a **Business Associate Agreement (BAA)**.
- **Breach Notification Rule** requires timely notification of affected individuals (and sometimes HHS/media) following a qualifying breach.

---

## 9. GDPR — Brief

- EU regulation with **extraterritorial reach** — applies to any organization processing an EU resident's personal data, regardless of where the organization itself is based.
- Key principles: lawfulness/fairness/transparency, purpose limitation, data minimization, accuracy, storage limitation, integrity/confidentiality, accountability.
- **Data subject rights**: access, rectification, erasure ("right to be forgotten"), portability, restriction of processing, objection.
- A **Data Processing Agreement (DPA)** is required between a data controller and any processor; breach notification is required within **72 hours** of becoming aware of a qualifying breach.

---

## 10. Vanta & Automated Compliance — Workstreet's Actual Business Model

- **Vanta** (Workstreet's named top implementation partner) represents the modern shift from **point-in-time manual evidence gathering** to **continuous, automated compliance monitoring** — connecting to a client's actual systems (cloud infrastructure, HR platforms, code repositories, identity providers) via **read-only API integrations**, continuously pulling evidence and monitoring control status in near-real-time rather than a scramble of screenshots once a year.
- **Multi-framework evidence reuse**: a single connected evidence base commonly supports SOC 2, ISO 27001, HIPAA, and other frameworks simultaneously, since many underlying technical controls (access review, encryption status, logging enablement) satisfy requirements across several frameworks at once.
- **Direct OCI tie-in worth articulating**: a tool like Vanta needs a **tightly-scoped, read-only IAM policy grant** into a client's OCI tenancy (Topic 3's least-privilege philosophy applied to a third-party compliance tool specifically) to continuously pull **Cloud Guard findings** (Topic 6), **IAM configuration state** (Topics 2–3), and **logging enablement status** (Topic 10) as live, automated evidence — this is precisely the kind of practical, OCI-to-GRC-tool integration work this role would actually do at Workstreet.

---

## 11. Cross-Framework Evidence Reuse — The Real Practical Skill

- A well-implemented **SOC 2 program covers a large share of ISO 27001's Annex A controls already** — the underlying technical controls (access management, encryption, incident response, vendor management) overlap heavily even though the reporting format differs completely (attestation vs. certificate).
- **Practical implication for a consulting/delivery role**: don't treat each framework as a separate, from-scratch project — map a client's *existing* evidence (their Cloud Guard configuration, their Vault key management, Data Safe's compliance reports from Topic 9) against **every** framework they need simultaneously, rather than re-collecting the same underlying technical evidence multiple times in different formats.

---

## 12. Common Troubleshooting / Gotchas

1. **"The client thinks their SOC 2 report is enough to sell to a federal agency"** — correct this proactively; SOC 2 does not substitute for FedRAMP authorization.
2. **"The client says they're ISO 27001 certified but keeps calling their SOC 2 report a certification too"** — correct the terminology precisely; SOC 2 produces an attestation report, not a certificate — this distinction matters in contractual and marketing language.
3. **"A defense-contractor client assumes they can still self-attest to 800-171"** — outdated as of the November 10, 2025 DFARS rule; confirm which CMMC phase and level actually applies to their specific contracts.
4. **"The client is asking about FedRAMP 20x as if it's already the standard path"** — correct, current answer: it's in a limited Phase 2 pilot; the Rev. 5 process remains the only active production authorization path.

---

## 13. Anti-Patterns

1. **Treating each compliance framework as a fully separate project** instead of mapping shared underlying technical evidence across all of them simultaneously.
2. **Using "certified" and "attested" interchangeably** when discussing SOC 2 vs. ISO 27001 — a precision mistake that undermines credibility with a compliance-literate client.
3. **Assuming CMMC and FedRAMP have automatic reciprocity** because both trace back to NIST — they don't; equivalency has to be explicitly established, not assumed.
4. **Overstating FedRAMP 20x's current maturity** — it's a real, active initiative, but not yet the production authorization path.
5. **Granting a compliance automation tool (Vanta or similar) broader OCI IAM access than it actually needs** — the same least-privilege discipline from Topic 3 applies directly to third-party GRC tooling integrations, not just human users.

---

## 14. Worked Example — A Workstreet-Style Multi-Framework Client

A hypothetical Workstreet client: a healthtech startup selling to both commercial hospital systems and pursuing early conversations with a federal agency.

1. **Immediate need**: **SOC 2 Type II** (Security + Confidentiality + Privacy criteria) to close enterprise commercial deals — automated via Vanta connected read-only into their OCI tenancy, pulling Cloud Guard and IAM evidence continuously.
2. **Healthcare-specific**: **HIPAA** Security Rule safeguards layered on top, with **BAAs** executed with every vendor (including OCI itself, and Workstreet as their compliance delivery partner) touching PHI.
3. **Federal ambition, correctly scoped**: the team is advised explicitly that their SOC 2 report **won't** carry over to federal sales — a **FedRAMP** conversation (starting with impact-level scoping: likely Low or Moderate for their workload) is a separate, later-stage initiative, not a checkbox extension of what they already have.
4. **Evidence reuse**: the same underlying OCI technical controls (Vault-encrypted data, Cloud Guard posture, IAM least-privilege design) are mapped against SOC 2 and HIPAA simultaneously rather than re-documented from scratch for each — directly demonstrating Section 11's cross-framework efficiency principle.

This composite example demonstrates exactly the kind of framework-fluent, technically-grounded judgment Workstreet's delivery model depends on — knowing not just what each framework requires, but which ones a given client actually needs, in what order, and how much of the underlying technical evidence can be reused across them.

---

## 15. Interview Question Bank

### Theory
- "Does SOC 2 result in a certification?" → *No — an attestation report from a licensed CPA firm; ISO 27001 is the one that results in an actual certificate.*
- "How many controls are in ISO 27001:2022's Annex A, and how many themes are they organized into?" → *93 controls, across 4 themes: Organizational, People, Physical, Technological.*
- "What's the relationship between NIST 800-171 and NIST 800-53?" → *800-171 is a subset of 800-53, tailored specifically for protecting CUI on non-federal systems — 110 controls versus 800-53's 1,000+ across 20 families.*
- "Does a SOC 2 report satisfy FedRAMP requirements?" → *No — it does not substitute for verified FedRAMP authorization.*

### Practical / scenario
- "A defense-contractor client asks if they can still self-attest to NIST 800-171 compliance — what do you tell them?" → *That changed — the DFARS final rule implementing CMMC took effect November 10, 2025, ending self-attestation; confirm which CMMC phase and level applies to their specific contracts, especially given Phase 2's C3PAO requirement starting November 10, 2026.*
- "How would you scope a compliance automation tool's access into a client's OCI tenancy?" → Tightly-scoped, read-only IAM policy (Topic 3), pulling specifically from Cloud Guard, IAM configuration, and logging status — least privilege applied to the GRC tool itself, not just human users.
- "A client wants both SOC 2 and ISO 27001 — how do you approach the two projects?" → Map shared underlying technical evidence once, against both frameworks' specific reporting requirements, rather than treating them as two fully separate efforts.

### Tricky / gotcha
- "Is FedRAMP 20x now the standard authorization path?" → *No — it's in a limited Phase 2 pilot; the Rev. 5-based process remains the only active production path as of now.*
- "Does CMMC reciprocate automatically with FedRAMP since both trace back to NIST?" → *No — no automatic one-to-one reciprocity; equivalency has to be explicitly established, and cloud services handling CUI need FedRAMP Moderate authorization or equivalency under both.*
- "What's the practical difference between NIST 800-53 compliance and getting a FedRAMP ATO?" → *800-53 itself has no certification process — compliance is validated via the RMF process resulting in an agency ATO; FedRAMP is the cloud-specific authorization path built on a tailored subset of 800-53, assessed by a 3PAO.*

---

## 16. Rapid-Fire Fact Sheet (final review, 60 seconds before the call)

- **SOC 2**: AICPA, 5 TSC (Security mandatory + Availability/Processing Integrity/Confidentiality/Privacy), **attestation report** (not a certification), Type I (design, point-in-time) vs Type II (effectiveness, 6–12 months). Security = 33 core requirements; others add 28 more.
- **ISO 27001:2022**: **93 Annex A controls**, **4 themes** (Organizational, People, Physical, Technological), **Statement of Applicability**, 2-stage audit, **actual certificate**, annual surveillance + 3-year recert.
- **NIST 800-53**: 1,000+ controls, 20 families (Rev 5), no certification itself — **RMF → ATO**.
- **NIST 800-171**: subset of 800-53, **110 controls**, protects CUI on non-federal systems, mandated via **DFARS 252.204-7012**. **800-172** = enhanced tier, Final Public Draft as of March 2026.
- **CMMC 2.0**: **3 levels**; Level 2 = 800-171's 110 reqs; Level 3 = extends via 800-172. **DFARS 252.204-7021** enforces it. **Self-attestation ended Nov 10, 2025.** **Phase 2 (Nov 10, 2026)** = mandatory **C3PAO** (Cyber AB-accredited) third-party certification. Level 3 also needs **DIBCAC** government-led assessment. Reassessment every 3 years + annual self-affirmation.
- **FedRAMP**: based on tailored 800-53 subset, **Low/Moderate/High** impact levels, **3PAO**-assessed, **ATO** valid 3 years + annual subset assessment. **SOC 2 ≠ FedRAMP substitute.** **FedRAMP 20x** (KSI/outcome-based) = **limited Phase 2 pilot only**, Rev.5 remains the active production path.
- **CMMC and FedRAMP: no automatic reciprocity**; CUI-handling cloud services need **FedRAMP Moderate** (or equivalency) under both.
- **HIPAA**: Privacy Rule vs. Security Rule; Covered Entity vs. Business Associate; **BAA** required.
- **GDPR**: extraterritorial; **72-hour** breach notification; **DPA** required between controller/processor.
- **Vanta**: continuous, read-only API-based evidence collection, multi-framework reuse — needs tightly-scoped OCI IAM policy access, same least-privilege discipline as any other principal (Topic 3).

---

*You now have everything needed to speak fluently and confidently on compliance frameworks — including the most current, time-sensitive 2025–2026 regulatory developments — in the Workstreet interview specifically.*
