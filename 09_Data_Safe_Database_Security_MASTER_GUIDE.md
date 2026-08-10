# Data Safe (Database Security) — Master Guide
### Role: Senior OCI Cloud Infrastructure Engineer / Senior OCI Security Engineer / Senior OCI Cloud Admin
*Verified against current Oracle documentation — this is the single source you need for this topic.*

---

## 1. Overview — Eight Core Features

**Oracle Data Safe is a unified database security control center** for Oracle databases — in OCI, Cloud@Customer, other clouds (including AWS RDS for Oracle), and on-premises. The complete, official feature list — **know all eight**:

1. **Security Assessment**
2. **User Assessment**
3. **Data Discovery**
4. **Data Masking**
5. **Activity Auditing**
6. **Security Policies**
7. **SQL Firewall**
8. **Alerts**

This refines the shorter list from Topic 1's guide — **Security Policies and Alerts are distinct, separately-managed features**, not folded into auditing.

---

## 2. Security Assessment

- Examines **database configurations, user accounts, and security controls**, then produces findings with **remediation recommendations**.
- Recommendations are explicitly benchmarked against **STIG (Security Technical Implementation Guides), CIS (Center for Internet Security) Configurations, and GDPR** guidance — a direct, concrete tie to Topic 6's compliance framework content, but applied at the database configuration layer specifically.
- This is your baseline health-check tool — run it first on any newly registered target before layering on other features.

---

## 3. User Assessment

- Identifies **the riskiest database accounts** — the ones that would cause the most damage if compromised — and reviews the privileges granted to them.
- Evaluates concrete profile signals: **user type, password policy, last login, password age**.
- **User Assessment Baselines**: once established, flags automatically when **new accounts are added or an existing account's privileges change** — a drift-detection pattern conceptually similar to Cloud Guard's configuration detectors (Topic 6), but scoped specifically to database user/privilege state.
- Can be wired to **OCI Events** for proactive notification when baseline drift occurs — the same Events integration pattern from Topic 6.

---

## 4. Data Discovery (Sensitive Data Discovery)

- Ships with a library of **150+ predefined sensitive data types**, covering categories like personal identifiers, IT data, financial data, healthcare data, and employment data — and this library is **extensible with custom data types**.
- Predefined sensitive data types **come bundled with predefined masking formats**, directly linking discovery output to the masking capability (Section 5) — discovery isn't just a report, it's the input to your masking strategy.
- Output tells you the **data type, location, and volume** of sensitive data across a database, which is what actually drives risk prioritization and masking scope decisions.

---

## 5. Data Masking

- Replaces sensitive data with **realistic but fictitious information** — critical for creating safe non-production (dev/test) copies of production data without exposing real sensitive values to a broader population of engineers.
- **50+ included masking formats**, reusable **masking templates**, and support for **custom formats** for organization-specific requirements.
- **Don't confuse the two numbers**: **150+ sensitive data *types*** (Data Discovery) vs. **50+ masking *formats*** (Data Masking) — related but distinct catalogs, and mixing them up under interview pressure is an easy, avoidable mistake.

---

## 6. Activity Auditing

- Collects audit records directly from target databases and centralizes **audit policy management** across the fleet.
- **Audit Insights** proactively identifies **inefficient or overly noisy audit policies** — helping you tune signal-to-noise before you're drowning in low-value audit volume.
- Supports both **regulatory compliance** and **forensic/post-incident investigation** use cases.
- **Concrete quota worth knowing**: Autonomous Database includes **1 million audit records per database per month** at no extra charge when using Data Safe's audit collection — a real, specific number that signals genuine familiarity if you cite it.
- **Active Data Guard integration**: when a target has Data Guard associations, Data Safe can audit the **primary and all standby databases as a single logical target**, with multiple unified audit trails — meaning you don't have to register and manage each standby as a separate, disconnected target.

---

## 7. SQL Firewall — The Newest, Most Technically Interesting Feature

