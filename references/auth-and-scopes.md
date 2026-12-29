# Least-Privilege Authorization & Setup Guide

Grant only the Google Cloud APIs, OAuth scopes, and Workspace Admin privileges required by the toggles enabled in your `offboarding-policy.yaml`.

---

## Step 1: Choose Your Authorization Tier

### Path A: Standard Admin OAuth + Custom Admin Role (Recommended Default, No DWD)
- **Use when:** You enable `minimal_no_dwd` (all Phase 1 containment, Phase 3 Drive/Calendar Data Transfer, Groups removal, GAL hide, Phase 4 MDM devices, Phase 5 OU move, suspend, Vault check, license swap/reclaim).
- **Why it is safer:** No service account private key JSON files, and no Domain-Wide Delegation across every employee's mailbox.
- **How it works:** Create an **Internal** OAuth 2.0 client in GCP and authenticate as a dedicated IT automation Workspace account (for example `offboarding-bot@example.com`) assigned a **Custom Admin Role** with only the needed privileges.

### Path B: Service Account + Scoped Domain-Wide Delegation (Opt-In Only)
- **Use only when:** You also enable Phase 2 mailbox actions (Gmail OOO auto-reply, Gmail delegation, email forwarding) or Phase 3 external Drive link cleanup.
- **Guardrail:** Restrict the Service Account's Client ID in **Admin Console -> Security -> Access and data control -> API controls -> Manage Domain-Wide Delegation** strictly to the exact scopes listed below. Never grant broad `https://mail.google.com/` when `gmail.settings.basic` / `gmail.settings.sharing` suffices.

---

## Step 2: Enable Only the Required GCP APIs

Create a dedicated GCP project (for example `workspace-offboarding-ops`), then enable only the APIs matching your policy:

```bash
# Core (always required for Tier A)
gcloud services enable admin.googleapis.com
gcloud services enable sheets.googleapis.com

# Enable if Phase 5 license swap/reclaim is enabled
gcloud services enable licensing.googleapis.com

# Enable if safety.check_vault_holds is true
gcloud services enable vault.googleapis.com

# Enable if notifications use Gmail or Google Chat
gcloud services enable gmail.googleapis.com

# Enable ONLY if Phase 3 external Drive link audit (Tier B DWD) is true
gcloud services enable drive.googleapis.com
```

---

## Step 3: Scope-to-Feature Matrix

Compute the exact minimal scope list from your `offboarding-policy.yaml`:

| Enabled Policy Toggle(s) | Exact OAuth Scope | Tier |
| :--- | :--- | :--- |
| Queue reading + Audit Log writing | `https://www.googleapis.com/auth/spreadsheets` | User MCP |
| IT / Manager email alerts | `https://www.googleapis.com/auth/gmail.send` | User MCP |
| Password reset, recovery wipe, GAL hide, OU move, suspend, delete | `https://www.googleapis.com/auth/admin.directory.user` | Path A |
| Force sign-out, revoke OAuth tokens, revoke ASPs, turn off 2SV | `https://www.googleapis.com/auth/admin.directory.user.security` | Path A |
| Strip delegated Admin roles | `https://www.googleapis.com/auth/admin.directory.rolemanagement` | Path A |
| Remove from Google Groups & check sole owners | `https://www.googleapis.com/auth/admin.directory.group` | Path A |
| Transfer Drive/Docs & Calendar ownership | `https://www.googleapis.com/auth/admin.datatransfer` | Path A |
| MDM mobile device wipe | `https://www.googleapis.com/auth/admin.directory.device.mobile.action` | Path A |
| Flag assigned ChromeOS devices | `https://www.googleapis.com/auth/admin.directory.device.chromeos.readonly` | Path A |
| Check Google Vault holds | `https://www.googleapis.com/auth/ediscovery.readonly` | Path A |
| Swap to Archived User license / remove license | `https://www.googleapis.com/auth/apps.licensing` | Path A |
| Set Gmail OOO auto-reply | `https://www.googleapis.com/auth/gmail.settings.basic` | Path B (DWD) |
| Gmail delegates & auto-forwarding | `https://www.googleapis.com/auth/gmail.settings.sharing` | Path B (DWD) |
| Audit/strip external Drive sharing links | `https://www.googleapis.com/auth/drive` | Path B (DWD) |

---

## Step 4: Create a Least-Privilege Custom Admin Role (Workspace Admin Console)

Instead of using a Super Admin account for routine offboarding:

1. Open **Admin Console -> Account -> Admin roles -> Create new role** (name it `Offboarding Automation`).
2. Grant only the privileges matching your enabled phases:
   - **Admin API privileges -> Users:** Read, Update, Suspend, Force password change (add Delete only if `retention.delete_enabled: true`).
   - **Admin API privileges -> Users -> Security Management:** Sign-out, manage OAuth tokens/ASPs.
   - **Admin API privileges -> Groups:** Read, Update (for member removal).
   - **Admin API privileges -> Data Transfer:** Manage Data Transfers.
   - **Admin API privileges -> License Management:** Manage Licenses.
   - **Admin API privileges -> Mobile Device Management:** Manage Devices (only if `mobile_wipe_mode != none`).
   - **Google Vault:** View Matters and Holds (only if `check_vault_holds: true`).
3. Assign this role to a dedicated non-human IT account (or your admin account) and enforce 2-Step Verification.
4. Note: Delegated roles cannot modify Super Admins. That aligns with this skill's hard guardrail (`block_super_admins: true`).

---

## Step 5: Connect MCP Servers

1. **Workspace User MCP (Sheets + Gmail/Chat):** Connect your client's official Google Workspace MCP (or Antigravity's built-in `gsheets` / `gmail` plugins) so the agent can read `Offboarding Queue`, append to `Audit Log`, and send approval emails.
2. **Admin Control Plane (`gws mcp` or Admin SDK MCP):**
   - Install Google's open-source Workspace CLI (`googleworkspace/cli` / `gws`), authenticate with your Internal OAuth client and the exact scopes from Step 3, and expose it as an MCP server (`gws mcp`) or allow the agent to invoke approved `gws` commands.
   - Alternatively, connect a self-hosted Admin SDK MCP server (such as `mcp-google-workspace-admin`) configured with the same minimal scopes.

---

## Step 6: Mandatory Read-Only Smoke Test

Before enabling any scheduled job, run these 3 read-only checks against a **synthetic test account** (never a real employee):

1. **Directory read:** Confirm `users.get` returns the test user and `isAdmin: false`.
2. **Data Transfer discovery:** Run `admin.datatransfer.v1` `applications.list` and confirm Drive (`55656082996`) and Calendar (`435070579839`) are returned.
3. **Sheet read/write:** Read `Offboarding Queue` and append a single synthetic `PREFLIGHT` row to `Audit Log`.

Only switch `safety.dry_run: false` after all 3 checks pass.
