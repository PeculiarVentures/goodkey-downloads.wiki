# Signing Git commits and SSH authentication with GoodKey (macOS)

This guide covers two related but separate workflows on macOS:

| Goal | What you register on GitHub | Outcome |
|------|-----------------------------|---------|
| **Git commit signing** | SSH **Signing Key** | Commits show as **Verified** |
| **SSH authentication** | SSH **Authentication Key** | `git push` / `ssh -T git@github.com` works over SSH |

You can do either workflow alone, or both with the same GoodKey key. Shared setup (client auth + PKCS#11 in the SSH agent) is below first; then each path is complete on its own.

> [!IMPORTANT]
> **Validated key for this guide:** create a GoodKey signing key with algorithm **`RSASSA_PKCS1_4096_SHA512`** (RSA · PKCS#1 v1.5 · 4096-bit · SHA-512).
>
> During dogfooding, **RSA-PSS did not work** for this SSH flow, and **RSA-2048 was rejected by GitHub**. Prefer the combination above unless you have already verified another SSH-compatible PKCS#1 algorithm end-to-end with both GoodKey and GitHub.

---

## Prerequisites

1. macOS with [GoodKey desktop client](https://github.com/PeculiarVentures/goodkey-downloads/releases) installed.
2. Access to the [GoodKey Portal](https://app.goodkey.co/).
3. A terminal session where you can run `gkutils`, `ssh-add`, `ssh-keygen`, and `git`.

PKCS#11 module path used in this guide:

```bash
/usr/local/lib/gkp11.so
```

If your install uses a different path, substitute it everywhere below.

---

## 1. Authenticate the GoodKey client

```bash
gkutils auth register
```

A browser window opens. Sign in at GoodKey and approve the client.

Check:

```bash
gkutils auth status
```

Expected (values will differ):

```text
Authenticated as:
  First Name: …
  Last Name: …
  Email: …
  Origin: https://api.goodkey.co
  Organization: …
```

List keys (you will need the ID of the signing key later if several exist):

```bash
gkutils key list
```

---

## 2. Create the credential in GoodKey (key vs certificate)

### What GitHub commit signing needs

For **Git commit signing** and normal **SSH authentication** to GitHub, you need:

1. A **signing key** in GoodKey (private key stays in GoodKey; never exported).
2. The matching **OpenSSH public key** string (one line starting with `ssh-rsa …`).
3. That public key registered in GitHub as a **Signing Key** and/or **Authentication Key**.

You do **not** need a GoodKey **SSH certificate** for the basic “Verified commit” or `ssh -T git@github.com` flows described here.

| Artifact | When to use it |
|----------|----------------|
| **Signing key** (`RSASSA_PKCS1_4096_SHA512`) | Required for this guide |
| **OpenSSH public key** (`ssh-rsa AAAA…`) | What you paste into GitHub |
| **SSH certificate** (Portal → self-signed SSH certificate) | Optional advanced SSH cert workflows — not required for GitHub Signing Key / Authentication Key registration in this guide |

### Create the key in the Portal

1. Open [https://app.goodkey.co/](https://app.goodkey.co/) → your organization → **Keys**.
2. Create a new key with algorithm **`RSASSA_PKCS1_4096_SHA512`**.
3. Leave the key **Active**.
4. Confirm it appears in the client:

```bash
gkutils key list
```

Expected: an active RSA key whose name/type matches what you created (example name: `Key RSASSA_PKCS1_4096_SHA512`).

---

## 3. Load GoodKey into the SSH agent (shared)

SSH and Git signing use identities from the agent addressed by **`SSH_AUTH_SOCK`**, not from “the terminal” itself. Different terminals can talk to different agents.

### 3.1 See which agent this shell uses

```bash
echo "$SSH_AUTH_SOCK"
ssh-add -L
```

Note the socket path. Identities listed by `ssh-add -L` are what *this* agent currently has.

### 3.2 Start an agent only if needed

If `SSH_AUTH_SOCK` is empty, start one in **this** shell:

```bash
eval "$(ssh-agent -s)"
echo "$SSH_AUTH_SOCK"
```

> [!WARNING]
> Do **not** add `ssh-add -s …` blindly to `~/.zshrc`, and do **not** start a new `ssh-agent` in every terminal “just in case”. That creates multiple agents and makes keys appear “missing” in other windows. Prefer the agent already provided by your session when `SSH_AUTH_SOCK` is set.

### 3.3 Register the GoodKey PKCS#11 module

```bash
ssh-add -s /usr/local/lib/gkp11.so
```

**PIN / passphrase prompt:** GoodKey’s PKCS#11 module may ask for a password/PIN. For GoodKey you can press **Enter** or type any short string — the client does not use that value as a real unlock secret. Enter something deliberately (or leave blank) so the prompt completes; do not cancel the prompt.

Expected:

```text
Card added: /usr/local/lib/gkp11.so
```

If you see `agent refused operation` / `Could not add card`:

```bash
eval "$(ssh-agent -s)"
ssh-add -s /usr/local/lib/gkp11.so
```

Then confirm identities:

```bash
ssh-add -L
```

Expected: one or more lines in **OpenSSH public key** format, for example:

```text
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQ… comment-or-label
```

### 3.4 Persistence boundaries (read this)

| Situation | What to expect |
|-----------|----------------|
| **Same agent, new terminal** | If the new terminal has the **same** `SSH_AUTH_SOCK`, identities from `ssh-add -L` usually remain. |
| **Different `SSH_AUTH_SOCK`** | Identities will be missing. Compare `echo "$SSH_AUTH_SOCK"` across terminals. |
| **Agent restarted / logout / reboot** | Identities are gone until you run `ssh-add -s /usr/local/lib/gkp11.so` again against the agent you will use. |
| **GoodKey client/service restarted** | Reload with `ssh-add -s` if signing or `ssh-add -L` no longer lists the key. |

**Manual recovery (tested pattern):** in the shell where Git/SSH fails:

```bash
echo "$SSH_AUTH_SOCK"
ssh-add -L
ssh-add -s /usr/local/lib/gkp11.so
ssh-add -L
```

Listing an identity is **not** enough by itself — still verify signing (section 4) or `ssh -T` (section 5).

> [!NOTE]
> Setting `PKCS11Provider` in `~/.ssh/config` can help **SSH authentication**. It does **not** by itself configure Git’s `ssh-keygen -Y sign` commit-signing path. For Git signing, keep the identity loaded in the agent used by that shell (and configure `user.signingkey` as below).

---

## 4. Git commit signing (complete path)

### 4.1 Export / select the OpenSSH public key

List public keys from the PKCS#11 module:

```bash
ssh-keygen -D /usr/local/lib/gkp11.so
```

Or from the agent (after `ssh-add -s`):

```bash
ssh-add -L
```

**OpenSSH format:** GitHub expects a **single line**, typically:

```text
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQ…[base64]…
```

No PEM (`-----BEGIN PUBLIC KEY-----`), no wrapping mid-line when pasting into GitHub.

### 4.2 Multiple identities — pick the right one

If more than one `ssh-rsa` line appears:

1. Keep `gkutils key list` open and note the GoodKey key you created for signing (`RSASSA_PKCS1_4096_SHA512`).
2. Compare each OpenSSH line (length / fingerprint) with what you expect for that key.
3. Save **only** the chosen line to a file:

```bash
mkdir -p ~/.ssh
nano ~/.ssh/goodkey.pub
```

Paste **one** OpenSSH public key line, save, then verify:

```bash
wc -l ~/.ssh/goodkey.pub
cat ~/.ssh/goodkey.pub
```

Expected: **1** line starting with `ssh-rsa`.

If the module has exactly one key, you may redirect:

```bash
ssh-keygen -D /usr/local/lib/gkp11.so > ~/.ssh/goodkey.pub
cat ~/.ssh/goodkey.pub
```

> [!NOTE]
> Do **not** rely on `open ~/.ssh/goodkey.pub` alone — it opens a GUI editor and does not confirm format. Prefer `cat` / `pbcopy` so you see the exact line you will paste into GitHub:

```bash
pbcopy < ~/.ssh/goodkey.pub
```

### 4.3 Register a GitHub Signing Key

1. GitHub → **Settings** → **SSH and GPG keys** → **New SSH key**.
2. Key type: **Signing Key** (not Authentication Key).
3. Paste the single OpenSSH line from `~/.ssh/goodkey.pub`.
4. Save.

### 4.4 Configure Git for SSH signatures

```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/goodkey.pub
git config --global commit.gpgSign true
```

Optional check that signing works **before** a real commit (uses the public key file + agent):

```bash
echo "goodkey-sign-test" | ssh-keygen -Y sign -f ~/.ssh/goodkey.pub -n file
```

Expected: a signature blob is printed (or written) without asking to export a private key. If this fails, reload PKCS#11 (`ssh-add -s`) in **this** shell and confirm `ssh-add -L` still shows the same key.

### 4.5 Create a verified test commit

```bash
git add .
git commit -m "Test commit with GoodKey SSH signature"
git push
```

On GitHub, open the commit and confirm it is marked **Verified** with your SSH signing key.

---

## 5. SSH authentication to GitHub (complete path)

Use this when you want `git@github.com` auth via GoodKey. You may reuse the same key as for signing, or a different one — still prefer **`RSASSA_PKCS1_4096_SHA512`**.

### 5.1 Get the OpenSSH public key

Same as §4.1–4.2: `ssh-keygen -D` / `ssh-add -L`, select one line if several exist, confirm with `cat`.

### 5.2 Register a GitHub Authentication Key

1. GitHub → **Settings** → **SSH and GPG keys** → **New SSH key**.
2. Key type: **Authentication Key**.
3. Paste the OpenSSH public key line.
4. Save.

### 5.3 Verify SSH login

Ensure GoodKey is loaded in **this** shell’s agent (`ssh-add -L`), then:

```bash
ssh -T git@github.com
```

Expected:

```text
Hi <username>! You've successfully authenticated, but GitHub does not provide shell access.
```

---

## 6. Troubleshooting

| Symptom | What to check |
|---------|----------------|
| `Client for GoodKey Server is not initialized` | Run `gkutils auth register`, then `gkutils auth status`. |
| `agent refused operation` when adding the card | Start/select an agent (`eval "$(ssh-agent -s)"`), retry `ssh-add -s /usr/local/lib/gkp11.so`. |
| Key works in one terminal, missing in another | Compare `echo "$SSH_AUTH_SOCK"`. Reload with `ssh-add -s` on the socket Git actually uses. |
| Several `ssh-rsa` lines; wrong key on GitHub | Save only the intended line to `~/.ssh/goodkey.pub`; re-register that exact line on GitHub. |
| GitHub rejects the key / signing fails | Confirm algorithm is **`RSASSA_PKCS1_4096_SHA512`** (PKCS#1, not PSS; avoid documenting untested RSA-2048 for this flow). |
| Pasted key rejected by GitHub | Must be one OpenSSH line (`ssh-rsa AAAA…`), not PEM. |
| `ssh-add -L` shows the key but Git commit is not Verified | Confirm GitHub key type is **Signing Key**; `gpg.format=ssh`; `user.signingkey` points at the same `.pub` file; re-test with `ssh-keygen -Y sign`. |
| PIN prompt | Complete it (Enter or any string) for GoodKey PKCS#11; do not cancel. |
| After reboot | Re-run `ssh-add -s /usr/local/lib/gkp11.so` for the agent in the shell where you commit/push. |

### Optional: clear agent identities

```bash
ssh-add -D
```

Then load GoodKey again with `ssh-add -s /usr/local/lib/gkp11.so` when needed.

---

## Quick checklist (commit signing)

- [ ] Client: `gkutils auth status` OK  
- [ ] Key: `RSASSA_PKCS1_4096_SHA512`, active  
- [ ] Agent: `ssh-add -s /usr/local/lib/gkp11.so` → `ssh-add -L` shows the key  
- [ ] `~/.ssh/goodkey.pub` is **one** OpenSSH line for that key  
- [ ] GitHub **Signing Key** = that same line  
- [ ] `gpg.format=ssh`, `user.signingkey=~/.ssh/goodkey.pub`, `commit.gpgSign=true`  
- [ ] Test commit on GitHub is **Verified**  
