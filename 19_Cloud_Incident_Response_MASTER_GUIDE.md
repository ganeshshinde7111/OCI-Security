# Cloud Incident Response — Master Guide
### Role: Senior OCI Cloud Infrastructure Engineer / Senior OCI Security Engineer / Senior OCI Cloud Admin
*Verified against current documentation and industry practice — this is the single source you need for this topic.*

---

## 1. The IR Lifecycle Framework — NIST SP 800-61

The standard reference model, and the structure interviewers expect any IR answer to map onto: **Preparation → Detection & Analysis → Containment, Eradication & Recovery → Post-Incident Activity.**

**Interview-ready framing**: *"I structure every incident response answer around NIST 800-61's four phases — it's the shared vocabulary auditors, clients, and other security professionals all expect, and it maps cleanly onto specific OCI tooling at every phase."*

---

## 2. What's Genuinely Different About Cloud IR

- **Ephemeral resources**: a compromised container, function invocation, or autoscaled instance may simply not exist anymore by the time you investigate — evidence has to be captured **immediately** at detection, not "whenever convenient."
- **API-driven containment is a genuinely cloud-native lever with no clean physical-world analog**: beyond network isolation, you can instantly **revoke a principal's ability to act at all** — removing an instance from a dynamic group, disabling an API key, or tightening an IAM policy takes effect immediately and doesn't require touching the compromised resource itself. This is a distinctly cloud advantage over traditional on-prem IR.
- **Shared Responsibility Model boundaries** shift what you can even investigate — for a PaaS/SaaS OCI service, you may have log/audit visibility but not underlying infrastructure access, unlike full IaaS Compute where you control everything down to the boot volume.

---

## 3. Preparation

- **Documented playbooks** for the realistic scenario set (Section 9) — written *before* an incident, not improvised during one.
- **Pre-authorized "break glass" IR access**: a dedicated, tightly-scoped IAM group with the specific permissions an IR responder needs (NSG modification, Vault secret rotation, volume cloning) — provisioned and tested in advance, not requested mid-incident when speed matters most. This is the incident-response-specific application of the least-privilege group design from Topics 2–3.
- **Tooling readiness**: confirm Cloud Guard (Topic 6), the SIEM pipeline (Topic 10), and Data Safe alerting (Topic 9) are actually configured and tested *before* they're needed, not discovered to be misconfigured during a live incident.

---

## 4. Detection & Analysis

- **Primary OCI-native detection sources**, all covered in depth in earlier topics — a strong interview answer explicitly names which:
  - **Cloud Guard** (Topic 6) — Configuration/Activity/Threat problems, including Impossible Travel and Password Spraying detectors.
  - **SIEM pipeline** (Topic 10) — correlated Audit/Service/Custom logs, with prioritized alerting on IAM changes and failed privileged sign-ins.
  - **Data Safe Activity Auditing and SQL Firewall violations** (Topic 9) — for database-tier anomalies specifically.
- **Timeline reconstruction** relies heavily on **OCI Audit logs** (Topic 10) — every API call is recorded with the calling principal, making it possible to reconstruct exactly what a compromised identity did, in what order, across every service it touched.

---

## 5. Containment — The OCI-Specific Toolkit

### Network isolation — isolate, don't terminate
- The standard cloud IR principle applies directly: **isolate a compromised Compute instance rather than immediately terminating it**, to preserve running processes and in-memory state for forensic value.
- OCI mechanism: attach the instance's VNIC to a **restrictive Network Security Group (NSG)** with no outbound rules (and ingress limited only to a specific investigator IP if live access is still needed) — the direct OCI equivalent of the "isolation security group" pattern used across every major cloud.

### Credential/key containment — the distinctly cloud-native lever
- **Vault-backed containment** (Topic 8): immediately **rotate or revoke** any secret/key the compromised identity had access to — this is often faster and more complete than network isolation alone, since it cuts off access regardless of *where* the attacker is currently operating from.
- **IAM-based containment** (Topics 2–3): deactivate a compromised user's API signing key, force a Console password reset, and if the compromise involves an **instance/resource principal** specifically, remove the instance from its dynamic group or tighten the governing policy — instantly revoking that principal's ability to call OCI APIs at all, independent of any network-level control.
- **This dual containment model — network AND identity/API — is worth stating explicitly**: a sophisticated cloud IR answer contains an incident on *both* axes simultaneously, not just one.

---

## 6. Forensic Evidence Preservation — OCI-Specific Mechanics

