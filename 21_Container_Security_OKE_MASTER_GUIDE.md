# Container Security (OKE / Docker / Kubernetes) — Master Guide
### Role: Senior OCI Cloud Infrastructure Engineer / Senior OCI Security Engineer / Senior OCI Cloud Admin
*Verified against current Oracle documentation — this is the single source you need for this topic.*

*Flagged as a "nice to have" in the Workstreet JD — but OKE's security model turns out to be a direct, elegant extension of everything already covered in this series, so it's worth genuine depth.*

---

## 1. OKE Overview

**OKE (Oracle Container Engine for Kubernetes)** is Oracle's fully-managed, **CNCF-certified-conformant** Kubernetes service. Built-in security features, per Oracle's own overview — know this list: **data encryption at rest, Network Security Group support, private clusters, pod-level isolation, RBAC integration with OCI IAM, container image scanning and signing, workload identity, and OCI Audit integration.**

---

## 2. Basic vs. Enhanced Clusters — The Critical Gating Distinction

| | Basic Cluster | Enhanced Cluster |
|---|---|---|
| Guarantee | **SLO** (service-level objective) — no financial guarantee | **Financially-backed SLA**, tied to Kubernetes API server uptime |
| Control plane cost | **Free** ($0.00) | Paid |
| Node limit | Up to **1,000 nodes** | More than 1,000 |
| Virtual nodes | Not available | Available — removes the need to manually scale/upgrade/troubleshoot worker nodes |
| Add-on management | Largely your own responsibility | Granular — choose versions, opt in/out of automatic Oracle updates, per-add-on config |
| **Workload Identity** | **Not available** | **Available — Enhanced-cluster-only** |

**The single most important fact in this table**: **Workload Identity (Section 5) — arguably OKE's most important security feature — is gated to Enhanced clusters only.** If a client is running Basic clusters, this specific security capability simply isn't available to them at all — a real, concrete architectural constraint worth flagging proactively in any OKE security review, not just a footnote.

---

## 3. Access Control — A Genuinely Sophisticated Dual-Authorization Model

OKE integrates **two separate authorization layers**, and the precise relationship between them is worth knowing exactly:

- **OCI IAM**: broader permissions — controls whether a user can use the OKE API at all, and can define cluster administrators vs. cluster users at a coarse level.
- **Kubernetes RBAC**: fine-grained control via **Roles** (namespace-scoped permission sets), **ClusterRoles** (cluster-wide, including non-resource URLs like API version/health endpoints), **RoleBindings** (map a Role to a subject within one namespace), and **ClusterRoleBindings** (map a ClusterRole to a subject cluster-wide).

**The critical, precise mechanic — this is genuinely testable**: *"IAM and the Kubernetes RBAC Authorizer work together to enable users who have been successfully authorized by **at least one of them** to complete the requested Kubernetes operation."* **This is OR logic, not AND** — a user authorized by *either* layer can perform the operation. **Practical implication**: you cannot rely on one layer as a safety net for the other being too permissive — an overly broad IAM policy grants access even with a tight RBAC RoleBinding, and vice versa. Both layers need to be independently scoped correctly.

**RBAC binds directly to OCI identities via OCID** — Roles/ClusterRoles can be bound to **OCI IAM users, groups, and dynamic groups** by referencing their OCIDs in the RoleBinding/ClusterRoleBinding — meaning Kubernetes never needs its own separate identity store; it maps straight onto the identity model already covered in Topics 2–3.

---

## 4. Authentication Mechanics — How `kubectl` Actually Authenticates

- **Default, modern method**: **short-lived token configuration**, auto-generated via the Console's "Access Cluster" button (or OCI CLI). Every `kubectl` call is intercepted by a **Webhook Token authenticator**, which invokes OKE's custom authentication logic to retrieve the caller's context (their OCI IAM groups and applicable policies) — that context is then passed to the **RBAC authorizer**, which checks applicable Roles/RoleBindings to allow or deny the specific request.
- **Alternative method**: **X.509 client certificates** — an RSA key pair (minimum 2,048-bit PEM) authenticates the user, with **OCI IAM MFA supported as a genuine second factor**: the RSA key is the first factor, a code from a registered MFA device is the second — direct continuation of Topic 2's MFA content, now applied to cluster access specifically.
- **Node authorization**: a separate, dedicated authorization mode reserved specifically for worker-node **kubelet**-to-API-server communication — distinct from human user authentication entirely.
- **ABAC** (Attribute-Based Access Control) is still technically supported by upstream Kubernetes but is effectively deprecated in favor of RBAC — know the name, don't design around it.

