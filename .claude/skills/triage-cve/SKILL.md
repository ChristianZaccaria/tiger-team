---
name: triage-cve
description: >-
  Assesses existing CVE or GHSA Jiras for keep-and-fix vs close; resolves a GHSA
  to its CVE then continues. Uses or writes CVSS Score and SLA Date (or Due Date)
  on the Jira. On close, recommends VEX justification and a resolve comment;
  cve-close applies the resolve.
disable-model-invocation: true
---

# Triage CVE

One job: keep-and-fix vs close for **existing** CVE or GHSA Jiras. A GHSA ticket is the same job: resolve it to a CVE, then continue. **Keep** — report only (except CVSS and SLA, below). **Close** — report VEX justification and proposed resolve comment; do **not** resolve the Jira. `cve-close` applies the resolve after the user or orchestrator invokes it.

Jira writes this skill may make, by **name** never by field ID, and not keyed off issue type:

- **CVSS Score** — set the field when it is on the issue; comment when it is not. Set without asking.
- **SLA Date** / **Due Date** — only after the package is still present (KEEP). If **SLA Date** is on the issue, use it when filled and set it when empty. If **SLA Date** is not on the issue, use **Due Date** the same way. Set without asking.
- **Keep comment** — only on KEEP, and **only after the user says yes**. Show the draft first. Do not post it unprompted.

Never close because an SLA or due date has passed.

Prefer **close when justified**. Do not close because application code never hits the vulnerable path — if the flawed package is still in the image (especially the UBI base), **keep** and fix via rebuild or pin.

## Invocation

Manual or explicit only.

