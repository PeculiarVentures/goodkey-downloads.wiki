## Download and Installation

To begin using the GoodKey desktop client, download the latest version from the official GitHub releases page:

[GoodKey Downloads](https://github.com/PeculiarVentures/goodkey-downloads/releases)

* Important Note:
You might see a message stating the app can't be opened because it is from an unidentified developer.  
Go to **System Preferences > Security & Privacy > General**, and click **Open Anyway** to bypass this warning.

**Recommendation:**  
When installing or updating the GoodKey application, it is recommended to close any applications that interact with it, such as Adobe Acrobat, Fortify, and others, to avoid potential conflicts.

---

## Configuring Server Environment

By default, the GoodKey application operates with the production server. To use the canary server, you need to set a global environment variable `GOODKEY_ENV` with the value `canary`.

### Setting the Environment Variable

1. **Open Terminal**:  
   Launch the **Terminal** application from the Applications folder or by searching for it in Spotlight.

2. **Edit the Shell Profile**:  
   Depending on your shell, you need to edit the appropriate profile file. Use a text editor to open the file. For example, to edit with `nano`:
   - For **bash**: Edit `~/.bash_profile`
   ```bash
   nano ~/.bash_profile
   ```

   - For **zsh**: Edit `~/.zshrc`
   ```bash
   nano ~/.zshrc
   ```

3. **Add the Environment Variable:**  
   Add the following line to the file:
   ```bash
   export GOODKEY_ENV=canary
   ```
   Save the file and exit the editor.

4. **Apply the Changes:**  
   To apply the changes, either restart your computer or run the following command in the terminal:
   ```bash
   source ~/.zshrc
   ```
> [!NOTE]
> After setting the environment variable, it is important to restart your computer for the changes to take effect.


### Setting Up the GoodKey Client
* The GoodKey client allows users to manage cryptographic keys and certificates associated with their GoodKey account. 
* Before integrating it with applications, ensure that the client is properly installed and authenticated.

* If You Don't Have an Account:

1. **Go to the Login Page**  
   Visit the page: [https://login.goodkey.pp.ua/v0](https://login.goodkey.pp.ua/v0) and log in using your email or Google account.

2. **Create an Organization**  
   After logging in, create an organization within the platform.

3. **Create a Key in Your Organization**  
   Navigate to your newly created organization and generate a key.

4. **Generate a Certificate Signing Request (CSR)**  
   - Go to the "Certificates" section.  
   - Use the key you just created to generate a Certificate Signing Request (CSR).  

5. **Generate a Certificate**  
   - Copy the CSR you generated.  
   - Visit [https://peculiarventures.github.io/goodkey-demo-ca/](https://peculiarventures.github.io/goodkey-demo-ca/) to generate a certificate.  

6. **Import the Certificate**  
   - Copy the generated certificate in PEM format.  
   - Return to the "Certificates" section and import the certificate.

---

* If an Organization Already Exists:

1. **Create a Key and an Associated Certificate**  
   - Within your existing organization, generate a new key.  
   - Use this key to generate a certificate as described above (steps 4–6).

---

 **Create a Token**  
   - Navigate to your organization and create a token.  
   - During the token creation process, link it to the key and certificate you created.

 **Copy the Token**  
   - Once the token is created, copy it for use in your applications.

