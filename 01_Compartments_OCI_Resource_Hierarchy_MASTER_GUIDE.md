# OCI Compartments & Resource Hierarchy — Master Guide
### Role: Senior OCI Cloud Infrastructure Engineer / Senior OCI Security Engineer / Senior OCI Cloud Admin
*Verified against current Oracle documentation — this is the single source you need for this topic.*

---

## 1. What a Compartment Actually Is

A **compartment** is a logical, administrative container for organizing and isolating cloud resources within an OCI tenancy. It is **not** a network boundary, a data center, or a physical construct — it exists purely at the IAM/governance layer.

**Mental model**: think of your tenancy as a building. Compartments are rooms — not walls that block network traffic, but administrative boundaries that determine who can see, manage, and be billed for what's inside each room.

**Hard fact to internalize**: a virtual machine in Compartment A can still talk over the network to a database in Compartment B if the *network* configuration (VCN, security lists/NSGs, routing) allows it. Compartments control **who can administer** a resource via IAM policy — they do **not** control network reachability. This is one of the most common misconceptions and a favorite interview trap.

---

## 2. Where Compartments Sit in the Resource Hierarchy

```
Tenancy (Root Compartment)
 └── Top-level compartment (e.g., "Production")
      └── Sub-compartment (e.g., "Prod-Finance")
           └── Sub-compartment (e.g., "Prod-Finance-App")
                └── ... up to 6 levels of nesting deep
```

- Every OCI tenancy is created with one built-in **root compartment**, automatically provisioned at signup. The tenancy itself *is* the root compartment.
- From the root, administrators create **top-level compartments**, and from those, further **nested sub-compartments** — OCI supports nesting **up to six levels deep**.
- **Every resource lives in exactly one compartment at a time** — never zero, never more than one.
- Compartments are **tenancy-wide across regions**: once created, a compartment is automatically available in every region your tenancy is subscribed to — you don't recreate it per region.
- Compartments have their own **OCID** (e.g., `ocid1.compartment.oc1..aaaaaaaa...`) — you'll need this constantly for CLI/Terraform/policy work.

### Naming rules (exact, current)
- Max **100 characters**: letters, numbers, periods, hyphens, underscores.
- The name must be **unique within its parent compartment** — not tenancy-wide. Two sibling compartments cannot share a name, but a compartment in a completely different branch of the tree *can* reuse a name used elsewhere.
- Description: 1–400 characters, does **not** need to be unique, and can be changed anytime without affecting policies.

### Special case: Identity resources
**Users, groups, dynamic groups, and identity providers always attach directly to the tenancy (root) — never to a child compartment.** You cannot create a user "inside" a sub-compartment. This trips people up constantly — remember it as a flat rule: *identity lives at the tenancy level; workload resources live in compartments.*

---

## 3. Policy Inheritance — The Single Most Important Mechanic

- **Policies attached to a parent compartment automatically apply to all of its child compartments — inheritance flows downward only, never upward.**
- A policy attached at the tenancy (root) level applies everywhere. A policy attached at `Production` applies to `Production`, `Prod-Finance`, and `Prod-Finance-App` — but a policy attached at `Prod-Finance-App` has zero effect on `Production` or on sibling compartments.
- Policies are themselves OCI resources and live in a compartment too — best practice is to attach the policy at the **highest compartment level where the access should logically start**, not always at root (over-scoping from root is a common audit finding).
- You can combine a broad inherited policy with a **narrower, more specific policy at a child compartment** to grant additional access there — policies are additive, not overriding. There's no "deny" statement in standard IAM policy — access is default-deny, and only explicit `Allow` statements grant anything.

**Interview-ready one-liner**: *"Compartments give you the isolation boundary; policies attached at the right level of that hierarchy give you inherited, least-privilege access without having to write a separate policy for every single sub-compartment."*

---

## 4. Root Compartment — Best Practice

- **Keep the root compartment minimal.** Best practice is to use it only for: creating top-level compartments, housing tenancy-wide identity resources (users/groups — which live at tenancy level regardless), and tenancy-wide policies/quotas that genuinely need to apply everywhere.
- **Do not deploy workloads (compute, databases, storage) directly into the root compartment.** Doing so is the equivalent of "dumping everything in the building lobby" — it defeats the entire purpose of using compartments for access isolation and cost tracking, and it's flagged in essentially every OCI security/governance review.
- **Compartment quotas can be set on the root compartment** — useful for tenancy-wide caps (e.g., capping total OCPUs across the whole tenancy) rather than per-team caps.

