## GoodKey authorization

1. **Initiate the Registration Process on Goodkey:**

  ```bash
  gkutils auth register
  ```
or 

 ```bash
gkutils auth register -e canary 
  ```

2. **Authenticate via Browser:**

  - A browser window will open automatically.
  - Log in to your GoodKey account.
  - Authorize the client when prompted.
  - Approve any prompts to open the application from the browser.

 3. **Complete Registration:**
  - Return to the terminal.
  - The client should now be registered and authenticated.

 4. **Verifying Authentication**

After registration, check the authentication status again:
```bash
gkutils auth status
```
**Expected Output:**
```bash
Authenticated as:
  First Name: Olha 
  Last Name: Tests
  Email: olha.bilan@peculiarventures.com
  Origin: https://api.goodkey.pp.ua
  Organization: Git 
```

 5. **Listing Available Certificates**
To view all certificates associated with your account:

```bash
gkutils key list
```

Sample Output:

```bash
Keys:
  ID:      ee1d095a-2540-4094-87c9-20e39017c753
  Name:    Key RSASSA_PKCS1_4096_SHA512 
  Type:    KEY_TYPE_RSA
  Status:  KEY_STATUS_ACTIVE
```

## Setup SSH

1. **Add GoodKey PKCS#11 module to your SSH agent**

```bash
ssh-add -s /usr/local/lib/gkp11.so
```
Sample Output:

```bash
Enter passphrase for PKCS#11: 
Card added: /usr/local/lib/gkp11.so
```
> [!NOTE]
> The password field is optional, you can enter any value or press enter.

2. **Extract public key from GoodKey module**

```bash
ssh-keygen -D /usr/local/lib/gkp11.so
```

Sample Output:
```bash
% ssh-keygen -D /usr/local/lib/gkp11.so
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQDIER98shFPh6rQ36lGlk8uyfWSyfQzCuKDx8LGPlR/vOYDlkZZflZ2t4pH1dt8mfcerphdTwtzXBuiWgTYjKgrAlXRXEcuvxVeJS17bCBqihRxK0yfunDGAWx1GxHjJh26I9ThowF8yWcMR5/OEHyT+EzWqfLsF0diEkNB59CTEL31ISnbBxRPVLfJ6ErjUHt5lxYZptacr3v3U7VwW/md1rndX+e287uMWg1Q/Ibs6Et1GrDk3z8D7JYCl7jAXHl7efB4gm7Jtq5fAccH3kiY+oi/9E71B3MMq6i+DaMz5Vc/800hdgxJ5+7pem5dLeA27VLsK5v4B0mYgrFrJH50pe/MFG9yFMLxMYqwODkomYPwV8eHej3ru8sD1NKVl8tmbi0+6PKnGhTwgBpSN3AiVvDvylmWY+Y+5zt2/mZ1RceyXoSWKhjSMi0a8BMg3FdB/t4jOKbBICO03Qnn8rX4TtfVL0kQHnvpkelxXS0c7vIYY1Zg+7H97DUQt7VDdo0wJkJnSkRo5YJ9MG5bDGY05yJkawAysvfzbrzxifgp1w1mKE3GiUHgYrAWnwl7AB4j/rQpYlel7pxmkDni0sq8CW83EO01BCW3MAi1BvghFmjx/OdMvIwBFd3ow7oFreTKg6Dc5CP0mAADFbRHN3ut3KOe1TOEs62x3sSy2I3a9Q==
```

3. **Add public key to your server (e.g. GitHub)**

  - Copy the public key from the output of the previous command
  - Open your GitHub account settings
  - Go to SSH and GPG keys
  - Add a new Authentication SSH key and save 

4. **Test your connection**

```bash
ssh -T git@github.com
```
Sample Output:
```bash
% ssh -T git@github.com
Hi OlhaPeculiar! You've successfully authenticated, but GitHub does not provide shell access.
```

5. **Add new commit to repository**  ???


> [!NOTE]
> SSH agent uses SHA512 by default for RSA keys. If you use the Canary server use RSASSA_PKCS1_4096_SHA512 mechanism.

> [!NOTE]
> if an error occurs "agent refused operation" or "Could not add card "/usr/local/lib/gkp11.so": agent refused operation" - use the command:

```bash
eval $(ssh-agent)
```

## SSH commit signing

> [!NOTE]
> You can remove All identities with command 
```bash
% ssh-add -D                        
```

1. **Add GoodKey PKCS#11 module to your SSH agent**

```bash
ssh-add -s /usr/local/lib/gkp11.so
```
2. **Extract public key from GoodKey module**

```bash
ssh-keygen -D /usr/local/lib/gkp11.so
```

3. **Add public key to your server (e.g. GitHub)**

  - Copy the public key from the output of the previous command
  - Open your GitHub account settings
  - Go to SSH and GPG keys
  - Add a new SSH key
  - Set `Key type` to `Signing Key`

