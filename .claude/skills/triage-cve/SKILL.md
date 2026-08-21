---
name: triage-cve
description: >-
  Decides whether existing CVE Jiras should be kept and fixed or closed, using
  Red Hat (then cve.org) CVSS/severity and whether the affected RHOAI version is
  listed as supported. Use when triaging CVE tickets, a severity × support
  matrix, or whether to close a CVE Jira.
---

# Triage CVE

One job: keep-and-fix vs close for **existing** CVE Jiras. Assessment only: do not create Jiras, change code, comment, or transition.

## Inputs

Ask if missing:

- **Jira key(s)** — one or more CVE tickets to triage

If Jira tools are missing, stop and tell the user to set up Jira MCP. Target repository, team name, and component are not required.

Batch: run the steps below independently per issue. Report keep vs close in this conversation only. Do not write to Jira.

## Per issue

1. **Load the Jira.** Read summary, description, status, and Affects Version (use field names, not IDs). Extract `CVE-YYYY-NNNNN`. If there is no CVE id, skip this issue and ask.

2. **Affected version.** In order: RHOAI version in the **title**; else **Affects Version**; else treat as **default / main / master**. Match product versions on major.minor (e.g. `3.2` and `3.2.0` are the same).

3. **CVSS and severity** (always report score, qualitative severity, and source):
   - First: `GET https://access.redhat.com/hydra/rest/securitydata/cve/<CVE>.json` — use Red Hat threat severity and CVSSv3.
   - If not found: `GET https://cveawg.mitre.org/api/cve/<CVE>` ([cve.org](https://www.cve.org/)). Map High → Important, Medium → Moderate, Critical → Critical, Low → Low.

4. **Support.** Look up listed RHOAI versions at runtime (Product Life Cycle API `GET https://access.redhat.com/product-life-cycles/api/v1/products` for OpenShift AI Self-Managed, or the [lifecycle page](https://access.redhat.com/support/policy/updates/rhoai-sm/lifecycle)). Never hardcode dates.
   - **Supported** — version is listed. When keeping a product-version fix, quote the support end date.
   - **Unsupported** — version is not listed (dead RHOAI branch).
   - Default branch is not a product version: treat as will-ship (proactive).

5. **Decide** with the matrix. Write a short why: CVE, score, source, version, supported or not, SLA due date if keeping.

6. **Keep** — report KEEP in this conversation (CVE, score, source, version, support end, SLA, fix scope). Do not comment on the Jira. Do not start `resolve-cve` until the user asks.

7. **Close** — report CLOSE in this conversation with the why. Do not comment or transition.

SLA clock: Jira created date. Critical **7** calendar days, Important **28**, Moderate **57**.

## Matrix

Severity is Red Hat’s (or the mapped cve.org label).

| Severity | CVSS | Default / main / master | Supported (listed on lifecycle page) | Unsupported (not listed) |
| --- | --- | --- | --- | --- |
| Critical | any | Keep, fix. SLA 7d | Keep, fix. SLA 7d. State support end | Recommend close |
| Important | any | Keep, fix. SLA 28d | Keep, fix. SLA 28d. State support end | Recommend close |
| Moderate | ≥ 7.0 | Keep, fix. SLA 57d | Keep, fix. SLA 57d. State support end | Recommend close |
| Moderate | < 7.0 | Keep, fix on **default only**. SLA 57d | Recommend close. Do not resolve on the RHOAI branch | Recommend close |
| Low | any | Recommend close | Recommend close | Recommend close |

Mixed versions on one Jira: **keep** if any affected version is default, or is supported and in-scope for a fix (Critical, Important, or Moderate with CVSS ≥ 7.0). **Recommend close** when the Jira is only for an unsupported (dead) RHOAI branch, or only for a supported version that is Moderate with CVSS < 7.0.

## Next skill

`resolve-cve` — fix keeps only (not written yet). Invoke only when the user asks. Pass Jira, CVE, and fix scope.
