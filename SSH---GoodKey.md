
## Setup SSH

1. **Add GoodKey PKCS#11 module to your SSH agent**

```bash
ssh-add -s /usr/local/lib/gkp11.so
```

2. **Extract public key from GoodKey module**

```bash
ssh-keygen -D /usr/local/lib/[gkp11.so](http://gkp11.so/) ( list ) 
```

3. **Add public key to your server (e.g. GitHub)**

  - Copy the public key from the output of the previous command
  - Open your GitHub account settings
  - Go to SSH and GPG keys
  - Add a new SSH key

4. **Test your connection**

```bash
ssh -T git@github.com
```
git fetch
git pull
git push