# Google Workspace Offboarding Action Catalog

This reference maps every standard enterprise offboarding capability to its exact Google Workspace API endpoint, OAuth scope, safe execution order, and CLI fallback (`gws` from `googleworkspace/cli` or `gam` / GAM7).

Always verify supported Data Transfer application IDs in your tenant with `applications.list` before running transfers for the first time.

---

## Execution Order Rules (Prevent Race Conditions & Data Loss)

1. **Pre-flight first:** Verify leaver exists, is NOT a Super Admin, manager exists and is active, and record Vault holds, licenses, groups, and devices.
2. **Containment before handover:** Revoke sessions (`users.signOut`), reset password, and revoke OAuth tokens/ASPs so the leaver cannot act while handover runs.
3. **Mailbox handover (Tier B DWD) BEFORE suspension:** Gmail API calls (OOO, delegation, forwarding) fail or behave inconsistently once a user is suspended.
4. **Data Transfer BEFORE license removal or deletion:** Wait until `transfers.get` reports `overallTransferStatusCode == "completed"` before removing or downgrading the user's Workspace license.
5. **Vault Hold check BEFORE license removal or deletion:** Removing a license from a user under a Google Vault hold can purge data unless you swap to an **Archived User (AU)** license.

---

## Phase 1: Immediate Containment & Session Kill (Tier A: Admin OAuth)

| Action | Google API Endpoint | Scope | Example `gws` / GAM7 Command |
| :--- | :--- | :--- | :--- |
| Force sign-out of all sessions | `admin.directory.v1` `users.signOut` | `admin.directory.user.security` | `gws admin directory users signOut --params '{"userKey":"USER"}'` / `gam user USER signout` |
| Reset password (random high-entropy) | `admin.directory.v1` `users.patch` | `admin.directory.user` | `gam update user USER password random` |
| List & revoke OAuth tokens | `admin.directory.v1` `tokens.list` + `tokens.delete` | `admin.directory.user.security` | `gam user USER deprovision` (revokes OAuth + ASPs + signOut) |
| List & revoke App Passwords (ASPs) | `admin.directory.v1` `asps.list` + `asps.delete` | `admin.directory.user.security` | `gam user USER delete asps` |
| Clear recovery email & phone | `admin.directory.v1` `users.patch` (`recoveryEmail: ""`, `recoveryPhone: ""`) | `admin.directory.user` | `gam update user USER recoveryemail "" recoveryphone ""` |
| Strip delegated Admin roles | `admin.directory.v1` `roleAssignments.list` + `delete` | `admin.directory.rolemanagement` | `gam print adminroles user USER` then `gam delete admin ...` |
| Turn off 2-Step Verification (optional) | `admin.directory.v1` `users.turnOff2SV` (where supported) / Admin Console | `admin.directory.user.security` | `gam user USER turnoff2sv` |

---

## Phase 2: Mailbox Handover (Tier B: Requires Domain-Wide Delegation)

Run these steps **before** setting `suspended: true`. Skip this entire phase if your organization uses `minimal_no_dwd`.

| Action | Google API Endpoint | Scope (DWD) | Notes |
| :--- | :--- | :--- | :--- |
| Set Gmail Out-of-Office (OOO) | `gmail.v1` `users.settings.updateVacation` | `gmail.settings.basic` | Impersonates the departing user via DWD. Set `enableAutoReply: true`, `responseSubject`, `responseBodyPlainText`, `restrictToContacts: false`, `restrictToDomain: false`. |
| Remove existing Gmail delegates | `gmail.v1` `users.settings.delegates.list` + `delete` | `gmail.settings.sharing` | Clears old delegates before adding manager. |
| Add manager as Gmail delegate | `gmail.v1` `users.settings.delegates.create` | `gmail.settings.sharing` | Manager can access mailbox without sharing passwords (requires user not suspended while reading via delegation). |
| Configure Gmail auto-forwarding | `gmail.v1` `users.settings.forwardingAddresses.create` + `updateAutoForwarding` | `gmail.settings.sharing` | Alternative without DWD: after deleting the user later, add their old address as an alias on the manager or a Google Group. |

---

## Phase 3: Data Ownership & Access Cleanup

### Official Data Transfer Application IDs

Verify in your domain using:
```bash
gws admin datatransfer applications list --params '{"customerId":"my_customer"}'
```

Standard Google Workspace Application IDs:
- **Google Drive and Docs:** `55656082996`
  - Parameter `PRIVACY_LEVEL`: `["SHARED", "PRIVATE"]` (if omitted, defaults to `SHARED` only, which misses private files!).
- **Google Calendar:** `435070579839`
  - Parameter `RELEASE_RESOURCES`: `["TRUE"]` (cancels/releases conference rooms for future non-private events).

> Note: **Looker Studio** is not supported by the Admin SDK Data Transfer API. Handle Looker Studio ownership separately in the Admin Console if your org uses it.

