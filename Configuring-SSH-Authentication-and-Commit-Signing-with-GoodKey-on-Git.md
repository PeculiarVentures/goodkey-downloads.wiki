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


