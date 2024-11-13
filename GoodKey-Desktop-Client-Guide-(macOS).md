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

### Setting the Environment Variable on macOS

1. **Open Terminal**:  
   Launch the **Terminal** application from the Applications folder or by searching for it in Spotlight.

2. **Edit the Shell Profile**:  
   Depending on your shell, you need to edit the appropriate profile file:
   - For **bash**: Edit `~/.bash_profile`
   - For **zsh**: Edit `~/.zshrc`

   Use a text editor to open the file. For example, to edit with `nano`, run:
   ```bash
   nano ~/.zshrc
Note: After setting the environment variable, it is important to restart your computer for the changes to take effect.

### Setting Up the GoodKey Client
* The GoodKey client allows users to manage cryptographic keys and certificates associated with their GoodKey account. 
* Before integrating it with applications, ensure that the client is properly installed and authenticated.

1. ** 


