# Entra ID Lifecycle Automation Lab

PowerShell and Microsoft Graph automation for identity lifecycle management in Microsoft Entra ID. This project demonstrates how repeatable onboarding and offboarding workflows can reduce manual access administration, apply consistent department-based access, and produce an audit trail for review.

> **Personal lab project:** Built and tested in a Microsoft Entra test tenant using fictitious users. It is not a production-ready solution and has not been deployed in a corporate environment.

**Tools:** PowerShell 7 | Microsoft Graph PowerShell SDK | Microsoft Entra ID | CSV | Certificate-based authentication

## Project at a glance

| Workflow | Implementation | Status |
| --- | --- | --- |
| Joiner (onboarding) | [New-Joiner.ps1](scripts/New-Joiner.ps1) | Built and tested in lab |
| Leaver (offboarding) | [Offboard-Users.ps1](scripts/Offboard-Users.ps1) | Built and tested in lab |
| Mover (department or role change) | Not yet implemented | Planned |

The lab focuses on identity provisioning, access removal, role-based group assignment, repeatable execution, non-interactive authentication, and documented evidence of changes and failures.

## Lab validation

| Test | Result |
| --- | --- |
| Bulk offboarding | 3 test users; 18 successful steps |
| Invalid user | Lookup failure logged and skipped; batch continued |
| Control user | Unchanged |
| Bulk onboarding | 2 valid users created, licensed, and assigned department groups; a manager was set for one |
| Invalid department | Row rejected during validation |
| Repeat execution | Existing joiners skipped; leaver re-run completed after fixing empty-license handling |

The [sample audit log](samples/sample-audit-log.csv) records the offboarding test, including the invalid user. The screenshots below document the lab results.

## How the workflows work

### Joiner (onboarding)

CSV input → validate names and department → check for an existing account → create user → assign license → add department groups → set manager (if supplied) → write audit log.

- User principal names are generated from the first and last names and the configured tenant domain.
- Department-to-group assignments are defined in an access policy map. For example, Sales gets All-Staff and Sales; Engineering gets All-Staff and Engineering.
- Account creation uses a generated password and forces a change at first sign-in. The password is not printed or delivered by the script.
- Existing accounts are skipped; invalid names or unrecognized departments are rejected before provisioning.

### Leaver (offboarding)

CSV input → look up user → disable account → revoke sign-in sessions → tag offboarding timestamp → remove group memberships → attempt license removal → write audit log.

