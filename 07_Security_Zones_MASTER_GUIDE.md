# Security Zones — Master Guide
### Role: Senior OCI Cloud Infrastructure Engineer / Senior OCI Security Engineer / Senior OCI Cloud Admin
*Verified against current Oracle documentation — this is the single source you need for this topic.*

---

## 1. Core Concept — Preventive, Not Detective

A **Security Zone** is the association of **one or more compartments** with a **Security Zone Recipe** (a curated set of security policies). Once active, **OCI validates every resource create/update operation in that compartment against the recipe's policies — and denies the operation outright if it would violate any of them.**

This is the precise refinement of what Topic 1 and Topic 6 described more loosely: **Cloud Guard is detective** (finds and reacts to problems after the fact, even if fast); **Security Zones is preventive** (blocks the non-compliant action from ever succeeding in the first place). They're designed to work together, not as alternatives.

**A Security Zone policy is fundamentally different from an IAM policy** (a distinction worth stating explicitly if asked): an **IAM policy** grants a user/group the *ability* to manage a resource at all. A **Security Zone policy** governs whether a management operation someone is *already permitted to perform* still **complies with a required security posture**. Put another way: IAM answers "can you touch this?"; Security Zones answers "even if you can, is this specific configuration allowed?" — two independent layers of control.

---

## 2. Prerequisite: Cloud Guard Must Be Enabled First

- **You must enable Cloud Guard before you can create a Security Zone.**
- The reason is practical: Security Zones only prevents **new** non-compliant actions going forward — it does **not** retroactively fix or flag resources that were already non-compliant *before* the zone was created. **Cloud Guard is what actually detects those pre-existing violations**, surfacing them so you can remediate before (or as part of) converting a populated compartment into a Security Zone.
- Every Security Zones operation is itself logged through the **Audit service**, since Security Zones operations run through the same public API surface as Cloud Guard.

---

## 3. Recipes — Maximum Security vs. Custom

| Recipe type | Who manages it | Behavior |
|---|---|---|
| **Maximum Security Recipe** | Oracle | Every tenancy has one, predefined, includes **all available Security Zone policies** — currently on the order of several dozen (commonly cited around 80 in recent implementations, and Oracle adds more over time). **Cannot be modified** by the customer. Most restrictive by design. |
| **Custom Recipe** | You (customer) | Created from scratch or by **cloning** an existing recipe (including cloning the Maximum Security Recipe as a starting point). You can **selectively enable/disable individual policies** — but you **cannot invent your own new policies**; you're choosing from Oracle's provided policy catalog only. |

**Practical guidance directly from Oracle's own documentation**: assign the Maximum Security Recipe to new zones by default for maximum posture, and only move to a custom recipe if you have a specific, understood reason to relax something — with an explicit caution to **"use caution when disabling policies in the recipe."**

You can also **change which recipe a zone uses at any time**, and there is no hard limit on the number of Security Zones you can create beyond your tenancy's standard compartment/service limits.

---

## 4. The Five Core Security Principles (know these cold — this is the actual content of "what Security Zones enforces")

