# CVE triage

CVE and GitHub Security Advisory (GHSA) scanners open a lot of Jiras. Many are not worth fixing — the affected RHOAI version is already out of support, the severity and version combination falls below our fix threshold, the flaw does not apply to the named image, or the dependency is already fixed on the branch. A GHSA ticket is the same question after we resolve the GHSA to its CVE. Triage answers one question before anyone spends time on a fix: **keep and fix, or close?**

Run with `/triage-cve` or when an agent workflow explicitly names `triage-cve` — not from casual CVE or triage chat. **Hold until all three are provided:** Jira key(s), target repository (local path or clone URL), and **git branch** to inspect.

On **close**, triage shows a summary table plus the proposed resolve comment. Run `/cve-close` to set Resolution (and **VEX Justification** when that field is on the issue; otherwise the comment carries the wording), post that comment, and transition to **Resolved**.

Triage writes **CVSS Score** automatically (when missing or empty) and, **only after the package is still present** (KEEP), **SLA Date** or **Due Date** automatically. On **keep**, it drafts a short “keep open” comment (why, where found, SLA due) and **asks before posting**. We key off whether those fields are on the issue, not the issue type — Vulnerability issues have **CVSS Score**, **SLA Date**, and **VEX Justification**; Bug issues have **Due Date** instead. A passed SLA or due date is **not** a reason to close — if the Jira is still open, tell the user to fix the CVE ASAP. If the package is gone, close and skip SLA.

## The process

For each Jira we read the ticket and pull out the CVE id — or a `GHSA-xxxx-xxxx-xxxx`, which we resolve to a CVE via `GET https://api.github.com/advisories/<GHSA-id>` (`cve_id`). Then we take the affected RHOAI version (and whether it is **released** or pre-GA from the Affects Version object), and where the flaw comes from. If a GHSA has no CVE yet, we stop and ask. **We check support first** via the Product Life Cycle API (`curl -sS -H 'Accept: application/json' 'https://access.redhat.com/product-life-cycles/api/v1/products'`, product **Red Hat OpenShift AI Self-Managed**) — if the version is EOL or not listed, we close early on a released dead branch (including Low); only Low on unsupported **pre-GA** continues. Then we take CVSS from the Jira **CVSS Score** field when it is filled, otherwise we fetch CVSS/severity (and prodsec `package_state`), and verify on your branch **only where the Jira says the flaw lives** — app lockfiles/manifests (`go.mod`, `pyproject.toml`, …) or base image / RPMs — **pull that image** and query the package, not the whole tree. If the ticket does not say, we check all layers. We keep when the flawed package is still in that scope. We close only when prodsec says not affected, the branch is EOL, or the package is absent or already fixed in the in-scope layers.

## Why we check source and fix status

For [RHOAIENG-85009](https://redhat.atlassian.net/browse/RHOAIENG-85009) the Jira names sqlite as an OS/base package — **pull the image** (built, or the `FROM` base) and query `sqlite-libs`. Do not decide from `go.mod` or from the Dockerfile text alone.

## Why severity and support still matter

When fix status is unclear, we fall back to **severity × where the fix would land** only after the codebase check in step 5. A CVE on a dead **released** RHOAI branch does not need a product fix — we close it, including Low. Low on unsupported **pre-GA** only we keep (180-day SLA). Critical, Important, and Moderate (CVSS ≥ 7.0) we keep on upstream default or a supported version. Moderate below 7.0 we only keep for upstream default.

## SLA

Only on a **keep** (flaw still present). If **SLA Date** is on the issue and filled, use it; if empty, set it from created date (**7** Critical, **28** Important, **57** Moderate, **180** Low). If **SLA Date** is not on the issue, use **Due Date** the same way. Never close because that date has passed.

## After triage

A **keep** recommendation is input for fixing — use `resolve-cve` (when available) only when you explicitly want to start the fix. On keep, the agent asks before posting the keep-open comment. A **close** recommendation is input for `cve-close` — invoke that skill when you want the Jira resolved.
