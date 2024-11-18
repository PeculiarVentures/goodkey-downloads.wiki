## Downloading and Installing the GoodKey Client

To begin using the GoodKey desktop client, download the latest version from the official GitHub releases page:

- [GoodKey Downloads](https://github.com/PeculiarVentures/goodkey-downloads/releases)

### Allowing Installation of an Untrusted Application

**Note:** The GoodKey application is currently unsigned. You will need to allow the installation of an untrusted application on your system. Please follow your operating system's guidelines for installing unsigned applications.

- **Windows:** You may receive a warning from SmartScreen. Click **More info** and then **Run anyway**.

**Important:** When installing or updating the GoodKey application, it is recommended to close any applications that interact with it, such as Adobe Acrobat, Fortify, and others, to avoid potential conflicts.

### Configuring Server Environment

The GoodKey application supports working with different servers. By default, it operates with the production server. To use the canary server, you need to set a global environment variable `GOODKEY_ENV` with the value `canary`.

#### Setting the Environment Variable on Windows

1. **Open the System Properties:**

   - Press `Win + Pause/Break` or right-click on `This PC` and select `Properties`.
   - Click on `Advanced system settings`.

2. **Open Environment Variables:**

   - In the System Properties window, click on the `Environment Variables` button.

3. **Add a New System Variable:**

   - In the Environment Variables window, click `New` under the `System variables` section.
   - Enter `GOODKEY_ENV` as the variable name and `canary` as the variable value.
   - Click `OK` to save the new variable.

4. **Restart Your Computer:**
   - For the changes to take effect, restart your computer.
