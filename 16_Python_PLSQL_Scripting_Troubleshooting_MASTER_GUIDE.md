# Scripting & Troubleshooting: Python & PL-SQL — Master Guide
### Role: Senior OCI Cloud Infrastructure Engineer / Senior OCI Security Engineer / Senior OCI Cloud Admin
*Verified against current Oracle documentation — this is the single source you need for this topic.*

---

## 1. Why This Topic Matters

The Deloitte JD explicitly calls out **"Automation using Terraform, Python, or VBA"** and separately **"Troubleshooting and analytical skills using PL-SQL queries."** This guide covers the two most concretely testable pieces — the OCI Python SDK for automation/auditing, and PL-SQL for database-layer access troubleshooting — plus a brief, honest treatment of VBA's real role in this kind of consulting work.

---

## 2. OCI Python SDK — Authentication

### Config file (API signing key) — local/CLI development
Standard pattern for a script run from a laptop or CI runner outside OCI — reads a config file (`~/.oci/config`) containing the tenancy OCID, user OCID, fingerprint, and private key path.

### Instance Principal — the preferred pattern for scripts running inside OCI
```python
import oci

signer = oci.auth.signers.InstancePrincipalsSecurityTokenSigner()
identity_client = oci.identity.IdentityClient(config={}, signer=signer)
```
- **By default, this authenticates against the region returned by the instance metadata service** (`http://169.254.169.254/opc/v1/instance/region`) — no config file, no embedded credential at all, direct continuation of Topic 2's dynamic-group/instance-principal content.
- **Prerequisite**: the instance must belong to a **dynamic group** with a matching rule covering it, and a **policy** granting that dynamic group the needed permissions — e.g. `Allow dynamic-group ScriptRunners to inspect users in tenancy` — exactly the Topic 2/3 pattern applied to a real script.
- **CLI setup helper**: `oci setup instance-principal` — configures instance principal auth on an existing instance from a machine that already has OCI CLI authentication configured (e.g., runnable from Cloud Shell, which uses a delegation token).
- **Audit trail detail worth citing precisely**: every API call made via instance principal is logged by the **Audit service** (Topic 10) with the **calling instance's OCID recorded as the `principalId`** in the event log — meaning a security review can trace exactly which script/instance performed a given action, not just "some automated process."

---

## 3. OCI Python SDK — Pagination (the single most important practical gotcha)

- **A naive `list_*` call only returns one page of results** — the same class of bug flagged in Topic 5's SCIM section (default ~50-record pagination), but here at the SDK level, and just as easy to get silently wrong in a security audit script.
- The **`oci.pagination`** module provides four purpose-built helpers — know when to use each:

| Function | Behavior |
|---|---|
| `list_call_get_all_results(list_func_ref, *args, **kwargs)` | **Eagerly** fetches every page, returns a single `Response` object whose `.data` holds the complete combined list |
| `list_call_get_all_results_generator(list_func_ref, yield_mode, *args, **kwargs)` | **Lazily** fetches pages on demand via a generator — `yield_mode` controls whether it yields individual records (`'record'`) or full response objects (`'response'`) |
| `list_call_get_up_to_limit(list_func_ref, record_limit, page_size, *args, **kwargs)` | Eagerly fetches only up to a specified record limit |
| `list_call_get_up_to_limit_generator(...)` | Lazy version of the above |