Security Zone policies are organized around five recurring principles, spanning Compute, Networking, Object Storage, Block Volume, and Database resources (note: **Database policies don't apply to Oracle Exadata Cloud@Customer** — a specific, testable carve-out):

### 1. Restrict Resource Movement
- Resources **cannot be moved out of** a Security Zone into a standard (less secure) compartment.
- Data **cannot be copied out** of a Security Zone to a standard compartment either — both are treated as potential downgrades in security posture and blocked.
- Conversely, an **existing resource cannot be moved into** a Security Zone unless it already satisfies every policy in that zone's recipe.

### 2. Component Co-location
- Every required component of a resource must **also** reside inside the same Security Zone.
- Concrete example (a favorite in interviews): **a compute instance in a Security Zone can't use a boot volume that isn't also in a Security Zone.**

### 3. No Public Internet Accessibility
- No public subnets allowed — all subnets in a Security Zone VCN must be private.
- You **cannot attach an Internet Gateway** to a VCN inside a Security Zone.
- Compute instances in a private subnet can't have public IP addresses, by extension.
- Private access to public OCI services (like Object Storage) is achieved via a **Service Gateway** instead — this is the standard, compliant pattern for a Security Zone workload that still needs to reach Object Storage without any public exposure.

### 4. Mandatory Encryption with Customer-Managed Keys
- Data must be encrypted **both in transit and at rest**, using **customer-managed keys** — not Oracle-managed keys.
- Concrete example: Object Storage buckets in a Security Zone must use a customer-managed master encryption key from the **Vault** service (direct callback to Topic 6/Vault content).

### 5. Mandatory Regular Automatic Backups
- Resources in a Security Zone must be **regularly and automatically backed up** — this is an explicit, enforced policy category, not just a general best-practice suggestion.

---

## 5. Enforcement Mechanics — Exactly What Happens

- On **create or update**, OCI validates the operation against every policy in the zone's assigned recipe **before** allowing it to proceed.
- **Any single violated policy results in the entire operation being denied**, with an error returned to the user (e.g., attempting to create a public subnet in a zone that prohibits it returns an explicit denial, not a silent failure).
- This applies uniformly regardless of *how* the action is attempted — Console, CLI, SDK, or Terraform all go through the same validation, since it's enforced at the control-plane/API level, not just in the Console UI.

---

## 6. Sub-Compartment Inheritance

- **By default, a compartment and all its sub-compartments belong to the same Security Zone** as the parent.
- You **can** create a **different** Security Zone (with a different recipe) for a specific sub-compartment, overriding the default inheritance for that branch — conceptually similar to how Cloud Guard targets can be nested and take over from a certain point down (Topic 6).

---

## 7. Scale & Limits

- The number of Security Zones you can create is governed by standard OCI **service limits** (requestable increases apply, same mechanism as any other OCI service limit) — practically, this is rarely a real-world constraint since it scales with your compartment structure.

---

## 8. Permissions Required

- Before creating a Security Zone, you need sufficient IAM permissions to **manage Security Zones tenancy-wide** — since Security Zones operations run through the same API surface as Cloud Guard, the relevant policy grant is typically expressed against Cloud Guard's resource family (consistent with Topic 3's `cloud-guard-family` pattern) — always verify the exact current resource-type name against the IAM policy reference before writing production policy, since Oracle occasionally introduces more granular resource-types over time.

---

## 9. Common Troubleshooting / Gotchas

1. **"I can't create a Security Zone at all"** — check that **Cloud Guard is enabled** first; it's a hard prerequisite.
2. **"I can't move this existing resource into my Security Zone compartment"** — expected if the resource doesn't already satisfy every policy in the target zone's recipe; fix the resource's configuration first (encryption, network exposure, etc.), then move it.
3. **"My boot volume creation failed inside a Security Zone"** — likely a Component Co-location violation; the boot volume (or its target compartment) isn't itself inside the same Security Zone as the instance.
4. **"A public bucket creation attempt just got flatly denied with no partial result"** — this is correct, expected behavior; Security Zones denies non-compliant operations outright rather than creating a resource and flagging it afterward (that reactive pattern is Cloud Guard's job, not Security Zones').
5. **"I disabled a policy in my custom recipe and now something feels less protected than I expected"** — exactly why Oracle's own guidance explicitly warns to use caution disabling policies; changes apply zone-wide immediately to everything using that recipe.

---

## 10. Anti-Patterns

1. **Trying to convert a populated, non-compliant compartment straight into a Security Zone without first running Cloud Guard to find existing violations** — you'll hit a wall of denied operations and confused teams; remediate first, based on Cloud Guard's findings.
2. **Assuming Security Zones is a substitute for Cloud Guard** — it isn't; it has no detection/remediation role for resources that predate the zone, and no monitoring of user *activity* the way Cloud Guard's Activity/Threat detectors do. They're complementary, not interchangeable.
3. **Cloning the Maximum Security Recipe and disabling policies "to make deployment easier" without documenting why** — undermines the entire point of using Maximum Security as the default baseline, and creates an audit question later ("why is this specific control disabled here").
4. **Forgetting that data copy-out (not just resource move-out) is also restricted** — teams sometimes assume only moving a *resource* is blocked, and are surprised when copying *data* out to a standard compartment is blocked too.
5. **Not planning a hybrid architecture for workloads that genuinely need a public-facing tier** — see the worked example below for the correct pattern (peering a Security Zone to a standard compartment, rather than trying to force a public-facing component to live *inside* the Security Zone itself, which its "no public internet" policy would simply deny).

---

## 11. Worked Example — Extending Acme-Corp with a Hybrid Architecture

A very common real pattern, confirmed directly in Oracle partner documentation: sensitive backend resources live inside a Maximum Security Zone; anything genuinely public-facing lives in a standard compartment; the two are connected via a **Local Peering Gateway**.

```
Root
 └── Acme-Corp
      ├── Acme-Prod-Secure (Security Zone — Maximum Security Recipe)
      │    ├── Autonomous Database        ← customer-managed key, private only
      │    ├── App-tier Compute            ← private subnet, no public IP, boot volume in-zone
      │    └── Object Storage buckets       ← customer-managed key, no public access
      │         ↕ (Service Gateway — private path to OCI public services)
      │         ↕ (Local Peering Gateway)
      └── Acme-Prod-Public (standard compartment, NOT a Security Zone)
           └── Load Balancer + WAF          ← the only genuinely internet-facing tier
```

