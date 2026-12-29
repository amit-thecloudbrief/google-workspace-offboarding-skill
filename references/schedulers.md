# Scheduled Execution Setup: Antigravity & Gemini Enterprise

Use one of the two schedulers below to run the multi-stage offboarding state machine daily (for example, weekdays at 9:00 AM in your local timezone).

Both configurations enforce **human-in-the-loop approval** by default and start safely in dry-run or disabled state until verified.

---

## Option 1: Antigravity Scheduled Automation

Antigravity runs recurring jobs via a background `schedule` sidecar (`sidecar.json`). Every new automation starts **DISABLED** so you can test-run it once, verify permissions, and then enable it.

### 1. Create the Sidecar Config
Save the following as `<configDir>/sidecars/workspace-offboarding-daily/sidecar.json` (or ask Antigravity to run `/automation` using this prompt):

```json
{
  "builtin": "schedule",
  "enabled": false,
  "args": [
    "CRON_TZ=Asia/Kolkata 0 9 * * 1-5",
    "agentapi",
    "new-conversation",
    "--",
    "Use the workspace-offboarding skill (Workflow 3: Scheduled Multi-Stage Execution). Load offboarding-policy.yaml from the workspace, inspect the Offboarding Queue Google Sheet for any leavers due today or eligible for Day 30 / Day 90 stage transitions, run read-only pre-flight checks, enforce all approval gates and safety guardrails (never touch Super Admins, never delete or remove licenses without Vault hold checks and explicit human approval), append results to the Audit Log tab, and send the IT summary."
  ]
}
```

> Replace `Asia/Kolkata` with your IANA timezone (for example `America/New_York` or `Europe/London`). Never use abbreviations like `IST` or `EST`.

### 2. Test-Run & Enable Checklist
1. Keep `safety.dry_run: true` in `offboarding-policy.yaml`.
2. Add one synthetic test row (`alex.leaver@example.com`) to `Offboarding Queue`.
3. Trigger a single manual test run of the automation so Antigravity records required tool permissions and confirms the pre-flight output.
4. Review the `Audit Log` tab and the approval summary email.
5. Switch `safety.dry_run: false` when ready, then click **Enable** on the automation card in Antigravity.

---

## Option 2: Gemini Enterprise Scheduled Routine (Cloud-Persistent)

Gemini Enterprise runs scheduled routines in the cloud even when your laptop is closed, with centralized Admin Console governance.

### 1. Admin Console Governance Prerequisites
Before creating the routine, a Workspace Admin must approve the connectors:
1. Open **Google Admin Console -> Generative AI -> Gemini Enterprise -> Connectors & MCP / Agent Gateway**.
2. Approve your internal **Google Workspace connector** (Sheets, Gmail/Chat) and your **Admin SDK MCP connector** (restricted to the IT Admins OU or dedicated IT security group).
3. Under **Policy Decision Points (PDP) / Human-in-the-Loop Controls**, require explicit user confirmation for write actions on the Admin SDK connector (especially `mobiledevices.action`, `licenseAssignments.delete`, and `users.delete`).

### 2. Create the Scheduled Routine
1. Open **Gemini Enterprise -> Agents / Workflows -> New Scheduled Routine**.
2. **Name:** `Workspace Offboarding Daily Check`
3. **Schedule:** Weekdays (Mon-Fri) at `09:00` in your organization's timezone.
4. **Grounding / Knowledge Files:** Attach `SKILL.md`, `references/offboarding-catalog.md`, and your organization's `offboarding-policy.yaml`.
5. **Routine Prompt:**

```text
Follow the workspace-offboarding skill (Workflow 3: Scheduled Multi-Stage Execution) using the attached offboarding-policy.yaml.

1. Read the "Offboarding Queue" tab in the configured Google Sheet.
2. Identify any rows due for Day 0 containment, Day 30 license reclamation, or Day 90 review.
3. Run read-only pre-flight checks (verify user exists, check isAdmin/Super Admin status, verify manager exists, list groups, devices, licenses, and Vault holds).
4. Enforce all safety guardrails:
   - Never modify Super Admin accounts.
   - Never remove a license or delete a user if Data Transfer is incomplete or a Google Vault hold is active.
   - In strict approval mode, do not execute writes; instead send an Approval Request summary to IT with pre-flight findings and wait for human sign-off.
5. For explicitly approved rows only, execute the enabled actions in safe order, update the queue stage, append per-action rows to the "Audit Log" tab, and send the completion summary.
```

### 3. Dry-Run Verification
Run the routine manually once with `safety.dry_run: true` and a synthetic row in `Offboarding Queue`. Confirm the routine halts at the approval gate and writes a clean `PREFLIGHT` row to `Audit Log` before switching to live mode.