---

## 5. Compartment Design Patterns

There's no single "correct" pattern — the right one reflects your **access control boundaries and governance needs**, decided *before* you create resources.

| Pattern | Structure | Best for |
|---|---|---|
| **By environment** | `Root → Prod / Dev / Test` | Simple orgs, single team, strict prod isolation |
| **By business unit / project** | `Root → Finance / HR / Sales` | Multi-team orgs needing chargeback/cost allocation per department |
| **Hybrid (most common in enterprise)** | `Root → BusinessUnit → Environment → Application` | Large orgs — combines cost allocation *and* environment isolation |
| **By client (consulting/MSP context)** | `Root → ClientName → Prod/Dev` | Exactly the Deloitte/Workstreet delivery model — one compartment tree per client engagement keeps blast radius and billing cleanly separated |

### Worked example (realistic, enterprise/consulting-flavored)

```
Root
 └── Acme-Corp                      (client/business unit)
      ├── Acme-Prod
      │    ├── Acme-Prod-AppTier
      │    └── Acme-Prod-DataTier
      ├── Acme-Dev
      │    ├── Acme-Dev-AppTier
      │    └── Acme-Dev-DataTier
      └── Acme-Shared
           ├── Acme-Shared-Networking
           └── Acme-Shared-Security   (Vault, logging, Cloud Guard targets)
```

This design gives you:
- Clean SOD: a Dev-tier engineer's group has no path to Prod policies, because Prod policies aren't attached anywhere in Dev's ancestry.
- Clean billing: Cost Analysis can be filtered by `Acme-Corp` to show 100% of that client's spend instantly.
- Clean blast radius: compromising a Dev credential cannot reach Prod, because there's no inherited policy path between sibling branches.

---

## 6. Creating & Managing Compartments — All Three Methods

### Console
Navigation Menu → Identity & Security → Compartments → Create Compartment → provide Name, Description, select parent compartment, optionally add tags.

### CLI
```bash
# Get the parent compartment OCID first (root = tenancy OCID)
oci iam compartment list --compartment-id-in-subtree true

# Create a compartment
oci iam compartment create \
  --compartment-id <parent_compartment_OCID> \
  --name "Acme-Prod" \
  --description "Production compartment for Acme Corp engagement"
```
After creation, the compartment's `lifecycleState` moves from `CREATING` to `ACTIVE` — confirm this before referencing it in dependent automation.

### Terraform
```hcl
resource "oci_identity_compartment" "acme_prod" {
  compartment_id = var.parent_compartment_ocid   # parent; use tenancy_ocid for a top-level compartment
  name            = "Acme-Prod"
  description     = "Production compartment for Acme Corp engagement"
  enable_delete   = true   # if false, `terraform destroy` removes it from state only, not from OCI
}

resource "oci_identity_compartment" "acme_prod_apptier" {
  compartment_id = oci_identity_compartment.acme_prod.id   # nests under acme_prod
  name            = "Acme-Prod-AppTier"
  description     = "App tier sub-compartment"
}
```

---

## 7. Moving Resources Between Compartments

- Most OCI resource types can be moved between compartments **without downtime and without recreating them**.
- Practical use case: a project starts in a shared `Dev` compartment, then "graduates" — its resources get moved into a new dedicated compartment as it becomes a standalone initiative, with zero service interruption.
- Not every resource type supports moving — always verify support for the specific resource type before promising a client zero-downtime reorganization in an interview answer or in real delivery.

---

## 8. Deleting a Compartment — Exact Mechanics

This is a frequently-tested "gotcha" area — know the precise sequence:

1. **The compartment must be completely empty** — all resources moved, deleted, or terminated, *including any policies attached directly to that compartment*, before deletion can succeed.
2. Deletion is **asynchronous** — it submits a work request, and the compartment's state changes to `Deleting` while that request executes (typically a few minutes).
3. While `Deleting`, the compartment **disappears from the compartment picker** in the Console.
4. If the work request fails (e.g., a resource was missed), the compartment **reverts to `Active`** — it is not deleted.
5. Once successfully deleted, state becomes `Deleted` and OCI **appends a random string to the name** (e.g., `Acme-Prod` → `Acme-Prod.qR5hP2BD`) — freeing up the original name for reuse elsewhere.
6. The deleted compartment stays **visible in the Console for 90 days** before being fully removed from the picker.
7. Any existing policy statements that referenced the deleted compartment by name **automatically update to the new (suffixed) name** — they don't silently break.