- The **Security Zone** compartment (`Acme-Prod-Secure`) holds everything that should never be directly internet-reachable, is fully encrypted with customer-managed keys, and can't have its resources moved or its data copied out to a less-secure compartment.
- The **standard compartment** (`Acme-Prod-Public`) holds the load balancer/WAF — the intentional single point of public entry — connected to the secure tier via a **Local Peering Gateway**, not by relaxing the Security Zone's "no public internet" policy.
- This is the correct, Oracle-documented pattern for "I need Maximum Security posture on my backend but still need a public-facing app" — a strong answer if asked to design this exact scenario.

---

## 12. Interview Question Bank

### Theory
- "What's the fundamental difference between Cloud Guard and Security Zones?" → *Cloud Guard is detective — finds and responds to problems after they occur. Security Zones is preventive — blocks the non-compliant action from happening at all, at the API/control-plane level.*
- "What's the difference between a Security Zone policy and an IAM policy?" → *IAM policy grants the ability to manage a resource; Security Zone policy governs whether a permitted management operation still complies with required security posture — two independent layers.*
- "Name the five core Security Zone principles." → *Restrict Resource Movement, Component Co-location, No Public Internet Accessibility, Mandatory Encryption with customer-managed keys, Mandatory Automatic Backups.*
- "Can you create a Security Zone without Cloud Guard enabled?" → *No — Cloud Guard must be enabled first; it's what detects pre-existing violations in resources that predate the zone.*

### Practical / scenario
- "A client needs Maximum Security posture for sensitive backend data but also needs a public-facing web app — how do you design it?" → Walk through Section 11's hybrid pattern: Security Zone for the backend, standard compartment for the public tier, connected via Local Peering Gateway.
- "You're moving an existing compute instance into a Security Zone and it's being denied — why, and what do you check?" → *The instance (or a component like its boot volume) doesn't yet satisfy every policy in the target recipe — check encryption (customer-managed key), network exposure (public IP/subnet), and that the boot volume itself is also in-zone.*
- "How would you loosen a Security Zone's policies for one legitimate, understood exception without weakening the whole zone?" → *Clone the Maximum Security Recipe into a custom recipe, disable only the specific policy needed, document why, and consider scoping the more permissive recipe to a dedicated sub-compartment rather than the whole zone, using the default inheritance override.*

### Tricky / gotcha
- "If I have a public bucket policy violation attempt in a Security Zone, does Cloud Guard or Security Zones catch it?" → *Security Zones denies the attempt outright, in real time, before it ever succeeds — Cloud Guard would only be relevant for a violation that existed before the zone was created, or for activity/threat-pattern detection more broadly.*
- "Can you copy data from a Security Zone into a standard compartment, even if you don't move the resource itself?" → *No — data copy-out is restricted under Restrict Resource Movement, independent of whether the underlying resource itself is being moved.*
- "Do sub-compartments automatically inherit their parent's Security Zone?" → *Yes, by default — but you can create a distinct Security Zone (with a different recipe) for a specific sub-compartment to override that.*
- "Can a custom recipe include a brand-new policy the customer invents?" → *No — customers select from Oracle's existing policy catalog (enable/disable), they cannot author entirely new Security Zone policies.*

---

## 13. Rapid-Fire Fact Sheet (final review, 60 seconds before the call)

- Security Zone = **compartment(s) + recipe**; enforcement is **preventive** (denies non-compliant operations outright), contrasted with Cloud Guard's **detective** model.
- **Cloud Guard must be enabled before creating a Security Zone.**
- **Maximum Security Recipe**: Oracle-managed, all policies, immutable, default/recommended starting point.
- **Custom Recipe**: clone + selectively enable/disable from Oracle's catalog — **cannot author new policies**.
- **Five core principles**: Restrict Resource Movement, Component Co-location, No Public Internet, Mandatory Customer-Managed-Key Encryption, Mandatory Automatic Backups.
- Database Security Zone policies **don't apply to Exadata Cloud@Customer**.
- **Sub-compartments inherit the parent's zone by default**, can be overridden per sub-compartment.
- **Resources/data can't move or be copied out** of a Security Zone to a standard compartment; **existing resources can't move in** unless already compliant.
- Correct pattern for a public-facing tier alongside a secure backend: **standard compartment peered to the Security Zone via Local Peering Gateway** — never relax the "no public internet" policy itself.
- Security Zone policy vs IAM policy: **"can you?" (IAM) vs. "is this configuration allowed?" (Security Zone)**.

---

*You now have everything needed to speak fluently and confidently on Security Zones — architecture, enforcement mechanics, and design patterns — in both interviews.*