- **This is genuinely important to get right**: SQL Firewall is **built directly into the Oracle AI Database 26ai kernel itself** — Data Safe is the **management/policy layer** on top, not the enforcement engine. The actual blocking happens inside the database engine.
- **How it works — a learning-based, zero-trust model**:
  1. **Enable SQL Firewall** on the 26ai target database.
  2. **Collect and baseline authorized SQL activity** for a specific database user — Data Safe learns normal application behavior: which SQL statements the app actually issues, **and the context it connects with** (network address, OS user, program used).
  3. **Generate and enforce a SQL Firewall policy** — an **allowlist** of approved SQL statements *and* approved connection paths, built directly from that learned baseline.
  4. **Monitor violations** via pre-defined **Violation Reports**, giving a fleet-wide view of anomalous SQL activity across every protected target.
- **This is explicitly framed as a zero-trust approach to database access** — protection against both SQL injection attacks and compromised/misused accounts, since even a valid, authenticated session gets blocked if its SQL or connection context deviates from the learned baseline. (This is the exact SQL Firewall concept flagged back in Topic 1 — now with the precise mechanics behind it.)

---

## 8. Alerts

- An **Alert** notifies you when a specific audit event happens on a target database.
- An **Alert Policy** defines the event to monitor — **alert policies are rule-based and triggered directly from collected audit data** (Section 6), not a separate independent detection mechanism.

---

## 9. Target Database & Registration

- A **Target Database** is any Oracle database Data Safe has been registered against — registration is a **required prerequisite** before any assessment, discovery, masking, auditing, or SQL Firewall activity can happen on it.
- **For non-Autonomous Database targets**, you must create a dedicated **Oracle Data Safe service account** directly on the target database, then **grant/revoke specific roles** on that account to control exactly which Data Safe features are enabled or disabled for that particular target — a concrete, per-target permission surface separate from OCI IAM entirely (this lives inside the database itself).

---

## 10. Connectivity Architecture — Private Endpoint vs. On-Premises Connector

Data Safe itself runs on its **own OCI-managed VCN** in your working region. To reach a target database, you use one of two connectivity mechanisms:

| | Data Safe Private Endpoint | Data Safe On-Premises Connector |
|---|---|---|
| What it is | A **VNIC with a private IP** representing the Data Safe service, placed inside **your** VCN/subnet | A **software connector** installed on a host machine, establishing an **outbound, encrypted TLS tunnel** to a "Cloud Connections Manager" sitting on Data Safe's own VCN |
| Best for | Databases with private IPs in OCI; databases on compute instances; external databases **if** you already have FastConnect/VPN Connect peering established | External/on-prem/other-cloud databases **without** existing network peering — the simpler, no-peering-required option |
| Coverage | **One private endpoint can connect to every database sharing that VCN** | **One connector can support multiple target databases** |
| Direction of connection | OCI reaches into your VCN | Connector-initiated **outbound** TLS tunnel — the connector reaches out, nothing reaches in, which is generally the more firewall-friendly posture |
| Placement guidance | — | Oracle recommends **not** installing the connector on the same host as the target database itself |

**Recommendation pattern to state confidently in an interview**: *private endpoint is preferred when the database is in OCI or reachable via established peering; on-premises connector is preferred specifically when no such peering exists* — e.g., registering an Amazon RDS for Oracle instance quickly without setting up FastConnect first.

---

## 11. Supported Targets (Broader Than Most People Assume)

- **Autonomous Database**, on-premises Oracle databases, Oracle databases on **Compute** (in OCI *or* a non-Oracle cloud), **Exadata Cloud@Customer**, and — genuinely worth knowing — **Amazon RDS for Oracle**.
- The RDS-for-Oracle support is a strong "Data Safe isn't just an OCI-only tool" fact to have ready if a client (especially at Workstreet, which serves varied startup infrastructure) has a mixed-cloud database footprint.

---

## 12. Compliance Reporting

- **Turnkey reports** map directly to major regimes: **GDPR, CCPA, DPDPA, PCI DSS, HIPAA**, and others — a direct callback to Topic 6's compliance framework table, now specifically at the database evidence layer.

