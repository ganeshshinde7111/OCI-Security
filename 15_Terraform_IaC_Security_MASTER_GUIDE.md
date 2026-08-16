# Infrastructure as Code: Terraform for Security — Master Guide
### Role: Senior OCI Cloud Infrastructure Engineer / Senior OCI Security Engineer / Senior OCI Cloud Admin
*Verified against current Oracle documentation — this is the single source you need for this topic.*

---

## 1. Two Ways to Run Terraform Against OCI — Know Both

| | Self-managed Terraform CLI | OCI Resource Manager (ORM) |
|---|---|---|
| State file | You build and secure your own backend (typically Object Storage + locking) | **Automatically managed and stored by Resource Manager** — no backend setup needed |
| Drift detection | Manual discipline — you have to remember to run `terraform plan` periodically | **First-class, on-demand "Check Drift" action** built into the stack |
| Cost | Free (open source), but you own your CI/CD runner infrastructure | **Free** — no charge for stacks, jobs, state management, or drift detection; you only pay for the OCI resources actually provisioned |
| Access control | Whatever your CI/CD platform enforces | **Fully integrated with OCI IAM** — stack operations are governed by compartment/policy, same model as everything else (Topics 1, 3) |
| Audit trail | Whatever your CI/CD platform logs | Captured automatically by the **OCI Audit service** (Topic 1/10) |

**Interview-ready framing**: *"Both are legitimate — plain Terraform CLI gives more toolchain flexibility if a client already has a mature CI/CD pipeline; Resource Manager is the stronger default recommendation when a client wants state security, drift detection, and IAM-governed access control without having to build and secure that infrastructure themselves."*

---

## 2. OCI Resource Manager — Core Concepts

- **Resource Manager is Oracle's managed Terraform-as-a-Service.** The core object is a **stack**: a collection of Terraform configuration files (`.tf`), their variables, the state file, and full execution history, all bundled together.
- **Only one job can run on a given stack at a time** — plan/apply/destroy jobs are serialized per stack, a specific operational constraint worth knowing (prevents concurrent conflicting operations on the same infrastructure).
- **Job types**: **Plan, Apply, Destroy, Import State, and Drift Detection** — each job's logs and outputs are preserved in the stack's job history, giving a full audit trail of every operation ever run against that stack.
- **Currently supports Terraform 1.x**, kept updated regularly by Oracle — if you cite an old version number (like 0.14) in an interview, that's a stale answer; the current baseline is the 1.x line.

### Stack creation sources (know all four — genuinely useful for consulting engagements)
1. **ZIP file** upload.
2. **Object Storage** reference.
3. **Git repository** — both **GitLab and GitHub** are supported configuration source providers (GitHub support was a later addition, worth knowing as a current-state fact).
4. **Generated from an existing compartment scan** or directly from a resource-creation page — **this is the brownfield/import path**, letting you generate a starting Terraform configuration from resources that already exist rather than writing everything from scratch.

---

## 3. Drift Detection — A Genuine ORM Differentiator

- With plain Terraform CLI, catching drift requires **remembering to run `terraform plan`** periodically against the live environment — an entirely manual discipline.
- **ORM makes this an explicit, first-class action**: the stack detail page has a dedicated **"Check Drift"** option under Terraform Actions, comparing the actual deployed state of resources against the stack's Terraform state **on demand**.
- **CLI equivalent**: `oci resource-manager stack detect-drift --stack-id <stack_OCID>`.
- **Documented causes of drift** worth citing specifically: a team member manually adding a tag or changing a resource via the **Console**, running **CLI commands outside of Resource Manager**, or a resource simply **failing/changing state on its own**.
- **Security relevance**: drift detection is one of your strongest tools for catching exactly the kind of out-of-band manual change that undermines a policy-as-code security baseline (Section 6) — someone manually loosening a security list rule "just for a quick test" is precisely what a drift report surfaces.

---

## 4. State File Security

- The **Terraform state file** (`.tfstate`, JSON format) maps your configuration to real deployed resources and their metadata — and **can contain sensitive values** depending on which resource attributes Terraform tracks (this is a well-known general Terraform risk, not OCI-specific, but directly relevant to a security review).
- **With self-managed Terraform**: you're responsible for the state backend's own security — encryption at rest (ideally Vault-backed customer-managed keys, Topic 8), tightly scoped IAM policy on who can read/write the state (Topic 3), and a locking mechanism to prevent concurrent corruption.
- **With Resource Manager**: **state files are automatically generated, stored, and locked by the service** — removing an entire category of "did we secure our own Terraform backend correctly" risk from the client's plate. This is a genuinely strong point to make if recommending ORM over a self-managed backend for a client without mature existing Terraform tooling.
- **Since Terraform 0.14+, plan output has more careful handling of sensitive values** — marking variables as `sensitive = true` in your configuration prevents their values from being echoed in plan/apply output logs, which matters directly for anything pulling a Vault secret into a resource argument.

---

## 5. Secrets in Terraform — Never Hardcode

