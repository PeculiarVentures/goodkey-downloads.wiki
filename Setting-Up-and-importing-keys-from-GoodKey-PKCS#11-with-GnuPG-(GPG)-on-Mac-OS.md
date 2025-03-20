## Install GnuPG

First, you need to install GnuPG and its dependencies. You can do this using
Homebrew, a package manager for macOS.

- `gnupg`: GnuPG is a complete and free implementation of the OpenPGP standard.
  It allows you to encrypt and sign your data and communications.
- `gnupg-pkcs11-scd`: This is a plugin for GnuPG, which allows it to use PKCS#11
  (a standard for interfacing with cryptographic tokens such as smart cards) for
  operations.
- `pinentry-mac`: This is a macOS-specific program that allows GnuPG to prompt
  the user for passwords when needed. It integrates with the macOS keychain and
  supports the Mac's secure password entry system.

```bash
brew install gnupg gnupg-pkcs11-scd pinentry-mac
```
1. **Set up GPG agent**

GnuPG uses a program called `gpg-agent` to manage your keys and perform
cryptographic operations. You need to configure `gpg-agent` to use the GoodKey
PKCS#11 module.

2. **Configure `gpg-agent`**

Create or edit the file `~/.gnupg/gpg-agent.conf` and add the following line to it:

```plaintext
scdaemon-program /opt/homebrew/bin/gnupg-pkcs11-scd
pinentry-program /opt/homebrew/bin/pinentry-mac
```

> [!NOTE]
> It is important that the paths to the files are valid. You can use the `whereis` command to determine the correct path.

```bash
whereis gnupg-pkcs11-scd
whereis pinentry-mac
```

For example, the output might look like this:

```bash
gnupg-pkcs11-scd: /opt/homebrew/bin/gnupg-pkcs11-scd /opt/homebrew/share/man/man1/gnupg-pkcs11-scd.1
pinentry-mac: /opt/homebrew/bin/pinentry-mac /opt/homebrew/share/man/man1/pinentry-mac.1
```

For debugging purposes, you can also add the following line to the file:

```plaintext
log-file /path/to/logfile.log
debug-level guru
```

3. **Configure `gnupg-pkcs11-scd`**

Create or edit the file `~/.gnupg/gnupg-pkcs11-scd.conf` and add the following
line to it:

```plaintext
providers goodkey
provider-goodkey-library /usr/local/lib/gkp11.so
```