- **Boot volume cloning**: `oci bv boot-volume create --source-boot-volume-id <OCID>` — clones the boot volume of a potentially-compromised instance **without disrupting the running instance**, since it's a point-in-time clone operation. If the instance is still running, wait for the first clone to complete before creating additional clones.
- **Block volume cloning**: the same pattern applies to any attached data volumes via `oci bv volume create` — critical because a **custom image only captures the boot volume**, not attached block volume data, so evidence preservation for a data volume needs its own explicit clone.
- **Evidence isolation pattern**: clones can be placed in a **separate, access-restricted compartment** (given the right permissions) — directly reusing Topic 1's compartment isolation model to create a dedicated "digital evidence" compartment that ordinary operational staff can't touch, preserving chain of custody.
- **Boot volumes are encrypted by default** — evidence preservation inherits this baseline protection automatically, without extra configuration.
- **Chain of custody**: document exactly when each clone/snapshot was taken, by whom, and under what IAM identity — the Audit log (Topic 10) itself becomes part of the evidentiary record, since it independently proves when the preservation action occurred.
- **Network forensics**: **VCN Flow Logs** provide the network-layer timeline (what talked to what, when) to complement the Audit log's API-call-layer timeline.

---

## 7. Eradication & Recovery — Rebuild From Clean IaC, Don't Clean In Place

