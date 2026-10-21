GitHub also has a separate **Authentication Key** for `git` over SSH — that is optional and covered at the end. An SSH **certificate** is not required.

**Recommended algorithm:** `RSASSA_PKCS1_4096_SHA512` (RSA, PKCS#1 v1.5, 4096-bit, SHA-512). Create a new key with it, or use an existing active key that has this algorithm. Other SSH/Git-compatible options: [SSH and Git signing algorithms](SSH-and-Git-signing-algorithms).

**Need:** [GoodKey client](https://github.com/PeculiarVentures/goodkey-downloads/releases), [Portal](https://app.goodkey.co/), Git 2.34+, PKCS#11 module at `/usr/local/lib/gkp11.so` (adjust if different).

---

### 1. Install the client and sign in

```bash
gkutils auth register
```

A browser opens for GoodKey login. Log in and check status 

```bash
gkutils auth status
```

### 2. Create a signing key in the Portal

1. Open [https://app.goodkey.co/](https://app.goodkey.co/) → your organization → **Keys**.
2. Create a key with algorithm **`RSASSA_PKCS1_4096_SHA512`**.
3. Keep the key **Active**.

```bash
gkutils key list
```

Copy the **ID** of that key (the UUID next to it).

```bash
KEY_ID="paste-your-key-id-here"
gkutils key info --id "$KEY_ID"
```

### 3. Export the OpenSSH public key

```bash
mkdir -p "$HOME/.ssh"
chmod 700 "$HOME/.ssh"

gkutils key pub \
  --id "$KEY_ID" \
  --format ssh \
  --out "$HOME/.ssh/goodkey.pub"

cat "$HOME/.ssh/goodkey.pub"        # must be one line starting with ssh-rsa
pbcopy < "$HOME/.ssh/goodkey.pub"   # copies it for GitHub
```

Export **by key ID** so the file contains exactly one key (not every key GoodKey exposes).

### 4. Add it on GitHub as a Signing Key

1. GitHub → **Settings** → **SSH and GPG keys** → **New SSH key**.
2. Key type: **Signing Key** (not Authentication Key).
3. Paste the line from `~/.ssh/goodkey.pub` → save.

### 5. Load GoodKey into the SSH agent

```bash
echo "$SSH_AUTH_SOCK"   # which agent this shell uses
ssh-add -s /usr/local/lib/gkp11.so
```

If asked for a PIN/password, press **Enter**. Expected: `Card added: /usr/local/lib/gkp11.so`.

Confirm the key can sign (listing alone is not enough):

```bash
ssh-add -l
ssh-add -T "$HOME/.ssh/goodkey.pub"
```

**Does this stay loaded?**  
`ssh-add -s` adds GoodKey to the SSH **agent** behind `$SSH_AUTH_SOCK`, not to “the Mac” forever.

| Situation | What usually happens |
|-----------|----------------------|
| Another terminal with the **same** `SSH_AUTH_SOCK` | Keys often still listed (`ssh-add -l`) |
| Another terminal / IDE with a **different** socket | Keys missing — run `ssh-add -s` again there |
| Reboot, logout, or agent restart | Keys gone — run `ssh-add -s` again before signing |

Do **not** put `ssh-add -s` in `~/.zshrc`, and do not start a new `ssh-agent` in every window. Prefer the agent your session already has.

> A `PKCS11Provider` line in `~/.ssh/config` can help **SSH login** to GitHub. It does **not** by itself set up Git commit signing — you still need this step plus `user.signingkey` in step 6.

### 6. Configure Git and make a verified commit

Use a Git email that is on your GitHub account, then:

```bash
git config --global gpg.format ssh
git config --global user.signingkey "$HOME/.ssh/goodkey.pub"
git config --global commit.gpgSign true

git commit -m "Test commit with GoodKey SSH signature"
git push
```

On GitHub, open the commit — it should show **Verified**.

---

## SSH authentication (optional)

Only if you also want `git clone` / `push` over `git@github.com` via GoodKey (separate from commit signing).

1. GitHub → **New SSH key** → type **Authentication Key** → paste the same `ssh-rsa` line (or export another key the same way).
2. Optional `~/.ssh/config` when several keys are loaded:

```sshconfig
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/goodkey.pub
    IdentitiesOnly yes
```

3. Test (agent must still have GoodKey loaded — step 5):

```bash
ssh -T git@github.com
```

Expected: `Hi <username>! You've successfully authenticated…`

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Client not initialized | Step 1: `gkutils auth register` |
| Unsure which key ID | `gkutils key list`, then `gkutils key info --id …` |
| Several keys / wrong signing key | Re-do step 3 with the correct `KEY_ID`; `goodkey.pub` must be one line |
| `agent refused operation` | Confirm `/usr/local/lib/gkp11.so` exists; retry `ssh-add -s`. If `SSH_AUTH_SOCK` is empty: `eval "$(ssh-agent -s)"` then retry |
| Key works in Terminal, not in IDE | Compare `echo "$SSH_AUTH_SOCK"`; re-run step 5 for that app’s agent |
| Commit not Verified | Step 4 must be **Signing Key**; step 5 loaded; `user.signingkey` points at `goodkey.pub` |
| Signing worked yesterday, fails today | Agent lost the card (reboot / new socket). Reload: `ssh-add -e /usr/local/lib/gkp11.so` then `ssh-add -s /usr/local/lib/gkp11.so`, then `ssh-add -T ~/.ssh/goodkey.pub` |

### Fallback without `gkutils key pub --format ssh`

If your client build does not support SSH format yet, run `ssh-keygen -D /usr/local/lib/gkp11.so`, copy **exactly one** `ssh-rsa` line for your key into `~/.ssh/goodkey.pub`, then continue from step 4.

---

## See also

- [SSH and Git signing algorithms](SSH-and-Git-signing-algorithms) — which GoodKey algorithms work with SSH authentication and Git commit signing
