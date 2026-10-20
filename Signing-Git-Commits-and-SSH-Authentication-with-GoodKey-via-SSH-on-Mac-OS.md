# Signing Git commits and SSH authentication with GoodKey (macOS)

GitHub treats these as two separate registrations (the same GoodKey key can be used for both):

| Goal | GitHub key type | Success looks like |
|------|-----------------|--------------------|
| Sign commits | **Signing Key** | Commit is **Verified** |
| `git` over SSH | **Authentication Key** | `ssh -T git@github.com` succeeds |

**Recommended key:** `RSASSA_PKCS1_4096_SHA512` (RSA, PKCS#1 v1.5, 4096-bit, SHA-512). You need a signing **key** and its OpenSSH public key (`ssh-rsa …`). An SSH **certificate** is not required.

**Prerequisites:** [GoodKey client](https://github.com/PeculiarVentures/goodkey-downloads/releases), [Portal](https://app.goodkey.co/), Git 2.34+, PKCS#11 module at `/usr/local/lib/gkp11.so` (adjust if different).

---

## Setup (once)

### 1. Authenticate and pick a key

```bash
gkutils auth register   # if needed
gkutils auth status
gkutils key list
```

In the Portal → **Keys** → create or select **`RSASSA_PKCS1_4096_SHA512`** → keep it **Active**.

Set the key ID you will use:

```bash
KEY_ID="your-goodkey-key-id"
gkutils key info --id "$KEY_ID"
```

### 2. Export one OpenSSH public key

Prefer export **by key ID**. Do not redirect `ssh-keygen -D` straight into `goodkey.pub` when GoodKey exposes several keys — that file would contain multiple lines and break `user.signingkey`.

```bash
mkdir -p "$HOME/.ssh"
chmod 700 "$HOME/.ssh"

gkutils key pub \
  --id "$KEY_ID" \
  --format ssh \
  --out "$HOME/.ssh/goodkey.pub"
```

Check:

```bash
wc -l < "$HOME/.ssh/goodkey.pub"    # expect 1
cat "$HOME/.ssh/goodkey.pub"        # one line: ssh-rsa AAAA…
ssh-keygen -lf "$HOME/.ssh/goodkey.pub"
pbcopy < "$HOME/.ssh/goodkey.pub"
```

### 3. Load GoodKey into the SSH agent

Identities live on the agent behind `SSH_AUTH_SOCK`. Prefer the existing macOS login agent; only start a new one if the socket is empty:

```bash
echo "$SSH_AUTH_SOCK"
# if empty:
#   eval "$(ssh-agent -s)"

ssh-add -s /usr/local/lib/gkp11.so
ssh-add -l
```

At the PIN/password prompt, press **Enter** (GoodKey does not use that value as a real unlock PIN). Expected: `Card added: …`. The agent may list several keys; Git will use the one in `user.signingkey`.

Optional check that this public key can sign via the agent:

```bash
ssh-add -T "$HOME/.ssh/goodkey.pub"
```

> After reboot or a different `SSH_AUTH_SOCK`, run `ssh-add -s` again in the shell (or app) that runs Git. Do not put `ssh-add -s` in `~/.zshrc` or start a new agent in every window.

---

## Sign Git commits

1. GitHub → **Settings** → **SSH and GPG keys** → **New SSH key** → type **Signing Key** → paste the line from `~/.ssh/goodkey.pub` → save.

2. Configure Git:

```bash
git config --global gpg.format ssh
git config --global user.signingkey "$HOME/.ssh/goodkey.pub"
git config --global commit.gpgSign true
```

3. Commit and push; on GitHub the commit should be **Verified**.

```bash
git commit -m "Test commit with GoodKey SSH signature"
git push
```

Use a Git `user.email` that is associated with your GitHub account.

---

## SSH authentication (optional)

1. GitHub → **New SSH key** → type **Authentication Key** → paste the same (or another) `ssh-rsa` line.

2. To force this identity when several keys are loaded, add to `~/.ssh/config`:

```sshconfig
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/goodkey.pub
    IdentitiesOnly yes
```

3. Test:

```bash
ssh -T git@github.com
```

Expected: `Hi <username>! You've successfully authenticated…`

This SSH config is for authentication only; it is not required for commit signing.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Client not initialized | `gkutils auth register` |
| Key missing in another terminal / IDE | Compare `echo "$SSH_AUTH_SOCK"`; re-run `ssh-add -s` for that agent |
| Several keys / wrong signing key | Re-export with `gkutils key pub --id … --format ssh`; ensure `goodkey.pub` has one line |
| `agent refused operation` | Confirm `/usr/local/lib/gkp11.so` exists; retry `ssh-add -s`; avoid a one-off agent unless diagnosing |
| Commit not Verified | GitHub key type **Signing Key**; matching `user.signingkey`; `ssh-add -T ~/.ssh/goodkey.pub` |
| Reload provider | `ssh-add -e /usr/local/lib/gkp11.so` then `ssh-add -s /usr/local/lib/gkp11.so` (prefer this over `ssh-add -D`) |

### Fallback without `gkutils key pub --format ssh`

If your client build does not support SSH format yet, list keys with `ssh-keygen -D /usr/local/lib/gkp11.so`, copy **exactly one** `ssh-rsa` line for your key into `~/.ssh/goodkey.pub`, then `wc -l` / `ssh-keygen -lf` as above.
