
## gkutils

Options:
- `-h, --help`: Display help.
- `-v, --version`: Get the version of the GoodKey service.

Examples:
```bash
gkutils --help
```
```bash
gkutils --version
```
## gkutils auth
Manage authentication and connection to the GoodKey service.

Options:
- `-h, --help`: Display help.
- `refresh`: Refresh the current authentication token.
- `register`: Register the application to the GoodKey service.
- `status`: Check the current authentication status.
- `unregister`: Remove the application's connection.

Examples:

```bash
gkutils auth refresh
```
```bash
gkutils auth register
```
```bash
gkutils auth register -t <token>
```
```bash
gkutils auth status
```
```bash
gkutils auth unregister
```
## gkutils cert
Manage certificates.

Options:
- `-h, --help`: Display help.
- `info`: Show certificate information.
- `list`: List all certificates.

Examples:

```bash
gkutils cert info -i <certificate_ID>
```
```bash
gkutils cert list
```
## gkutils key
Manage keys.

Options:
- `-h, --help`: Display help.
- `info`: Get information about a key.
- `list`: List all keys.
- `sign`: Sign a file or message using a specified key.

Examples:

```bash
gkutils key info -i <key_ID>
```
```bash
gkutils key list
```
```bash
gkutils key sign --key <key_ID> --message "message"
```
## gkutils integration
Manage GoodKey integrations with external applications.

Options:
- `-h, --help`: Display help.
- `add`: Add a GoodKey integration.
- `list`: List all available integrations.
- `remove`: Remove a GoodKey integration.

Examples:

```bash
gkutils integration add <integration_name>
```
```bash
gkutils integration list
```
```bash
gkutils integration remove <integration_name>
```
## gkutils log
Change the log level.

Options:
- `-d, --debug`: Enable debug mode.
- `-h, --help`: Display help.
- `-l, --level`: Set the log level (default "fatal").

Examples:

```bash
gkutils log --level debug
```

> [!NOTE]
> Change-permissions command 

```bash
sudo chmod 666 /tmp/GoodKeyConfig.log
```

> [!NOTE]
> Open log 

```bash
 code /tmp/GoodKeyPkcs11.log
```
```bash
open /tmp
```
```bash
cat /tmp/GoodKeyPkcs11.log
```
> [!NOTE]
> Extract the public key for a key and output it in PEM, DER, or SSH format, to a file or stdout.

Usage:

```bash
  gkutils key pub [flags]
```

```bash
Flags:

  -d, --debug           Enable debug mode.
  -f, --format string   Output format: pem, der, or ssh (default: pem).
  -h, --help            help for pub
  -i, --id string       ID of the key to extract public key from (required).
  -o, --out string      Output file (if not set, output to stdout).
```

Example (OpenSSH public key for GitHub signing / SSH auth):

```bash
gkutils key pub --id <key_ID> --format ssh --out ~/.ssh/goodkey.pub
```