- **Frontmatter** — `disable-model-invocation: true` is supported in Cursor and Claude Code ([Claude Code skills docs](https://code.claude.com/docs/en/skills)): the model should not auto-invoke; the user runs `/triage-cve` or an orchestrator names this skill.
- **Body** — portable rule if frontmatter is ignored: run these steps only when the user typed `/triage-cve`, an orchestrator explicitly called `triage-cve`, or the user clearly asked to run this skill. If loaded for ambient CVE or triage chat alone, stop and do not apply this workflow.

## Inputs

**Required** — collect at invocation. **Hold** — do not load Jiras, call APIs, or report keep/close until all three are provided:

- **Jira key(s)** — one or more CVE or GHSA tickets to triage
- **Target repository** — local path or clone URL of the codebase that builds the affected image or component
- **Branch** — git branch in that repository to inspect (e.g. the branch for the affected RHOAI version)

If any input is missing, ask for all missing items and stop. Do not infer the branch from the Jira Affects Version or proceed with partial triage. Do not fall back to prodsec `fix_state` and the matrix alone.

If Jira read access is missing, stop and tell the user to configure Jira integration. Jira write is required to persist CVSS and SLA/Due Date. If write is missing, continue keep/close in this conversation, say what was not written, and tell the user to configure Jira write. Team name and component are not required. Use snake_case for all MCP tool parameters (e.g. `issue_key`, not `issueKey`).

Batch: more than one Jira in the same session are **disconnected** — do not reuse CVE id, GHSA, score, package, image, branch findings, keep/close, or comments from one ticket on another. Run the steps independently per issue. If tickets span different branches, ask which branch applies to **that** key (do not assume the previous ticket’s branch). Report keep vs close per Jira. Do not transition or post the resolve comment; name `cve-close` instead. CVSS and SLA/Due Date writes are the exception.

## Per issue

1. **Load the Jira.** Read summary, description, status, labels, Affects Version, **CVSS Score**, **SLA Date**, and **Due Date** (use field names, not IDs). Record whether **CVSS Score** is **on the issue** (present in the payload, even if empty) and whether it has a value. If **CVSS Score** is on the issue, also record whether **SLA Date** is on the issue and has a value; if **CVSS Score** is not on the issue, skip checking for **SLA Date** (it won't be there either) and record **Due Date** instead. Do not apply SLA yet. Extract `CVE-YYYY-NNNNN` if present. If none, extract `GHSA-xxxx-xxxx-xxxx` from summary, labels, or description and **resolve it to a CVE** before any later step:

   ```bash
   curl -sS -H 'Accept: application/vnd.github+json' \
     'https://api.github.com/advisories/<GHSA-id>'
   ```

   Use `cve_id` from that JSON. Report both the GHSA and the resolved CVE. If `cve_id` is null or the advisory is not found, skip this issue and ask. If there is neither a CVE nor a GHSA, skip this issue and ask.

   Extract flaw source: `pscomponent:` label, else image path in summary (e.g. `rhoai/<image-name>`), else the component/image token on a GHSA ticket (title, `Component :` in the description, or labels). If **CVSS Score** was on the issue, also record whether **VEX Justification** is on the issue (present in the payload, even if empty); if **CVSS Score** was not on the issue, skip checking for **VEX Justification** (it won't be there either). Record the affected **package**, **ecosystem**, and **fixed version** from the Jira (summary, description `Package :` / `Component :` / `Fixed In`, labels, Upstream Affected Component). From that, record **search scope** for step 5 — do not wait until the repo walk:

   - **App manifests** — language package (Go module, PyPI, Maven, npm, crates, …) or a named lockfile/manifest (`go.mod`, `pyproject.toml`, `pom.xml`, …).
   - **Base / OS image** — RPM/deb/apk, NEVRA (`giflib`, `.el9`, `ubi`, `FROM`, base image).
   - **Ambiguous** — not enough on the ticket; step 5 uses all layers.

   Then continue from step 2 with the CVE.

2. **Affected version.** In order: RHOAI version in the **title**; else **Affects Version**; else treat as **default / main / master**. Match product versions on major.minor (e.g. `3.2` and `3.2.0` are the same). From the Affects Version object, record **released** when present (`released: true` = GA'd; `false` = pre-GA).

3. **Support (first gate).** Look up RHOAI EOL/support at runtime **before** CVE JSON or repository inspection. Use the Product Life Cycle API (fastest; do not use the HTML lifecycle page):

   ```bash
   curl -sS -H 'Accept: application/json' \
     'https://access.redhat.com/product-life-cycles/api/v1/products'
   ```

   From the JSON `data` array, find product **`Red Hat OpenShift AI Self-Managed`**. Match the affected RHOAI version to `versions[].name` on major.minor (e.g. `rhoai-2.25` → `2.25`). Never hardcode dates.

   - **Supported** — version is listed and `type` is not `End of life`. Quote support end dates from the `Full support` and `Extended update support` phases when keeping a product-version fix.
   - **Unsupported** — version is not listed, or `type` is `End of life` (dead RHOAI branch).
   - Default branch is not a product version: treat as will-ship (proactive).
   - **GA cross-check** — `General availability` phase dates from the API when `released` is missing on the Jira version object.
   - **Early close:** when every affected version is unsupported and none is default/main/master, the ticket is a dead-branch-only candidate. Fetch severity next (step 4). **CLOSE** when severity is Critical, Important, or Moderate on unsupported. **CLOSE** for Low only when `released: true` on unsupported. **Continue** for Low on unsupported pre-GA (`released: false`) or when `released` is missing — cross-check GA from the lifecycle API, then continue triage. Skip steps 5–6 only for early closes.

4. **CVSS and severity** (always report score, qualitative severity, and source — including for early close):
   - If **CVSS Score** is on the issue **and populated**: use that score (leading number, e.g. `7.5` from `7.5 CVSS:3.1/…`). Do **not** look up CVSS in hydra or cve.org. Still fetch hydra (then cve.org) when **Severity** or `package_state` is still needed.
   - If **CVSS Score** is on the issue but **empty**, or the field is **not on the issue**: look up the score — first `GET https://access.redhat.com/hydra/rest/securitydata/cve/<CVE>.json` (Red Hat threat severity, CVSSv3, `package_state`, flaw details); if not found, `GET https://cveawg.mitre.org/api/cve/<CVE>` ([cve.org](https://www.cve.org/)). Map High → Important, Medium → Moderate, Critical → Critical, Low → Low. Then **persist** the score:
     - Field **on the issue** (empty): set **CVSS Score** by name. Prefer the hydra string shape when you have a vector (`7.5 CVSS:3.1/…`); otherwise the numeric score. If set is rejected, post a comment instead.
     - Field **not on the issue**: do not try to add the field. Post a short comment with CVE, score, and source (e.g. `CVSS 7.5 (Red Hat) for CVE-YYYY-NNNNN`). Do not post a second CVSS comment if one is already there.
   - Several CVE ids on one Jira: persist each score; the matrix uses the **highest**.
   - If step 3 was a dead-branch-only candidate: **CLOSE** for Critical, Important, or Moderate on unsupported; **CLOSE** for Low only when `released: true`; **continue** for Low when `released: false` or missing.

5. **Flaw source and fix status** (only when still in play — supported version, default/main/master, Low on unsupported pre-GA, or Low on unsupported when `released` is unknown):
   - Match flaw source to `package_state` on the Red Hat CVE JSON for product **Red Hat OpenShift AI (RHOAI)**. Report `fix_state` (e.g. Not affected, Affected, Will not fix).
   - **Not affected** at prodsec for that image → **CLOSE** (not in scope for this component).
   - **Will not fix** at prodsec → usually **CLOSE** unless the user overrides; state why.
   - For **Affected** or when prodsec is stale: verify on the **branch the user provided** in the target repository. Cross-check branch vs Jira affected version; if they disagree, note it and use the provided branch.
   - **Scope the repo check from the Jira** (step 1). Do **not** grep the whole tree for the CVE id. Do **not** open manifests or Dockerfiles that are out of scope.
     - **App manifests** — only that ecosystem’s lockfiles/manifests (e.g. `go.mod` / `go.sum`, `pyproject.toml` / lock, `pom.xml`). Skip Dockerfiles, RPM locks, and source.
     - **Base / OS image** — resolve the `FROM` tag (and the built image tag/digest when one exists), **pull that image** (`--platform linux/amd64`). **Wait until the pull completes.** Then query the installed package. Skip application lockfiles and source. Do not decide from the Dockerfile text alone.
     - **Ambiguous** — all three layers below. If any in-scope layer is base/OS, still **pull the image** (`--platform linux/amd64`). **Wait until the pull completes.**
   - Layers (use only those in scope). Recipe can lie; for **base / OS**, the **pulled image** is ground truth:
     - **Application layer** — lockfiles and manifests in scope.
     - **Base / OS layer** — `FROM` tag to know **which image to pull**; RPM/apk/deb pins or `.rpm.lock` only as a hint.
     - **Built / base image** — **pull** the image (`podman`/`docker` pull `--platform linux/amd64`, or `skopeo` if pull is blocked). **Wait until the pull completes.** Then query the flawed package (RPM/apk/deb version, or the library in the image). Prefer the **built** image for this branch/version when a tag or digest can be resolved; otherwise pull the **FROM** base. Compare to the fixed version in the flaw description.
     - If the image cannot be pulled, say **image not pulled** and do **not** CLOSE as already fixed. KEEP if the recipe still shows a vulnerable pin; otherwise stop and ask (registry, tag, or credentials).
   - **CLOSE** only when:
     - Prodsec **Not affected** (above), or unsupported/EOL (step 3), or
     - The vulnerable package is **absent** or **already at a fixed version** in every **in-scope** layer. For **base / OS**, that means the **pulled image**, not the recipe alone.
   - **KEEP** when the pulled image (base scope) or an in-scope manifest (app scope) still has the package at a vulnerable version.
   - Report **search scope** in the table. **Never close** solely because the application does not call the vulnerable code path or library.
   - **Never close** because **SLA Date** or **Due Date** has passed. If the package is **not** present (absent or already fixed) or prodsec **Not affected**, **CLOSE** and **skip** SLA (no persist, no overdue warning).

6. **Decide** with the matrix when steps 3–5 did not close — only after step 5 when step 5 applied.

7. **Keep** — the package is still present. **Then** SLA (not before). Do not transition the Jira or post a resolve comment. Do not start `resolve-cve` until the user asks.

   Clock when a date must be computed: Jira **created** date. Critical **7** calendar days, Important **28**, Moderate **57**, Low **180**. Use **YYYY-MM-DD**.

   - **SLA Date** on the issue **and populated** with a readable date: use it. Do not overwrite.
   - **SLA Date** on the issue but **empty**: compute (or copy **Due Date** if that is already a date) and set **SLA Date** by name without asking. If set is rejected, set **Due Date** instead.
   - **SLA Date** not on the issue: if **Due Date** is populated, use it. If empty, compute and set **Due Date** by name without asking.
   - If the issue is still open (not Resolved or Closed) **and** that date is **before today**: do **not** close. Tell the user plainly that the **SLA due date has passed** and they **should fix the CVE ASAP**. Put that warning first in the KEEP report.
   - If write fails, still report the date and any overdue warning in this conversation.

   Report using the **Report format** below. Then **ask** whether to post the keep comment. Do not post it until the user says yes.

   Keep comment — one short paragraph, same shape every time. Why we keep it open, where the package was found, what to do, SLA due date:

   > **Keep open.** `sqlite-libs` is still in the UBI base of `rhoai/odh-kueue-controller-rhel9` at a vulnerable version (not in `go.mod`). Rebuild on a fixed UBI. **SLA due: 2026-09-16.**

8. **Close** — report using the **Report format** below. Fill **VEX Justification** and **Resolution** from this map (same names `cve-close` will set). Do **not** search Jira field catalogs. If **VEX Justification** is **not** on the issue (typical Bug), put the map wording in the proposed resolve comment instead of a field. Do **not** use Vulnerable Code not in Execute Path. **Vulnerable Code not Present** is allowed when the vulnerable code is not in the artifact — **not** because the app never calls a package that is still shipped.

   | Close reason | VEX Justification | Resolution |
   | --- | --- | --- |
   | unsupported / EOL | unset | Not a Bug |
   | prodsec not affected | Component not Present | Not a Bug |
   | package absent | Component not Present | Not a Bug |
   | vulnerable code not present | Vulnerable Code not Present | Not a Bug |
   | already fixed | unset | Done |
   | inline mitigation (user override) | Inline Mitigations already Exist | Not a Bug |

   Show the proposed **resolve comment** for review. When VEX is **unset** (EOL or already fixed), the comment must still say why. Do not tell the user to copy-paste. Do not transition or post that comment. Name `cve-close` and pass Jira key(s), close reason, and the comment. Skip SLA persist and overdue warning on CLOSE.

## Report format

Always present triage results as **markdown tables** — not prose lists. One table per Jira. For batch triage, repeat per issue; do not merge tickets into one narrative.

### CLOSE

```markdown
### RHOAIENG-85009 — CLOSE

| Field | Value |
| --- | --- |
| CVE | CVE-2026-11824 |
| GHSA | GHSA-… (only when the Jira was GHSA-sourced) |
| CVSS / severity / source | 7.8, Important, Jira CVSS Score / Red Hat / cve.org |
| CVSS written | field set / comment posted / already on ticket / not written |
| Version | rhoai-2.25 |
| Branch inspected | `<branch>` |
| Flaw source | rhoai/odh-kueue-controller-rhel9 |
| Search scope | app manifests / base+image / all layers (ambiguous) |
| prodsec fix_state | Affected |
| Support | Supported until … / Unsupported (EOL) / … |
| Base image (recipe) | e.g. `ubi9` tag; sqlite RPM in Dockerfile/brew if present |
| Built image | registry tag/digest inspected; flawed package version found or absent |
| App dependencies | e.g. not in go.mod; or version if present |
| VEX status | known_not_affected / fixed |
| VEX Justification | exact dropdown name, or unset; **in comment** if the field is not on the issue |
| Resolution | Not a Bug / Done |
| Why close | EOL, prodsec not affected, package absent from app+base+built image, or fixed in all checked layers |

**Proposed resolve comment** (applied by `cve-close` if invoked):

> … concise factual comment …
```

Fill every row that applies. Never ask the user to copy-paste into Jira.

### KEEP

If overdue, the first line of the KEEP report must be:

**SLA due date has passed (YYYY-MM-DD). The Jira is still open — fix this CVE ASAP.**

```markdown
### RHOAIENG-12345 — KEEP

| Field | Value |
| --- | --- |
| CVE | … |
| GHSA | GHSA-… (only when the Jira was GHSA-sourced) |
| CVSS / severity / source | … (Jira CVSS Score / Red Hat / cve.org) |
| CVSS written | field set / comment posted / already on ticket / not written |
| Version | … |
| Branch inspected | … |
| Flaw source | … |
| Search scope | app manifests / base+image / all layers (ambiguous) |
| prodsec fix_state | … |
| Support | … (support end date if applicable) |
| Base image (recipe) | UBI tag; flawed package in recipe if present |
| Built image | tag/digest inspected, or not verified |
| App dependencies | direct dep version or not present |
| SLA due | YYYY-MM-DD (on time / PASSED) |
| SLA written | SLA Date set / Due Date set / already on ticket / not written |
| Fix scope | e.g. rebuild on fixed UBI, bump RPM pin, refresh base image tag |
| Why keep | e.g. sqlite still in UBI at vulnerable version; or dep vulnerable; execute path unused but package shipped |

**Proposed keep comment** (post only if the user says yes):

> **Keep open.** `sqlite-libs` is still in the UBI base of `rhoai/odh-kueue-controller-rhel9` at a vulnerable version (not in `go.mod`). Rebuild on a fixed UBI. **SLA due: 2026-09-16.**
```

Ask: “Post this keep comment on the Jira?” If yes, post it. If no, leave the ticket uncommented.

## Matrix

Severity is Red Hat’s (or the mapped cve.org label). Apply only when steps 3–5 did not already close.

| Severity | CVSS | Default / main / master | Supported (lifecycle API, not EOL) | Unsupported (not listed or EOL) |
| --- | --- | --- | --- | --- |
| Critical | any | Keep, fix. SLA 7d | Keep, fix. SLA 7d. State support end | Recommend close |
| Important | any | Keep, fix. SLA 28d | Keep, fix. SLA 28d. State support end | Recommend close |
| Moderate | ≥ 7.0 | Keep, fix. SLA 57d | Keep, fix. SLA 57d. State support end | Recommend close |
| Moderate | < 7.0 | Keep, fix on **default only**. SLA 57d | Recommend close. Do not resolve on the RHOAI branch | Recommend close |
| Low | any | Keep, fix. SLA 180d | Keep, fix. SLA 180d. State support end | Close if **released** (`released: true`); keep if pre-GA (`released: false`) or `released` missing. SLA 180d when keeping |

Mixed versions on one Jira: **keep** if any affected version is default, is supported and in-scope for a fix (Critical, Important, Moderate with CVSS ≥ 7.0, or Low), or is Low on unsupported pre-GA or with `released` unknown. **Recommend close** when every affected version is unsupported released with no in-scope version, or only unsupported with Moderate CVSS < 7.0 and no other in-scope version.

## Next skill

- Close: `cve-close` — apply the resolve. Invoke only when the user or orchestrator asks. Pass Jira key(s), close reason, and the proposed resolve comment.
- Keep: `resolve-cve` — fix keeps only (not written yet). Invoke only when the user asks. Pass Jira, CVE, and fix scope.
