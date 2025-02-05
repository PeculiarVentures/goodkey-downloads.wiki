### Supported and Tested Cryptographic Operations

| Component                     | Operation  | RSA PKCS1 | RSA PSS | RSA OAEP | ECDSA | ECDH |
|--------------------------------|------------|-----------|---------|---------|-------|------|
| **Outlook**                    | **Sign**   | ✅        | -       | -       | ✅     | -    |
|                                | **Encrypt**| ✅        | -       | -       | -     | -    |
| **Acrobat (PKCS11)**           | **Sign**   | ✅        | ❌      | -       | ❌    | -    |
|                                | **Encrypt**| ✅        | -       | ❌      | -     | -    |
| **GPG (PKCS11)**               | **Sign**   | ✅        | ❌      | -       | ❓    | -    |
|                                | **Encrypt**| ✅        | -       | ❌      | -     | -    |
| **CNG (Windows) - Signtool**   | **Sign**   | ✅        | ❌      | -       | ✅    | -    |
|                                | **Encrypt**| ❌        | -       | ✅      | -     | -    |
| **GoodKey.CLI (Win/Mac) - PKCS11** | **Sign**   | ✅    | ✅      | -       | ✅    | -    |
|                                    | **Encrypt**| ✅    | -       | ✅      | -     | -    |
| **GoodKey.CLI (Win) - CNG**     | **Sign**   | ✅        | ✅      | -       | ✅    | -    |
|                                | **Encrypt**| ✅        | -       | ✅      | -     | -    |
| **GoodKey (Win) - Signtool(GitHub)**    | **Sign**   | ✅        | -       | -       | ✅    | -    |
|                                | **Encrypt**| ✅        | -       | -       | -     | -    |

### Legend:
- ✅ - Supported and tested  
- ❌ - Not supported  
- ❓ - Uncertain / Needs verification  
- `-` - Not applicable