For more information about the configuration options, see the
[link](https://manpages.ubuntu.com/manpages/focal/man1/gnupg-pkcs11-scd.1.html#configuration).

4. **Reload the agent**

After you have made the changes to the configuration files, you need to reload
the `gpg-agent` process. You can do this by running the following command:

```bash
gpgconf --kill all
```
5. **Verify the configuration**

You can verify that the configuration is correct.

```bash
gpg --card-status
```

If the configuration is correct, you should see information like the following:

```plaintext
gpg: WARNING: server 'scdaemon' is older than us (0.10.0 < 2.4.4)
gpg: Note: Outdated servers may lack important security fixes.
gpg: Note: Use the command "gpgconf --kill all" to restart them.
Reader ...........: [none]
Application ID ...: D2760001240111503131AD9199261111
Application type .: OpenPGP
Version ..........: 11.50
Manufacturer .....: ?
Serial number ....: AD919926
Name of cardholder: [not set]
Language prefs ...: [not set]
Salutation .......:
URL of public key : [not set]
Login data .......: [not set]
Signature PIN ....: forced
Key attributes ...: rsa48 rsa48 rsa48
Max. PIN lengths .: 0 0 0
PIN retry counter : 0 0 0
Signature counter : 0
Signature key ....: [none]
Encryption key....: [none]
Authentication key: [none]
General key info..: [none]

Please try command "openpgp" if the listing does not look correct
```
## Import the key into GnuPG

> [!NOTE]
> In order to import keys, you need to log in to GoodKey account

1. **Initiate the Registration Process:**

  ```bash
  gkutils auth register
  ```
or 

 ```bash
gkutils auth register -e canary 
  ```

2. **Authenticate via Browser:**

  - A browser window will open automatically.
  - Log in to your GoodKey account.
  - Authorize the client when prompted.
  - Approve any prompts to open the application from the browser.

 3. **Complete Registration:**
   - Return to the terminal.
  - The client should now be registered and authenticated.

 4. **Verifying Authentication**

After registration, check the authentication status again:
```bash
gkutils auth status
```

**Expected Output:**
```bash
Authenticated as:
  ID: b3c46563-61c5-4e61-a08c-0e6be6fd3090
  First Name: Olha 
  Last Name: Tests
  Email: olha.bilan@peculiarventures.com
  Token:
    Type: Bearer
    Origin: https://api.goodkey.pp.ua
  Organization:
    ID: f34c41d7-082a-45bd-992e-893d7e4acfa1
    Name: Git 
```

 5. **Listing Available Certificates**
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

 6. **Import your keys using the `gpg` command.**

```bash
gpg --expert --full-generate-key
```

When prompted, select the following options:

```plaintext
gpg (GnuPG) 2.4.4; Copyright (C) 2024 g10 Code GmbH
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Please select what kind of key you want:
  (1) RSA and RSA
  (2) DSA and Elgamal
  (3) DSA (sign only)
  (4) RSA (sign only)
  (7) DSA (set your own capabilities)
  (8) RSA (set your own capabilities)
  (9) ECC (sign and encrypt) *default*
  (10) ECC (sign only)
  (11) ECC (set your own capabilities)
  (13) Existing key
  (14) Existing key from card
Your selection? 14
```
After selecting `14` (Existing key from card), the application will display the available keys on the PKCS#11 device, allowing you to choose one.

```plaintext
Card serial number: D27600012401115031311D8D639F1111
Available keys:
  (1) 2D18329887CA5C7467EBA4C85E04856E81E58AF6 PeculiarVentures/GoodKey/98b7a470d1644f64/GoodKey\x20Token/DD167583F8B7AAD4806DD91EE272F0F68317D928 rsa2048
Your selection? 1
```

Select the key you want to import by entering the corresponding number. The application will then ask you to specify the actions that the key can perform.

```plaintext
Possible actions for this RSA key: Sign Certify Encrypt Authenticate
Current allowed actions:

   (0) Finished

Your selection? 0
```

Select `0` (Finished) to continue. Then, you will be prompted to specify how long the key should be valid.

```plaintext
Please specify how long the key should be valid.
         0 = key does not expire
      <n>  = key expires in n days
      <n>w = key expires in n weeks
      <n>m = key expires in n months
      <n>y = key expires in n years
Key is valid for? (0)
Key does not expire at all
Is this correct? (y/N) y
```

After that, you will be prompted to enter a User ID for the key.

```plaintext
GnuPG needs to construct a user ID to identify your key.

Real name: Your Name
Email address: your@email.com
Comment:
You selected this USER-ID:
    "Your Name <your@email.com>"

Change (N)ame, (C)omment, (E)mail or (O)kay/(Q)uit? O
```

After that, you will be prompted to enter a PIN for PKCS#11 token. Enter the
PIN. GnuPG will then import the key.

```plaintext
pub   rsa2048 2024-02-14 [SCE]
      283DFF0B947C3E995E2A0FAD451EFEF51AF5D728
uid                      Your Name <your@email.com>
```
### List the secret keys

List the keys in your GnuPG keyring.

```bash
gpg --list-secret-keys
```

You should see the imported key in the list.

```plaintext
sec>  rsa2048 2024-02-14 [SCE]
      283DFF0B947C3E995E2A0FAD451EFEF51AF5D728
      Card serial no. = 3131 AD919926
uid                      Your Name <your@email.com>
```