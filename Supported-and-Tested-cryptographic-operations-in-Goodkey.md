

| Component                     | Operation  | RSA PKCS1 | RSA PSS | RSA OAEP | ECDSA | ECDH |
|--------------------------------|------------|-----------|---------|---------|-------|------|
| **Outlook** (Win)          | **Sign**   | ✅        | -       | -       | ✅     | -    |
|                                | **Encrypt**| ✅        | -       | -       | -     | -    |
| **Acrobat (PKCS11)** (Win/Mac) | **Sign**   | ✅        | ❌      | -       | ❌    | -    |
|                                | **Encrypt**| ✅        | -       | ❌      | -     | -    |
| **GPG (PKCS11)** (Mac)         | **Sign**   | ✅        | ❌      | -       | ❓    | -    |
|                                | **Encrypt**| ✅        | -       | ❌      | -     | -    |
| **CNG - Signtool** (Win)  | **Sign**   | ✅        | ❌      | -       | ✅    | -    |
|                                | **Encrypt**| ❌        | -       | ✅      | -     | -    |
| **GoodKey.CLI - PKCS11** (Win/Mac)| **Sign**   | ✅    | ✅      | -       | ✅    | -    |
|                                    | **Encrypt**| ✅    | -       | ✅      | -     | -    |
| **GoodKey.CLI - CNG** (Win)    | **Sign**   | ✅        | ✅      | -       | ✅    | -    |
|                                | **Encrypt**| ✅        | -       | ✅      | -     | -    |
| **GoodKey GPG,SSH Github action** (Mac)    | **Sign**   | ✅        | -       | -       | ✅    | -    |
|                                | **Encrypt**| ✅        | -       | -       | -     | -    |

 Legend:
- ✅ - Supported and tested  
- ❌ - Not supported  
- ❓ - Uncertain / Needs verification  
- `-` - Not applicable