```bash
oci iam compartment delete --compartment-id <compartment_OCID>
```

**Common real-world snag**: nested resources like Vault keys have a mandatory retention/deletion grace period (commonly cited as 7 days for scheduled key deletion) — meaning a compartment holding a Vault can't be instantly emptied even if you delete everything else immediately. Plan compartment teardown timelines around this.

---

## 9. Compartment Quotas — Full Syntax Reference

Quotas let administrators cap resource consumption **per compartment**, independent of Oracle's tenancy-wide service limits. Same declarative language family as IAM policy.

### Three statement types
| Keyword | Effect |
|---|---|
| `set` | Sets the maximum amount of a resource usable in a compartment |
| `unset` | Resets the quota back to the default service limit |
| `zero` | Removes access to that resource entirely for the compartment |

### Syntax pattern
```
<action> <service-family> quota <quota-name> to <value> in compartment <compartment-name>
```

### Real examples (verified syntax)
```
# Cap compute cores for a dev compartment
set compute-core quota standard2-core-count to 10 in compartment Acme-Dev

# Block a compartment from using a service family entirely
zero email-delivery quotas in compartment Acme-Dev
zero notifications quotas in compartment Acme-Dev

# Target a nested (grandchild) compartment specifically
set compute-core quota standard2-core-count to 10 in compartment Acme-Corp:Acme-Prod:Acme-Prod-AppTier

# Allowlist pattern: zero everything, then explicitly re-allow specific shapes
zero compute-core quotas in tenancy
set compute-core quota standard-e4-core-count to 240 in tenancy
```

### Scope rules to know cold
- Quotas can operate at **availability domain (AD)**, **regional**, or **global** scope depending on the resource — an AD-scoped quota of 120 OCPUs actually means 120 **per AD**, not 120 total.
- **Usage in sub-compartments rolls up and counts toward the parent's quota** — a quota set on `Acme-Prod` is consumed by everything under `Acme-Prod-AppTier` and `Acme-Prod-DataTier` too.
- **Quotas can be set at the root compartment** for genuinely tenancy-wide caps.
- Quotas *prevent new allocation* going forward — they do **not** retroactively delete or shut down resources that already exceed the new cap.

**Real interview-worthy use case to mention**: "Create a compartment for a developer sandbox, block everything except 1 database instance, 10 standard2 cores, and 50GB block storage" — this is a textbook allowlist quota design.

---

## 10. Tagging + Compartments Together

