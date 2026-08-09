# OCI Identity Domains, Users, Groups & Dynamic Groups — Master Guide
### Role: Senior OCI Cloud Infrastructure Engineer / Senior OCI Security Engineer / Senior OCI Cloud Admin
*Verified against current Oracle documentation — this is the single source you need for this topic.*

---

## 1. The Core Distinction: Two Orthogonal Hierarchies

This is the single most important mental model for this whole topic, and it directly refines something from Topic 1:

> **Compartments partition OCI *resources*. Identity Domains partition OCI *principals* (users and groups).** They are two separate, parallel hierarchies that both exist inside a tenancy — not the same tree.

**Refinement on Topic 1**: it's accurate that users/groups/dynamic groups are never placed inside the *resource* compartment tree alongside compute instances or databases. But the **identity domain itself is an OCI resource with its own compartment assignment** — when you create a new (non-default) identity domain, you choose which compartment "owns" it for management/RBAC purposes. The **users and groups inside that domain are still an isolated population scoped to the domain**, not scattered across the resource compartment hierarchy. Every tenancy ships with one **Default identity domain**, anchored at the root/tenancy level — this is what almost all classic IAM guidance (including "users attach to the tenancy") is really describing.

---

## 2. Identity Domains — Theory

An **identity domain** is a container for managing users, groups, authentication settings (including MFA), federation/SSO configuration, and OAuth administration. It represents a distinct **user population** and its associated security configuration.