---

## 13. IAM Policy for Data Safe

- **`data-safe-family`** — the top-level aggregate resource-type granting access to **every** Data Safe resource across every feature.
- **Per-feature family resource-types** exist underneath it — e.g., **`data-safe-assessment-family`** covers *both* User Assessment and Security Assessment resources specifically, without granting masking or auditing access.
- **Individual resource-types** exist for the most granular control — e.g., **`masking-reports`** covers only Data Masking report resources specifically.

```
# Broad Data Safe admin
Allow group DataSafeAdmins to manage data-safe-family in compartment Acme-Corp:Acme-Shared:Acme-Shared-Security

# Narrower: an auditor group that only needs assessment visibility, nothing else
Allow group ComplianceAuditors to read data-safe-assessment-family in compartment Acme-Corp
```

---

## 14. Common Troubleshooting / Gotchas

1. **"Data Safe can't reach my on-prem database"** — check whether you're using a private endpoint without established FastConnect/VPN peering (won't work) versus needing an on-premises connector instead.
2. **"SQL Firewall is blocking legitimate application traffic"** — the learned baseline may be incomplete; the collection/baselining phase (step 2 in Section 7) needs to capture the **full range** of the application's real SQL and connection contexts before you enforce, or legitimate variation gets treated as a violation.
3. **"My audit volume is huge and unhelpful"** — run **Audit Insights** first to identify and tune noisy/inefficient audit policies rather than just collecting everything indiscriminately.
4. **"I registered a non-Autonomous target but some Data Safe features aren't working"** — check the roles granted to the Data Safe **service account on the target database itself** — feature availability per target is controlled there, not just by OCI IAM.
5. **"Standby databases aren't showing audit data alongside the primary"** — confirm Active Data Guard association was set up correctly during registration; this is what enables the single-target, multi-trail audit view.

---

## 15. Anti-Patterns

1. **Enabling SQL Firewall enforcement before adequately baselining application behavior** — guarantees false-positive blocking of legitimate traffic.
2. **Treating Data Discovery and Data Masking as unrelated tools** — discovery output (with its bundled masking formats) should directly drive masking scope, not be run as a disconnected reporting exercise.
3. **Granting `data-safe-family` broadly when a narrower per-feature family would do** — e.g., an auditor role only needing assessment visibility shouldn't also get masking or SQL Firewall management rights.
4. **Assuming Data Safe is OCI-only** — missing the real support for Cloud@Customer, non-Oracle cloud compute, and Amazon RDS for Oracle undersells the tool's actual reach in a mixed-cloud client environment.
5. **Skipping Security Assessment as a first step** — jumping straight to masking or auditing without first establishing the configuration baseline misses the cheapest, fastest win Data Safe offers.

---

## 16. Worked Example — Extending Acme-Corp

Continuing the running scenario, Acme's Fusion/Oracle database estate inside `Acme-Corp:Acme-Prod`:

