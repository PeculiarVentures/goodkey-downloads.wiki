| Component                           | RSA PKCS1  | RSA PSS | RSA OAEP | EC P256/P384/P521     | EC K256       | ED25519/448 | X25519   | ML-DSA 65 | SLH-DSA SHA2-128s |
| ----------------------------------- | ---------- | ------- | -------- | --------------------- | ------------- | ----------- | -------- | --------- | ----------------- |
| **GK Server**                       | ✅ sign/enc | ✅ sign  | ✅ enc    | ✅ derive/sign         | ✅ derive/sign | ✅ sign      | ✅ derive | ✅ sign    | ✅ sign            |
| **GK PKCS11 module**                | ✅ sign/enc | ✅ sign  | ✅ enc    | ✅ derive/sign         | ✅ derive/sign | ✅ sign      | ✅ derive | ✅ sign    | ✅ sign            |
| **CNG (Windows)**                   | ✅ sign/enc | ✅ sign  | ✅ enc    | ✅ sign (P256/384/521) | 🚫            | 🚫           | 🚫       | 🚫        | 🚫                |
| **Outlook (Win)**                   | ✅          | 🚫      | 🚫       | ✅                     | 🚫            | 🚫           | 🚫       | 🚫        | 🚫                |
| **Acrobat (PKCS11, Win/Mac)**       | ✅          | 🚫      | 🚫       | 🚫                    | 🚫            | 🚫           | 🚫       | 🚫        | 🚫                |
| **GPG (PKCS11, Mac)**               | ✅          | 🚫      | 🚫       | ❓                     | ❓            | ❓           | ❓        | 🚫        | 🚫                |
| **CNG - Signtool (Windows)**        | ✅          | 🚫      | ✅        | ✅ (P256/384/521)      | 🚫            | 🚫           | 🚫       | 🚫        | 🚫                |
| **GoodKey GPG, SSH, GitHub Action** (Mac) | ✅          | 🚫      | 🚫       | ✅                     | 🚫            | ✅           | 🚫       | 🚫        | 🚫                |



                                                         

* ✅ - Supported and tested                                    
* 🚫 - Not supported by the application (but may be supported by the server)
* ❓ - Unknown / requires verification                                 