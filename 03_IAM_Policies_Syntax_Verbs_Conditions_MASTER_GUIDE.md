# OCI IAM Policies — Syntax, Verbs & Conditions — Master Guide
### Role: Senior OCI Cloud Infrastructure Engineer / Senior OCI Security Engineer / Senior OCI Cloud Admin
*Verified against current Oracle documentation — this is the single source you need for this topic.*

---

## 1. Policy Statement Anatomy

```
Allow <subject> to <verb> <resource-type> in <location> [where <condition>]
```

Every policy statement has exactly these parts:
- **Subject** — who the policy applies to (a group, dynamic group, or special keyword)
- **Verb** — the level of access (`inspect`, `read`, `use`, `manage`)
- **Resource-type** — what it applies to (an individual type, a family, or `all-resources`)
- **Location** — where it applies (a compartment or `tenancy`) — **required**, no statement can omit it
- **Condition** *(optional)* — a `where` clause that further restricts when the statement applies

**With Identity Domains, the syntax changes slightly**: for a subject in a **non-default** identity domain, you must prefix the subject with the domain name:
```
Allow <domain_name>/<subject> to <verb> <resource-type> in <location> [where <condition>]
Allow group 'AcmeWorkforce'/'AcmeDevEngineers' to manage instance-family in compartment Acme-Corp:Acme-Dev
```
Subjects in the **Default** domain typically don't need this prefix — this is the backward-compatible case most simple tenancies use.

---

## 2. Subjects — Every Option, Precisely

| Subject | Meaning | Note |
|---|---|---|
| `group <name>` | A regular (human) group | Standard, most common |
| `group id <ocid>` | Reference a group by OCID instead of name | Survives renames — more robust for automation |
| `dynamic-group <name>` | A dynamic group (Topic 2) | For workload/service identities |
| `any-user` | **Every** principal in the tenancy — users, instance principals, resource principals, *and service principals* | Broadest possible subject; use with extreme caution, almost always paired with a tight `where` condition |
| `any-group` | All users and instance principals — **excludes service principals** | Safer default than `any-user` when you genuinely need a broad "anyone" grant |
| `service '<service_name>'` | A specific OCI service acting on your behalf (e.g., Object Storage needing to use a Vault key) | Used for service-to-service integration patterns |

**Multiple subjects in one statement**: comma-separate them — `Allow group A-Admins, B-Admins to manage instance-family in compartment Projects-A-and-B`.

---

## 3. Verbs — The Complete Reference

Verbs are **cumulative** — each level includes everything below it. From least to most access: **inspect → read → use → manage**.