- **Defined tags** (via tag namespaces) and **free-form tags** attach to individual resources, while compartments group resources structurally — used together, they give two independent, complementary axes of governance (e.g., filter by compartment *and* by a `CostCenter` tag simultaneously).
- Tags support automation (e.g., auto-shutdown scripts targeting resources tagged `Environment=Dev` regardless of which compartment they're in) in a way pure compartment structure can't, since a resource only ever lives in one compartment but can carry many tags.

---

## 11. Cost & Governance Tooling Built on Compartments

- **Cost Analysis** can break down spend by compartment — critical for chargeback models; if each team/project has its own compartment, their cost is instantly isolated in reporting.
- **Compartment Explorer / Tenancy Explorer** gives a cross-region view of everything inside a given compartment.
- Administrative privileges can be **delegated per compartment** — a "compartment administrator" can fully manage their own branch of the tree without needing tenancy-wide admin rights. This is the mechanism that makes multi-team, self-service OCI usage safe at scale.

---

## 12. Common Anti-Patterns (know these — they're common "what would you flag" interview prompts)

1. **Everything in root** — kills least-privilege IAM and cost visibility from day one.
2. **No plan before provisioning** — compartment design has to be decided up front; restructuring later means moving resources and rewriting policies, which is avoidable rework.
3. **Over-nesting** — technically allowed to 6 levels, but excessive depth makes policy management and mental tracking harder without a real isolation benefit. Nest only as deep as your actual access-control boundaries require.
4. **Forgetting inheritance direction** — writing a policy at a child compartment expecting it to also grant access at the parent (it won't — inheritance is strictly downward).
5. **Mixing environments in one compartment** ("just for now") — Dev and Prod resources sharing a compartment means they share a policy surface, breaking SOD from day one.
6. **Attaching policies inconsistently** — some at root, some scattered at random child levels with no logic — makes it very hard to answer "who can access X" quickly, which is exactly what auditors ask.

---

## 13. Sample IAM Policy Set Built on the Worked Hierarchy

Using the `Acme-Corp` tree from Section 5, a realistic least-privilege policy set:

```
# Broad admin, scoped only to this client's entire tree
Allow group AcmeAdmins to manage all-resources in compartment Acme-Corp

# Dev engineers: full control in Dev only, nothing in Prod
Allow group AcmeDevEngineers to manage all-resources in compartment Acme-Corp:Acme-Dev

# Prod support: read-only visibility, no write access
Allow group AcmeProdSupport to read all-resources in compartment Acme-Corp:Acme-Prod

# Service-to-service: app instances reading secrets, scoped tightly
Allow dynamic-group AcmeAppInstances to use secret-family in compartment Acme-Corp:Acme-Shared:Acme-Shared-Security

# Security team: manage Cloud Guard tenancy-wide, regardless of client
Allow group SecurityAdmins to manage cloud-guard-family in tenancy
```

Notice the pattern: **broadest group gets the broadest (but still client-scoped) grant; every other group is scoped to the smallest compartment branch that lets them do their job.**

---

## 14. Interview Question Bank

### Theory
- "What's the difference between a compartment and a resource group/tag?" → *Compartment = structural, a resource lives in exactly one; tag = descriptive metadata, a resource can have many, doesn't affect access by itself.*
- "Do compartments restrict network traffic?" → *No — that's the classic trap. They control administrative access via IAM, not network reachability.*
- "How deep can compartments nest?" → *Up to six levels.*
- "Where do users and groups live in this hierarchy?" → *Always at the tenancy/root level — never inside a child compartment.*

### Practical / scenario (likely whiteboard-style)
- "Design a compartment structure for a new client engagement with Prod and Dev environments." → Walk through the worked example in Section 5 out loud.
- "A developer says they can manage resources in Prod that they shouldn't be able to. Where do you look first?" → *Check where the policy granting them access is attached — likely inherited from a parent compartment scoped too broadly, or they're in a group with a policy attached higher up the tree than intended.*
- "How would you cap a dev team's resource usage without giving them a hard 'no' on everything?" → Describe a `set` quota allowlist pattern (Section 9).
- "How would you safely decommission an entire client engagement's environment?" → Move/delete resources bottom-up through the tree, remember the Vault key grace-period snag, then delete compartments once genuinely empty; note the deletion is async and reversible-if-failed.

### Tricky / gotcha
- "If I attach a policy to a child compartment, does it affect the parent?" → *No — inheritance is one-directional, downward only.*
- "Can two compartments have the same name?" → *Yes, as long as they're not siblings under the same parent — uniqueness is scoped to the parent, not tenancy-wide.*
- "What happens to policies referencing a compartment you just deleted?" → *They auto-update to reference the new suffixed name rather than breaking.*
- "Can you delete a compartment immediately after deleting everything inside it?" → *Not always — some resources (e.g., Vault keys) have mandatory grace periods that block immediate compartment deletion even though everything else is gone.*

---

## 15. Rapid-Fire Fact Sheet (final review, 60 seconds before the call)

- Compartments = logical/administrative, **not** network boundaries.
- Nesting depth: **up to 6 levels**.
- Every resource lives in **exactly one** compartment.
- Compartment names: unique **within parent**, not tenancy-wide; max 100 characters.
- **Users/groups/dynamic groups/identity providers attach to the tenancy**, never to a child compartment.
- Compartments are **available across all subscribed regions automatically**.
- Policy inheritance: **downward only**, never upward; access is additive, default-deny.
- Root compartment: keep minimal — no workloads, just top-level structure, tenancy-wide policies/quotas.
- Deletion: must be **empty**, is **asynchronous**, deleted compartments keep a **90-day** visible retention with a **randomized suffix** on the name.
- Quotas: three verbs — `set`, `unset`, `zero`; **sub-compartment usage rolls up to parent**; can be **AD, regional, or global** scoped; can be set at **root**.
- Most resources can be **moved between compartments with no downtime**, though not universally for every resource type.

---

*You now have everything needed to speak fluently and confidently on this topic in both interviews — theory, exact syntax, a worked design, common traps, and a rapid-fire recap.*
