
By default, the GoodKey application operates with the production server. To use the canary server, you need to set a global environment variable `GOODKEY_ENV` with the value `canary`.

**Setting the Environment Variable**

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