---

## 5. Workload Identity — The Pod-Level Extension of Everything in Topic 2

**This is the single strongest, most impressive point you can make in this whole topic**: OKE Workload Identity is **conceptually identical to Topic 2's dynamic groups and instance principals** — the exact same underlying philosophy of credential-free, policy-scoped authentication — just extended **one layer deeper**, from the whole VM down to an individual pod/service account.

### Exact mechanics
- **Workload identity = the unique combination of cluster + namespace + service account.** This specific triplet is what an IAM policy condition actually references.
- You define an **OCI IAM policy scoped to a specific Kubernetes service account** — every pod using that service account can then directly call OCI APIs per the permissions in that policy, with **no embedded credential anywhere in the pod**.
- **All pods in a workload should share the same Kubernetes service account** so they share the same OCI-level identity and permission scope.
- **OCI Audit automatically tracks every API call made by a workload identity** — the exact same audit-attribution pattern as Topic 16's instance-principal-logged-with-`principalId` fact, now at the pod level.
- **Explicitly framed by Oracle as a zero-trust security improvement**: pods get access only to the specific resources their workload identity's policy grants, nothing more.

```
Pod (application code)
   │  makes an OCI API call
   ▼
OCI IAM Policy — scoped to a specific Kubernetes Service Account
   │
   ▼
OCI Resource (Object Storage, Database, Vault secret, etc.)
   +
OCI Audit logs every call automatically
```

**Interview-ready framing**: *"Workload Identity solves exactly the same problem instance principals solve for a whole VM — no embedded credentials, policy-scoped access, full audit attribution — just scoped down to the pod level via the cluster/namespace/service-account triplet instead of the instance OCID. It's the same design pattern repeating at a finer grain."* Drawing this parallel explicitly is exactly the kind of cross-topic synthesis that signals genuine platform fluency rather than memorized facts.

---

## 6. Pod Security Standards

- Kubernetes' current, upstream-standard model for restricting what a pod is allowed to do at the container-runtime level — replacing the older, now-removed PodSecurityPolicy.
- **Three levels**: **Privileged** (no restrictions), **Baseline** (blocks known privilege escalations while remaining broadly compatible), **Restricted** (heavily locked down — enforces best practices like non-root execution, no privilege escalation, dropped capabilities).
- Concrete `securityContext` settings that matter most: `runAsNonRoot: true`, `readOnlyRootFilesystem: true`, dropping unnecessary Linux capabilities, and disallowing privilege escalation — the practical implementation of "least-privilege container" as a technical setting, not just a principle.

---

## 7. Network Security — Two Independent Layers

