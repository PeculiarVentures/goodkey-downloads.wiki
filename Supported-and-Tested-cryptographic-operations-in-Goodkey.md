| Component                           | RSA PKCS1  | RSA PSS | RSA OAEP | EC P256/P384/P521/K256       | ED25519/448 | X25519   | ML-DSA 65 | SLH-DSA SHA2-128s |
| ----------------------------------- | ---------- | ------- | -------- | ---------------------------- | ----------- | -------- | --------- | ----------------- |
| **GK Server**                       | ✅ sign/enc | ✅ sign  | ✅ enc    | ✅ derive/sign (all)  | ✅ sign      | ✅ derive | ✅ sign    | ✅ sign            |
| **GK PKCS11 module**                | ✅ sign/enc | ✅ sign  | ✅ enc    | ✅ derive/sign (all)  | ✅ sign      | ✅ derive | ✅ sign    | ✅ sign            |
| **CNG (Windows)**                   | ✅ sign/enc | ✅ sign  | ✅ enc    | ✅ sign (P256/384/521, K256 not always) | 🚫           | 🚫       | 🚫        | 🚫                |
| **Outlook (Win)**                   | ✅          | 🚫      | 🚫       | ✅                           | 🚫           | 🚫       | 🚫        | 🚫                |
| **Acrobat (PKCS11, Win/Mac)**       | ✅          | 🚫      | 🚫       | 🚫                          | 🚫           | 🚫       | 🚫        | 🚫                |
| **GPG (PKCS11, Mac)**               | ✅          | 🚫      | 🚫       | ❓                           | ❓           | ❓       | 🚫        | 🚫                |
| **CNG - Signtool (Windows)**        | ✅          | 🚫      | ✅        | ✅ sign (P256/384/521, K256 not always) | 🚫           | 🚫       | 🚫        | 🚫                |
| **GoodKey GPG, SSH, GitHub Action (Mac)** | ✅          | 🚫      | 🚫       | ✅                           | ✅           | 🚫       | 🚫        | 🚫                |

                                                         

* ✅ - Supported and tested                                    
* 🚫 - Not supported by the application (but may be supported by the server)
* ❓ - Unknown / requires verification                    

| Component                         | RSA PKCS1 | RSA PSS | RSA OAEP | EC\*    | ED25519/448 | X25519 | ML-DSA 65 | SLH-DSA SHA2-128s |
| --------------------------------- | --------- | ------- | -------- | ------- | ----------- | ------ | --------- | ----------------- |
| **GoodKey Server**             | **🖊🔒**   | **🖊**   | **🔒**   | **🖊🔑** | **🖊**       | **🔑** | **🖊**     | **🖊**             |
|                                   |           |         |          |         |             |        |           |                   |
| **PKCS11**                        |           |         |          |         |             |        |           |                   |
| &nbsp;&nbsp;GoodKey PKCS11 (Windows,Mac) | 🖊🔒       | 🖊       | 🔒       | 🖊🔑     | 🖊           | 🔑     | 🖊         | 🖊                 |
| &nbsp;&nbsp;GPG (macOS)              | 🖊         | 🚫      | 🚫       | ❓      | ❓          | ❓     | 🚫        | 🚫                |
| &nbsp;&nbsp;SSH (macOS)              | 🖊         | 🚫      | 🚫       | 🖊       | 🖊           | 🚫     | 🚫        | 🚫                |
| &nbsp;&nbsp;GitHub (GPG/SSH) (macOS) | 🖊         | 🚫      | 🚫       | 🖊       | 🖊           | 🚫     | 🚫        | 🚫                |
| &nbsp;&nbsp;Acrobat (Windows,Mac)        | 🖊         | 🚫      | 🚫       | 🚫      | 🚫          | 🚫     | 🚫        | 🚫                |
|                                   |           |         |          |         |             |        |           |                   |
| **CNG (Windows)**                      |           |         |          |         |             |        |           |                   |
| &nbsp;&nbsp;GoodKey CNG           | 🖊🔒       | 🖊       | 🔒       | 🖊\*\*   | 🚫          | 🚫     | 🚫        | 🚫                |
| &nbsp;&nbsp;Signtool              | 🖊         | 🚫      | 🔒       | 🖊\*\*   | 🚫          | 🚫     | 🚫        | 🚫                |
| &nbsp;&nbsp;Outlook               | 🖊         | 🚫      | 🚫       | 🖊       | 🚫          | 🚫     | 🚫        | 🚫                |
| &nbsp;&nbsp;Acrobat               | 🖊         | 🚫      | 🚫       | 🖊       | 🚫          | 🚫     | 🚫        | 🚫                |

**Legend:**

- 🖊 — sign
- 🔒 — encrypt
- 🔑 — derive
- 🚫 — Not supported by application / not applicable
- ❓ — Uncertain / Needs verification

\* EC: P256, P384, P521, K256  
\*\* Only P256, P384, P521