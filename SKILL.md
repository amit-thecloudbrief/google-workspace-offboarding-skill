---
name: workspace-offboarding
description: Automate Google Workspace employee offboarding and user deprovisioning without a dedicated third-party tool using Google Workspace MCP, Admin SDK / gws CLI, a YAML policy file, and scheduled runs in Antigravity or Gemini Enterprise. Covers session sign-out, OAuth revocation, Drive and Calendar ownership transfer, Vault hold checks, license reclamation, least-privilege authorization, dry runs, and audit logging.
---

# Google Workspace Offboarding

Use this skill when a Google Workspace administrator wants to:
- Set up an automated, policy-driven employee offboarding workflow using Google Workspace MCP / Admin SDK (`gws mcp` or an Admin SDK MCP server) instead of a dedicated third-party offboarding tool.
- Choose which offboarding steps to enable and generate an `offboarding-policy.yaml` file.
- Generate a least-privilege Google Cloud and Workspace Admin Console authorization checklist matched strictly to the enabled steps.
- Configure a scheduled background job in **Antigravity** or **Gemini Enterprise** to process leavers across Day 0 containment, Day 30 license reclamation, and optional Day 90 deletion.
- Run a dry-run simulation or an ad-hoc single-user offboarding with human-in-the-loop approval gates and full audit logging.

Reference files bundled with this skill:
- `references/offboarding-catalog.md`: Complete 6-phase action catalog with Google API endpoints, Data Transfer application IDs, scopes, and `gws` / GAM7 fallback commands.
- `references/auth-and-scopes.md`: Step-by-step GCP project, OAuth 2.0 + Custom Admin Role (No-DWD) vs Service Account + Domain-Wide Delegation (DWD) setup, and read-only verification checks.
- `references/schedulers.md`: Copy-pasteable scheduled job setups for Antigravity (`sidecar.json`) and Gemini Enterprise (Scheduled Routines).
- `templates/offboarding-policy.example.yaml`: Commented policy configuration template.
- `templates/offboarding-tracker-sheet.csv`: Importable Google Sheet template for the HR/IT `Offboarding Queue` tab.
- `templates/offboarding-audit-log.csv`: Importable Google Sheet template for the `Audit Log` tab.

---

## Hard Safety Guardrails (Never Bypass)

1. **Never delete a user account or wipe a mobile device without explicit human confirmation** on that specific user, even in a scheduled run.
2. **Never modify or offboard a Super Admin account automatically.** Always halt and escalate to another Super Admin for manual handling.
3. **Never remove or downgrade a paid Workspace license before checking:**
   - Whether Google Drive and Calendar Data Transfers have finished (status `completed`), and
   - Whether the user is covered by an active Google Vault hold (if Vault is enabled, switch to an **Archived User (AU)** license instead of deleting the license or account).
4. **Preserve safe execution order.** If Domain-Wide Delegation (DWD) mailbox handover steps (Gmail OOO, Gmail delegation, email forwarding) are enabled, run them **before** setting `suspended: true`. Always run `users.signOut` and revoke OAuth tokens/ASPs first so the user cannot act while handover runs.
5. **Dry-run first.** Before enabling any scheduled job, run a read-only pre-flight check against a synthetic test account, never a real employee.
6. **Never invent API results, Data Transfer IDs, or status updates.** If an MCP tool is unavailable for a step (for example, `transfers.insert` or DWD Gmail Settings), explicitly state the gap and emit the exact `gws` or GAM7 command from `references/offboarding-catalog.md` rather than claiming the step ran.

---

## Workflow 1: Interactive Setup & Policy Picker

Run this workflow when the admin says "set up Workspace offboarding", "create an offboarding policy", or runs the skill for the first time.

