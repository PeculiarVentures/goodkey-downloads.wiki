# SSH and Git signing algorithms (Goodkey)

Compatibility of Goodkey key algorithms with **SSH authentication**, **Git commit signing** (SSH signatures), and what the **current Goodkey CLI / agent path** accepts for those flows.

`N` in RSA names means key size (`2048`, `3072`, `4096`, …) where the row applies to that family.

**Note:** GitHub requires RSA keys to be at least **3072** bits. Prefer `4096` (as in the walkthrough default `RSASSA_PKCS1_4096_SHA512`). Do not use RSA-2048 for GitHub SSH authentication or commit signing.

For a step-by-step walkthrough, see [Signing Git Commits and SSH Authentication with Goodkey via SSH on Mac OS](Signing-Git-Commits-and-SSH-Authentication-with-Goodkey-via-SSH-on-Mac-OS).

| Goodkey algorithm | SSH authentication | Git signing | Current CLI / agent path | Notes |
|-------------------|--------------------|-------------|--------------------------|-------|
| `RSASSA_PKCS1_N_SHA512` | Yes | Yes | Accepts | Uses supported RSA signature `rsa-sha2-512` |
| `RSASSA_PKCS1_N_SHA256` | Yes, with SHA-256 choice | Possible with extra setup | Currently rejects | OpenSSH supports `rsa-sha2-256`. Git needs `-O hashalg=sha256` via the signing program; the default integration does not do that yet |
| `RSASSA_PKCS1_N_SHA384` | No | No | Rejects | OpenSSH has no RSA signature variant with SHA-384 |
| `RSASSA_PKCS1_N_SHA1` | Legacy `ssh-rsa` only | No in the SSHSIG flow used here | Rejects | SHA-1 is outside the modern scenario documented here |
| `RSA_PSS_N_*` | No | No | Rejects | OpenSSH RSA signatures use PKCS#1 v1.5, not PSS ([RFC 8332](https://www.rfc-editor.org/rfc/rfc8332)) |
| `ECDSA_P256_SHA256` | Yes | Yes | Accepts | Maps to `ecdsa-sha2-nistp256` |
| `ECDSA_P384_SHA384` | Yes | Yes | Accepts | Maps to `ecdsa-sha2-nistp384` |
| `ECDSA_P521_SHA512` | Yes | Yes | Accepts | Maps to `ecdsa-sha2-nistp521` |
| Other hash + `ECDSA_P256` / `P384` / `P521` combinations | No | No | Rejects | SSH fixes the hash per curve: P-256→SHA-256, P-384→SHA-384, P-521→SHA-512 ([RFC 5656](https://www.rfc-editor.org/rfc/rfc5656)) |
| `ECDSA_K256_*` (secp256k1) | No | No | Rejects | Stock OpenSSH does not support this curve; provider may surface `ssh-unknown` |
| `ED_25519` | Yes | Yes | Accepts | Supported as `ssh-ed25519` |
| `ED_448` | No | No | Rejects | OpenSSH implements Ed25519, not Ed448 |
| `ML_DSA_44`, `ML_DSA_65`, `ML_DSA_87` | No in the verified stack | No | Rejects | No compatible path to load these Goodkey keys into the OpenSSH setup used here |
| `SLH_DSA_SHA2_128S` | No | No | Rejects | No support for this signature type in the stack used here |
| `RSAES_PKCS1_N`, `RSA_OAEP_N_*` | No | No | Rejects | Encryption algorithms; they do not produce the required signatures |
| `ECDH_P256`, `ECDH_P384`, `ECDH_P521`, `ECDH_K256`, `X_25519` | No (not auth keys) | No | Rejects | Key agreement, not signing |
| `ML_KEM_512`, `ML_KEM_768`, `ML_KEM_1024` | No (not auth keys) | No | Rejects | Key encapsulation, not digital signatures |

## Practical shortlist (Git signing + CLI accepts)

For RSA, use **3072-bit or larger** (GitHub minimum); the walkthrough uses **4096**.

Use one of these for the macOS Git / SSH guide:

- `RSASSA_PKCS1_*_SHA512` (walkthrough default: `RSASSA_PKCS1_4096_SHA512`)
- `ECDSA_P256_SHA256`, `ECDSA_P384_SHA384`, `ECDSA_P521_SHA512`
- `ED_25519`
