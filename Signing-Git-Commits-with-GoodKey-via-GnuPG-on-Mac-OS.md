
1. **Download client and Set up GPG agent**

> [!NOTE]
> Error: "gnupg@2.2 has been disabled because it is a versioned formula! It was disabled on 2025-04-01", it's still possible to install the agent via brew. However, importing the key into GnuPG will need to follow step 13. If you install the agent using the Mac application from https://gpgtools.org/, the key import will go through step 14, as explained in the guide.


- Follow to install flow [Gpg UI client ](https://gpgtools.org/)

- GnuPG uses a program called `gpg-agent` to manage your keys and perform
cryptographic operations. You need to configure `gpg-agent` to use the GoodKey
PKCS#11 module.

2. **Integration gpg-agent**

```bash
gkutils integration add gpg
```

3. **Verify the configuration**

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

> [!NOTE]
> For signing Git commits with GoodKey via GnuPG we use only Algorithm RSASSA_PKCS1_2048_SHA256 (Signing)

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

Expected result:

```bash
Authenticated as:
  First Name: Olha 
  Last Name: Tests
  Email: olha.bilan@peculiarventures.com
  Origin: https://api.goodkey.pp.ua
  Organization: Git 
```

 5. **Listing Available Certificates**
To view all certificates associated with your account:

```bash
gkutils cert list
```

Expected result:

```bash
Certificates:
  ID:      0ab05e8a-abba-46e7-8145-056b28985863
  Type:    x509
  Name:    Self-Signed for EC P-256
  Has Key: true

  Certificates:
  ID:      b6a14780-b0da-4de4-8306-6395c25a22a7
  Type:    CERTIFICATE_TYPE_X509
  Name:    Certificate for git (gpg) 
  Has Key: true
```
> [!NOTE]
> It is mandatory to check the list of certificates to ensure that a key is linked to the certificate.

> [!NOTE]
> Certificate must be with RSA algorithm. 

6. **Reload the agent**

After you have made the changes to the configuration files, you need to reload
the `gpg-agent` process. You can do this by running the following command:

```bash
gpgconf --kill all
```

 7. **Import your keys using the `gpg` command.**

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
Your selection? 
```

There are 2 ways to import the key (depending on the gpg version. 14 way works on gpg (GnuPG) 2.2.41)

------

### After selecting `13` (Existing key from card)

> [!NOTE]
> To proceed, you’ll need the keygrip (also referred to as KEY-FRIEDNLY) of the key stored on your smart card or token.

* How to find the keygrip:
Run the following command in your terminal:

```bash
gpg-agent --server gpg-connect-agent << EOF
SCD LEARN
EOF
```
This will return details about the keys available on your smart card or token. Look for a line like this in the output:

```bash
gnupg-pkcs11-scd[3059]: chan_0 -> S KEY-FRIEDNLY 7975EAEADAAC37CD9817A7BACE13C5376F2B33EB /CN=Test certificate/O=GoodKey/C=US/emailAddress=olha.bilan@peculiarventures.com on GoodKey Token
```
In this example, the keygrip is:7975EAEADAAC37CD9817A7BACE13C5376F2B33EB

* Copy your keygrip — you’ll need to enter it in the next step.

* When prompted: Enter the keygrip - Paste the keygrip value you copied earlier. 

* Next, you'll see a list of capabilities the key can have:

```plaintext
Possible actions for a RSA key: Sign Certify Encrypt Authenticate 
Current allowed actions: Sign Certify Encrypt 

   (S) Toggle the sign capability
   (E) Toggle the encrypt capability
   (A) Toggle the authenticate capability
   (Q) Finished

Your selection? Q
```
* You can choose to enable or disable specific capabilities, but if you're fine with the current settings, just type Q to continue.

* How long the key should be valid:

```bash
Please specify how long the key should be valid.
         0 = key does not expire
      <n>  = key expires in n days
      <n>w = key expires in n weeks
      <n>m = key expires in n months
      <n>y = key expires in n years
Key is valid for? 
```
* Enter your desired validity period. Or just 0

* Finally, you’ll be prompted to enter a User ID for the key.

```plaintext
GnuPG needs to construct a user ID to identify your key.

Real name: Test name 
Email address: 
olha.bilan@peculiarventures.com
Comment: 
You selected this USER-ID:
    "Test name <olha.bilan@peculiarventures.com>"

Change (N)ame, (C)omment, (E)mail or (O)kay/(Q)uit? O
```
* After you enter O you have such result 

```plaintext
gpg: revocation certificate stored as '/Users/olha/.gnupg/openpgp-revocs.d/20AC74E883F557901AB712610432EF124BECFEF3.rev'
public and secret key created and signed.

pub   rsa2048 2025-04-17 [SCE]
      20AC74E883F557901AB712610432EF124BECFEF3
uid                      test name <test@test.com>
```
* Now if open UI client Gpg Keychain you see added new key: 

<img width="503" alt="image" src="https://github.com/user-attachments/assets/f97bb210-9ddc-44fe-800c-43147f06893d" />

------

### After selecting `14` (Existing key from card), the application will display the available keys on the PKCS#11 device, allowing you to choose one.

```plaintext
Card serial number: D27600012401115031311D8D639F1111
Available keys:
  (1) 2D18329887CA5C7467EBA4C85E04856E81E58AF6 PeculiarVentures/GoodKey/98b7a470d1644f64/GoodKey\x20Token/DD167583F8B7AAD4806DD91EE272F0F68317D928 rsa2048
Your selection? 1
```

* Select the key you want to import by entering the corresponding number. The application will then ask you to specify the actions that the key can perform.

```plaintext
Possible actions for this RSA key: Sign Certify Encrypt Authenticate
Current allowed actions:

   (Q) Finished

Your selection? Q
```

* Select `Q` (Finished) to continue. Then, you will be prompted to specify how long the key should be valid.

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

* After that, you will be prompted to enter a User ID for the key.

```plaintext
GnuPG needs to construct a user ID to identify your key.

Real name: Test name 
Email address: 
olha.bilan@peculiarventures.com
Comment: 
You selected this USER-ID:
    "Test name <olha.bilan@peculiarventures.com>"

Change (N)ame, (C)omment, (E)mail or (O)kay/(Q)uit? O
```
> [!NOTE]
> When importing the key, it is important to enter the email address to which the Git account is registered (the email used for commits)

> [!NOTE]
> After that, you will be prompted to enter a PIN for PKCS#11 token. 
Enter the PIN. GnuPG will then import the key.

> [!NOTE]
> For GK PIN is not really needed and if the application asks for a pin, you can enter any value

```plaintext
pub   rsa2048 2025-03-20 [SCEA]
      0CE368B4723FDB39A58C9DB77058634E7521A871
uid                      test name <olha.bilan@peculiarventures.com>
```
* Now if open UI client Gpg Keychain you see added new key: 

<img width="503" alt="image" src="https://github.com/user-attachments/assets/f97bb210-9ddc-44fe-800c-43147f06893d" />

## Commit signing

1. **Setup GPG key**

- Get list of GPG keys --list-keys

```sh
gpg --list-keys
```
Expected result:
```sh
uid           [ expired] GPGTools Team <team@gpgtools.org>
uid           [ expired] [jpeg image of size 6329]

pub   rsa4096 2020-05-04 [SC] [expired: 2024-05-03]
      B97E9964ACAD1907970D37CC8A9E3745558E41AF
uid           [ expired] GPGTools Support <support@gpgtools.org>

pub   rsa2048 2025-03-20 [SCEA]
      0CE368B4723FDB39A58C9DB77058634E7521A871
uid           [ultimate] test name <olha.bilan@peculiarventures.com>

```

2. **Export public key**

```sh
gpg --armor --export [ID_key]
```
Expected result:

```sh
gpg --armor --export 0CE368B4723FDB39A58C9DB77058634E7521A871
-----BEGIN PGP PUBLIC KEY BLOCK-----

mQENBGfcDjMBCADAIKM56WDqm/qwgjHh3sQWv+NBN/pgHn2Z5eprCeGx+OWrVTif
ksFKcICn8vDHd7PEbDGLpRGNC4q8/UE2X50OjOmlVJO0r3gJ6w3MhLvmVWbPLG/J
kpf4xj6BcZSJVD7AaocJBf7MZO/+yrxUSPYJSY4bwUwy6s40UM8tAb4sC+6gct5l
1YXFhu92C95BktAzw/IS+EOl6D3cBhQsTw9oIzRTjBvUqLm4lLdoQvfKkvpU4WWu
ZJsYN4Z3iuDgFrcwryPb+MrMw9z+2Y/uwwTxq2SrV7WZDwfzabSzr3zKBxYkAY0r
vEvq0sKghcsIUYCI7Yj7dGmaEXHOrYyHO95dABEBAAG0K3Rlc3QgbmFtZSA8b2xo
YS5iaWxhbkBwZWN1bGlhcnZlbnR1cmVzLmNvbT6JAU4EEwEIADgWIQQM42i0cj/b
OaWMnbdwWGNOdSGocQUCZ9wOMwIbLwULCQgHAgYVCgkICwIEFgIDAQIeAQIXgAAK
CRBwWGNOdSGocXhgB/9AHoAUW8SCK1dLa0ggNqcvMD6WqwjX9w/iyIfShGuUAvXT
5ezfHZW7zePP1/10dSwEHQ1AdDlI2zGZ8JNPd0NaLvSlAQ0ZlpKsoRbCKOt2YaZQ
Oci44fTyj4xPih7PJlHXTKo3DmsDj6d+LOfFWvPTZLSNuFfyrglcuRtvud/RMYnK
rx348RyymoyVn9p8J4yIXXH9yPjnkgecuL+37xsGvMXdc724b0al5GU3COV54OTn
XGeIR7D8vkEFKlaeEdi4kaiQAgKhFDnEyGYf/AIASeT2ZlJ3q6NAWzX1iFY+3icu
Utow9Mx4YROjrQn8XnT8paTe2j+P9Ams/bvrQ01Z
=H8Eu
-----END PGP PUBLIC KEY BLOCK-----
```
> [!NOTE]
> Copy all PUBLIC KEY BLOCK

3. **Add public key to GitHub**

  - Go to GitHub User profile settings
  - Click on SSH and GPG keys
  - Click on New GPG key
  - Paste the public key and add Title
  - Click on button Add GPG key
  - Confirm access ( enter your password ) 

4. **Configure Git to use GPG key**

```sh
git config --global commit.gpgsign true
git config --global user.signingkey [ID_key]
```
5. **Add new commit to repository** 
6. **Verify that your commit was signed with the committer's verified signature**

Expected result:

<img width="1282" alt="image" src="https://github.com/user-attachments/assets/1f3adc7f-8e11-4d7f-835a-81ed70ba1526" />

## Troubleshooting tips
You can do integration gpg-agent of another way 
## Install GnuPG

Need to install GnuPG and its dependencies. You can do this using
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

1. **Configure `gpg-agent`**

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

2. **Configure `gnupg-pkcs11-scd`**

Create or edit the file `~/.gnupg/gnupg-pkcs11-scd.conf` and add the following
line to it:

```plaintext
providers goodkey
provider-goodkey-library /usr/local/lib/gkp11.so
```

For more information about the configuration options, see the
[link](https://manpages.ubuntu.com/manpages/focal/man1/gnupg-pkcs11-scd.1.html#configuration).

