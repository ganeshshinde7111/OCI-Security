# Cloud Guard (CSPM) — Master Guide
### Role: Senior OCI Cloud Infrastructure Engineer / Senior OCI Security Engineer / Senior OCI Cloud Admin
*Verified against current Oracle documentation — this is the single source you need for this topic.*

---

## 1. What Cloud Guard Is

**Cloud Guard is OCI's native Cloud Security Posture Management (CSPM) service** — it continuously examines OCI resources for weak configurations and monitors user/operator activity for risky behavior, then can suggest, assist with, or automatically take corrective action. It's available across OCI tenancies at no additional charge for its core detectors.

Four building blocks make up the whole service, and every interview question maps back to one of them:

```
Target  →  Detector Recipe  →  (finds)  →  Problem  →  Responder Recipe  →  (acts on) →  Remediation / Notification
```

---

## 2. Targets — Defining Scope

- A **target** defines *what* Cloud Guard monitors — tied to a specific compartment **and all its child compartments**, until another target is encountered further down the tree.
- **Targets cannot overlap** — only a single target applies to any given compartment and its resources at one time. If you need an exception for a sub-branch, you create a *separate* target scoped to that sub-branch, and it takes over monitoring from that point down.
- A target can be the **entire tenancy** (a target placed at the root compartment) — and this is **required if you want Cloud Guard to monitor IAM policies specifically**, since policy resources live at the tenancy level.
- You must define **at least one target** when enabling Cloud Guard; you can add more later.
- **Exemption pattern**: to exclude a compartment from checks entirely, declare it as its own target but **don't attach any detector recipes to it** — this carves it out of the parent target's coverage without disabling Cloud Guard globally.

---

## 3. Detector Recipes — The Five Types

| Detector type | What it looks for | Required for a target? |
|---|---|---|
| **Configuration** | Resource configuration settings that could pose a risk (public bucket, wide security list, missing MFA, weak TLS/cipher on a load balancer) | **Yes — mandatory** |
| **Activity** | Actions/operations performed on resources (IAM policy changes, unusual admin actions) | **Yes — mandatory** |
| **Threat** | Subtle, building patterns of malicious activity — e.g., a "Rogue User" flagged via **Impossible Travel** or **Password Spraying** detection | Optional |
| **Container Security Config** | Governance rules for containerized workloads (e.g., OKE) — flags things like privileged containers or `hostIPC: true` in a pod spec | Optional |
| **Instance Security** | Runtime security for Compute virtual machines and bare metal hosts | Optional |