- **Node-level**: standard OCI **Network Security Groups** (Topic content from earlier network security discussions) applied to the worker nodes themselves.
- **Pod-level**: Kubernetes-native **Network Policies** (via the cluster's CNI plugin) restrict pod-to-pod traffic to only what's explicitly needed — the direct implementation of "least-privilege network access between services" at the container-orchestration layer, independent of and complementary to the node-level NSGs.
- **Both layers matter together**: an NSG controls what can reach a *node*; a Network Policy controls what can reach a *pod* once traffic is already inside the cluster network — securing only one layer leaves the other as a gap.

---

## 8. Image Security — Pointer Back to Topic 20

Container image scanning (OCI Container Registry's native CVE scanning) and image **signing** (the Helm-chart-signing-plus-Vault-verification pattern) are already covered in full depth in **Topic 20** — that content applies directly here and isn't repeated; the key point for this topic specifically is that OKE's own deployment pipeline (via OCI DevOps) is what typically enforces it.

---

## 9. Compliance — A Direct Topic 18 Tie-In

**OKE clusters already carry attestation against major regulatory frameworks** — Oracle's own positioning explicitly cites **FedRAMP High, HIPAA, PCI, and SOC 2** as frameworks OKE is already approved/compliant against at the platform level. This is a genuinely strong, specific fact for the Workstreet interview: a client running regulated workloads on OKE inherits real compliance groundwork at the platform layer, rather than having to prove every control from scratch — directly relevant to the compliance-framework content from Topic 18.

---

## 10. Common Troubleshooting / Gotchas

1. **"A user has an overly broad IAM policy but a tight RoleBinding, and still has more access than expected"** — expected, given the OR-logic relationship (Section 3); the IAM policy alone is sufficient to grant access regardless of how tight the RBAC RoleBinding is.
2. **"We tried to set up Workload Identity but it's not available"** — confirm the cluster is **Enhanced**, not Basic; this feature is architecturally unavailable on Basic clusters.
3. **"Pods using the same service account have inconsistent OCI access"** — verify every pod in the workload is actually using the *same* Kubernetes service account; workload identity is scoped to the cluster+namespace+service-account triplet specifically.
4. **"Traffic between two pods that shouldn't be able to talk is still getting through"** — check for a missing or overly permissive Network Policy; an NSG alone doesn't restrict pod-to-pod traffic within the cluster network.

---

## 11. Anti-Patterns

1. **Assuming Basic clusters get the same security capabilities as Enhanced** — Workload Identity specifically is Enhanced-only; this needs to factor into cluster-tier selection during initial design, not be discovered later.
2. **Tightening only IAM policy or only RBAC and assuming that's sufficient** — because of the OR-logic relationship, both layers independently need correct, least-privilege scoping.
3. **Giving every workload its own separate service account "for clarity" without a real access-boundary reason** — unnecessarily fragments the workload identity model; pods that genuinely operate as one workload should share one service account.
4. **Relying on node-level NSGs alone for network segmentation** — misses pod-to-pod traffic control entirely; Network Policies are a separate, necessary layer.
5. **Embedding OCI credentials in a pod's environment variables/config** instead of using Workload Identity — reintroduces exactly the credential-sprawl problem Topics 2 and 8 warn against, now inside a container.

---

## 12. Worked Example — Extending Acme-Corp

Continuing the running scenario: Acme runs a customer-facing microservice on OKE that needs to read a Vault secret and write to an Object Storage bucket.

1. **Cluster tier**: Acme provisions an **Enhanced cluster** specifically because Workload Identity is a hard requirement for their security design — a Basic cluster was ruled out early for this reason.
2. **Access control**: `AcmeDevEngineers` (Topic 2's IAM group) get IAM-level `use` rights on the OKE API for this cluster; separately, a Kubernetes `RoleBinding` scoped to the `payments-service` namespace grants them only `get`/`list` on Pods and Deployments — deliberately scoped tightly on **both** the IAM and RBAC layers, given the OR-logic relationship from Section 3.
3. **Workload Identity**: the microservice's pods all share a single Kubernetes service account, `payments-app-sa`, in the `payments` namespace. An IAM policy scoped to the workload identity `AcmeCluster/payments/payments-app-sa` grants exactly `use secret-family` (for the Vault secret, Topic 8) and `manage objects` on one specific bucket — nothing more.
4. **Audit**: every API call the pod makes under this identity is automatically tracked in OCI Audit (Topic 10), giving Acme's SOC full attribution without any embedded credential ever existing inside the pod.
5. **Network**: node-level NSGs restrict which subnets can reach the worker nodes at all; a Kubernetes Network Policy inside the cluster further restricts the `payments-service` pods to only communicate with the specific internal services they actually depend on.
6. **Compliance**: because this workload processes payment data, Acme's compliance team leans on OKE's existing **PCI**-relevant platform attestation (Section 9) as part of their broader PCI DSS evidence package, rather than proving every infrastructure control from first principles.

This composite example demonstrates the full OKE security story end to end — cluster tier selection driven by a real security requirement, dual-layer access control, pod-level credential-free identity, defense-in-depth networking, and compliance leverage — a strong answer if asked to "design secure OKE access for a new client workload handling sensitive data."

---

## 13. Interview Question Bank

### Theory
- "What's the relationship between OCI IAM and Kubernetes RBAC in OKE — is it AND or OR?" → *OR — a user authorized by either layer can complete the operation; both need independent, correct scoping since neither is a reliable backstop for the other.*
- "What's the exact identity OKE Workload Identity is scoped to?" → *The unique combination of cluster, namespace, and Kubernetes service account.*
- "Is Workload Identity available on every OKE cluster?" → *No — Enhanced clusters only; it's architecturally unavailable on Basic clusters.*

### Practical / scenario
- "How would you let a pod securely read a Vault secret without embedding credentials?" → OKE Workload Identity — scope an IAM policy to the pod's Kubernetes service account, granting exactly the `secret-family` access needed, with every call automatically tracked in OCI Audit.
- "A client is deciding between Basic and Enhanced OKE clusters for a security-sensitive workload — what do you tell them?" → If Workload Identity (or virtual nodes, granular add-on management, or an SLA) is required, Enhanced is the only option — Basic doesn't support it at all.
- "How would you restrict pod-to-pod traffic within a cluster, beyond node-level network security?" → Kubernetes Network Policies via the CNI — a separate, necessary layer independent of node-level NSGs.

### Tricky / gotcha
- "If a user's IAM policy is overly broad but their Kubernetes RoleBinding is tightly scoped, are they still restricted?" → *No — because of the OR-logic relationship, the broad IAM policy alone is sufficient to grant access, regardless of how tight the RBAC binding is.*
- "Can Kubernetes RBAC bind directly to an OCI dynamic group?" → *Yes — RoleBindings/ClusterRoleBindings can reference OCI users, groups, and dynamic groups by OCID.*
- "Does an OKE cluster inherit any compliance attestation automatically, or does every control need to be proven from scratch?" → *OKE itself is already positioned against major frameworks (FedRAMP High, HIPAA, PCI, SOC 2) at the platform level — a real head start for a client's compliance evidence, not a from-scratch effort.*

---

## 14. Rapid-Fire Fact Sheet (final review, 60 seconds before the call)

- **OKE = CNCF-certified-conformant**, fully managed. Built-in security: encryption at rest, NSG support, private clusters, pod isolation, RBAC+IAM integration, image scanning/signing, **Workload Identity**, OCI Audit.
- **Basic**: free control plane, SLO only, up to 1,000 nodes, **no Workload Identity**. **Enhanced**: financially-backed SLA, virtual nodes, granular add-ons, **Workload Identity available**, >1,000 nodes.
- **Access control = OR logic**: IAM **or** Kubernetes RBAC — either alone is sufficient to authorize; both need independent correct scoping.
- **Role** = namespace-scoped; **ClusterRole** = cluster-wide + non-resource URLs. **RoleBinding**/**ClusterRoleBinding** bind these to subjects, directly via **OCID** — including dynamic groups.
- **Auth methods**: short-lived token (Webhook Token authenticator → RBAC authorizer) is default; X.509 cert + OCI IAM MFA is the alternative; separate **node authorization** mode for kubelet.
- **Workload Identity** (Enhanced-only): identity = **cluster + namespace + service account**; IAM policy scoped to that service account; **every pod in a workload should share one service account**; **OCI Audit tracks every call automatically** — the direct pod-level extension of Topic 2's instance principal/dynamic group pattern.
- **Pod Security Standards**: Privileged / Baseline / **Restricted** (non-root, no privilege escalation, dropped capabilities).
- **Two independent network layers**: node-level **NSGs** + pod-level **Network Policies** — both needed, neither substitutes for the other.
- **OKE already carries platform-level attestation**: **FedRAMP High, HIPAA, PCI, SOC 2** — real compliance leverage (Topic 18 tie-in).
- Image scanning/signing: covered fully in **Topic 20** — OCI Container Registry native CVE scanning + Helm-chart-signing/Vault-verification pattern.

---

*You now have everything needed to speak fluently and confidently on OKE and container security — with the Workload Identity-to-Topic-2 parallel as your strongest differentiator — in the Workstreet interview specifically.*
