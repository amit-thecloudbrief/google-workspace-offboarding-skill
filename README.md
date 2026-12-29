# Google Workspace Offboarding Automation (Open-Source Agent Skill)

**Automate Google Workspace employee offboarding and user deprovisioning for free** using **Google Workspace MCP**, the **Google Admin SDK (`gws` CLI)**, a YAML policy file, and a scheduled AI agent in **Antigravity** or **Gemini Enterprise**.

This repository packages a complete, auditable **Google Workspace offboarding checklist and workflow** into a portable Agent Skill (`SKILL.md`). It handles Day 0 account containment, Google Drive and Calendar ownership transfer, Google Groups removal, mobile device wipe, Google Vault hold verification, Archived User license swaps, and Day 30 license reclamation with human-in-the-loop approval gates.

Works with **Antigravity**, **Gemini Enterprise**, **Claude Code**, **Codex**, and **Gemini CLI**.

Web guide and full setup reference: [thecloudbrief.com/skills/workspace-offboarding](https://thecloudbrief.com/skills/workspace-offboarding)

---

## How to Automate Google Workspace Employee Offboarding Without a Paid Tool

You can automate Google Workspace offboarding without buying a third-party management subscription by connecting a scheduled AI agent to two layers:

1. **Workspace User MCP (Sheets, Gmail, Chat):** Reads an HR/IT `Offboarding Queue` Google Sheet, sends approval requests and handover summaries, and appends per-action entries to an `Audit Log` tab.
2. **Admin Control Plane (`gws mcp` / Google Admin SDK):** Executes directory, security, data transfer, device, and licensing calls (`directory_v1`, `datatransfer_v1`, `licensing_v1`, `vault_v1`) in a strict, race-condition-free order.

Official Google Workspace end-user MCP servers cover user-plane apps (Gmail, Drive, Calendar, Sheets) but do not expose Admin SDK endpoints directly. Pairing Workspace User MCP with Google's open-source `googleworkspace/cli` (`gws` / `gws mcp`) or an Admin SDK MCP server closes that gap while keeping full auditability and least-privilege control.

```mermaid
flowchart LR
    HR["HR / IT Queue\n(Google Sheet or /Leavers OU)"] --> Agent["Scheduled Agent\n(Antigravity Cron or Gemini Enterprise Routine)"]
    Agent --> Policy["offboarding-policy.yaml\n(Enabled Steps, Delays, Guardrails)"]
    Agent --> Gate{"Approval Gate\n(Human Sign-Off)"}
    Gate -->|Approved| Admin["Admin Control Plane\n(gws mcp / Admin SDK MCP)"]
    Gate -->|Approved| UserMCP["Workspace User MCP\n(Sheets, Gmail, Chat)"]
    Admin --> Tenant["Google Workspace Tenant\n(Directory, Data Transfer, Licensing, MDM)"]
    UserMCP --> Audit["Audit Log Sheet & IT/Manager Summary"]
```

---

## Google Workspace Offboarding Checklist: What This Skill Automates

Manually offboarding a Google Workspace user takes 15 to 25 Admin Console clicks across Users, Security, Groups, Drive, Calendar, Devices, and Billing. Missing one step (such as revoking third-party OAuth tokens, verifying Drive transfer completion before removing a license, or checking Google Vault holds) causes security exposure or permanent data loss.

| Offboarding Step | Automated via MCP + `gws` | Google API / Method | Auth Tier |
| :--- | :--- | :--- | :--- |
| Scheduled trigger (leave date or `/Leavers` OU) | Yes (Google Sheet or OU) | Sheets API / Directory `users.list` | Tier A (No DWD) |
| Force sign-out of all active web/device sessions | Yes | Directory `users.signOut` | Tier A (No DWD) |
| Reset password & clear recovery phone/email | Yes | Directory `users.patch` | Tier A (No DWD) |
| Revoke third-party OAuth tokens & App Passwords | Yes | Directory `tokens.delete`, `asps.delete` | Tier A (No DWD) |
| Strip delegated Workspace Admin roles | Yes | Directory `roleAssignments.delete` | Tier A (No DWD) |
| Transfer Google Drive & Docs ownership to manager | Yes | Data Transfer API (`55656082996`) | Tier A (No DWD) |
| Transfer Calendar ownership & release meeting rooms | Yes | Data Transfer API (`435070579839`) | Tier A (No DWD) |
| Remove from all Google Groups & flag sole-owner groups | Yes | Directory `groups.list`, `members.delete` | Tier A (No DWD) |
| Hide departing user from Global Address List (GAL) | Yes | Directory `users.patch` | Tier A (No DWD) |
| Remote wipe mobile devices (BYOD or corporate MDM) | Yes (approval-gated) | Directory `mobiledevices.action` | Tier A (No DWD) |
| Move to `/Offboarding/Suspended` OU & suspend account | Yes | Directory `users.patch` | Tier A (No DWD) |
| Check Google Vault holds before changing licenses | Yes | Vault API `matters.holds.list` | Tier A (No DWD) |
| Swap to Archived User (AU) license or reclaim seat | Yes (after cooling-off) | Licensing API `licenseAssignments` | Tier A (No DWD) |
| Set Gmail Out-of-Office (OOO) auto-reply | Optional | Gmail `users.settings.updateVacation` | Tier B (Opt-in DWD) |
| Add manager as Gmail delegate / set forwarding | Optional | Gmail `users.settings.delegates` | Tier B (Opt-in DWD) |
| Audit & remove external Google Drive sharing links | Optional | Drive `files.list`, `permissions.delete` | Tier B (Opt-in DWD) |
| Per-action audit log & IT/manager summary | Yes | Sheets `values.append`, Gmail/Chat | User MCP |
| Cold archive mailbox/Drive to external object storage | Manual gap | Use Google Vault + AU license or Workspace Data Export | N/A |
| Real-time HRIS webhook sync | Not included | Export to the Google Sheet queue or bridge via webhook | N/A |

---

## Least-Privilege Security: Offboarding Without Domain-Wide Delegation

Most scripts force you to create a high-privilege Service Account with Domain-Wide Delegation (DWD) across your entire tenant. This skill splits authorization into two explicit tiers so you grant only what you use:

- **Tier A: Standard Admin OAuth + Custom Admin Role (No DWD, Recommended Default).** Uses an Internal OAuth 2.0 client bound to a least-privilege Custom Workspace Admin Role. Zero service account keys and zero DWD blast radius. Covers session kill, password reset, OAuth/ASP revocation, Drive and Calendar Data Transfer, Groups removal, GAL hide, MDM wipe, OU move, suspension, Vault hold check, and license reclamation.
- **Tier B: Full Mailbox & Drive Handover (Opt-in DWD).** Adds a tightly scoped Service Account with Domain-Wide Delegation only if you enable Gmail OOO auto-reply, Gmail delegation/forwarding, or external Drive link cleanup.

See [references/auth-and-scopes.md](references/auth-and-scopes.md) for the exact scope-to-feature matrix and Custom Admin Role checklist.

---

## 15-Minute Quickstart

### 1. Install the Skill
- **Antigravity:** Copy this folder to `.agent/skills/workspace-offboarding/` (or your global skills directory).
- **Claude Code / Codex / Gemini CLI:** Copy `workspace-offboarding/` into your agent's `skills/` directory.
- **Gemini Enterprise:** Attach `SKILL.md`, `references/offboarding-catalog.md`, and your `offboarding-policy.yaml` as grounding files for your IT Admin agent or Scheduled Routine.

### 2. Import the Google Workspace Offboarding Tracker Sheet
Create a Google Sheet named `Workspace Offboarding Tracker` with two tabs:
- Tab 1 (`Offboarding Queue`): import [templates/offboarding-tracker-sheet.csv](templates/offboarding-tracker-sheet.csv)
- Tab 2 (`Audit Log`): import [templates/offboarding-audit-log.csv](templates/offboarding-audit-log.csv)

### 3. Run the Interactive Policy & Authorization Wizard
Prompt your agent:
> "Use the `workspace-offboarding` skill to set up my offboarding policy and least-privilege authorization checklist."

The agent will:
1. Let you choose a preset (`minimal_no_dwd`, `standard_voluntary`, `urgent_involuntary`, or `custom`) and write your `offboarding-policy.yaml`.
2. Output the exact minimal `gcloud services enable` commands, OAuth scopes, and Custom Admin Role privileges for only the toggles you enabled.
3. Run a read-only smoke test against a synthetic test account before touching real users.

### 4. Schedule Daily Execution in Antigravity or Gemini Enterprise
Follow [references/schedulers.md](references/schedulers.md) to configure:
- **Antigravity:** A daily `sidecar.json` cron automation (starts disabled until your dry run passes).
- **Gemini Enterprise:** A cloud-persistent daily Scheduled Routine with Admin Console connector governance and human-in-the-loop approval gates.

---

## Built-In Safety Guardrails

- **Super Admin Lock:** Never modifies or offboards a Super Admin account automatically; halts and escalates to IT.
- **Google Vault Hold Check:** Verifies Vault holds before removing or downgrading a license so retention data is never purged accidentally.
- **Safe Execution Order:** Runs DWD mailbox handover (if enabled) before account suspension, and verifies Data Transfer `completed` status before reclaiming a paid license.
- **Human-in-the-Loop Approval Gates:** Defaults to `strict` approval mode. High-impact actions (`mobile_wipe`, `license_remove`, `user_delete`) always require explicit human sign-off.
- **Dry-Run First:** Full read-only pre-flight simulation (`safety.dry_run: true`) before enabling live writes.

---

## Frequently Asked Questions (FAQ)

### Does suspending a Google Workspace user stop license billing?
No. Suspending a user blocks sign-in and keeps their data intact, but Google Workspace continues billing for the active license until you unassign the license or switch the user to a lower-cost **Archived User (AU)** license via the Enterprise License Manager API.

### What is the safest order of steps for Google Workspace offboarding?
First run read-only pre-flight checks (verify Super Admin status, manager account, and Vault holds). Next run immediate containment (`users.signOut`, password reset, OAuth token and App Password revocation). Run any DWD mailbox steps (Gmail OOO, delegation) **before** suspending the account. Start Google Drive and Calendar Data Transfers, remove group memberships, hide from the Global Address List, and suspend the user. Only reclaim or swap the license after Data Transfer reaches `completed` and Vault holds are verified.

### What are the Google Workspace Data Transfer API application IDs for Drive and Calendar?
The standard Google Admin SDK Data Transfer API application IDs are `55656082996` for **Google Drive and Docs** (pass `PRIVACY_LEVEL: ["SHARED", "PRIVATE"]` so private files are included) and `435070579839` for **Google Calendar** (pass `RELEASE_RESOURCES: ["TRUE"]` to free booked rooms). Always verify IDs in your domain with `applications.list`.

### Can Google's official Workspace MCP server suspend users or transfer Drive ownership?
Official Google Workspace end-user MCP servers cover user-plane apps (Gmail, Drive, Calendar, Sheets) and do not expose Admin SDK control-plane operations. To execute directory, data transfer, device, and licensing actions from an agent, pair Workspace User MCP with Google's open-source `googleworkspace/cli` (`gws mcp`) or an Admin SDK MCP server.

### Do I need Domain-Wide Delegation (DWD) to automate Google Workspace offboarding?
No. Using **Tier A (`minimal_no_dwd`)**, you can automate sign-out, password reset, OAuth/ASP revocation, Drive and Calendar ownership transfer, Google Groups removal, GAL hiding, MDM mobile wipe, OU moves, suspension, Vault hold checks, and license reclamation using standard Admin OAuth and a Custom Admin Role. DWD is only required if you also automate user-mailbox actions such as Gmail OOO auto-replies, Gmail delegation, or external Drive link removal.

### When should a company use a dedicated commercial offboarding platform instead?
This skill fits teams with roughly 10 to 300 Workspace seats that want transparent, zero-subscription automation with human approval gates. Larger organizations (500+ seats) that require native real-time HRIS webhooks, automated cold backups to external object storage outside Google Vault, or bundled email signature management may prefer a dedicated commercial suite.

---

## Package Contents

- [SKILL.md](SKILL.md): Core agent instructions and 4 workflows (Setup, Auth, Scheduled Run, Ad-Hoc/Dry-Run).
- [references/offboarding-catalog.md](references/offboarding-catalog.md): Complete 6-phase Google Admin SDK API, scope, and `gws` / GAM7 command reference.
- [references/auth-and-scopes.md](references/auth-and-scopes.md): Least-privilege GCP and Workspace Admin Console authorization guide.
- [references/schedulers.md](references/schedulers.md): Antigravity and Gemini Enterprise scheduled automation templates.
- [templates/offboarding-policy.example.yaml](templates/offboarding-policy.example.yaml): Commented checkbox policy config.
- [templates/offboarding-tracker-sheet.csv](templates/offboarding-tracker-sheet.csv): HR/IT `Offboarding Queue` sheet template.
- [templates/offboarding-audit-log.csv](templates/offboarding-audit-log.csv): Per-action `Audit Log` sheet template.

---

## License

MIT License. Built for Google Workspace administrators.