1. **Ask 4 concise setup questions** (one short group or interactive choices):
   - **Preset tier:**
     - `minimal_no_dwd` (Recommended starting point): Standard Admin SDK OAuth only, zero Domain-Wide Delegation. Covers sign-out, password reset, OAuth/ASP revoke, Drive + Calendar Data Transfer, Groups removal, hide from GAL, OU move, suspend, and delayed license reclaim.
     - `standard_voluntary`: Full voluntary offboarding including mailbox handover (adds DWD Gmail OOO auto-reply, manager delegation/forwarding, external Drive link audit).
     - `urgent_involuntary`: Immediate containment (password reset, sign-out, OAuth/ASP revoke, recovery info wipe, admin role strip, MDM account/device wipe, immediate suspend, followed by handover).
     - `custom`: Admin picks individual actions from Phases 1-6 in `references/offboarding-catalog.md`.
   - **Trigger source:**
     - `google_sheet` (Recommended): HR/IT adds rows to an `Offboarding Queue` Google Sheet (`templates/offboarding-tracker-sheet.csv`).
     - `leavers_ou`: Admin moves leavers into a designated OU (for example `/Offboarding/Pending`).
     - `manual`: Admin triggers single-user runs on demand.
   - **Cooling-off & retention schedule:** Default is Day 0 (containment + handover + suspend), Day 30 (Vault hold check + Archived User license swap or license reclaim), Day 90 (approval-gated deletion prompt). Confirm or customize day counts.
   - **Approval gate mode:**
     - `strict` (Default): Scheduled run performs read-only pre-flight checks and sends an approval summary; no write actions run until a human approves.
     - `two_stage`: Auto-executes reversible Day 0 containment only for rows explicitly marked `approved_by` in the HR Sheet; still requires explicit human confirmation for mobile wipe, license removal, and account deletion.
2. **Generate `offboarding-policy.yaml`** based on `templates/offboarding-policy.example.yaml`, setting only the admin's chosen toggles to `true`.
3. **Transition directly to Workflow 2** to produce the minimal authorization checklist for that exact policy.

---

## Workflow 2: Least-Privilege Authorization Wizard

Read the admin's `offboarding-policy.yaml` and `references/auth-and-scopes.md`, then output a tailored setup checklist containing **only** what their enabled steps require:

1. **GCP APIs to enable:** Print the exact `gcloud services enable ...` command for only the needed APIs (`admin.googleapis.com`, `licensing.googleapis.com`, `vault.googleapis.com`, `gmail.googleapis.com`, `drive.googleapis.com`, `sheets.googleapis.com`).
2. **OAuth Scopes & Auth Path:**
   - List every required OAuth scope and why it is needed.
   - Explicitly state whether the policy fits **Path A (Standard Admin OAuth + Custom Admin Role, no DWD)** or requires **Path B (Service Account + scoped Domain-Wide Delegation)**.
   - If Path B is triggered by only 1 or 2 optional toggles (like Gmail OOO), note that disabling those toggles drops the DWD requirement completely.
3. **Connector Setup:**
   - **Layer 1 (Workspace User MCP):** Connect Sheets + Gmail/Chat for reading the `Offboarding Queue`, writing the `Audit Log`, and sending approval/completion summaries.
   - **Layer 2 (Admin Control Plane):** Configure Google's open-source `gws mcp` (`googleworkspace/cli`) or an Admin SDK MCP server scoped to the listed Admin SDK APIs.
4. **Read-Only Smoke Test:** Run a non-destructive verification against a test account:
   - Verify Directory API read (`users.get` on a synthetic test user).
   - Verify Data Transfer `applications.list` returns Drive (`55656082996`) and Calendar (`435070579839`).
   - Verify the `Offboarding Queue` and `Audit Log` tabs are readable/writable.
5. **Scheduler Setup:** Read `references/schedulers.md` and generate either:
   - An **Antigravity** scheduled automation (`sidecar.json`, starting **DISABLED** until a dry run succeeds), or
   - A **Gemini Enterprise** Scheduled Routine prompt and Admin Console connector/approval checklist.

---

## Workflow 3: Scheduled Multi-Stage Execution (Daily Cron Run)

Use this workflow when invoked by a scheduled automation in Antigravity or Gemini Enterprise.

### Step 1: Load Policy & Queue
- Read `offboarding-policy.yaml`.
- Fetch rows from the `Offboarding Queue` Google Sheet (or list users in `trigger.leavers_ou`).
- Ignore rows with `stage: COMPLETED`, `stage: CANCELLED`, or `stage: HOLD_SUPER_ADMIN`.
- Filter to rows where `leave_date <= today` (for Day 0) or where `days_since_day0` meets `day_30_license` or `day_90_delete` thresholds.
- If no rows are due, log a quiet no-op and exit cleanly.

### Step 2: Read-Only Pre-Flight Checks (Every Due User)
For each due user, inspect before modifying anything:
1. Confirm the user exists and check `isAdmin` / `isDelegatedAdmin`. If `isAdmin: true` (Super Admin) and `safety.block_super_admins: true`, mark `HOLD_SUPER_ADMIN`, notify IT immediately, and skip.
2. Confirm `manager_email` (or fallback archive account) exists and is active (`suspended: false`).
3. List current Workspace licenses, Google Groups memberships, assigned mobile/ChromeOS devices, and (if enabled) Google Vault holds.
4. Record the pre-flight snapshot in the summary.