- **Never write a plaintext secret directly into a `.tf` file or a `.tfvars` file** — this is the single most common real-world Terraform security mistake, and it also means the secret ends up embedded in the state file *and* likely in source control history.
- **Correct pattern**: pull the actual secret value at plan/apply time using a **data source against OCI Vault** (Topic 8), so the secret never lives in your configuration files — only a reference (the secret's OCID) does.
```hcl
# Reference the secret by OCID — the actual value is fetched at apply time, never stored in the .tf file
data "oci_secrets_secretbundle" "db_password" {
  secret_id = var.db_password_secret_ocid
}

resource "oci_database_autonomous_database" "example" {
  # ...
  admin_password = data.oci_secrets_secretbundle.db_password.secret_bundle_content[0].content
}
```
- Mark any variable carrying sensitive material as `sensitive = true` so it's redacted from CLI/plan output.
- This is the direct Terraform-layer implementation of the "never embed long-lived credentials" philosophy running through Topics 2 and 8.

---

## 6. Policy-as-Code / Landing Zone Module Pattern

- A **reusable baseline module** enforces a consistent security posture (mandatory logging enabled, a Cloud Guard target attached, no public buckets, MFA-required IAM policy) across every new compartment/environment a client stands up — instead of manually re-implementing the baseline each time and inevitably drifting between environments.
- Parameterize the module per environment/client (compartment name, contact email for notifications, environment tier) rather than copy-pasting and hand-editing a new version each time.
- This is exactly the mechanism that operationalizes everything from **Topic 1** (compartment structure), **Topic 6** (Cloud Guard targets/recipes), and **Topic 7** (Security Zone assignment) as code, rather than as one-off manual Console configuration per client.

```hcl
module "acme_prod_baseline" {
  source              = "./modules/security-baseline"
  compartment_id      = oci_identity_compartment.acme_prod.id
  enable_cloud_guard  = true
  security_zone_recipe = "maximum-security"
  notification_email  = "secops@acme.com"
}
```

---

## 7. CI/CD Gating for Security-Sensitive Changes

- **`plan` runs on every pull request** for visibility — every reviewer can see exactly what would change before anything is applied.
- **`apply` is gated behind explicit approval** for anything touching IAM policy, Vault, or production compartments — a direct implementation of the change-management ITGC control from **Topic 13** (Program Changes domain).
- With **Resource Manager specifically**, this gating is reinforced by **OCI IAM policy on the stack itself** (Section 8) — not just whatever your external CI/CD tool enforces — giving a second, independently-controlled layer of approval.

---

## 8. IAM Policy for Resource Manager Itself

Stacks are OCI resources like any other — they live in a compartment and are governed by IAM policy (Topic 3), meaning "who can run `apply` against production infrastructure" is itself a policy decision, not just a CI/CD pipeline permission.

```
# Broad stack management for a platform team
Allow group PlatformEngineers to manage orm-stacks in compartment Acme-Corp:Acme-Shared

# Narrower: allow running plan/read jobs without allowing apply/destroy
Allow group Reviewers to read orm-stacks in compartment Acme-Corp:Acme-Prod
Allow group Reviewers to read orm-jobs in compartment Acme-Corp:Acme-Prod
```
*(Exact resource-type names for Resource Manager should be verified against the current IAM policy reference at implementation time — the pattern of scoping `manage` vs. `read` per group is the durable, transferable concept to demonstrate.)*

---

## 9. Common Troubleshooting / Gotchas

1. **"Our drift report shows changes we didn't make in Terraform"** — check the documented causes first: a manual Console change, a CLI command run outside Resource Manager, or a resource that changed/failed state on its own.
2. **"Two people tried to apply the same stack at once and one failed"** — expected; **only one job runs per stack at a time**, by design, to prevent concurrent conflicting operations.
3. **"A secret value showed up in our plan output logs"** — the corresponding variable likely wasn't marked `sensitive = true`, or the secret was hardcoded directly instead of pulled via a Vault data source.
4. **"We want to bring an existing, manually-built environment under Terraform management"** — use the **compartment-scan-based configuration generation** (or the CLI/API **Import State** job) rather than trying to hand-write a matching configuration from scratch.

---

## 10. Anti-Patterns

1. **Hardcoding secrets in `.tf`/`.tfvars` files** instead of referencing them via a Vault data source — leaks the value into both source control history and the state file.
2. **Building and securing a custom Terraform state backend from scratch** when Resource Manager already provides this at no additional cost — reasonable only when there's a specific toolchain requirement Resource Manager can't meet.
3. **Skipping drift detection entirely** and only relying on the next scheduled `apply` to "fix" whatever changed — misses the actual point, which is *detecting* unauthorized changes promptly, not just eventually reconciling them.
4. **Copy-pasting a security baseline into each new environment's configuration** instead of using a shared, versioned module — guarantees drift between environments over time as one copy gets updated and others don't.
5. **Letting CI/CD tooling be the only gate on IAM/production changes** without also scoping OCI IAM policy on the stack itself — loses the independent, defense-in-depth layer Resource Manager's IAM integration provides.

---

## 11. Worked Example — Extending Acme-Corp

Continuing the running scenario:

1. **Platform choice**: Acme uses **OCI Resource Manager** rather than self-managed Terraform — no existing mature CI/CD Terraform tooling, so ORM's automatic state management and built-in drift detection are a clear win.
2. **Landing zone module**: the `security-baseline` module (Section 6) is applied to every new client-facing compartment under `Acme-Corp`, enforcing Cloud Guard targets (Topic 6), Security Zone assignment where appropriate (Topic 7), and mandatory logging (Topic 10) consistently.
3. **Secrets**: the Autonomous Database admin password is never in a `.tf` file — it's generated and stored in **Vault** (Topic 8), referenced via a `data "oci_secrets_secretbundle"` block at apply time.
4. **Brownfield onboarding**: for an existing client compartment that predates Acme's Terraform adoption, the team uses **compartment-scan-based configuration generation** to bring it under management without manually rewriting every resource by hand.
5. **Governance**: `PlatformEngineers` hold `manage` rights on stacks in the shared compartment; a separate `Reviewers` group can `read` stacks and job history for visibility without being able to trigger an `apply` — IAM-enforced, independent of whatever the CI/CD pipeline itself gates.
6. **Ongoing drift monitoring**: a weekly **Check Drift** run against production stacks catches any manual Console changes before they become invisible, undocumented deviations from the security baseline.

This composite example demonstrates the full IaC-for-security story — platform choice, reusable baseline modules, proper secrets handling, brownfield onboarding, and layered access governance — a strong answer if asked to "design how you'd bring a new or existing client's OCI environment under Infrastructure as Code."

---

## 12. Interview Question Bank

### Theory
- "What's the difference between running Terraform yourself vs. using OCI Resource Manager?" → *Self-managed CLI requires you to build and secure your own state backend and remember to check for drift manually; Resource Manager automatically manages state, offers on-demand drift detection, and is free beyond the resources it provisions, with IAM-integrated access control.*
- "How do you avoid hardcoding secrets in Terraform?" → *Reference them via a Vault data source at apply time, and mark the corresponding variable `sensitive = true` so it's redacted from plan/apply output.*
- "What causes drift, according to Oracle's own documentation?" → *Manual changes in the Console, CLI commands run outside Resource Manager, or a resource failing/changing state independently.*

### Practical / scenario
- "How would you bring an existing, manually-built OCI environment under Terraform management?" → Use compartment-scan-based configuration generation, or the Import State job type, rather than hand-writing configuration from scratch.
- "Design a reusable security baseline for every new client compartment." → Walk through Section 6's landing zone module pattern — Cloud Guard target, Security Zone assignment, mandatory logging, all parameterized and versioned.
- "How would you gate IAM-policy-changing Terraform applies specifically?" → CI/CD approval gating on the pipeline side, reinforced independently by OCI IAM policy scoping on the stack itself (Section 8) — defense in depth, not reliance on a single control.

### Tricky / gotcha
- "Can two people apply the same Resource Manager stack simultaneously?" → *No — only one job runs per stack at a time, by design.*
- "Does marking a Terraform variable `sensitive = true` remove it from the state file too?" → *No — it only redacts it from CLI/plan output; the state file itself may still contain the value, which is exactly why state file security (encryption, tightly scoped access) matters independently.*
- "If a client wants to migrate from local Terraform CLI usage to Resource Manager, what's the relevant job type?" → *Import State — it sets a provided Terraform state file as the stack's current state, specifically designed for this migration scenario.*

---

## 13. Rapid-Fire Fact Sheet (final review, 60 seconds before the call)

- **Resource Manager (ORM) = free**, managed Terraform-as-a-Service; **stack** = config files + variables + state + job history.
- **Only one job per stack at a time** (plan/apply/destroy serialized).
- **Job types**: Plan, Apply, Destroy, **Import State** (migrate existing local state in), **Drift Detection**.
- **Currently supports Terraform 1.x**, updated regularly.
- Stack sources: **ZIP, Object Storage, Git (GitHub + GitLab), or compartment-scan/resource-page generation** (the brownfield path).
- **Drift Detection is an on-demand, first-class action** (`Check Drift` / `oci resource-manager stack detect-drift`) — not automatic/continuous. Causes: manual Console changes, out-of-band CLI, resource failure.
- **State file is automatically managed/locked by Resource Manager** — no self-built backend needed; self-managed Terraform requires you to secure this yourself.
- **Never hardcode secrets** — pull via a **Vault data source** (`data "oci_secrets_secretbundle"`), mark variables `sensitive = true` (redacts plan output only, **not** the state file itself).
- **Landing zone/baseline modules** operationalize compartments (Topic 1), Cloud Guard (Topic 6), and Security Zones (Topic 7) as versioned, reusable code.
- **CI/CD gating + independent OCI IAM policy on the stack itself** = defense in depth for IAM/production changes.
- Resource Manager is **fully OCI-IAM-integrated and Audit-logged** — stack access control and history follow the same governance model as everything else in this series.

---

*You now have everything needed to speak fluently and confidently on Terraform and OCI Resource Manager for security-focused Infrastructure as Code — in both interviews.*
