# Signing Git commits and SSH authentication with GoodKey (macOS)

Two separate GitHub registrations (you can use the same GoodKey key for both):

| Goal | GitHub key type | Success looks like |
|------|-----------------|--------------------|
| Sign commits | **Signing Key** | Commit is **Verified** |
| `git` over SSH | **Authentication Key** | `ssh -T git@github.com` succeeds |

**Use this key in GoodKey:** `RSASSA_PKCS1_4096_SHA512` (RSA PKCS#1, 4096, SHA-512). Do **not** use RSA-PSS. You need a signing **key** and its OpenSSH public key (`ssh-rsa …`) — an SSH **certificate** is not required for these flows.

**Prerequisites:** [GoodKey client](https://github.com/PeculiarVentures/goodkey-downloads/releases), [Portal](https://app.goodkey.co/), PKCS#11 module at `/usr/local/lib/gkp11.so` (adjust the path if yours differs).

---

## Setup (once)

### 1. Authenticate the client

```bash
gkutils auth register
gkutils auth status
gkutils key list
```

### 2. Create the key

In the Portal → **Keys** → create **`RSASSA_PKCS1_4096_SHA512`** → keep it **Active**. Confirm with `gkutils key list`.

### 3. Load GoodKey into the SSH agent

Identities live on the agent behind `SSH_AUTH_SOCK` (not “in the terminal”). If the variable is empty:

```bash
eval "$(ssh-agent -s)"
```

Then:

```bash
ssh-add -s /usr/local/lib/gkp11.so
ssh-add -L
```

At the PIN/password prompt, press **Enter** or type any short string (GoodKey does not use a real unlock PIN). Expected: `Card added: …` and one or more `ssh-rsa …` lines.

If you get `agent refused operation`, run `eval "$(ssh-agent -s)"` and retry `ssh-add -s`.

> After reboot, another terminal with a different `SSH_AUTH_SOCK`, or a GoodKey restart, run `ssh-add -s` again in the shell where you commit or push. Do **not** put `ssh-add -s` in `~/.zshrc` or start a new agent in every window.

---

## Sign Git commits

### 1. Save the OpenSSH public key

```bash
ssh-keygen -D /usr/local/lib/gkp11.so
# or: ssh-add -L
```

GitHub needs **one OpenSSH line** (`ssh-rsa AAAA…`), not PEM.

**One key:** 

```bash
mkdir -p ~/.ssh
ssh-keygen -D /usr/local/lib/gkp11.so > ~/.ssh/goodkey.pub
cat ~/.ssh/goodkey.pub
```

**Several keys:** pick the line for your `RSASSA_PKCS1_4096_SHA512` key, put only that line in `~/.ssh/goodkey.pub`, then `cat` it. Copy with `pbcopy < ~/.ssh/goodkey.pub`.

### 2. Add it on GitHub as a Signing Key

GitHub → **Settings** → **SSH and GPG keys** → **New SSH key** → type **Signing Key** → paste the line → save.

### 3. Configure Git

```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/goodkey.pub
git config --global commit.gpgSign true
```

### 4. Test

```bash
git commit -m "Test commit with GoodKey SSH signature"
git push
```

On GitHub the commit should be **Verified**.

---

## SSH authentication (optional)

Same public key (or another `RSASSA_PKCS1_4096_SHA512` key):

1. GitHub → **New SSH key** → type **Authentication Key** → paste the `ssh-rsa` line.
2. Ensure `ssh-add -L` shows the key in this shell, then:

```bash
ssh -T git@github.com
```

Expected: `Hi <username>! You've successfully authenticated…`

> `PKCS11Provider` in `~/.ssh/config` can help SSH login; it does **not** replace the Git signing setup above.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Client not initialized | `gkutils auth register` |
| Key missing in another terminal | Compare `echo "$SSH_AUTH_SOCK"`; re-run `ssh-add -s` |
| Wrong key / several `ssh-rsa` lines | One line in `~/.ssh/goodkey.pub`; same line on GitHub |
| GitHub rejects the key | Use `RSASSA_PKCS1_4096_SHA512`; paste OpenSSH, not PEM |
| Commit not Verified | Key type must be **Signing Key**; check `gpg.format` / `user.signingkey`; reload agent |
| Clear agent | `ssh-add -D`, then `ssh-add -s /usr/local/lib/gkp11.so` again |
