# GoodKey Test Utility (`gktest`)

`gktest` is a utility for simplifying and automating validation of **GoodKey** integrations with various cryptographic providers and platform APIs.  
It checks your environment, ensures all required components are available, and performs common key management and crypto operations — all via terminal commands.

---

## Key Features

- **Environment Checking** — automatic system inspection for required components  
- **PKCS#11 Integration** — testing and validation of PKCS#11 providers  
- **OpenSSL Operations** — signing, encryption, certificate verification  
- **Command Logging** — record all executed operations for easier debugging  

---

### Useful Links

- **Repository**: [GitHub](https://github.com/PeculiarVentures/goodkey-test)  
- **Package**: [GitHub Packages](https://github.com/PeculiarVentures/goodkey-test/pkgs/npm/goodkey-test)  
- **Issues**: [GitHub Issues](https://github.com/PeculiarVentures/goodkey-test/issues)  
- **Documentation**: See README in repository  

---

### Quick Commands

1. Check the Environment

```bash
gktest openssl check
```
Expected output:
```bash
MacBook-Air ~ % gktest openssl check           
✔ OS: darwin 24.5.0 arm64
✔ gkutils version: 1.4.3
✔ OpenSSL version: OpenSSL 3.5.0 8 Apr 2025 (Library: OpenSSL 3.5.0 8 Apr 2025)
✔ PKCS11 engine: loaded
```

2. Authenticate with GoodKey and choosing the organization in which to test the keys

```bash
gkutils auth register -e canary
```
3. Sign with All Available Keys

```bash
gktest openssl sign --all
```
Actions:
* Selects all available signing keys.
* Performs signing.
* Verifies signed content.

Expected output:
```bash
MacBook-Air ~ % gktest openssl sign --all
✔ Engine ready
✔ Found 1 key(s) with signing capabilities.
✔ SUCCESS: Signing_key_RSAPSS (8a009208-67c1-436a-ab14-ab3cbc8485e6) with RSA_PSS_4096_SHA512
✔ All keys testing finished. Attempted: 1, Success: 1, Failures: 0, Keys Skipped (no sign algos): 0.
```

4. Encrypt with All Available Keys
```bash
gktest openssl encrypt --all
```
Actions:
* Selects all keys with encryption capability.
* Performs encryption and decryption.
* Verifies decrypted content matches the original.

Expected output:
```bash
MacBook-Air ~ % gktest openssl encrypt --all    
✔ Engine ready
✔ Found 2 key(s) with encryption capabilities.
⠧ Processing key 40902a91-fea5-41f6-98b3-6b7775227e56 (Encryption_key_9vsS7o7w).✔ SUCCESS: Encryption_key_9vsS7o7w (40902a91-fea5-41f6-98b3-6b7775227e56) with R⠼ Processing key 68159917-0791-4536-88bb-ec1b5f1d8cdc (Encryption_key_kRJgEHa4).✔ SUCCESS: Encryption_key_kRJgEHa4 (68159917-0791-4536-88bb-ec1b5f1d8cdc) with R✔ All keys encryption testing finished. Attempted: 2, Success: 2, Failures: 0, Keys Skipped (no encrypt algos): 0.
```
5. Sign 1 Key
```bash
gktest openssl sign
```
Expected output:
```bash
MacBook-Air ~ % gktest openssl sign         
✔ Engine ready
✔ Found 1 key(s) with signing capabilities.
? Select key to use (Use arrow keys)
❯ 0 │ [RSA] 8a009208-67c1-436a-ab14-ab3cbc8485e6 Signing_key_RSAPSS
```
- Choose key ( for example 0) and click enter 

Expected output:
```bash
✔ Select key to use 0 │ [RSA] 8a009208-67c1-436a-ab14-ab3cbc8485e6 
Signing_key_RSAPSS
✔ Key info for 8a009208-67c1-436a-ab14-ab3cbc8485e6 (Signing_key_RSAPSS) fetched.
ℹ Public key exported to public-8a009208-67c1-436a-ab14-ab3cbc8485e6.pem
✔ Public key export complete
```
-  Select signing option and click enter 

Expected output:
```bash
✔ Select signing option RSA_PSS_4096_SHA512
✔ Signature complete
✔ Verification complete
ℹ Cleaned up public-8a009208-67c1-436a-ab14-ab3cbc8485e6.pem
ℹ Cleaned up /Users/olha/goodkey-data.txt.sig
ℹ Cleaned up auto-generated /Users/olha/goodkey-data.txt
✔ Cleanup complete
```

6. Encrypt 1 Key
```bash
gktest openssl encrypt 
```
Expected output:
```bash
MacBook-Air ~ % gktest openssl encrypt      
✔ Engine ready
✔ Found 2 key(s) with encryption capabilities.
? Select key to use (Use arrow keys)
❯ 0 │ [RSA] 40902a91-fea5-41f6-98b3-6b7775227e56 Encryption_key_9vsS7o7w
  1 │ [RSA] 68159917-0791-4536-88bb-ec1b5f1d8cdc Encryption_key_kRJgEHa4
```
- Choose key ( for example 0) and click enter 

Expected output:
```bash
✔ Select key to use 0 │ [RSA] 40902a91-fea5-41f6-98b3-6b7775227e56 
Encryption_key_9vsS7o7w
✔ Key info for 40902a91-fea5-41f6-98b3-6b7775227e56 (Encryption_key_9vsS7o7w) fetched.
ℹ Public key exported to public-40902a91-fea5-41f6-98b3-6b7775227e56.pem
✔ Public key export complete
```
-  Select encrypt option and click enter 

Expected output:
```bash
✔ Select encryption option RSA_OAEP_3072_SHA256
✔ Encryption complete
✔ Decryption complete
✔ Verification complete: decrypted content matches original
ℹ Cleaned up public-40902a91-fea5-41f6-98b3-6b7775227e56.pem
ℹ Cleaned up /Users/olha/goodkey-encrypt-data.txt.enc
ℹ Cleaned up /Users/olha/goodkey-encrypt-data.txt.dec
ℹ Cleaned up auto-generated /Users/olha/goodkey-encrypt-data.txt
✔ Cleanup complete
```
7. Check Logs
To open the PKCS#11 log file:
```bash
code /tmp/GoodKeyPkcs11.log
```











