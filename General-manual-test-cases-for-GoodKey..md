
Field | Description
-- | --
Test Case ID | RW-01
Test Case Summary | Windows code signing via SignTool with GoodKey cloud key
Priority | High
Related Requirement | https://github.com/PeculiarVentures/goodkey-downloads/wiki/GoodKey-desktop-guide-(Windows)#signing-files-with-signtool
Prerequisites | 
Test Data | 
Test Environment | 
Steps | 
Expected Result | 
Postconditions | 

## RW-01 — Windows code signing via SignTool with GoodKey cloud key

| Field | Description |
| --- | --- |
| **Test Case ID** | RW-01 |
| **Test Case Summary** | Windows code signing via SignTool with GoodKey cloud key |
| **Priority** | High |
| **Related Requirement** | https://github.com/PeculiarVentures/goodkey-downloads/wiki/GoodKey-desktop-guide-(Windows)#signing-files-with-signtool |

## Prerequisites

1. Windows 11
2. GoodKey desktop client installed from [GitHub releases](https://github.com/PeculiarVentures/goodkey-downloads/releases).
3. Windows SDK installed (SignTool available).
4. Access to GoodKey Portal (staging or production).
5. User with passkey; **Owner** or **Admin** in the organization.
6. **On the platform already exist:** signing key (RSA, **Active**), CSR for this key, and imported certificate **linked to the key**.
7. PowerShell available.

## Test Data

- **Organization:** existing org with key + certificate
- **Key name:** e.g. `Code Signing RSA 2048` (from Prerequisites)
- **Certificate:** imported cert linked to key
- **Access token name:** `rw01-signing-token` (optional)
- **Test file:** `data.ps1` (must **not** be empty)

**`data.ps1` content:**

```powershell
# Sample PowerShell script
Write-Output "This is a sample script for signing."
```

## Test Environment

- **OS:** Windows 10/11 (64-bit)
- **Browser:** Chrome or Edge (latest)
- **Portal:** staging/production URL (e.g. `https://app.goodkey.pv-test.win`)
- **GoodKey client:** latest release
- **Windows SDK:** SignTool in `C:\Program Files (x86)\Windows Kits\10\bin\{VERSION}\x64`
- **Shell:** PowerShell (standard)

## Steps

1. Log in to Portal → select org with existing key and certificate.
2. Verify key status is **Active** and certificate is **linked to key** on certificate detail page.
3. *(Optional)* Organization → Access tokens → Create token `rw01-signing-token` → link to key and certificate → Copy token (`gk_…`).
4. Open PowerShell → run `gkutils auth status` (record state).
5. Register client:
   ```powershell
   gkutils auth register -t <YourAccessToken> -e canary
   ```
   *(or browser flow: `gkutils auth register`)*.
6. Run `gkutils auth status` → confirm authenticated user (ID, name, email).
7. Run `gkutils key list` → key from Prerequisites is listed, status **active**.
8. Run `gkutils cert list` → certificate is listed, **Has Key: true**.
9. Run `Get-ChildItem -Path Cert:\CurrentUser\My` → locate GoodKey signing cert → copy **SHA-1 thumbprint**.
10. Create test file `data.ps1` with test data (non-empty).
11. Add SignTool to PATH:
    ```powershell
    $env:PATH += ";C:\Program Files (x86)\Windows Kits\10\bin\{VERSION}\x64"
    ```
12. Sign file:
    ```powershell
    signtool sign /sha1 {THUMBPRINT} /fd SHA256 /tr http://timestamp.digicert.com /td SHA256 /v .\data.ps1
    ```
13. Verify signature:
    ```powershell
    signtool verify /pa /v .\data.ps1
    ```
14. *(Optional negative)* Attempt to sign an **empty** file → expect failure.
15. *(Optional negative)* Deactivate key in Portal → retry sign → expect failure.

## Expected Result

- Key, CSR, and certificate already present on platform (not created in this test).
- Client authenticated successfully (`gkutils auth status`).
- Key and certificate visible in CLI (`gkutils key list`, `gkutils cert list`).
- GoodKey certificate visible in `Cert:\CurrentUser\My` via PowerShell.
- `signtool sign` completes successfully on `data.ps1`.
- `signtool verify /pa /v` confirms **valid signature**.
- Private key is **not** exported to disk; signing uses GoodKey cloud key via provider.
- *(Negative)* Empty file signing fails; signing fails after key deactivation.

**Test PASSED** when file is signed and verified using GoodKey cloud key.

## Postconditions

1. Revoke/delete access token `rw01-signing-token` if created in step 3.
2. Delete local test file `data.ps1`.
3. Key, CSR, and certificate remain on platform (pre-existing assets — no cleanup unless policy requires).