### Example Data Transfer Request Body (`transfers.insert`)

```json
{
  "oldOwnerUserId": "DEPARTING_USER_NUMERIC_ID",
  "newOwnerUserId": "MANAGER_NUMERIC_ID",
  "applicationDataTransfers": [
    {
      "applicationId": "55656082996",
      "applicationTransferParams": [
        {
          "key": "PRIVACY_LEVEL",
          "value": ["SHARED", "PRIVATE"]
        }
      ]
    },
    {
      "applicationId": "435070579839",
      "applicationTransferParams": [
        {
          "key": "RELEASE_RESOURCES",
          "value": ["TRUE"]
        }
      ]
    }
  ]
}
```

### Phase 3 Action Table

| Action | Google API Endpoint | Scope | Auth Tier |
| :--- | :--- | :--- | :--- |
| Transfer Drive & Docs ownership | `admin.datatransfer.v1` `transfers.insert` (`55656082996`) | `admin.datatransfer` | Tier A (No DWD) |
| Transfer Calendar & release rooms | `admin.datatransfer.v1` `transfers.insert` (`435070579839`) | `admin.datatransfer` | Tier A (No DWD) |
| Check Data Transfer status | `admin.datatransfer.v1` `transfers.get` | `admin.datatransfer.readonly` | Tier A (No DWD) |
| List & remove Google Groups memberships | `admin.directory.v1` `groups.list` + `members.delete` | `admin.directory.group` | Tier A (No DWD) |
| Detect sole-owner Google Groups | `admin.directory.v1` `members.list` (check `role == OWNER`) | `admin.directory.group.readonly` | Tier A (No DWD) |
| Hide user from Global Address List | `admin.directory.v1` `users.patch` (`includeInGlobalAddressList: false`) | `admin.directory.user` | Tier A (No DWD) |
| Audit/strip external Drive sharing links | `drive.v3` `files.list` + `permissions.delete` | `drive` | Tier B (DWD) |

---

## Phase 4: Device & Endpoint Cleanup (Tier A: Admin OAuth)

Always require explicit human approval before issuing a wipe.

| Action | Google API Endpoint | Scope | Notes |
| :--- | :--- | :--- | :--- |
| List assigned mobile devices | `admin.directory.v1` `mobiledevices.list` (`query: "email:USER"`) | `admin.directory.device.mobile.readonly` | Run during pre-flight. |
| Account wipe (BYOD) or Device wipe (corporate) | `admin.directory.v1` `mobiledevices.action` | `admin.directory.device.mobile.action` | `action: "account_wipe"` for BYOD; `action: "admin_remote_wipe"` for corporate-owned only. |
| List assigned ChromeOS devices | `admin.directory.v1` `chromeosdevices.list` (`query: "user:USER"`) | `admin.directory.device.chromeos.readonly` | Flag serial numbers in IT summary for physical asset return. |

---

## Phase 5: Retention, Archiving & License Reclamation (Tier A: Admin OAuth)

| Action | Google API Endpoint | Scope | Notes |
| :--- | :--- | :--- | :--- |
| Move user to `/Offboarding/Suspended` OU | `admin.directory.v1` `users.patch` (`orgUnitPath`) | `admin.directory.user` | Separates leavers from active policies and dynamic groups. |
| Suspend account | `admin.directory.v1` `users.patch` (`suspended: true`) | `admin.directory.user` | Keeps data intact; billing continues until license is swapped or removed. |
| Check Google Vault holds | `vault.v1` `matters.list` + `matters.holds.list` | `ediscovery.readonly` | Mandatory safety check before removing any license or deleting a user. |
| Swap to Archived User (AU) license | `apps.licensing.v1` `licenseAssignments.patch` | `apps.licensing` | Preserves Vault/eDiscovery data at lower cost than a full seat. Verify your edition's AU SKU ID first. |
| Remove paid license | `apps.licensing.v1` `licenseAssignments.delete` | `apps.licensing` | Only after Data Transfer is `completed`, Vault holds are clear, and human approval is recorded. |
| Final user deletion (optional, Day 90+) | `admin.directory.v1` `users.delete` | `admin.directory.user` | Permanent after 20-day recovery window. Never auto-run without fresh human approval. |

---

## Phase 6: Audit Trail & Notifications (Workspace User MCP)

| Action | Google API / MCP Tool | Scope | Notes |
| :--- | :--- | :--- | :--- |
| Read `Offboarding Queue` tab | Google Sheets MCP (`values.get`) | `spreadsheets` | Drives scheduled multi-stage state transitions. |
| Append per-action audit rows | Google Sheets MCP (`values.append`) | `spreadsheets` | Logs timestamp, run ID, leaver, stage, action, status, details. |
| Send approval request & completion summary | Gmail MCP (`messages.send`) or Google Chat MCP | `gmail.send` | Notifies IT ops and manager. |