1. **Registration**: Acme's production Autonomous Database is registered as a Data Safe target via a **private endpoint** (it's already in OCI, no external peering needed).
2. **Security Assessment**: run first — benchmarked against CIS and STIG, surfacing a handful of configuration gaps to remediate before go-live.
3. **User Assessment**: flags three overprivileged service accounts; a **baseline** is established so any future unauthorized privilege change triggers an **OCI Events** notification (tying back to Topic 6's event routing).
4. **Data Discovery + Masking**: discovers PII in a customer table (tied directly to the SOD/SOX content from Topics 1 and 3); a matching predefined masking format is applied automatically when a **non-production copy** is created for Acme's QA team.
5. **Activity Auditing**: enabled with a tuned policy (via Audit Insights) to avoid drowning the 1M/month included record allowance in low-value noise.
6. **SQL Firewall**: enabled specifically on the customer PII table's access path — baseline collected from the known application service account, then enforced as an allowlist, closing off the exact kind of SQL-injection or compromised-credential scenario that would otherwise bypass IAM-layer controls entirely.

This composite example demonstrates fluency across the full Data Safe feature set in a single coherent client scenario — a strong answer if asked to "design a database security program for a new client's production Oracle environment."

---

## 17. Interview Question Bank

### Theory
- "Name Data Safe's eight core features." → *Security Assessment, User Assessment, Data Discovery, Data Masking, Activity Auditing, Security Policies, SQL Firewall, Alerts.*
- "What frameworks does Security Assessment benchmark against?" → *STIG, CIS Configurations, and GDPR guidance.*
- "Where does SQL Firewall actually enforce — in Data Safe or in the database?" → *In the Oracle AI Database 26ai kernel itself — Data Safe manages the policy, the database engine does the enforcement.*

### Practical / scenario
- "How would you roll out SQL Firewall for a sensitive table without breaking the application?" → Walk through the enable → baseline/collect → generate allowlist policy → enforce → monitor violations workflow from Section 7, emphasizing a thorough baselining period first.
- "A client's on-prem Oracle DB has no FastConnect or VPN set up to OCI — how do you connect Data Safe to it?" → *On-premises connector — it doesn't require pre-established network peering, unlike the private endpoint route.*
- "How would you scope IAM so an external auditor can see assessment results but nothing else?" → `Allow group Auditors to read data-safe-assessment-family in compartment X` — narrower than the full `data-safe-family`.

### Tricky / gotcha
- "Is the number of predefined sensitive data types the same as the number of masking formats?" → *No — 150+ sensitive data types (Data Discovery) vs. 50+ masking formats (Data Masking); related but distinct catalogs.*
- "Can Data Safe monitor a database that isn't even in Oracle Cloud?" → *Yes — it explicitly supports Cloud@Customer, non-Oracle cloud compute, on-premises, and even Amazon RDS for Oracle.*
- "Does registering a Data Guard-associated database require registering the standby separately?" → *No — Active Data Guard associations let you audit the primary and standby(s) as a single target with multiple unified audit trails.*
- "What controls which Data Safe features are active on a non-Autonomous target — OCI IAM or something else?" → *Primarily the roles granted to the dedicated Data Safe service account created directly on that target database — a permission surface separate from OCI IAM.*

---

## 18. Rapid-Fire Fact Sheet (final review, 60 seconds before the call)

- **Eight features**: Security Assessment, User Assessment, Data Discovery, Data Masking, Activity Auditing, Security Policies, SQL Firewall, Alerts.
- Security Assessment benchmarks: **STIG, CIS, GDPR**.
- User Assessment: risk-ranks accounts, evaluates password/login/age signals, **Baselines** flag drift, integrates with **OCI Events**.
- Data Discovery: **150+ sensitive data types**, extensible, bundled with matching masking formats.
- Data Masking: **50+ masking formats** (don't confuse with the 150+ sensitive types) — realistic fictitious data for non-prod.
- Activity Auditing: **Audit Insights** tunes noisy policies; **1M audit records/month free per Autonomous DB**; supports Active Data Guard single-target multi-trail auditing.
- **SQL Firewall enforces inside the Oracle AI Database 26ai kernel**, not in Data Safe itself — learn baseline → generate allowlist (SQL + connection context) → enforce → monitor violations. Zero-trust model.
- Alerts are **rule-based, triggered from audit data** via Alert Policies.
- Connectivity: **Private Endpoint** (VNIC in your VCN, needs peering for external DBs) vs. **On-Premises Connector** (outbound TLS tunnel, no peering required, supports multiple targets per connector).
- Supported targets go beyond OCI: **Cloud@Customer, non-Oracle cloud compute, Amazon RDS for Oracle.**
- Non-Autonomous targets need a **Data Safe service account on the database itself**, with granted/revoked roles controlling feature access.
- IAM: **`data-safe-family`** (everything) → **per-feature families** (e.g., `data-safe-assessment-family`) → **individual resource-types** (e.g., `masking-reports`).

---

*You now have everything needed to speak fluently and confidently on Data Safe — every feature, connectivity architecture, and access control — in both interviews.*