4. **Save the same public key to a file**

```bash
ssh-keygen -D /usr/local/lib/gkp11.so > ~/.ssh/goodkey.pub
```

But it works if your pkcs11 module has only one key. If you have more than one key, you need to create this file manually.

```bash
touch ~/.ssh/goodkey.pub
open ~/.ssh/goodkey.pub
```

5. **Add the public key to your git configuration**

```bash
git config --global user.signingkey ~/.ssh/goodkey.pub
```

6. **Set git format**

```bash
git config --global gpg.format ssh
```

7. **Enable commit signing**

```bash
git config --global commit.gpgSign true
```

8. **Go to your git repository and make a commit**

9. **Push your commit**
Sample Output:

<img width="1258" alt="image" src="https://github.com/user-attachments/assets/05f290ac-9a3b-4f5b-9f48-e111441bc5be" />







# Guide to integrating GoodKey and GitHub via SSH



## ✅ Registering an application on GoodKey

1. **Start registration in the terminal:**

- For the main server:

```bash
gkutils auth register
```

- For the Canary server:

```bash
gkutils auth register -e canary
```

2. **Authorize through the browser:**

- A browser will open automatically.
- Log in to GoodKey.
- Confirm the application registration.

3. **Verify successful registration:**

```bash
gkutils auth status
```

Expected result:

```bash
Authenticated as:
  First Name: Olha
  Last Name: Tests
  Email: olha.bilan@peculiarventures.com
  Origin: https://api.goodkey.pp.ua
  Organization: Git
```

4. **View the list of available keys:**

```bash
gkutils key list
```

Example result:

```bash
Keys:
  ID:      ee1d095a-2540-4094-87c9-20e39017c753
  Name:    Key RSASSA_PKCS1_4096_SHA512
  Type:    KEY_TYPE_RSA
  Status:  KEY_STATUS_ACTIVE
```

## Registering GoodKey PKCS#11 in the SSH agent

1. **Start the SSH agent (if not already running):**

```bash
eval $(ssh-agent -s)
```

2. **Add the PKCS#11 module to the SSH agent:**

```bash
ssh-add -s /usr/local/lib/gkp11.so
```

You can enter any string or just press Enter when prompted for a password.

Example result:

```bash
Card added: /usr/local/lib/gkp11.so
```

> [!NOTE]
> if an error occurs "agent refused operation" or "Could not add card "/usr/local/lib/gkp11.so": agent refused operation" - use the command:

```bash
eval $(ssh-agent)
```
> [!NOTE]
> SSH agent uses SHA512 by default for RSA keys. If you use the Canary server use RSASSA_PKCS1_4096_SHA512 mechanism.

Configuring SSH to work with GitHub

## SSH Authorization

1. **Get the public key from GoodKey:**

```bash
ssh-keygen -D /usr/local/lib/gkp11.so
```

2. **Add the obtained key to GitHub:**

- Copy the output of the command above.
- Go to **GitHub → Settings → SSH and GPG keys**.
- Add a new key (**Authentication Key**).

3. **Verify successful SSH authorization:**

```bash
ssh -T git@github.com
```

Example result:

```bash
Hi OlhaPeculiar! You've successfully authenticated, but GitHub does not provide shell access.
```

## Signing commits with an SSH key

1. **Get the public key (if you haven't already):**

```bash
ssh-keygen -D /usr/local/lib/gkp11.so
```
2. **Save the public key to a file (e.g., `~/.ssh/goodkey.pub`):**

If the module has one key:

```bash
ssh-keygen -D /usr/local/lib/gkp11.so > ~/.ssh/goodkey.pub
```

If there are multiple keys, create and insert the key manually:

```bash
touch ~/.ssh/goodkey.pub
open ~/.ssh/goodkey.pub
```

3. **Add this public key to GitHub as a Signing Key:**

- Copy the key.
- Go to **GitHub → Settings → SSH and GPG keys**.
- Add a new key with type **Signing Key**.

4. **Configure Git to use the SSH key for signing:**

Specify the key for signing:

```bash
git config --global user.signingkey ~/.ssh/goodkey.pub
```

Set the SSH signature format:

```bash
git config --global gpg.format ssh
```

Activate mandatory commit signing:

```bash
git config --global commit.gpgSign true
```

5. **Create and sign a commit:**

```bash
git commit -m "Test commit with GoodKey SSH signature"
git push
```

6. **Verify the signature success:**

- Open the repository on GitHub and make sure the commit is marked as **Verified** using the SSH key.

## Cleaning SSH agent keys (optional)

To remove all registered keys from the SSH agent, run:

```bash
ssh-add -D
```

## Final verification:

- The SSH key has been successfully added to GitHub (for authorization and signing).
- You can commit and push with a GoodKey signature without issues.
- Your commits appear as verified on GitHub.

