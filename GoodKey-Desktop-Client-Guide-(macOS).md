## Download and Installation

To begin using the GoodKey desktop client, download the latest version from the official GitHub releases page:

[GoodKey Downloads](https://github.com/PeculiarVentures/goodkey-downloads/releases)

* Important Note:
You might see a message stating the app can't be opened because it is from an unidentified developer.  
Go to **System Preferences > Security & Privacy > General**, and click **Open Anyway** to bypass this warning.

**Recommendation:**  
When installing or updating the GoodKey application, it is recommended to close any applications that interact with it, such as Adobe Acrobat, Fortify, and others, to avoid potential conflicts.

---

## Configuring Server Environment

By default, the GoodKey application operates with the production server. To use the canary server, you need to set a global environment variable `GOODKEY_ENV` with the value `canary`.

**Setting the Environment Variable**

1. **Open Terminal**:  
   Launch the **Terminal** application from the Applications folder or by searching for it in Spotlight.

2. **Edit the Shell Profile**:  
   Depending on your shell, you need to edit the appropriate profile file. Use a text editor to open the file. For example, to edit with `nano`:
   - For **bash**: Edit `~/.bash_profile`
   ```bash
   nano ~/.bash_profile
   ```

   - For **zsh**: Edit `~/.zshrc`
   ```bash
   nano ~/.zshrc
   ```

3. **Add the Environment Variable:**  
   Add the following line to the file:
   ```bash
   export GOODKEY_ENV=canary
   ```
   Save the file and exit the editor.

4. **Apply the Changes:**  
   To apply the changes, either restart your computer or run the following command in the terminal:
   ```bash
   source ~/.zshrc
   ```
> [!NOTE]
> After setting the environment variable, it is important to restart your computer for the changes to take effect.


## Setting Up the GoodKey Client

 **If You Don't Have an Account:**

1. **Go to the Login Page**  
   Visit the page: [https://login.goodkey.pp.ua/v0](https://login.goodkey.pp.ua/v0) and log in using your email or Google account.

2. **Create an Organization**  
   After logging in, create an organization within the platform.

3. **Create a Key in Your Organization**  
   Navigate to your newly created organization and generate a key.

4. **Generate a Certificate Signing Request (CSR)**  
   - Go to the "Certificates" section.  
   - Use the key you just created to generate a Certificate Signing Request (CSR).  

5. **Generate a Certificate**  
   - Copy the CSR you generated.  
   - Visit [https://peculiarventures.github.io/goodkey-demo-ca/](https://peculiarventures.github.io/goodkey-demo-ca/) to generate a certificate.  

6. **Import the Certificate**  
   - Copy the generated certificate in PEM format.  
   - Return to the "Certificates" section and import the certificate.

**If an Organization already exists:**

1. **Create a Key and an Associated Certificate**  
   - Within your existing organization, generate a new key.  
   - Use this key to generate a certificate as described above (steps 4–6).

---

 **Create a Token**  
   - Navigate to your organization and create a token.  
   - During the token creation process, link it to the key and certificate you created.

 **Copy the Token**  
   - Once the token is created, copy it for use in your applications.

**Register the Client with the Token:** 
```bash
 gkutils auth register -t <YourAccessToken>
```

Replace <YourAccessToken> with your actual token.

**Verifying Authentication**

After registration, check the authentication status again:
```bash
gkutils auth status
```

**Expected Output:**
```bash
Authenticated as:
  ID:         fc02a79e-280e-4e8e-aacc-81b1cf37ccdb
  First Name: Stepan
  Last Name:  Miroshin
  Email:      microshine@peculiarventures.com
```

Managing Keys and Certificates
Once authenticated, you can manage your cryptographic assets using the GoodKey client.

**Listing Available Keys**
To view all keys associated with your account:

```bash
gkutils key list
```

Sample Output:
```bash
Keys:
  ID:      021c9cf9-c9f3-4da6-b948-ae2c501b9fbd
  Name:    RSA 2048
  Type:    rsa2048
  Status:  active

  ID:      22db28de-ef40-4d10-8f0d-013750883ce9
  Name:    EC P-256
  Type:    ecP256
  Status:  active
```

**Listing Available Certificates**
To view all certificates associated with your account:

```bash
gkutils cert list
```

Sample Output:

```bash
Certificates:
  ID:      0ab05e8a-abba-46e7-8145-056b28985863
  Type:    x509
  Name:    Self-Signed for EC P-256
  Has Key: true

  ID:      88b78152-1065-49f2-a1be-9aee11e9e46a
  Type:    x509
  Name:    Self-Signed for RSA 2048
  Has Key: true
```

## Integrating GoodKey PKCS#11 Module with Applications
The GoodKey client includes a PKCS#11 module (gkp11.dll for Windows and gkp11.so for macOS/Linux) that enables integration with various applications for cryptographic operations.

Adobe Acrobat Reader
Adobe Acrobat Reader can utilize the GoodKey PKCS#11 module to digitally sign PDF documents.

Adding the PKCS#11 Provider
Launch Adobe Acrobat Reader.

Access Preferences:

Windows: Click Edit > Preferences.
macOS: Click Acrobat Reader > Preferences.
Navigate to Signature Settings:

Select Signatures from the left sidebar.
Under Identities & Trusted Certificates, click More....
Attach the PKCS#11 Module:

In the Digital ID and Trusted Certificate Settings window, select Digital IDs on the left.
Click PKCS#11 Modules and Tokens.
Click Attach Module....
Browse and select the PKCS#11 library:
Windows: C:\Windows\System32\gkp11.dll
macOS/Linux: /usr/local/lib/gkp11.so
Click Open, then OK to confirm.
Signing a Document
Open the PDF Document you wish to sign.

Prepare the Form:

Go to Tools > Prepare Form.
Use the Add a Digital Signature Field tool to place a signature field in the document.
Exit Prepare Form Mode:

Click Close in the Prepare Form toolbar.
Sign the Document:

Click on the signature field you added.
In the Sign with a Digital ID dialog, select your certificate from the GoodKey PKCS#11 module.
If prompted for a password, enter any value (GoodKey does not require a password).
Follow the on-screen instructions to complete the signing process.
Save the signed document.
Note: Adobe Acrobat Reader does not support ECDSA signatures. Use an RSA certificate for signing.

##Using pkcs11-tool
The pkcs11-tool utility, which is part of the OpenSC project, allows command-line interaction with PKCS#11 modules for various cryptographic operations.

Installing pkcs11-tool
To install pkcs11-tool, download the latest release from the [OpenSC GitHub releases page](https://github.com/opensc/opensc/releases) and follow the installation instructions for your operating system.

Listing Objects on the Device
To display all objects (keys, certificates) on the GoodKey PKCS#11 module:

pkcs11-tool --module /usr/local/lib/gkp11.so -O
This command will list all keys and certificates available on the device. Make sure to copy the ID of the private key you intend to use for signing operations.

Listing Supported Mechanisms
To list all cryptographic mechanisms supported by the GoodKey PKCS#11 module:

pkcs11-tool --module /usr/local/lib/gkp11.so -M
Signing and Verifying Data
Use the key ID obtained from the list of objects for signing and verifying data. You can get the key ID by listing the objects on the device using the pkcs11-tool command.

To sign data, you need a test file with the data you want to sign. You can use your own file or create a new one. For example, you can create a new file with sample data using the echo command:

echo "Sample data to be signed" > data.txt
RSA Algorithm
Signing Data with RSA:

pkcs11-tool --module /usr/local/lib/gkp11.so --sign \
  -m SHA256-RSA-PKCS \
  --id <RSA_KEY_ID> \
  --input-file data.txt \
  --output-file signature.bin
Verifying RSA Signature:

pkcs11-tool --module /usr/local/lib/gkp11.so --verify \
  -m SHA256-RSA-PKCS \
  --id <RSA_KEY_ID> \
  --input-file data.txt \
  --signature-file signature.bin
Replace <RSA_KEY_ID> with your RSA key's identifier.

ECDSA Algorithm
Signing Data with ECDSA:

pkcs11-tool --module /usr/local/lib/gkp11.so --sign \
  -m ECDSA-SHA256 \
  --id <EC_KEY_ID> \
  --input-file data.txt \
  --output-file signature.bin
Verifying ECDSA Signature:

pkcs11-tool --module /usr/local/lib/gkp11.so --verify \
  -m ECDSA-SHA256 \
  --id <EC_KEY_ID> \
  --input-file data.txt \
  --signature-file signature.bin
Replace <EC_KEY_ID> with your ECDSA key's identifier.

##Fortify
Fortify is a cryptographic library that supports PKCS#11 modules. To configure Fortify to use the GoodKey PKCS#11 module:

Locate the Fortify Configuration File:

~/.fortify/config.json
Edit the Configuration File:

nano ~/.fortify/config.json
Add GoodKey as a Provider:

Insert the following JSON snippet into the providers array:

{
  "providers": [
    {
      "name": "GoodKey",
      "lib": "/usr/local/lib/gkp11.so",
      "slots": [0]
    }
  ]
}
Save and Close the File.

Test the Configuration:

Visit the [Fortify Examples Page](https://peculiarventures.github.io/fortify-examples/example5.html).
Select GoodKey as the provider.
Choose a certificate for signing.
Enter a message and click Sign.
Note: On Windows, GoodKey certificates will also be available in Fortify through the system provider.