### Step 3: Enforce Approval Gate
- If `approval.mode == "strict"` (or if the current stage involves a destructive action such as `mobile_wipe`, `license_remove`, or `user_delete`), **do not execute writes**.
- Instead, send an **Approval Request** (email/Chat/Antigravity reply) listing:
  - User email, manager email, policy tier, current stage, target stage.
  - Exact actions queued and pre-flight findings (groups count, devices count, license SKU, Vault hold status).
  - Clear instruction to approve (for example: fill in `approved_by` and `approved_at` in the Sheet, or reply "Approve offboarding for `<email>`").
- Update `stage` to `PENDING_APPROVAL` and stop for that user.

### Step 4: Execute Approved Stage in Safe Order
Only for rows that satisfy the approval gate, execute strictly in this order (skipping disabled toggles in `offboarding-policy.yaml`):

- **Stage A (`DAY0_CONTAINMENT` -> `HANDOVER_COMPLETE`):**
  1. **Containment:** `users.signOut` -> reset password to random string -> revoke OAuth tokens (`tokens.delete`) -> revoke App Passwords (`asps.delete`) -> clear recovery phone/email -> strip delegated admin roles.
  2. **Mailbox Handover (before suspension, only if DWD enabled):** set Gmail Vacation/OOO responder -> add manager as Gmail delegate (and remove stale delegates) -> configure forwarding if enabled.
  3. **Data Transfer:** call Data Transfer `transfers.insert` for Drive & Docs (`55656082996`, `PRIVACY_LEVEL: ["SHARED", "PRIVATE"]`) and Calendar (`435070579839`, `RELEASE_RESOURCES: ["TRUE"]`) to `manager_email`. Record the `transferId`.
  4. **Access & Directory Cleanup:** remove from all Google Groups (flag any group where the user was the sole owner for IT review) -> hide from Global Address List (`includeInGlobalAddressList: false`) -> optional external Drive link audit (DWD).
  5. **Device Cleanup (only if explicitly approved):** issue MDM `account_wipe` (BYOD) or `admin_remote_wipe` (corporate) via `mobiledevices.action`; flag assigned ChromeOS devices.
  6. **Suspend & Move OU:** move user to `lifecycle.suspended_ou` and set `suspended: true`.
  7. Update Sheet row to `stage: COOLING_OFF`, set `day0_completed_at`, and store `transfer_id`.

- **Stage B (`COOLING_OFF` -> `LICENSE_RECLAIMED`, after `retention.license_reclaim_days`):**
  1. Verify Data Transfer `transfer_id` status is `completed`. If still pending or failed, halt and alert IT.
  2. Check Google Vault holds (`matters.holds.list`).
  3. If under Vault hold or `retention.use_archived_user_license: true`, swap the active Workspace SKU to the matching **Archived User (AU)** SKU via Enterprise License Manager API. Otherwise remove the active license only if explicitly approved.
  4. Update Sheet row to `stage: LICENSE_RECLAIMED`.

- **Stage C (`LICENSE_RECLAIMED` -> `COMPLETED`, after `retention.delete_after_days`, optional):**
  1. Never auto-delete. Always require a fresh human approval for final deletion.
  2. Verify no active Vault holds exist.
  3. If approved, call `users.delete` (or keep archived if policy says `delete_enabled: false`).
  4. Update Sheet row to `stage: COMPLETED`.

### Step 5: Audit Log & Notifications
- Append one row per executed action to the `Audit Log` tab (`timestamp_utc`, `run_id`, `leaver_email`, `stage`, `action`, `status`, `details`, `actor`).
- Send a concise completion summary to `notifications.it_email` and (if configured) a handover confirmation to `manager_email`.

---

## Workflow 4: Ad-Hoc Single-User Offboarding & Dry-Run Mode

When an admin runs this skill interactively for a single user (for example, "Offboard `alex.leaver@example.com`, manager `pat.manager@example.com`, dry run"):

1. Load `offboarding-policy.yaml` (or ask which preset to apply if none exists).
2. Run **Step 2 (Read-Only Pre-Flight Checks)**.
3. Present a clear execution table showing every action that will run, which tool/API executes it, and any warnings (Super Admin status, Vault holds, sole-owner groups, mobile devices).
4. If dry-run mode is active, stop here and output the exact `gws` / API calls that would have been made without modifying anything.
5. Otherwise, ask for explicit confirmation before executing writes, then run Step 4 and Step 5.