- **The strongest, most sophisticated point to make in this whole topic**: once a resource is confirmed compromised, the correct recovery action is almost always to **terminate it and redeploy fresh from known-good Infrastructure as Code** (Topic 15's Terraform/Resource Manager content) — not to attempt to manually "clean" malware or unauthorized changes off a system that can no longer be fully trusted.
- This treats compromised infrastructure as **disposable/immutable** — a resource that was compromised once can never be proven 100% clean through in-place remediation; a fresh deploy from a version-controlled, known-good configuration provides a genuinely verifiable clean state instead.
- **Direct tie-in to Topic 15**: this is exactly why maintaining infrastructure as code isn't just an operational convenience — it's a real security control, because it's what makes "rebuild from scratch" a fast, low-friction recovery option instead of a multi-day rebuild-from-memory effort.

---

## 8. Post-Incident Activity

- **Blameless postmortem** — focus on process/control gaps, not individual blame, to maximize honest information sharing during the review.
- **Root cause analysis feeds directly back into the controls covered across this whole guide series**:
  - A missed detection → tune Cloud Guard detector recipes or add a Threat detector that wasn't previously enabled (Topic 6).
  - A resource that shouldn't have been publicly reachable → reconsider Security Zone assignment for that compartment (Topic 7).
  - Excessive standing access that widened the blast radius → feed into the next SOD/access review cycle (Topic 13).
  - A credential that lived too long before rotation → revisit Vault rotation cadence (Topic 8).
- **This closing-the-loop step is what actually distinguishes mature IR from a one-off firefight** — the incident should measurably improve the security posture it exposed, not just get resolved and forgotten.

---

## 9. Real Incident Scenario Playbooks

### Scenario 1 — Leaked API key (e.g., accidentally committed to a public repo)
1. **Contain**: immediately deactivate the specific API signing key (Topic 2); if it's a Vault-managed secret, rotate it (Topic 8).
2. **Analyze**: review Audit logs for every action taken under that key since it was likely exposed.
3. **Eradicate/Recover**: rebuild any resource the compromised key was used to create, from clean IaC (Section 7).
4. **Post-incident**: review why the key was in a position to leak — often a Section 8 "credential shouldn't have been embedded/exportable in the first place" finding tying back to Topic 8's key-delegate and secrets-management guidance.

### Scenario 2 — Compromised IAM/Console credentials
1. **Contain**: force password reset, revoke active sessions, deactivate associated API keys.
2. **Analyze**: full Audit log review of the principal's activity — specifically checking for any **new policy, group, or user created** by the compromised account, since a sophisticated attacker often tries to establish persistence via a new access path before being noticed.
3. **Eradicate/Recover**: remove any unauthorized access grants the attacker created, not just the original compromised credential.
4. **Post-incident**: assess whether MFA was enforced (Topic 2) — a very common root-cause finding.

### Scenario 3 — Compromised Compute instance (malware/cryptomining)
1. **Contain**: isolate via restrictive NSG (Section 5) rather than terminating immediately.
2. **Preserve evidence**: clone boot and block volumes into an isolated compartment (Section 6).
3. **Analyze**: check Cloud Guard Instance Security detector findings and any Vulnerability Scanning Service results (Topic 6) for the likely entry vector.
4. **Eradicate/Recover**: terminate the compromised instance, redeploy fresh from IaC (Section 7).
5. **Post-incident**: confirm whether Cloud Guard's Instance Security detector was even enabled beforehand (Topic 6) — a real gap if not.

### Scenario 4 — Suspected data exfiltration via Object Storage
1. **Contain**: check for any unexpectedly public bucket setting or an unauthorized **Pre-Authenticated Request (PAR)** URL that may have been generated, and revoke it immediately.
2. **Analyze**: review Object Storage access logs and the Audit trail for the access pattern and volume of data retrieved.
3. **Eradicate/Recover**: rotate any credential with access to the bucket; tighten the bucket's IAM policy/Security Zone assignment if it was in a standard (non-Security-Zone) compartment that should have been more restricted (Topic 7).
4. **Post-incident**: assess whether Data Safe's Sensitive Data Discovery (Topic 9) had already flagged this data as sensitive, and whether that finding had been acted on.

---

## 10. Multi-Cloud IR Coordination (Workstreet-Relevant, Topic 17 Tie-In)

- The inconsistent-logging-format and identity-fragmentation challenges from Topic 17 become acute specifically **during** an incident that might span multiple clouds — an attacker who pivots from a compromised AWS credential into an OCI resource (or vice versa) is genuinely hard to trace without centralized visibility.
- **The same two architectural fixes from Topic 17 are what make cross-cloud IR tractable at all**: a **unified SIEM** (Topic 10's pattern, extended across every cloud) for correlated timeline reconstruction, and a **unified identity front door** (Topic 14's pattern) so a single compromised human identity's blast radius across every connected cloud can be assessed and contained from one place, rather than chasing separate credentials per cloud.

---

## 11. Regulatory Notification Tie-In (Topic 18)

- Containment and eradication don't end an incident's obligations — **notification timelines are themselves a hard requirement** for many clients: **GDPR's 72-hour breach notification window** and **HIPAA's Breach Notification Rule** both start a clock the moment a qualifying breach is confirmed, independent of how quickly the technical response itself concludes.
- **A mature IR playbook explicitly includes a legal/compliance notification step**, not just technical containment — genuinely relevant for Workstreet given the GRC-consulting context from Topic 18.

---

## 12. Common Troubleshooting / Gotchas

1. **"We terminated the compromised instance immediately and now can't investigate root cause"** — the classic mistake; isolate first, preserve evidence via volume cloning, *then* terminate.
2. **"Our evidence volumes are sitting in the same compartment as production, accessible to the same people"** — undermines chain of custody; use a dedicated, access-restricted evidence compartment.
3. **"We rotated the leaked key but the attacker still has access"** — check whether they established a **secondary persistence mechanism** (a new policy, group, or user) during the compromise window — full Audit log review, not just addressing the original entry point.
4. **"We tried to clean the compromised instance and redeployed it, but we're not confident it's actually clean"** — exactly why rebuild-from-IaC is preferred over in-place remediation; a cleaned-in-place resource can never be as verifiably trustworthy as a fresh deploy from known-good code.

---

## 13. Anti-Patterns

1. **Terminating a compromised resource before preserving forensic evidence** — destroys the ability to determine root cause.
2. **Attempting in-place remediation ("cleaning") of a compromised resource** instead of rebuilding from clean IaC — never fully verifiable as trustworthy again.
3. **Containing only at the network layer** and forgetting the identity/API-level containment lever (dynamic group removal, key deactivation, Vault rotation) that's uniquely available in cloud environments.
4. **Treating post-incident review as a formality** rather than genuinely feeding findings back into Cloud Guard tuning, Security Zone assignment, or SOD review.
5. **Forgetting regulatory notification timelines** while focused purely on technical containment — a fast technical response doesn't excuse a missed 72-hour GDPR window.

---

## 14. Worked Example — Extending Acme-Corp

Continuing the running scenario: an Acme Compute instance in `Acme-Prod-AppTier` starts showing anomalous outbound traffic, flagged by a Cloud Guard Instance Security detector (Topic 6).

1. **Detect**: Cloud Guard problem fires; the SIEM pipeline (Topic 10) correlates it with unusual VCN Flow Log activity on the same instance.
2. **Contain**: the instance's VNIC is moved to a restrictive isolation NSG (no outbound); simultaneously, its dynamic group membership (Topic 2) is reviewed to confirm what OCI API access it had, and any Vault secrets it could reach (Topic 8) are rotated as a precaution — dual network *and* identity containment.
3. **Preserve**: boot and attached block volumes are cloned via `oci bv boot-volume create`/`oci bv volume create` into `Acme-Corp:Acme-Shared:Acme-Evidence`, a dedicated compartment with restricted access, before anything is torn down.
4. **Eradicate/Recover**: rather than attempting to clean the instance, it's terminated and a fresh instance is redeployed from Acme's existing Terraform module (Topic 15) — verifiably clean, not just presumed clean.
5. **Notify**: because the affected workload processes customer data, Acme's legal/compliance team is looped in immediately to assess the GDPR 72-hour notification clock (Topic 18), run in parallel with — not after — the technical response.
6. **Post-incident**: the review finds the Instance Security detector had only been enabled a week prior, and the root cause was an outdated package with a known CVE the Vulnerability Scanning Service had already flagged but nobody had actioned — feeding directly into a process fix for triaging VSS findings promptly going forward.

This composite example demonstrates the full IR lifecycle applied with genuine OCI-specific mechanics — dual-axis containment, proper evidence preservation, IaC-based recovery, and regulatory awareness — a strong answer if asked to "walk me through how you'd respond to a compromised production instance."

---

## 15. Interview Question Bank

### Theory
- "What are the four phases of NIST 800-61?" → *Preparation, Detection & Analysis, Containment/Eradication/Recovery, Post-Incident Activity.*
- "What's uniquely different about containment in a cloud environment vs. traditional on-prem IR?" → *API-driven identity/access revocation — you can instantly cut off a principal's ability to act via IAM/dynamic-group changes, independent of network isolation, with no clean physical-world equivalent.*
- "Why is rebuilding from IaC preferred over cleaning a compromised resource in place?" → *A resource that was compromised can never be fully verified clean through in-place remediation; a fresh deploy from known-good, version-controlled code provides a genuinely verifiable clean state.*

### Practical / scenario
- "Walk me through responding to a compromised production Compute instance." → Section 14's worked example — detect via Cloud Guard/SIEM, dual-axis contain (NSG isolation + identity/Vault rotation), preserve evidence via volume cloning into an isolated compartment, rebuild from IaC rather than clean in place, notify per regulatory timelines, close the loop in post-incident review.
- "How would you preserve forensic evidence for a compromised instance without destroying it?" → Isolate via NSG rather than terminating, then clone both boot and block volumes (`oci bv boot-volume create` / `oci bv volume create`) into a dedicated, access-restricted evidence compartment.
- "How do you handle a data breach's regulatory notification obligations alongside the technical response?" → Loop in legal/compliance immediately and in parallel with technical containment — GDPR's 72-hour clock and HIPAA's Breach Notification Rule don't wait for the technical investigation to finish.

### Tricky / gotcha
- "If you terminate a compromised instance immediately, what do you lose?" → *The ability to determine root cause — running processes and in-memory state are gone, and you lose the chance to clone volumes for forensic analysis before they're destroyed.*
- "Does rotating a leaked API key alone guarantee the attacker no longer has access?" → *No — check for secondary persistence (a new policy, group, or user the attacker may have created during the compromise window) via a full Audit log review, not just the original entry point.*
- "Is network isolation sufficient containment on its own?" → *Not necessarily — a sophisticated answer contains on both the network axis and the identity/API axis (key deactivation, dynamic group removal, Vault rotation) simultaneously.*

---

## 16. Rapid-Fire Fact Sheet (final review, 60 seconds before the call)

- **NIST 800-61 four phases**: Preparation → Detection & Analysis → Containment/Eradication/Recovery → Post-Incident Activity.
- **Cloud IR's unique lever**: API-driven identity/access revocation, independent of network isolation — a genuinely cloud-native containment axis.
- **Isolate, don't terminate** — preserve running state/evidence first (NSG-based network isolation).
- **Dual-axis containment**: network (NSG) **and** identity/credential (Vault rotation, API key deactivation, dynamic group removal) — do both, not just one.
- **Evidence preservation**: `oci bv boot-volume create` / `oci bv volume create` to clone volumes; place clones in a **dedicated, access-restricted evidence compartment**; boot volumes encrypted by default.
- **Rebuild from clean IaC (Topic 15), don't clean in place** — compromised infrastructure is disposable/immutable, never fully verifiably clean otherwise.
- **Detection sources**: Cloud Guard (Topic 6), SIEM pipeline (Topic 10), Data Safe alerts/SQL Firewall (Topic 9), Audit logs for timeline reconstruction.
- **Post-incident findings must feed back** into Cloud Guard tuning, Security Zone assignment, SOD review, and Vault rotation cadence — closing the loop is what defines mature IR.
- **Regulatory notification runs in parallel with technical response**: GDPR 72-hour window, HIPAA Breach Notification Rule (Topic 18).
- **Multi-cloud IR** depends on the same unified-SIEM and unified-identity fixes from Topic 17 — otherwise cross-cloud attacker pivoting is very hard to trace.

---

*You now have everything needed to speak fluently and confidently on cloud incident response — with genuine OCI-specific mechanics, not generic theory — in the Workstreet interview specifically.*