**Only Configuration and Activity detector recipes are mandatory when creating a target** — the other three are opt-in based on your workload mix (e.g., skip Container Security Config entirely if you're not running OKE).

### Real detector rule examples worth having ready
- Configuration: "Bucket is public," weak load balancer cipher suites/TLS < 1.2, IAM users/credentials created or discarded unexpectedly.
- Threat: Impossible Travel (same user authenticating from geographically incompatible locations in a short window), Password Spraying (many accounts, few passwords, low-and-slow pattern).
- Container Security Config: a pod running with `privileged: true` or `hostIPC: true`.

### Vulnerability Scanning Service (VSS) integration
Cloud Guard can surface **Vulnerability Scanning Service** findings (host scans, port scans, container image scans) as Configuration Detector problems — but only if the **VSS target compartment matches, or is a subcompartment of, the Cloud Guard target compartment**, and the relevant scanning detector rules are enabled (auto-enabled and locked in Oracle-managed recipes; must be manually enabled if you're using a custom/cloned recipe). Container Registry also auto-scans every pushed image against the CVE database by default, feeding the same ecosystem.

---

## 4. Reporting Region — A Frequently-Missed Architectural Detail

- You choose a **reporting region** when you first enable Cloud Guard — this is the single region where Cloud Guard **correlates and aggregates problems** across every region it monitors.
- **Create, Update, and Delete operations on Cloud Guard configuration can only be performed from the reporting region.** Read operations (viewing problems, browsing recipes) work from any region.
- **Notifications/Events integration only fires from the reporting region** — if you're expecting an event and nothing arrives, confirm you're looking at (and configured routing in) the correct region.
- The reporting region choice also supports **data sovereignty** requirements — relevant if a client has a regulatory requirement about where security telemetry is stored.
- **Practical constraint**: the reporting region is effectively fixed once set (Terraform explicitly disallows updating it in place) — switching it is a disruptive administrative action, not a routine config change, and switching does **not** carry forward existing problem/configuration history from the old reporting region.

---

## 5. Managed Lists

- **Managed lists** are allow-lists/deny-lists that certain detector rules reference to reduce false positives and align detection with organizational policy — e.g., a list of known-safe CIDR ranges that shouldn't trigger a "suspicious IP" finding.
- Both **Oracle-provided** and **customer-provided/edited** managed lists exist.
- **Governance caution**: an overly broad allow-list is a real risk — it doesn't just reduce noise, it can actively hide genuine problems from detection. Managed lists need their own periodic review, not "set and forget."

---

## 6. Responder Recipes — Automated & Manual Remediation

- A **responder** is the action Cloud Guard takes in reaction to a problem a detector identified. A **responder recipe** bundles multiple **responder rules**, each defining a specific action.
- **A responder recipe is technically optional on a target** — but skipping it has two real consequences worth knowing:
  1. **No automated remediation control** — without an attached (and enabled) responder rule, you lose the ability to auto-remediate; you can still fix problems manually regardless.
  2. **No Cloud Events emission** — to route Cloud Guard problems to the OCI Events service (for downstream automation/ticketing/SIEM routing), a responder recipe must be attached **and** its Cloud Event rule enabled (enabled by default when present).
- **Rule Trigger setting, per responder rule**: **"Execute automatically"** (true auto-remediation) vs. **"Ask me"** (detect and notify only, human approves the fix).
- **Some destructive actions are deliberately not automatable** even if you want them to be — e.g., rules like "Terminate Compute Instance" or "Rotate Vault Key" are commonly restricted to manual trigger only, since auto-executing a destructive action on a false positive could cause real damage. Know this as a specific, concrete "guardrails on the guardrails" example.
- **Required IAM policy**: enabling certain responders requires explicit IAM policy statements granting Cloud Guard's own service principal permission to actually perform the remediation action (e.g., to flip a bucket back to private, Cloud Guard's service principal needs `manage` rights on that bucket in that compartment) — this is a direct callback to Topic 3's `service '<name>'` subject pattern.

```
# Typical baseline policy enabling Cloud Guard to operate/remediate tenancy-wide
Allow service cloudguard to manage all-resources in tenancy
Allow service cloudguard to read compartments in tenancy
```
*(Exact required statements vary by which specific responders you enable — always cross-check the per-responder policy reference before enabling auto-remediation broadly.)*

---

## 7. Oracle-Managed vs. User-Managed Recipes — The Cloning Workflow

- **Oracle-managed recipes** ship by default and are kept current by Oracle, but you can only make **limited edits** directly: for detector recipes, just the *Conditional group specification* and, where applicable, an *Input setting*. You **cannot** disable individual rules or change their risk level directly on an Oracle-managed recipe.
- **To fully customize** (enable/disable specific rules, change a rule's risk level, add scoping conditions), you must **clone** the Oracle-managed recipe first — this produces a **user-managed** copy you have full control over.
- **Best practice, stated plainly by Oracle's own guidance**: clone both the detector recipe and the responder recipe before customizing, rather than trying to force changes onto the Oracle-managed original.
- **Precedence rule**: changes made at the **recipe level** apply globally to every target that uses that recipe — but changes made at the **target level** (via the `TargetDetectorRecipe`/`TargetResponderRecipe` object created when you attach a recipe to a target) **override** the recipe-level settings for that specific target. This lets you use one shared base recipe with per-target tuning on top.
- **Duplicate-problem avoidance**: if cloning results in two rules (original + clone) that would both fire for the same event, Cloud Guard creates a problem only for the **most recently modified** rule — you won't get double alerts from an overlapping original/clone pair.

---

## 8. Problems — Lifecycle & Attributes

- **Risk levels**: **Critical, High, Medium, Low, Minor** — five levels, not four; know the exact list.
- **Retention**: problems are kept for **90 days**, then automatically deleted.
- Each problem records: problem name, risk level, **detector type** (Activity / Configuration / Threat / Container Security Config / Instance Security), the affected resource, and the target it was detected under.
- Problems can be filtered by detector type, date range, and label (e.g., filtering to `Labels = VSS` to isolate Vulnerability Scanning-originated problems specifically).
- Problems can be resolved manually, resolved via an automated responder action, or dismissed (with justification) if determined to be a false positive or accepted risk.

---

## 9. Setup Workflow — Practical

### Console
1. Enable Cloud Guard, choosing a **reporting region**.
2. Select compartments to monitor (commonly the **root compartment**, for full tenancy coverage and IAM policy monitoring).
3. Attach the **Configuration** and **Activity** detector recipes (Oracle-managed to start).
4. Optionally attach Threat, Container Security Config, and Instance Security detector recipes based on workload.
5. Attach a responder recipe if you want automated remediation and/or Cloud Events routing.
6. **First scan runs within minutes; full tenancy coverage can take up to about an hour** — don't panic if results aren't complete immediately.

### CLI
```bash
# Enable Cloud Guard tenancy-wide with a chosen reporting region
oci cloud-guard configuration update \
  --compartment-id <tenancy_ocid> \
  --reporting-region "us-ashburn-1" \
  --status "ENABLED"

# Create a target scoped to the whole tenancy
oci cloud-guard target create \
  --compartment-id <tenancy_ocid> \
  --display-name "tenancy-wide-monitoring" \
  --target-resource-id <tenancy_ocid> \
  --target-resource-type "COMPARTMENT" \
  --target-detector-recipes '[{"detectorRecipeId": "<recipe_ocid>"}]'

# Attach an additional detector recipe to an existing target
oci cloud-guard target-detector-recipe create \
  --detector-recipe-id <detector_recipe_ocid> \
  --target-id <target_ocid>
```

### Terraform
```hcl
resource "oci_cloud_guard_cloud_guard_configuration" "tenancy_config" {
  compartment_id    = var.tenancy_ocid
  reporting_region  = "us-ashburn-1"   # cannot be changed in place after creation
  status            = "ENABLED"
}
```

---

## 10. Common Troubleshooting / Gotchas

1. **"I set up notifications but nothing fires"** — check you're operating in the **reporting region**; Events/Notifications integration only works from there.
2. **"I disabled a rule in the Oracle-managed recipe but it's still active"** — you can't disable individual rules directly on an Oracle-managed recipe; you have to clone it first.
3. **"Cloud Guard isn't monitoring my IAM policy changes"** — confirm a target exists at the **root compartment**; IAM/policy monitoring specifically requires this.
4. **"VSS findings aren't showing up in Cloud Guard"** — check that the Vulnerability Scanning target's compartment matches or is nested under the Cloud Guard target's compartment, and that the scanning-related detector rules are enabled.
5. **"Full coverage isn't showing yet"** — expected; initial full-tenancy coverage can take up to an hour after enabling.
6. **"Auto-remediation for a destructive action won't turn on"** — expected and by design for high-risk actions like instance termination or key rotation; these are commonly restricted to "Ask me" only.

---

## 11. Anti-Patterns

1. **Not putting a target at the root compartment** — misses IAM/policy-level monitoring entirely, a significant blind spot.
2. **Trying to edit Oracle-managed recipes directly instead of cloning** — you'll hit a wall on rule-level changes and risk-level adjustments; clone first.
3. **Turning on "Execute automatically" broadly without reviewing which responder rules are destructive** — some rules genuinely shouldn't be automated even if the toggle exists (though Oracle blocks the worst offenders from being automatable at all).
4. **Over-broad managed lists "to reduce noise"** — trades real detection coverage for a quieter dashboard; review allow-lists periodically.
5. **Assuming a compartment without an attached responder recipe means problems there can't be fixed** — they can always be remediated manually; a missing responder just means no *automation* for that target.
6. **Treating reporting region as a casual setting** — it's effectively fixed at enablement and switching is disruptive with no history carry-over.

---

## 12. Worked Example — Extending Acme-Corp

Continuing the running scenario from Topics 1–5:

```
Root                                     ← Cloud Guard target here (mandatory for IAM/policy monitoring)
 └── Acme-Corp
      ├── Acme-Prod                      ← separate target: stricter recipe, Instance Security enabled
      ├── Acme-Dev                       ← separate target: looser recipe, Threat detector only
      └── Acme-Shared
           └── Acme-Shared-Security       ← Vault, Cloud Guard's own baseline policy applies here too
```

- **Root target**: Configuration + Activity (mandatory baseline), catching tenancy-wide IAM/policy issues.
- **Acme-Prod target**: adds Instance Security and Threat detectors (Impossible Travel, Password Spraying matter most where real customer data lives); responder recipe cloned from Oracle-managed with **"Make Bucket Private" set to auto-remediate**, but **"Terminate Compute Instance" left on "Ask me"** — consistent with Oracle's own guardrail pattern.
- **Acme-Dev target**: lighter touch — Configuration + Activity only, notify-only responder recipe, since blast radius and compliance stakes are lower.
- **Because targets can't overlap**, `Acme-Prod` and `Acme-Dev` being separate targets is what allows this differentiated tuning in the first place — a single tenancy-wide target couldn't apply different rules to each.

This is a strong answer if asked to "design a Cloud Guard rollout for a new client with mixed Prod/Dev workloads" — it shows fluency in targets-not-overlapping, mandatory vs. optional detectors, and deliberate auto- vs. manual-remediation choices per environment.

---

## 13. Interview Question Bank

### Theory
- "What are the four core Cloud Guard building blocks?" → *Target → Detector Recipe → Problem → Responder Recipe.*
- "Which detector recipes are mandatory, and which are optional?" → *Configuration and Activity are mandatory for any target; Threat, Container Security Config, and Instance Security are optional.*
- "What are the five Cloud Guard risk levels?" → *Critical, High, Medium, Low, Minor.*
- "Can two targets overlap the same compartment?" → *No — targets can't overlap; only one target applies to a given compartment and its resources at a time.*

### Practical / scenario
- "How would you monitor IAM policy changes tenancy-wide?" → *Ensure a Cloud Guard target exists at the root compartment — this is required specifically for IAM/policy-level monitoring.*
- "You want to customize a rule's risk level in an Oracle-managed recipe — how?" → *Clone the recipe to create a user-managed copy first; you can't change rule-level settings like risk level directly on the Oracle-managed original.*
- "Design differentiated Cloud Guard coverage for Prod vs. Dev." → Two separate, non-overlapping targets, heavier detector/responder configuration on Prod, lighter on Dev (Section 12's worked example).
- "How do Cloud Guard problems get routed into a SIEM?" → Attach a responder recipe with the Cloud Event rule enabled → OCI Events service → downstream Function/Streaming/SIEM integration (ties back to Topic 1's Splunk pipeline).

### Tricky / gotcha
- "If I disable a responder recipe entirely, can problems still be fixed?" → *Yes — manually. Removing/disabling the responder only removes automation and Cloud Events routing, not the ability to remediate by hand.*
- "Can 'Terminate Compute Instance' be set to auto-execute?" → *No (or heavily restricted) — some genuinely destructive actions are deliberately kept to manual/"Ask me" trigger only, by design.*
- "Can you switch Cloud Guard's reporting region freely?" → *Not casually — it's effectively fixed after creation (Terraform disallows in-place update), and switching doesn't carry forward existing problem/config history.*
- "If a cloned rule and its Oracle-managed original would both fire on the same event, do you get two problems?" → *No — Cloud Guard creates a problem only for the most recently modified rule, avoiding duplicates.*

---

## 14. Rapid-Fire Fact Sheet (final review, 60 seconds before the call)

- Core chain: **Target → Detector Recipe → Problem → Responder Recipe.**
- **5 detector types**: Configuration, Activity (both **mandatory**), Threat, Container Security Config, Instance Security (all **optional**).
- **5 risk levels**: Critical, High, Medium, Low, Minor.
- **Targets cannot overlap**; root compartment target is **required to monitor IAM policies**.
- Exempt a compartment by making it its own target with **no detector recipes attached**.
- **Reporting region**: set at enablement, effectively fixed after; Create/Update/Delete only work from it; Notifications/Events only fire from it.
- **Managed lists** = allow/deny lists reducing false positives — review periodically, don't over-broaden.
- **Oracle-managed recipes**: limited direct edits only — **clone to fully customize** (enable/disable rules, change risk level).
- **Target-level settings override recipe-level settings** for that specific target.
- Responder rule trigger: **"Execute automatically"** vs **"Ask me"** — some destructive actions (instance termination, key rotation) are locked to manual.
- Responder recipe needed for **both** auto-remediation **and** Cloud Events routing (with the Cloud Event rule enabled).
- **Problems retained 90 days**, then auto-deleted.
- Certain responders need **explicit IAM policy** granting Cloud Guard's service principal remediation rights (`service cloudguard`).
- **First scan: minutes. Full tenancy coverage: up to ~1 hour.**

---

*You now have everything needed to speak fluently and confidently on Cloud Guard architecture, configuration, and operations in both interviews.*
