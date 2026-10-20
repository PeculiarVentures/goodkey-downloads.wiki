### Setting Execution Policy and Running PowerShell Scripts on Windows

To run PowerShell scripts that are not digitally signed, you need to change the execution policy temporarily. Follow these steps to allow script execution and run your script successfully.

1. **Download the Scripts** 

    [Scripts ](https://github.com/PeculiarVentures/goodkey-downloads/tree/main/scripts)

2. **Open PowerShell as Administrator**
- Press `Win + S` and type **PowerShell**.
- Right-click **Windows PowerShell** and select **Run as Administrator**.

3. **Set Execution Policy Temporarily**

Run the following command to bypass execution policy restrictions for the current session:

```bash
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```
```powershell
Execution Policy Change
The execution policy helps protect you from scripts that you do not trust. Changing the execution policy might expose
you to security risks. Do you want to change the execution policy?
[Y] Yes  [A] Yes to All  [N] No  [L] No to All  [S] Suspend  [?] Help (default is "N"):
```
- Type Y and press Enter to confirm.

4. **Navigate to the Script Directory**
Use the cd command to move to the directory where your script is located. 

For example:
cd "C:\Users\User\Desktop\Power Shell"

### Encryption/Decryption flow 

5. **Run the PowerShell Script**

Execute the script using the following command:
```bash
.\test-encryption.ps1
```

Expected Output:

```bash
Starting encryption/decryption test process...
Working directory: C:\Users\OlhaBilan\Desktop\Power Shell

=== ENCRYPTION PHASE ===
Test message: Test encryption message - 2025-02-06 10:39:24

Opening certificate store...
Found 6 total certificates
Found 1 encryption certificate
[0] C=US, O=GoodKey, CN=Wind RSA enc [DocEncryption]
Enter certificate number:
```
- Enter certificate number: 0 

Expected Output:

```bash
Encrypting message using certificate: C=US, O=GoodKey, CN=Wind RSA enc
Encryption successful: C:\Users\OlhaBilan\Desktop\Power Shell\test-encrypted.cms

=== DECRYPTION PHASE ===
Attempting to decrypt message...

Decryption Results:
Original message: Test encryption message - 2025-02-06 10:39:24
Decrypted message: Test encryption message - 2025-02-06 10:39:24

TEST PASSED: Messages match perfectly!

Cleaning up test file...
Test completed successfully.
```

### Signature flow 
6. **Run the PowerShell Script**

Execute the script using the following command:
```bash
.\test-signature.ps1
```
Expected Output:

```bash
Starting signature test process...
Working directory: C:\Users\OlhaBilan\Desktop\Power Shell

=== SIGNATURE TEST PHASE ===
Created test file: C:\Users\OlhaBilan\Desktop\Power Shell\test-script.ps1

Opening certificate store...
Found 2 code signing certificates
[0] C=US, O=GoodKey, CN=Wind code sign RSA [CodeSigning]
[1] C=US, O=GoodKey, CN=Wind code sign [CodeSigning]
Enter certificate number to sign the test file:
```
- Enter certificate number to sign the test file: 1

Expected Output:

```bash
Selected certificate: C=US, O=GoodKey, CN=Wind code sign

Available hash algorithms:
[0] SHA1
[1] SHA256  (default)
[2] SHA384
[3] SHA512
Select hash algorithm number or press Enter for SHA256: 
```
- Enter 1

Expected Output:
```bash
Using algorithm: SHA256

Signing the test file...
File signed successfully using SHA256 in 1419 ms

Verifying signature...
Signature Status: Valid
Signer: C=US, O=GoodKey, CN=Wind code sign
Timestamp:
Signature verification PASSED

Cleaning up test file...
Test completed
True
```