```python
# Correct pattern — guaranteed to get every compartment, not just the first page
all_compartments = oci.pagination.list_call_get_all_results(
    identity_client.list_compartments,
    compartment_id=tenancy_id,
    compartment_id_in_subtree=True   # recurses into every nested sub-compartment, not just direct children
).data
```
- **`compartment_id_in_subtree=True`** is a precise, specific, and very useful parameter to know — without it, a compartment listing call only returns *direct* children, silently missing anything nested deeper (a direct callback to Topic 1's compartment nesting content).

---

## 4. A Real, Citable Example — Auditing Stale API Keys Across Identity Domains

A genuine, published Oracle pattern (worth describing almost verbatim if asked "describe a script you've written or would write"):

```python
def discover_all_auditable_domains():
    all_comps = oci.pagination.list_call_get_all_results(
        identity_client.list_compartments,
        compartment_id=tenancy_id,
        compartment_id_in_subtree=True
    ).data
    all_comps.append(identity_client.get_compartment(compartment_id=tenancy_id).data)

    all_domains_info = []
    for comp in all_comps:
        domains_in_comp = oci.pagination.list_call_get_all_results(
            identity_domains_client.list_domains,
            compartment_id=comp.id
        ).data
        for dom in domains_in_comp:
            if dom.lifecycle_state == 'ACTIVE' and dom.url:
                all_domains_info.append({
                    "url": dom.url,
                    "display_name": dom.display_name,
                    "compartment_name": comp.name
                })
    return all_domains_info
```

This pattern — **recursively discover every compartment, then every identity domain within each, then audit a specific security attribute (stale API keys) across all of them** — is exactly the shape of script a Senior OCI Security Engineer should be able to describe from memory: full-tenancy discovery via `compartment_id_in_subtree`, correct pagination throughout, then a targeted security check layered on top.

### `showoci` — worth knowing by name
An open-source (community-maintained, not an official Oracle product) reporting tool built entirely on the Python SDK — extracts a full inventory of nearly every resource type across a tenancy, supports **both** user-based and instance-principal-based authentication, and can output to console, CSV, or JSON (including loading straight into an Autonomous DB for further analysis). **Worth naming as the standard go-to OCI inventory/reporting tool** many consultants reach for before writing something custom — a strong, specific answer if asked "how would you get a full picture of what's in a client's tenancy quickly."

---

## 5. Common Python/OCI SDK Security Automation Patterns

- **Bulk user/group access review**: paginate through all users/groups, cross-reference group membership against a defined "high-privilege" list, flag anomalies — the scripted version of the periodic access review evidence from Topic 13.
- **Cloud Guard problem triage**: pull open Cloud Guard problems via the SDK, filter by risk level and detector type (Topic 6), and push a summarized digest to a notification channel — useful when the built-in Notifications/Events routing (Topic 6) needs custom formatting or business logic layered on top.
- **Error handling**: OCI SDK calls raise `oci.exceptions.ServiceError` on API failures — a robust script wraps calls in `try/except oci.exceptions.ServiceError as e:` and inspects `e.status` / `e.code` to distinguish a transient issue (retry-worthy) from a genuine permissions or configuration problem (not retry-worthy, needs escalation).

---

## 6. PL-SQL — Database-Layer Access Troubleshooting

The core DBA views used to answer "what can this user actually do, and how did they get that access" — foundational, stable Oracle Database knowledge that directly complements Data Safe's Activity Auditing (Topic 9):

| View | What it answers |
|---|---|
| **`DBA_USERS`** | All database accounts — status, profile, last login date |
| **`DBA_ROLE_PRIVS`** | Which roles are granted to which users (or to other roles — roles can nest) |
| **`DBA_SYS_PRIVS`** | System-level privileges granted directly (not via a role) |
| **`DBA_TAB_PRIVS`** | Object-level privileges (SELECT/INSERT/UPDATE/DELETE) granted on specific tables |
| **`DBA_PROFILES`** | Password policy/profile settings per user — directly feeds Data Safe's User Assessment signals (Topic 9) |
| **`UNIFIED_AUDIT_TRAIL`** | The **current, modern** audit architecture (12c+) — this is what Data Safe's Activity Auditing actually collects from |
| **`DBA_AUDIT_TRAIL`** | The **legacy/traditional** audit view — still referenced in older environments, but `UNIFIED_AUDIT_TRAIL` is the current standard; know both names but lead with Unified Auditing as the current answer |
| **`V$SESSION`** | **Currently active** sessions — who's connected right now, from where, running what |

### The critical troubleshooting concept: privileges can arrive two ways
A user's *effective* access is the union of **directly granted privileges** (`DBA_SYS_PRIVS`, `DBA_TAB_PRIVS`) **and** privileges inherited through **role membership** (`DBA_ROLE_PRIVS`) — and **roles can be nested** (a role granted to another role). A real troubleshooting query has to walk this whole chain, not just check one view in isolation — checking only `DBA_TAB_PRIVS` and concluding a user has no access to a table, while missing that they have it through a role three levels deep, is a classic, avoidable mistake.

```sql
-- Direct object privileges
SELECT grantee, table_name, privilege FROM DBA_TAB_PRIVS WHERE grantee = 'APP_USER';

-- Roles this user holds directly
SELECT granted_role FROM DBA_ROLE_PRIVS WHERE grantee = 'APP_USER';

-- Recursive: what does each of those roles grant, including nested roles
-- (walk DBA_ROLE_PRIVS again using each granted_role as the new grantee)
```

---

## 7. VBA — A Real, If Smaller, Piece of the Toolkit

- In Big-4 consulting delivery specifically, **VBA-driven Excel automation** remains genuinely common for building **SOD conflict matrices**, formatting **client-deliverable compliance evidence** (Topic 13's audit-evidence artifacts), and automating repetitive report generation from exported access-review data.
- It's the lowest-ceiling of the three automation tools listed in the JD — keep your answer honest and proportionate: cite it as a real, practical tool for client-facing deliverable formatting, not as a platform automation tool on par with Python or Terraform.

---

## 8. Common Troubleshooting / Gotchas

1. **"Our audit script is missing users/compartments"** — almost always a **pagination** bug; confirm you're using `list_call_get_all_results` (or a generator variant), not a raw single-page `list_*` call.
2. **"A compartment scan is missing nested sub-compartments"** — confirm `compartment_id_in_subtree=True` is set on the `list_compartments` call.
3. **"A user seems to have access we can't explain from `DBA_TAB_PRIVS` alone"** — walk the full role chain via `DBA_ROLE_PRIVS`, including nested roles, before concluding the access is unexplained.
4. **"An instance-principal-authenticated script is failing with a permissions error"** — verify the dynamic group's matching rule actually covers this instance, and that a policy grants that dynamic group the specific permission being called (Topics 2 and 3).

---

## 9. Anti-Patterns

1. **Writing a "quick" audit script without pagination handling** — silently incomplete results are worse than an obvious failure, because they look correct.
2. **Embedding API keys in a script meant to run on an OCI instance** instead of using Instance Principal — reintroduces exactly the credential-sprawl risk Topics 2 and 8 both warn against.
3. **Checking only `DBA_TAB_PRIVS` or only `DBA_ROLE_PRIVS` in isolation** when troubleshooting access — misses the other grant path entirely.
4. **Treating VBA as equivalent in scope to Python/Terraform** in an interview answer — overstates its role and reads as less credible than a proportionate answer.
5. **Not wrapping SDK calls in proper `ServiceError` handling** — a script that fails ungracefully on a transient API blip provides worse operational reliability than one that distinguishes retry-worthy failures from real problems.

---

## 10. Worked Example — Extending Acme-Corp

Continuing the running scenario:

1. **Quarterly access review automation**: a Python script, running via **Instance Principal** on a scheduled Compute instance, uses `list_call_get_all_results` with `compartment_id_in_subtree=True` to enumerate every compartment under `Acme-Corp`, then every group and its membership, flagging anyone in `AcmeAdmins` who wasn't there the previous quarter — direct scripted support for Topic 13's periodic access review evidence.
2. **Stale credential audit**: adapting the Section 4 pattern, the same automation walks every identity domain under Acme's tenancy and flags API keys older than 90 days for rotation review (Topic 8's key rotation governance, applied to human user API keys specifically).
3. **Database-layer troubleshooting**: when a SOD review (Topic 13) flags a user with unexpected payment-approval access, the DBA is asked to confirm — a `DBA_ROLE_PRIVS` walk reveals the access came through a nested role three levels deep, not a direct grant, explaining why it wasn't caught by an earlier, shallower review.
4. **Client deliverable**: the quarterly findings are exported and formatted into a client-ready Excel workbook via a VBA macro, consistent with Acme's existing Deloitte-delivered compliance reporting format.

This composite example demonstrates fluency across both scripting layers — OCI-platform automation via Python, and database-layer forensic troubleshooting via PL-SQL — tied directly back to the SOD/SOX and Vault governance content from earlier topics.

---

## 11. Interview Question Bank

### Theory
- "What's the preferred authentication method for a Python script running on an OCI compute instance, and why?" → *Instance Principal — no embedded credential, authenticated via a dynamic group + policy, and every call is traceable in the Audit service back to the specific instance OCID.*
- "Why does pagination matter in OCI SDK scripts specifically?" → *A raw list call only returns one page; without `list_call_get_all_results` (or a generator variant), a script can silently process an incomplete result set.*
- "What's the difference between `DBA_AUDIT_TRAIL` and `UNIFIED_AUDIT_TRAIL`?" → *`DBA_AUDIT_TRAIL` is the legacy/traditional audit view; `UNIFIED_AUDIT_TRAIL` is the current, modern audit architecture (12c+) that Data Safe's Activity Auditing actually collects from.*

### Practical / scenario
- "Describe a script you'd write to audit access across a whole tenancy." → Walk through Section 4's real pattern: recursive compartment discovery with `compartment_id_in_subtree=True`, correct pagination throughout, then a targeted security check layered on top.
- "A user appears to have database access that isn't showing up in `DBA_TAB_PRIVS` — how do you investigate?" → Walk the role grant chain via `DBA_ROLE_PRIVS`, including nested roles, since privileges can arrive through role membership rather than a direct grant.
- "How would you get a quick, full inventory of a new client's OCI tenancy?" → Mention `showoci` by name as the standard community tool built on the Python SDK, before considering writing something fully custom.

### Tricky / gotcha
- "If a script uses instance principal auth, does OCI log which specific instance made each call?" → *Yes — the Audit service records the instance's OCID as the `principalId` for every call made under instance principal authentication.*
- "Does checking `DBA_ROLE_PRIVS` alone tell you everything a user can do?" → *No — you also need `DBA_SYS_PRIVS` and `DBA_TAB_PRIVS` for direct grants, and roles themselves can be nested, so the full picture requires walking the whole chain.*
- "What happens if you call an OCI `list_*` function directly without a pagination helper?" → *You only get the first page of results — silently incomplete, not an error, which is exactly what makes it a dangerous, easy-to-miss bug in an audit script.*

---

## 12. Rapid-Fire Fact Sheet (final review, 60 seconds before the call)

- **Instance Principal** (`InstancePrincipalsSecurityTokenSigner`) = preferred auth for scripts running inside OCI; needs a **dynamic group + policy**; CLI setup via `oci setup instance-principal`; every call logged in **Audit** with the instance OCID as `principalId`.
- **Pagination is the #1 SDK gotcha**: use `list_call_get_all_results` / `list_call_get_all_results_generator` / `list_call_get_up_to_limit(_generator)` — never trust a raw single-page `list_*` call for a security audit script.
- **`compartment_id_in_subtree=True`** recurses into nested sub-compartments — omit it and you silently miss anything not a direct child.
- **`showoci`** — community-maintained, Python-SDK-based full tenancy inventory/reporting tool, supports user and instance-principal auth, outputs CSV/JSON/Autonomous DB.
- SDK errors raise **`oci.exceptions.ServiceError`** — inspect `.status`/`.code` to distinguish transient vs. genuine failures.
- PL-SQL troubleshooting views: **`DBA_USERS`, `DBA_ROLE_PRIVS`, `DBA_SYS_PRIVS`, `DBA_TAB_PRIVS`, `DBA_PROFILES`, `V$SESSION`.**
- **`UNIFIED_AUDIT_TRAIL`** = current/modern audit architecture (what Data Safe collects from, Topic 9). **`DBA_AUDIT_TRAIL`** = legacy — know both names.
- **Privileges arrive two ways** — direct grants and role membership (roles can nest) — a full access picture requires walking both, not checking one view in isolation.
- **VBA** = real but proportionate — Excel/compliance-deliverable automation in Big-4 consulting delivery, not a platform automation tool on par with Python/Terraform.

---

*You now have everything needed to speak fluently and confidently on Python/OCI SDK scripting and PL-SQL troubleshooting — including real, citable script patterns — in both interviews.*
