1. **Check (Install) OpenSSL**
First, ensure OpenSSL is installed and up to date.

```bash
openssl version
```
Expected result:

```bash
OpenSSL 3.4.1 11 Feb 2025 (Library: OpenSSL 3.4.1 11 Feb 2025)
```

If OpenSSL is not installed, use Homebrew:
```bash
brew install openssl
```
2. **Install libp11 via Homebrew**
```bash
brew install libp11
```

```bash
ls /opt/homebrew/Cellar/libp11/*/lib/engines-3/pkcs11.dylib
```

You can test if the engine loads correctly:

```bash
openssl engine -t -c \
  -pre SO_PATH:/opt/homebrew/Cellar/libp11/0.4.13/lib/engines-3/pkcs11.dylib \
  -pre ID:pkcs11 \
  -pre LIST_ADD:1 \
  -pre LOAD
```
Expected result:
```bash
(dynamic) Dynamic engine loading support
[Success]: SO_PATH:/opt/homebrew/Cellar/libp11/0.4.13/lib/engines-3/pkcs11.dylib
[Success]: ID:pkcs11
[Success]: LIST_ADD:1
[Success]: LOAD
Loaded: (pkcs11) pkcs11 engine
     [ available ]
```
3. **Create a File to Sign**
```bash
touch bootloader.efi
```
4. **Authenticate and Check Available Keys**
Сheck the authentication status in Goodkey 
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
Check list available keys
```bash
gkutils key list
```
Expected result:
```bash
Keys:
  ID:      669812bb-5b74-432d-95e8-777a90c82943
  Name:    RSA2048
  Type:    RSA
  Status:  Active
  SPKI:    1854e38481aef3fedd579b43bb0b761c61ff5f1f
```
5. **List all private keys available on the GoodKey device via PKCS#11-module**
```bash
pkcs11-tool --module /usr/local/lib/gkp11.so -O --type privkey
```
Expected result:
```bash
Using slot 0 with a present token (0xfba6160e)
Private Key Object; RSA 
  label:      Key RSASSA_PKCS1_4096_SHA512 
  ID:         8ac8c12856417d019a93fc17bcd6ef721ec7449a
  Usage:      sign
  Access:     sensitive, always sensitive, never extractable, local
  Allowed mechanisms: RSA-PKCS
  uri:        pkcs11:model=GoodKey;manufacturer=PeculiarVentures;serial=98b7a470d1644f64;token=GoodKey%20Token;id=%8ac8c12856417d019a93fc17bcd6ef721ec7449a;object=Key%20RSASSA_PKCS1_4096_SHA512;type=private
```
6. **Prepare Environment and Sign the File**
Set environment variables before signing:
```bash
export PKCS11_MODULE_PATH=/usr/local/lib/gkp11.so
export OPENSSL_ENGINES=/opt/homebrew/Cellar/libp11/0.4.13/lib/engines-3
```
Sign the file:

> [!NOTE]
> In this example, we use the key called Gpg key. For OpenSSL, set object=Gpg key, which is the Name shown in the gkutils key list output.

```bash
openssl dgst -sha256 -engine pkcs11 -keyform engine \
  -sign "pkcs11:token=GoodKey Token;object=RSA2048;type=private;" \
  -out bootloader.efi.sig bootloader.efi
```

7. **Save the public key to a file**
```bash
gkutils key pub --id 669812bb-5b74-432d-95e8-777a90c82943 --out public.pem
```
8. **Verify Signature**

You can verify that the file was signed (depending on format) with either openssl or using the gkutils verify command if available.

```bash
openssl dgst -sha256 -verify public.pem -signature bootloader.efi.sig bootloader.efi
```
> [!NOTE]
> For understanding:

public.pem – the public key used to verify the signature. It performs the cryptographic check.

-signature bootloader.efi.sig – the file that contains the digital signature.

bootloader.efi – the original file that was signed.


