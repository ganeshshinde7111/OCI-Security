# DevSecOps & CI/CD Security — Master Guide
### Role: Senior OCI Cloud Infrastructure Engineer / Senior OCI Security Engineer / Senior OCI Cloud Admin
*Verified against current Oracle documentation — this is the single source you need for this topic.*

*Flagged as a "nice to have" in the Workstreet JD — keep answers credible and proportionate rather than overreaching, but the depth below covers you either way.*

---

## 1. Shift-Left Theory

**"Shift-left"** means moving security checks as early in the SDLC as possible — catching a misconfiguration or vulnerability in a pull request costs vastly less than catching it in production, where it might already be exploited. The whole DevSecOps discipline is really just systematically answering: **at which pipeline stage should each type of security check run?**

---

## 2. The Four Core Scanning Categories — Know What Each Catches

| Category | What it checks | When it runs |
|---|---|---|
| **SAST** (Static Application Security Testing) | Source code itself, without executing it — SQL injection patterns, hardcoded secrets, insecure crypto usage | Earliest — every commit/PR |
| **SCA** (Software Composition Analysis) | Third-party/open-source dependencies for **known CVEs** | Build time, alongside SAST |
| **IaC scanning** | Terraform/config-as-code for misconfigurations **before** anything is ever deployed (public buckets, missing encryption, overly permissive IAM) — direct complement to Topic 15 | Build time, before `apply`/`plan` approval |
| **DAST** (Dynamic Application Security Testing) | A **running** application from the outside — black-box style — catches things SAST structurally cannot (auth bypass, business logic flaws) | Later — against a deployed test/staging environment |

**Interview-ready framing**: *"SAST and SCA and IaC scanning all run before anything is deployed — they're the 'shift-left' checks. DAST necessarily needs something actually running, so it sits later in the pipeline, against a test environment, not production."*

---

## 3. OCI DevOps — Oracle's Native CI/CD Service