- Every tenancy starts with exactly one **Default domain** — used for OCI console/API/control-plane administration.
- You can create **additional custom identity domains** for other populations (e.g., isolating a consumer-facing app's users from your workforce/employee users).
- Oracle's own best-practice guidance: **don't host application/business users in the Default domain** — mixing administrative access with business application access violates least privilege and complicates sign-on policies.
- Different domains created for different populations are treated as **separate user populations for licensing purposes**, even though managed from the same OCI IAM service.
- Identity domains support **regional disaster recovery** — domain data is designed to remain available even if an entire OCI region becomes unavailable, transparently to applications via a single URL.

### Domain types (exact, current)

| Type | Best for | Key limits/notes |
|---|---|---|
| **Free** | Sandbox, POC, minimal OCI console/API access needs | ~2,000 user cap, 2 non-Oracle third-party apps, 3 external IdPs — not for production workforce IAM |
| **Oracle Apps Premium** | Oracle-heavy environments (ERP, HCM, EBS, OIC, Autonomous DB), including hybrid on-prem + OCI | Full features for Oracle targets; limited (typically ~6) non-Oracle apps; low-cost but scope-restricted |
| **Premium** | Full enterprise workforce IAM, production, mixed SaaS ecosystems | No restrictions on which applications can be targeted — the default recommendation for serious production workforce IAM |
| **External User** | Non-employees — consumers, partners, citizens, business partners | Social logon, self-registration, terms-of-use consent, profile/password self-management; excludes enterprise features like App Gateway/Provisioning Bridge since they're not relevant for non-employee use cases |
| *(Oracle Apps — plain)* | System-provisioned only | Not available for manual creation via Console — Oracle provisions it automatically through certain workflows (e.g., some EPM/SaaS provisioning paths) |

**Governance rule to remember**: never mix employee and non-employee (customer/partner) identities in the same domain — External User domains exist specifically to protect that internal/external boundary.

---

## 3. Users — Theory & Practical

A **user** is an entity (individual employee or system) that can authenticate and needs to manage or use OCI resources — distinct from end users of an *application* you build, who typically aren't OCI IAM users at all.

### Credential types a user can hold (know all of these — genuinely tested)

| Credential | Purpose |
|---|---|
| **Console password** | Interactive Console sign-in |
| **API signing key** (PEM/RSA key pair) | Authenticating programmatic API requests (CLI, SDK, Terraform) |
| **Auth token** | Authenticating to third-party APIs that don't support OCI's native signature auth (e.g., a Swift client, RMAN backups to Object Storage) |
| **Customer Secret Key** | Using the Amazon S3 Compatibility API with Object Storage (formerly called "Amazon S3 Compatibility API keys") |
| **OAuth 2.0 Client Credentials** | Interacting with services that use OAuth 2.0 authorization; scopes selected at generation time control what the token can do |
| **SMTP credentials** | Authenticating to the Email Delivery service |
| **IAM Database Password** | Authenticating directly to databases in the tenancy using the IAM user's own managed DB password |

### Practical lifecycle
1. Create the user (Console, CLI, or Terraform) → 2. Assign to the appropriate group(s), never grant policy to an individual → 3. Issue only the specific credential type needed for their actual use case (don't hand out API keys "just in case") → 4. Periodic access review → 5. Deactivate/remove from groups immediately on offboarding, don't just leave the account dormant.

```bash
oci iam user create \
  --name 'jane.doe' \
  --description 'Senior OCI Security Engineer' \
  --compartment-id ${OCI_CLI_TENANCY} \
  --email 'jane.doe@example.com'
```

```hcl
resource "oci_identity_user" "jane_doe" {
  compartment_id = var.tenancy_ocid
  name           = "jane.doe"
  description    = "Senior OCI Security Engineer"
  email          = "jane.doe@example.com"
}
```

---

## 4. Groups — Theory & Practical

A **group** is a collection of users who need the same type of access. Policies are written against **groups, never individual users** — this is non-negotiable best practice, not a style preference, because it's what makes access reviews and offboarding tractable at scale.

- **Permissions are additive**: if a user is in Group A (compute access) and Group B (storage access), they get the union of both — there's no conflict resolution needed because there's no explicit "deny."
- Every tenancy has a built-in **Administrators** group in the Default domain — it **cannot be deleted**, and it carries a permanent policy granting full administrative access to the entire tenancy (and any child tenancies/secondary domains). Keep this group's membership to an absolute minimum — it's the single highest-value target in the whole environment.
- You *can* create another group with equivalent tenancy-admin-level access, but Oracle explicitly recommends against it unless truly necessary, and if you do, keep its membership just as tightly controlled.

```bash
oci iam group create --name "AcmeProdSupport" --description "Read-only Prod support for Acme engagement"
oci iam group add-user --group-id <group_ocid> --user-id <user_ocid>
```

```hcl
resource "oci_identity_group" "acme_prod_support" {
  compartment_id = var.tenancy_ocid
  name           = "AcmeProdSupport"
  description    = "Read-only Prod support for Acme engagement"
}
```

---

## 5. Dynamic Groups — Deep Dive (this is where interviews get technical)

### Theory
A **dynamic group** solves a specific problem: **non-human OCI resources need to call OCI APIs securely, without embedded long-lived credentials.** Instead of listing static members like a regular group, a dynamic group's membership is defined by a **matching rule** evaluated against resource attributes — any resource that matches is automatically a member, including ones created *after* the rule was written.

Typical members: compute instances, Functions, Container Instances, Data Science notebook sessions, Database Tools connections — anything that needs to authenticate as "itself" rather than as a human user.

### Matching rule syntax — current, exact (this changed — know the update)
**Current requirement: every condition (or group of conditions) must be wrapped in an explicit `ANY` or `ALL` prefix.** Oracle changed matching-rule validation — rules that previously relied on an implicit prefix must now be rewritten explicitly, or they may not validate/behave as intended.

```
# ALL = every condition must match (logical AND)
ALL {instance.compartment.id = 'ocid1.compartment.oc1..xxxxx'}

# ANY = at least one condition must match (logical OR)
ANY {instance.compartment.id = 'ocid1.compartment.oc1..xxxxx', instance.compartment.id = 'ocid1.compartment.oc1..yyyyy'}

# Combining two conditions with AND (both must be true)
ALL {instance.compartment.id = 'ocid1.compartment.oc1..xxxxx', tag.MyNamespace.instance-type.value = 'compute-node'}
```

**Gotcha explicitly documented by Oracle**: writing two comma-separated conditions *without* wrapping them in `ALL{}` used to be silently treated a certain way — that implicit behavior is deprecated. Always be explicit. This is a very plausible "spot the bug" interview question.

### Variables you can match on
- `instance.id` — a specific compute instance OCID
- `instance.compartment.id` — all instances in a given compartment
- `tag.<namespace>.<key>.value` — instances/resources carrying a specific defined tag value
- `resource.type` — for non-instance resources (e.g., `'databasetoolsconnection'`)
- `resource.compartment.id` / `resource.id` — compartment- or resource-scoped matching for non-instance resource types

```
# Example: all Database Tools connections in a specific compartment
ALL {resource.type = 'databasetoolsconnection', resource.compartment.id = 'ocid1.compartment.oc1..xxxxx'}
```

### Operational facts to know cold
- A dynamic group has **zero permissions by default** — it only gains access once you write at least one IAM policy granting it access at the tenancy or compartment level.
- You can **only delete a dynamic group if it's empty** (no matching members).
- **Matching rule changes take about one hour to propagate** — don't expect instant effect when troubleshooting.
- Policies reference the dynamic group by **name or OCID** — internally IAM always resolves to the OCID.

```bash
oci iam dynamic-group create \
  --name "AcmeAppInstances" \
  --description "App tier instances for Acme Prod" \
  --matching-rule "ALL {instance.compartment.id = 'ocid1.compartment.oc1..xxxxx'}"
```

```hcl
resource "oci_identity_dynamic_group" "acme_app_instances" {
  compartment_id = var.tenancy_ocid
  name           = "AcmeAppInstances"
  description    = "App tier instances for Acme Prod"
  matching_rule  = "ALL {instance.compartment.id = '${var.acme_prod_apptier_compartment_id}'}"
}
```

### Instance Principal vs. Resource Principal — the exact distinction
Both let a workload authenticate to OCI APIs **without embedded credentials**, and both are granted access via a dynamic group + policy. The difference is *what* is authenticating:

| | Instance Principal | Resource Principal |
|---|---|---|
| Used by | Compute instances (VMs, bare metal) | Non-instance resources — Functions, Container Instances, Data Science notebook sessions, Database Tools connections, etc. |
| Conceptually | "This VM is allowed to..." | "This serverless/managed resource is allowed to..." — same idea, different implementation under the hood |

**Interview-ready one-liner**: *"Instance principal and resource principal solve the same problem — letting a workload authenticate without a stored credential — instance principal is specifically for compute instances, resource principal is the equivalent mechanism for everything that isn't a traditional instance, like Functions or Container Instances."*

---

## 6. Full Authentication Methods Landscape (recap table)

| Method | Typical use |
|---|---|
| Console password (+ MFA) | Interactive human login |
| API signing key | CLI / SDK / Terraform programmatic calls |
| Session token | Browser-based CLI session auth (`oci session authenticate`), expires by default in 60 minutes |
| Instance principal | Compute instance calling OCI APIs, no stored credential |
| Resource principal | Non-instance resource (Function, Container Instance, etc.) calling OCI APIs, no stored credential |
| Auth token | Third-party/Swift-style clients that can't do OCI signature auth |
| Customer Secret Key | S3-Compatibility API access to Object Storage |
| OAuth 2.0 Client Credentials | Services using OAuth 2.0 authorization flows |
| SMTP credentials | Email Delivery service |
| IAM Database Password | Direct DB authentication using IAM identity |

---

## 7. MFA — What to Know at a Practical Level
- Multi-Factor Authentication is a tenancy-wide **best practice recommendation**, and Cloud Guard has a detector specifically for accounts without MFA enabled (ties back to Topic 1's Cloud Guard content — a nice cross-topic connection to mention in an interview).
- MFA policy/settings live at the identity domain level as part of that domain's security configuration — meaning different domains (e.g., workforce vs. external users) can enforce different MFA requirements appropriate to each population.

---

## 8. Common Anti-Patterns

1. **Granting policy to individual users instead of groups** — breaks the moment that person changes roles or leaves; always go through a group.
2. **Housing business application users in the Default domain** — mixes admin-plane access with business-app access; violates least privilege per Oracle's own guidance.
3. **Over-populating the Administrators group** — the single highest-blast-radius mistake in OCI IAM.
4. **Writing dynamic group matching rules without explicit `ANY`/`ALL`** — legacy implicit behavior is deprecated; rules should be rewritten explicitly.
5. **Embedding long-lived API keys in application code/servers instead of using instance/resource principal** — exactly the credential-sprawl problem dynamic groups exist to eliminate.
6. **Expecting instant effect after a matching rule change** — budget for the ~1 hour propagation delay when troubleshooting access issues.

---

## 9. Worked Example — Building on the Topic 1 `Acme-Corp` Hierarchy

Continuing the same client-engagement compartment tree from Topic 1:

```
Root
 └── Acme-Corp
      ├── Acme-Prod
      │    ├── Acme-Prod-AppTier      ← dynamic group "AcmeAppInstances" matches instances here
      │    └── Acme-Prod-DataTier
      ├── Acme-Dev
      └── Acme-Shared
           └── Acme-Shared-Security    ← Vault lives here
```

**Identity setup layered on top:**
- All human users live in the **Premium** identity domain (workforce IAM, since Acme is a mixed Oracle + non-Oracle SaaS shop).
- Groups: `AcmeAdmins`, `AcmeDevEngineers`, `AcmeProdSupport` (from Topic 1's policy set).
- Dynamic group `AcmeAppInstances` matches every compute instance in `Acme-Prod-AppTier` via `ALL {instance.compartment.id = '<AppTier_OCID>'}`.

### Policy tying it together
```
# Human groups (from Topic 1)
Allow group AcmeAdmins to manage all-resources in compartment Acme-Corp
Allow group AcmeDevEngineers to manage all-resources in compartment Acme-Corp:Acme-Dev
Allow group AcmeProdSupport to read all-resources in compartment Acme-Corp:Acme-Prod

# Non-human workload identity — app instances reading a secret, no stored credential
Allow dynamic-group AcmeAppInstances to use secret-family in compartment Acme-Corp:Acme-Shared:Acme-Shared-Security
```

This is a genuinely strong answer to give if asked to "design IAM for a new client" — it demonstrates you think in terms of **both** human and non-human identity, not just user/group policy.

---

## 10. Interview Question Bank

### Theory
- "What's the difference between what a compartment isolates and what an identity domain isolates?" → *Compartments isolate resources; identity domains isolate principals (users/groups) — two separate hierarchies.*
- "Why shouldn't you put business application users in the Default identity domain?" → *Mixes admin-plane access with business-app access, breaking least privilege and complicating sign-on policy design.*
- "Name three credential types a user can hold besides a password." → *API signing key, Auth token, Customer Secret Key, OAuth2 Client Credentials, SMTP credentials, IAM DB password — any three.*
- "What's the difference between instance principal and resource principal?" → *Same underlying concept — credential-free authentication for a workload — instance principal is for compute instances specifically, resource principal covers everything else (Functions, Container Instances, etc.).*

### Practical / scenario
- "A new app server needs to read a secret from Vault. Walk me through the setup." → Create dynamic group matching the instance's compartment → write policy granting that dynamic group `use secret-family` in the Vault's compartment → app code uses the OCI SDK's resource/instance principal signer, no embedded key.
- "You just updated a dynamic group's matching rule and access still isn't working five minutes later — what do you tell the client?" → *Matching rule changes take about an hour to propagate — this is expected, not a bug; re-verify after that window before troubleshooting further.*
- "How would you design identity domains for a client with both employees and a customer-facing portal?" → Separate domains: Premium (or Oracle Apps Premium) for workforce, External User domain for portal customers — never share a domain between the two populations.

### Tricky / gotcha
- "If I write `instance.id = 'x', compartment.id = 'y'` as a matching rule without `ALL` or `ANY`, what happens?" → *This relies on deprecated implicit behavior — current guidance requires explicitly wrapping conditions in `ALL{}` or `ANY{}`; don't rely on the old implicit interpretation.*
- "Can a dynamic group have permissions on its own?" → *No — zero permissions until an explicit IAM policy is written granting it access.*
- "Can you delete a dynamic group that still has matching members?" → *No — it must be empty (i.e., the matching rule must resolve to zero current members) before deletion.*
- "Where does a newly created custom identity domain actually 'live'?" → *It's assigned to a compartment for management/RBAC purposes, but the users and groups inside it remain a logically isolated population scoped to that domain — not distributed across the resource compartment tree.*

---

## 11. Rapid-Fire Fact Sheet (final review, 60 seconds before the call)

- Compartments isolate **resources**; identity domains isolate **principals** — two parallel hierarchies.
- Every tenancy has one **Default** domain; you can add custom domains (Free, Oracle Apps Premium, Premium, External User).
- Never mix employee and non-employee identities in the same domain.
- Policies attach to **groups**, never individual users.
- **Administrators** group: can't be deleted, permanent full-tenancy-admin policy, keep membership minimal.
- Permissions across multiple group memberships are **additive**.
- User credential types: password, API signing key, Auth token, Customer Secret Key, OAuth2 Client Credentials, SMTP credentials, IAM DB password.
- Dynamic groups: membership defined by a **matching rule**, evaluated continuously (new matching resources auto-join).
- Matching rules **require explicit `ALL{}` / `ANY{}` prefixes** — implicit behavior is deprecated.
- Dynamic groups have **zero permissions by default** — require an explicit policy.
- Matching rule changes take **~1 hour** to propagate.
- Can only **delete a dynamic group when empty**.
- **Instance principal** = compute instances; **Resource principal** = everything else non-instance (Functions, Container Instances, Data Science, Database Tools connections).

---

*You now have everything needed to speak fluently and confidently on Identity Domains, Users, Groups & Dynamic Groups in both interviews.*
