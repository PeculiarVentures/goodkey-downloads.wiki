                 

| Component                         | RSA PKCS1 | RSA PSS | RSA OAEP | EC\*    | ED25519/448 | X25519 | ML-DSA 65 | SLH-DSA SHA2-128s |
| --------------------------------- | --------- | ------- | -------- | ------- | ----------- | ------ | --------- | ----------------- |
| **GoodKey Server**             | **🖊🔒**   | **🖊**   | **🔒**   | **🖊🔑** | **🖊**       | **🔑** | **🖊**     | **🖊**             |
|                                   |           |         |          |         |             |        |           |                   |
| **PKCS11 (Windows,macOS)**                 | 🖊🔒       | 🖊       | 🔒       | 🖊🔑     | 🖊           | 🔑     | 🖊         | 🖊                 |
| &nbsp;&nbsp;GPG (macOS)              | 🖊         | 🚫      | 🚫       | ❓      | ❓          | ❓     | 🚫        | 🚫                |
| &nbsp;&nbsp;SSH (macOS)              | 🖊         | 🚫      | 🚫       | 🖊       | 🖊           | 🚫     | 🚫        | 🚫                |
| &nbsp;&nbsp;GitHub (GPG/SSH) (macOS) | 🖊         | 🚫      | 🚫       | 🖊       | 🖊           | 🚫     | 🚫        | 🚫                |
| &nbsp;&nbsp;Acrobat (Windows,macOS)        | 🖊         | 🚫      | 🚫       | 🚫      | 🚫          | 🚫     | 🚫        | 🚫                |
|                                   |           |         |          |         |             |        |           |                   |
| **CNG (Windows)**                      | 🖊🔒       | 🖊       | 🔒       | 🖊\*\*   | 🚫          | 🚫     | 🚫        | 🚫                |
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