- **OCI DevOps is a free service** (Oracle doesn't charge for the orchestration itself — you pay for the underlying compute, storage, and registry usage it consumes) with four core components:
  1. **Code Repositories** — Git-style repos (comparable to GitHub/GitLab/Azure DevOps), billed for storage only.
  2. **Build Pipelines** — CI: triggered by commits, pull requests, or release tags; gathers resources from code repos, library repos (NPM, Maven, PyPI), and container registries; produces build artifacts.
  3. **Artifact Registry / Container Registry** — stores build outputs (Docker images, Helm charts, generic binaries, manifests).
  4. **Deployment Pipelines** — CD: pulls artifacts and deploys them to a target (OKE, Functions, Compute, and others).

### The single most important security fact about OCI DevOps
- **Deployment Pipelines authenticate to their target environment via a Service Principal — an OCI Dynamic Group with access inherited from OCI Security Policies.** **No credentials need to be embedded in the pipeline configuration at all** — this is the exact same credential-free, dynamic-group-based pattern from Topic 2, applied specifically to CI/CD.
- **This is a genuinely strong, precise point to make**: OCI DevOps pipelines don't need a stored deployment credential the way many third-party CI/CD tools require a service account key — access is entirely policy-driven, the same governance model as everything else in this whole guide series.

---

## 4. Application Dependency Management (ADM) — OCI's Native SCA Tool

- When a project is onboarded into OCI DevOps, it's automatically scanned for **dependency vulnerabilities** by the **Application Dependency Management** service — Oracle's own native SCA tool.
- Results surface as a **Knowledge Base** within the DevOps panel — a concrete, citable name if asked "does OCI have native dependency scanning."

---

## 5. Container Image Scanning

- **OCI Container Registry auto-scans every pushed image against a CVE database by default** — already flagged in Topic 6 as feeding Cloud Guard's Configuration Detector problems; this is the exact same capability, now viewed from the CI/CD-pipeline angle rather than the posture-management angle.
- Third-party tools (**Trivy, Grype**) are common complements/alternatives for teams wanting deeper OS-package-level scanning or a tool-agnostic pipeline step that works the same way across multiple registries.

---

## 6. IaC Scanning — Direct Topic 15 Tie-In

- **Checkov, tfsec, Terrascan** — scan Terraform configuration *before* it's ever applied, catching exactly the kind of misconfiguration Cloud Guard (Topic 6) and Security Zones (Topic 7) would otherwise have to catch **after** deployment.
- **Correct pipeline placement**: run these scans on every pull request touching `.tf` files, **before** the `plan`/`apply` approval gate from Topic 15 — shifting the same class of finding from "detected in production" to "blocked in review."

---

## 7. Secret Scanning — The Preventive Complement to Topic 19's Leaked-Key Scenario

- **gitleaks, truffleHog** — scan commit history and diffs for accidentally-committed credentials **before** they ever reach a shared repository (or immediately flag them if they already have).
- **Direct tie-in**: this is the *preventive* control for exactly the incident described in Topic 19's Scenario 1 (a leaked API key) — a mature pipeline catches the committed secret in the PR itself, rather than relying entirely on incident response after the fact.

---

## 8. Software Supply Chain Integrity — Beyond Just Scanning

### SBOM (Software Bill of Materials)
- A formal, structured inventory of every component and dependency in a piece of software — increasingly a **contractual and regulatory requirement** (driven significantly by US federal software supply chain policy), not just a nice-to-have artifact.
- A mature SCA process (Section 2/4) should be generating this as a natural byproduct, not as a separate manual exercise.

### SLSA (Supply-chain Levels for Software Artifacts)
- An industry framework/maturity model (Levels 1–4, now maintained under OpenSSF) for securing the *build process itself* — provenance tracking, build integrity, verifiable artifact signing — worth knowing by name as the reference framework this space is measured against.

### A real, concrete OCI-native supply chain integrity pattern — Helm chart signing + Vault verification
This is a genuinely strong, specific answer if asked "how would you ensure what's deployed is actually what was built, unmodified":
- **Build pipeline**: signs the Helm chart (and container image) as part of the build stage, delivering the signed artifact to the Artifact Registry/Container Registry.
- **Deploy pipeline**: before deploying, **verifies the Helm chart's signature against a key stored in OCI Vault** (Topic 8) — if the signature doesn't validate, the deployment doesn't proceed.
- This directly closes the exact gap SLSA's provenance/integrity levels are concerned with: proving what's about to be deployed is genuinely the artifact that was built and tested, not something tampered with in between — using Vault (Topic 8) as the trust anchor.

---

## 9. Securing the Pipeline Itself — The Pipeline Is a Target

A well-established, industry-wide principle worth stating explicitly (this is the direct lesson behind incidents like the SolarWinds supply-chain compromise): **the CI/CD pipeline is itself a privileged path into your environment, and therefore a target in its own right — a pipeline that ships secure software but is itself insecure just relocates the weak point.**

Concrete practices that follow from this:
- **Pipeline credentials should be least-privilege and short-lived**, ideally backed by workload/service-principal identity (Section 3's Dynamic Group pattern) rather than long-lived stored keys.
- **The registry a pipeline pushes to and pulls from must itself be trusted and access-controlled** — an attacker who can push to your registry can bypass every scan that already ran.
- **The pipeline's own configuration should be reviewed like code** — because an attacker who controls the pipeline definition controls what actually runs, regardless of how well the application code itself was scanned.

---

## 10. Gating Strategy — Block vs. Warn

- Not every finding should block a build — a blanket "fail on any finding" pipeline quickly gets bypassed or ignored by frustrated teams.
- **Reasonable default pattern**: **critical/high-severity** SAST, SCA, and IaC findings **block** the pipeline; medium/low findings **warn** and get tracked, not silently ignored. This mirrors the same risk-based prioritization principle from Topic 6's Cloud Guard responder design (auto-remediate high-confidence findings, notify-only for the rest) and Topic 10's "prioritize what you alert on" guidance — a consistent philosophy running through this entire guide series.

---

## 11. Common Troubleshooting / Gotchas

1. **"Our OCI DevOps deployment pipeline can't reach the target environment"** — check the pipeline's Dynamic Group matching rule and the governing IAM policy (Topics 2–3) — there's no embedded credential to check, since the whole point is that it authenticates via Service Principal.
2. **"A vulnerable dependency shipped even though we thought we had scanning"** — confirm ADM (or an equivalent SCA tool) is actually onboarded for that specific project, not just assumed to be running tenancy-wide.
3. **"A deployment succeeded with a tampered artifact"** — check whether the deploy pipeline is actually verifying the artifact's signature against Vault, or just pulling and deploying without that check.

---

## 12. Anti-Patterns

1. **Treating DAST as a substitute for SAST/SCA/IaC scanning** — it catches a different class of issue and necessarily runs later; skipping the earlier checks just delays discovery, doesn't replace the need for them.
2. **Embedding long-lived deployment credentials in pipeline configuration** when a Dynamic-Group/Service-Principal pattern is available — reintroduces exactly the credential-sprawl risk this whole series has warned against (Topics 2, 8, 16).
3. **Scanning artifacts but never verifying what actually gets deployed matches what was scanned** — without signing + verification, a scan result provides false confidence if the deployed artifact could still be swapped afterward.
4. **A blanket "block on any finding" policy** that gets routed around by frustrated engineers — undermines the whole program's credibility; use risk-based gating instead.
5. **Treating the pipeline's own configuration as exempt from security review** — it's not "just config," it's a privileged, executable path into the environment.

---

## 13. Worked Example — Extending Acme-Corp

Continuing the running scenario, Acme's application deployment pipeline for a customer-facing service:

1. **Build pipeline** (OCI DevOps): on every PR, runs SAST + secret scanning (gitleaks) + IaC scanning (Checkov against any `.tf` changes) — critical findings block the merge.
2. **SCA**: Application Dependency Management automatically flags a high-severity CVE in a transitive dependency — blocks the build until patched.
3. **Container image**: built, pushed to OCI Container Registry, auto-scanned against the CVE database (Topic 6's native scanning) as a second, independent check.
4. **Signing**: the build pipeline signs the resulting Helm chart; the artifact lands in Artifact Registry alongside the signed container image.
5. **Deploy pipeline**: authenticates to the target OKE cluster via a Dynamic Group Service Principal (Section 3) — no stored credential anywhere in the pipeline definition — and **verifies the Helm chart signature against Acme's Vault key** (Topic 8) before deploying; a signature mismatch halts the deployment outright.
6. **Post-deploy**: DAST runs against the newly deployed staging environment as a final check before promotion to production.

This composite example demonstrates the full shift-left story end to end — from PR-time scanning through credential-free deployment and cryptographic artifact verification — a strong answer if asked to "design a secure CI/CD pipeline for a new client on OCI."

---

## 14. Interview Question Bank

### Theory
- "What's the difference between SAST, DAST, and SCA?" → *SAST analyzes source code statically for issues like injection patterns or hardcoded secrets; SCA scans third-party dependencies for known CVEs; DAST tests a running application from the outside, catching issues like auth bypass that only appear at runtime.*
- "Why does DAST necessarily run later in the pipeline than SAST/SCA/IaC scanning?" → *It requires something actually deployed and running to test against — it can't happen at PR time the way static/dependency/config checks can.*

### Practical / scenario
- "How does an OCI DevOps deployment pipeline authenticate to its target environment?" → *Via a Service Principal — a Dynamic Group with access inherited from OCI IAM policy — no embedded credential in the pipeline configuration at all.*
- "How would you prove a deployed artifact hasn't been tampered with since it was built and scanned?" → Walk through Section 8's Helm chart signing + Vault-based signature verification pattern — sign at build time, verify at deploy time, halt on mismatch.
- "Design a gating strategy for a new client's CI/CD pipeline." → Risk-based: critical/high findings block, medium/low findings warn and get tracked — not a blanket all-or-nothing policy.

### Tricky / gotcha
- "Does OCI have native dependency vulnerability scanning?" → *Yes — Application Dependency Management (ADM), automatically applied when a project is onboarded into OCI DevOps, surfaced via a Knowledge Base in the DevOps panel.*
- "Is scanning an artifact enough to guarantee what gets deployed is safe?" → *No — without signing and signature verification at deploy time, a scan result doesn't guarantee the artifact that's actually deployed is the same one that was scanned.*
- "Should a CI/CD pipeline's own configuration be exempt from security review since it's 'just config, not application code'?" → *No — the pipeline is a privileged path into the environment and a target in its own right; its configuration should be reviewed like code.*

---

## 15. Rapid-Fire Fact Sheet (final review, 60 seconds before the call)

- **Shift-left** = catch issues as early in the SDLC as possible; a PR-time finding is far cheaper than a production incident.
- **4 categories**: **SAST** (static code), **SCA** (dependency CVEs), **IaC scanning** (Terraform misconfig, pre-deploy, direct Topic 15 tie-in), **DAST** (running app, necessarily later).
- **OCI DevOps** = free CI/CD service: Code Repositories, Build Pipelines, Artifact/Container Registry, Deployment Pipelines.
- **Deployment Pipelines authenticate via a Dynamic Group Service Principal** — **zero embedded credentials**, same pattern as Topic 2's instance/resource principal, applied to CI/CD.
- **Application Dependency Management (ADM)** = OCI's native SCA tool, auto-scans on project onboarding, results in a DevOps panel Knowledge Base.
- **OCI Container Registry auto-scans every pushed image** against a CVE database by default (Topic 6 tie-in).
- **Secret scanning** (gitleaks/truffleHog) = the preventive complement to Topic 19's leaked-API-key incident scenario.
- **SBOM** = formal dependency inventory, increasingly a hard requirement. **SLSA** = the reference maturity framework (Levels 1–4, OpenSSF) for build/provenance integrity.
- **Real OCI-native supply chain integrity pattern**: build pipeline **signs** the Helm chart → deploy pipeline **verifies against a Vault key** before deploying — direct Topic 8 tie-in.
- **The pipeline itself is a privileged target** — least-privilege/short-lived pipeline credentials, trusted/access-controlled registries, and pipeline config reviewed like code.
- **Gating**: risk-based (block critical/high, warn on medium/low) — not blanket all-or-nothing, which just gets bypassed.

---

*You now have everything needed to speak fluently and confidently on DevSecOps and CI/CD security — including OCI DevOps' genuine native capabilities — in the Workstreet interview specifically.*