| Verb | Target user (Oracle's framing) | What it covers |
|---|---|---|
| **inspect** | Third-party auditors | List resources only — **no** access to confidential info or user-specified metadata |
| **read** | — | Everything in `inspect` **plus** getting metadata and the resource's actual contents |
| **use** | — | Everything in `read` **plus** working with existing resources, including most updates — but generally **not** create or delete |
| **manage** | — | **All** permissions for that resource type, full lifecycle including create/delete |

### Exceptions you must know (interviewers love these)
- **Policies**: updating a policy requires `manage`, not `use` — because updating a policy can overwrite existing statements, which is functionally equivalent to creating a new policy. Also, `inspect` on policies returns the **full contents** of the policy (not just metadata) — a policy's own statements aren't "confidential" the way other resource metadata is.
- **Object Storage objects**: `inspect` lets you list objects in a bucket and do a HEAD request on one; `read` is what actually lets you download the object.
- **Networking / Load Balancer resources**: `inspect` returns **more than just names/OCIDs** — it includes full component contents (e.g., the actual rules inside a security list, the actual routes inside a route table). Don't assume `inspect` is "safe" and metadata-free for these resource types.
- **Aggregate (family) resource-types can include extra permissions beyond the simple sum of their individual resource-types** — e.g., `instance-family` isn't purely "instances + block volumes + VNICs added together"; it includes some bonus cross-cutting permissions Oracle bundles in for convenience.

### Concrete permission mapping (how it actually resolves under the hood)
A statement like `Allow group X to inspect volumes in compartment Y` grants a specific underlying permission, e.g. `VOLUME_INSPECT` (permissions are always written in `ALL_CAPS_WITH_UNDERSCORES`). Each verb+resource-type combination maps to one or more of these named permissions — this is exactly what the **Detailed Service Policy Reference** documents per-service, and it's the mechanism condition clauses like `request.permission != 'X'` hook into (Section 5).

---

## 4. Resource-Types

| Type | Meaning |
|---|---|
| **Individual resource-type** | e.g., `instances`, `vcns`, `subnets`, `volumes` — narrow, precise |
| **Family resource-type** | e.g., `instance-family`, `virtual-network-family`, `volume-family` — bundles related individual types so you don't need one statement per type |
| **`all-resources`** | Covers everything in the given compartment (or tenancy) — broadest possible grant, typically reserved for admin-tier groups |

A `<verb> <family>` statement is functionally equivalent to writing that verb against every individual resource-type in the family separately (plus, per Section 3, sometimes a bit more).

---

## 5. Location

- A single compartment (by **name**, **OCID**, or a **colon-separated path** for nested compartments: `Acme-Corp:Acme-Prod:Acme-Prod-AppTier`), or `tenancy` for the whole tenancy.
- **No multi-value syntax for location** — you cannot list two compartments in one statement. Write one statement per compartment:
  ```
  Allow group Developers to manage instance-family in compartment Project-A
  Allow group Developers to manage instance-family in compartment Project-B
  ```
- **To attach a policy to a compartment, you must be operating in that compartment context when you create it** (Console: select the compartment first; CLI/Terraform: specify the correct `compartment_id`).
- Remember from Topic 1: **policies attached to a parent apply to all descendants — inheritance is one-directional and cannot be blocked.**

---

## 6. Conditions — the `where` Clause

Conditions add fine-grained, attribute-based restrictions on top of a verb+resource-type+location grant.

### Comparison operators
```
Allow group NetworkAdmins to manage virtual-network-family in tenancy where target.compartment.id != 'ocid1.compartment.oc1..aaaaaaaaexampleocid'
```
`=` and `!=` are the standard comparisons; regex-style wildcard matching is also supported using slash-delimited patterns, e.g. `request.permission != /POLICY*/`.

### Key variable categories
| Variable | Refers to |
|---|---|
| `request.operation` | The specific API operation being called |
| `request.permission` | The underlying named permission being invoked (e.g., `SECRET_BUNDLE_READ`) |
| `request.principal.id` / `request.principal.type` | Who/what is making the call (useful for scoping `any-user` grants safely) |
| `request.region` / `request.ad` | Restrict a grant to a specific region or availability domain |
| `request.user.id` | The calling user's own OCID (useful for "only the creator can manage this" patterns) |
| `target.compartment.id` / `target.compartment.name` | The compartment the *target resource* sits in |
| `target.<resource>.id` | Resource-specific target variables (e.g., `target.workspace.id`, `target.app.id`, `target.function.id`) — restrict access to one specific resource instance rather than every resource of that type |

### Combining multiple conditions
Use `any {}` (logical OR) or `all {}` (logical AND) — exactly the same pattern as dynamic group matching rules from Topic 2:
```
# Grant only if BOTH conditions are true
Allow group comptA-admins to manage all-resources in compartment comptA where all {
  request.region = 'IAD',
  request.operation != 'CreateVault'
}

# Grant if EITHER compartment matches
Allow group groupA to manage all-resources in compA where any {
  target.compartment.name = 'compB',
  target.compartment.name = 'compC'
}
```

### Real, high-value examples worth memorizing
```
# Broad read access, but explicitly exclude secret contents (very common security pattern)
Allow group groupA to read all-resources in tenancy where request.permission != 'SECRET_BUNDLE_READ'

# Manage everything in a family except one destructive operation
Allow group group-name to manage dis-family in compartment compartment-name where request.permission != 'DIS_WORKSPACE_DELETE'

# Scope access to a single named resource instance, not every resource of that type
Allow group FunctionsInvokers to use fn-invocation in compartment cc-functions-compartment where target.app.id = 'ocid1.fnapp.oc1...'

# "Only the creator can manage what they created" pattern
Allow group group-name to use dis-workspaces in compartment compartment-name where target.workspace.createdBy = request.user.id
```

### Single-permission targeting (advanced, less common but real)
You can target one specific named permission directly using curly braces instead of a full resource-type:
```
Allow group groupA to {API_GATEWAY_READ} in compA where target.compartment.id = '...'
```

---

## 7. Policy Limits — Hard Numbers to Know

- **Maximum 500 policy statements along any single compartment path**, counted cumulatively from the root compartment down to that specific leaf compartment. This is a **hard limit that cannot be increased**.
- Critically: **policy statements at the root compartment count toward every single hierarchy path in the tenancy**, since root policies inherit everywhere. This is a direct, practical reason (beyond the "keep root minimal" governance advice from Topic 1) to avoid parking broad policies at root — every root-level statement eats into the 500-statement budget of *every* branch in your tenancy simultaneously.
- Peer compartments don't share the limit with each other — `Root + Compartment A` and `Root + Compartment B` are each evaluated against 500 independently; it's the **sum along one path**, not a tenancy-wide total.
- **Recommended mitigation as you approach the limit**: adopt **Tag-Based Access Control (TBAC)** — using tag variables in `where` conditions to write one flexible statement that covers many scenarios, instead of one statement per scenario.

---

## 8. Policy Management Facts Worth Knowing

- **Policies are purely additive — there is no explicit "deny" statement.** Access is default-deny; you only ever grant, never subtract, via policy. (If you need to carve out an exception, you do it with a `where` condition that excludes a specific permission/operation, as shown in Section 6 — not with a "Deny" statement, which doesn't exist.)
- **Deleting and recreating a policy with the exact same name produces a different OCID** — OCI treats it as a completely different policy object, not a resurrection of the old one. This matters if any automation or documentation referenced the old policy by OCID.
- **There is no way to block or override inheritance** — if you don't want a permission to cascade to a child compartment, the fix is to redesign where the grant is attached, not to add a "block" statement at the child.

---

## 9. Cross-Tenancy Policies (Advanced — genuinely relevant for consulting/MSP work)

For letting a group in **one tenancy** access resources in **another tenancy** — directly relevant to Deloitte-style multi-client engagements or Workstreet managing distinct client tenancies.

### The three keywords
| Keyword | Lives in | Purpose |
|---|---|---|
| **Define** | Either tenancy | Assigns a friendly local alias to a tenancy OCID or group OCID, for use in Endorse/Admit statements. Required in both tenancies. |
| **Endorse** | The **source** tenancy (where the group actually lives) | "This group of ours is allowed to try to act in that other tenancy" |
| **Admit** | The **destination** tenancy (where the resources live) | "We'll accept that group from that other tenancy, and here's exactly what we'll let them do" |

**Critical rule**: Endorse and Admit **must both exist and agree** — an Endorse statement alone grants nothing, and neither does an Admit statement alone. Both tenancies must explicitly opt in.

### Worked example
```
# In the SOURCE tenancy (where StorageAdmins group actually lives):
Define tenancy DestinationTenancy as ocid1.tenancy.oc1..<unique_ID>
Endorse group StorageAdmins to manage object-family in tenancy DestinationTenancy

# In the DESTINATION tenancy (where the Object Storage resources live):
Define tenancy SourceTenancy as ocid1.tenancy.oc1..<unique_ID>
Define group StorageAdmins as ocid1.group.oc1..<unique_ID>
Admit group StorageAdmins of tenancy SourceTenancy to manage object-family in tenancy
```

### Rules that are frequently tested
- Cross-tenancy statements **must be defined in the root compartment** of each tenancy — not in any child compartment.
- Both tenancies **must be subscribed to the same regions** for the shared resources to actually be reachable.
- Best practice: **endorse only the minimum permissions actually needed** — treat this exactly like any other least-privilege design decision, just spanning tenancy boundaries instead of compartments.
- Not every OCI service supports cross-tenancy access — verify support for the specific service before designing around it.

---

## 10. Policy Cookbook — Ready Patterns

```
# Tenancy-wide admin (use sparingly, minimal membership)
Allow group AcmeAdmins to manage all-resources in compartment Acme-Corp

# Network admin, tenancy-wide
Allow group NetworkAdmins to manage virtual-network-family in tenancy

# Storage admin, tenancy-wide
Allow group StorageAdmins to manage object-family in tenancy

# Read-only auditor — safer than any-user since it excludes service principals
Allow any-group to inspect all-resources in tenancy

# Auditor with real read access but explicitly no secret contents
Allow group Auditors to read all-resources in tenancy where request.permission != 'SECRET_BUNDLE_READ'

# Dev engineers — full control in Dev only
Allow group AcmeDevEngineers to manage all-resources in compartment Acme-Corp:Acme-Dev

# Service-to-service: Object Storage service using a Vault key on your behalf
Allow service objectstorage-<region_name> to use keys in compartment Acme-Corp:Acme-Shared:Acme-Shared-Security where target.key.id = '<key_OCID>'
```

---

## 11. Common Anti-Patterns

1. **Using `any-user` when `any-group` would do** — `any-user` silently includes service and resource principals, which is almost never what you actually intended for a "let everyone read this" grant.
2. **Parking broad grants at root "for convenience"** — burns the 500-statement budget across every hierarchy path in the tenancy simultaneously (Section 7), on top of the governance issues from Topic 1.
3. **Assuming `inspect` is always metadata-free** — wrong for policies, and wrong for networking/load balancer resource-types, both of which return substantive content under `inspect`.
4. **Trying to write a "Deny" statement** — doesn't exist; the only lever is scoping the `Allow` more tightly or adding an exclusion condition.
5. **Referencing subjects by name in automation-critical policies** — a renamed group breaks the policy silently; use `group id <ocid>` for anything programmatically generated or business-critical.
6. **Forgetting the identity-domain-qualified subject syntax** for non-default domains — a statement that looks syntactically fine can fail to match anyone if the domain prefix is missing.

---

## 12. Worked Example — Extending the Acme-Corp Design

Building on Topics 1 and 2's `Acme-Corp` hierarchy, adding condition-scoped statements:

```
# Admins: full control, but explicitly barred from directly reading secret contents
# (secrets should be read by the app via dynamic group, not by human admins routinely)
Allow group AcmeAdmins to manage all-resources in compartment Acme-Corp where request.permission != 'SECRET_BUNDLE_READ'

# Dev engineers: full control in Dev only
Allow group AcmeDevEngineers to manage all-resources in compartment Acme-Corp:Acme-Dev

# Prod support: read-only, and explicitly restricted to business hours region for audit clarity
Allow group AcmeProdSupport to read all-resources in compartment Acme-Corp:Acme-Prod where request.region = 'us-ashburn-1'

# App instances: scoped secret access via dynamic group (Topic 2), no human equivalent needed
Allow dynamic-group AcmeAppInstances to use secret-family in compartment Acme-Corp:Acme-Shared:Acme-Shared-Security

# Security team: Cloud Guard, tenancy-wide, regardless of client compartment
Allow group SecurityAdmins to manage cloud-guard-family in tenancy
```

This is a strong answer if asked to "harden" a basic policy set — it shows you reaching for conditions to close specific gaps (like humans routinely reading secrets they shouldn't need to touch directly) rather than just writing broad verb+resource-type grants.

---

## 13. Interview Question Bank

### Theory
- "What are the four verbs and are they cumulative?" → *inspect → read → use → manage, each including everything below it.*
- "Is there a 'Deny' statement in OCI IAM policy?" → *No — access is default-deny; policies are purely additive Allow statements.*
- "What's the difference between `any-user` and `any-group`?" → *`any-user` includes service and resource principals; `any-group` excludes service principals — prefer `any-group` for least privilege unless you specifically need to include services.*
- "Can policy attached to a child compartment affect its parent?" → *No — inheritance is strictly downward, and there's no mechanism to block inheritance either.*

### Practical / scenario
- "Write a policy letting an auditor group read everything except secret contents." → `Allow group Auditors to read all-resources in tenancy where request.permission != 'SECRET_BUNDLE_READ'`
- "A client is approaching the policy statement limit — what do you recommend?" → Explain the 500-statement-per-hierarchy-path hard limit, point out root-level statements count against every path, and recommend Tag-Based Access Control to consolidate.
- "Set up access for a third-party vendor's team to read your compute instances, without giving them a user account in your tenancy." → Walk through Define/Endorse (their tenancy) + Define/Admit (your tenancy), noting both must be in root compartment and both tenancies need matching region subscriptions.
- "How would you scope a policy so only the resource's own creator can manage it?" → `where target.<resource>.createdBy = request.user.id`

### Tricky / gotcha
- "Does `inspect` ever expose sensitive content?" → *Yes — policies (full statement contents) and networking resource-types (actual security list rules, route table entries) are exceptions where `inspect` returns more than bare metadata.*
- "If I delete a policy and immediately recreate one with the identical name and statements, is it the same policy?" → *No — it gets a new OCID and is treated as an entirely different object.*
- "Can a single policy statement target two compartments at once?" → *No — there's no multi-value location syntax; write one statement per compartment.*
- "Do root-level policy statements count against a leaf compartment's 500-statement limit?" → *Yes — root statements count toward every hierarchy path in the tenancy, since they're inherited everywhere.*

---

## 14. Rapid-Fire Fact Sheet (final review, 60 seconds before the call)

- Full syntax: `Allow <subject> to <verb> <resource-type> in <location> [where <condition>]` — location is mandatory.
- With non-default identity domains, subject needs a domain prefix: `group 'DomainName'/'GroupName'`.
- Verbs, cumulative: **inspect → read → use → manage**.
- Exceptions: policy `inspect` shows full contents; policy update needs `manage` not `use`; networking `inspect` shows full component contents (not just metadata).
- Resource-types: individual, family (bundles + sometimes bonus permissions), or `all-resources`.
- No multi-compartment syntax — one statement per compartment.
- Conditions use `where`, combined with `any{}` (OR) / `all{}` (AND); comparisons via `=`/`!=`, plus regex-style `/pattern*/` wildcards.
- **No "Deny" statement exists** — policy is purely additive, default-deny.
- **500 policy statements max per compartment hierarchy path** — hard limit, root statements count everywhere; TBAC is the recommended mitigation.
- Deleting + recreating a same-named policy = **new OCID**, different object.
- Cross-tenancy: **Define / Endorse / Admit**, both required in **root compartment**, both tenancies need matching region subscriptions.
- `any-user` includes service/resource principals; `any-group` does not — prefer `any-group` by default.

---

*You now have everything needed to speak fluently and confidently on IAM Policy syntax, verbs, and conditions in both interviews.*