Disabling sign-in before revoking sessions reduces the opportunity to start a new session during offboarding. Session revocation invalidates refresh tokens, but access tokens already issued may remain usable until they expire or supported continuous access evaluation takes effect. See [Microsoft's session revocation guidance](https://learn.microsoft.com/en-us/graph/api/user-revokesigninsessions).

The script stores the timestamp in `extensionAttribute1` in the lab, then attempts to remove direct group memberships and licenses. Dynamic, synchronized, or group-assigned entitlements can require a different process.

## Design and security controls

| Control | How it is implemented |
| --- | --- |
| Safe preview | `-WhatIf` previews intended changes without modifying users; read-only tenant queries still occur and an audit CSV is written. |
| Authentication | Certificate-based app-only sign-in when all three app parameters are provided; otherwise interactive delegated sign-in. |
| Per-user error handling | Failed lookups and validation errors are logged, and the batch continues. Individual provisioning or removal step failures are recorded. |
| Auditability | CSV output includes timestamp, user, step, status, and details. |
| Repeat execution | Joiner skips existing users. Leaver checks remaining groups and non-empty license IDs before attempting removals. |

### Microsoft Graph access

The lab's app registration was configured using these three Microsoft Graph application permissions; the scripts also request them as delegated scopes for interactive sign-in.

| Permission | Lab purpose |
| --- | --- |
| `User.ReadWrite.All` | User lifecycle operations and license changes |
| `GroupMember.ReadWrite.All` | Group membership changes |
| `Directory.Read.All` | Directory lookups |

These are broad tenant-level grants, not a claim of least privilege or a complete permission recipe for every tenant. Before using the workflow elsewhere, review the [Microsoft Graph permissions reference](https://learn.microsoft.com/en-us/graph/permissions-reference) and the specific operations' requirements, including [account updates](https://learn.microsoft.com/en-us/graph/api/user-update), [session revocation](https://learn.microsoft.com/en-us/graph/api/user-revokesigninsessions), and [license assignment](https://learn.microsoft.com/en-us/graph/api/user-assignlicense). Validate the permissions and applicable role restrictions in an isolated tenant. Never expose certificate private keys or real tenant data.

## Getting started

Use an isolated Entra test tenant with fictitious accounts and groups. The examples below are intended for lab use only.

### 1. Prerequisites

Install PowerShell 7 and the required Microsoft Graph modules:

```powershell
Install-Module Microsoft.Graph.Authentication, Microsoft.Graph.Users, Microsoft.Graph.Users.Actions, `
    Microsoft.Graph.Groups, Microsoft.Graph.Identity.DirectoryManagement -Scope CurrentUser
```

For Joiner, pre-create the All-Staff, Sales, and Engineering groups used by the sample policy and identify a valid license SKU available in your test tenant.

### 2. Configure authentication

For interactive lab testing, use the default sign-in flow. For unattended testing, create a single-tenant app registration and a certificate:

```powershell
$cert = New-SelfSignedCertificate -Subject 'CN=Lifecycle-Automation-Lab' `
    -CertStoreLocation 'Cert:\CurrentUser\My' -KeySpec Signature `
    -KeyExportPolicy NonExportable -NotAfter (Get-Date).AddYears(1)
Export-Certificate -Cert $cert -FilePath .\Lifecycle-Automation-Lab.cer
$cert.Thumbprint
```

Upload only the public certificate to the app registration, configure the required Graph application permissions and obtain authorized admin consent in the test tenant. Confirm the authentication mode with `(Get-MgContext).AuthType` after connecting; app-only runs should show `AppOnly`. The certificate's private key remains in the certificate store.

### 3. Preview first

Create a local `joiners.csv`:

```csv
FirstName,LastName,Department,JobTitle,ManagerUPN
Maya,Chen,Sales,Account Executive,manager@yourtenant.onmicrosoft.com
Dev,Patel,Engineering,Support Engineer,
```

```powershell
.\scripts\New-Joiner.ps1 -CsvPath .\joiners.csv -Domain yourtenant.onmicrosoft.com `
    -SkuPartNumber AAD_PREMIUM_P2 -WhatIf
```

Create a local `leavers.csv`:

```csv
UserPrincipalName
leaver1@yourtenant.onmicrosoft.com
leaver2@yourtenant.onmicrosoft.com
```

```powershell
.\scripts\Offboard-Users.ps1 -CsvPath .\leavers.csv -WhatIf
```

Replace the domain, SKU and sample identities with values from your own test tenant. Inspect the preview and resulting audit file before any lab changes. For a real run in the isolated lab, omit `-WhatIf`. To use certificate authentication, supply all of `-TenantId`, `-ClientId`, and `-CertThumbprint` with the test app's values.

## Audit evidence

Example from the sanitized [sample audit log](samples/sample-audit-log.csv):

```csv
"Timestamp","User","Step","Status","Detail"
"2026-11-05T20:02:03","leaver1@yourtenant.onmicrosoft.com","Disable account","Success",""
"2026-11-05T20:02:05","leaver1@yourtenant.onmicrosoft.com","Revoke sign-in sessions","Success",""
"2026-11-05T20:02:05","leaver1@yourtenant.onmicrosoft.com","Tag as offboarded","Success",""
```

### Leaver: before and after

![Leaver account before offboarding](docs/screenshots/leaver1-before.png)

![Leaver account after offboarding](docs/screenshots/leaver1-after.png)

### Joiner: created account

![Joiner onboarding result](docs/screenshots/joiner-maya-after.png)

## Lessons learned

- **Reliable failure reporting:** Graph cmdlets can emit non-terminating errors that bypass `try/catch`. Using `-ErrorAction Stop` allowed errors to be captured and logged accurately.
- **Useful dry runs:** `-WhatIf` initially prevented the audit CSV from being written. Exporting the audit log with `-WhatIf:$false` preserves preview evidence.
- **Safe re-runs:** An empty license ID was incorrectly counted as a license during a second offboarding run. Filtering empty values fixed the issue.
- **Authentication troubleshooting:** Device-code sign-in was rejected in the lab tenant, but browser sign-in worked. A trailing space in a pasted Client ID also caused an error that initially looked like a certificate problem.

## Known limitations and next steps

- Dynamic and on-premises-synchronized group memberships may not be removable through this workflow. Group-based licenses must be managed at their assignment source.
- Existing joiner accounts are skipped, so a second run does not automatically repair partially completed onboarding. Review and remediate failed steps separately.
- Privileged accounts and some sensitive updates may require additional permissions or roles. Review the broad application permissions and whether they can be narrowed or scoped before any production use.
- The offboarding tag assumes `extensionAttribute1` is reserved for this purpose. Do not overwrite an attribute used by another process.
- A real onboarding process needs a controlled credential delivery method, such as a properly configured Temporary Access Pass.
- Exchange Online mailbox handling, MFA method removal, Intune device retirement, and OneDrive handoff are outside the current scope.

Planned enhancements: implement the Mover workflow and share a department policy, add an approved HR feed with an approval step, investigate narrower permission boundaries (including applicable Administrative Units), and explore Azure Automation with managed identity.

