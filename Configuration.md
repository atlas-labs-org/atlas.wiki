# <span style="color: #FFA500;">&#x2699;</span> Configuration Guide for JamarcusAdmin

This guide will help you configure the JamarcusAdmin system after installation. Follow these steps to ensure your setup is correct and that the system functions as expected.

---

## 1. Setup Instructions

### Step 1: Placement
To begin setting up JamarcusAdmin, place the following folders in their respective locations within Roblox Studio:

- **ReplicatedStorage**: Place the `jamarcus_RepStg` folder here.
- **ServerScriptService**: Place the `jamarcus_SrvScrptSrv` folder here.
- **StarterGui**: Place the `jamarcus_StarterGui` folder here.

### Step 2: Additional Actions
After placing the folders, perform the following tasks:

- **Delete the "AdminPart" Object**: This is a temporary object used during setup.
- **Remove the "READ_ME" Script**: This script is no longer needed after setup.

### Important Note
- **Do Not Edit the Core**: Avoid editing `jamarcus_SrvScrptSrv -> jamarcus_CORE`. This file contains the core code for the system, and any changes can lead to system failure, requiring reinstallation and reconfiguration. Edit at your own risk.

---

## 2. Configuration Settings
The JamarcusAdmin system can be customized by modifying the `Settings (ModuleScript)` file located in `ReplicatedStorage -> jamarcus_RepStg`. Here are the key configuration options:

- **Prefix**: This determines the command prefix. The default is `:`. Change this if you prefer a different command prefix.
- **Datastore**: This is a unique identifier for data storage, including logs, bans, etc. Set this to a random value to avoid conflicts.
- **Server_Message_Header**: Change this text if you want a different header for server messages. Default is "Server Message: Testing 123".
- **Debug**: Set to `false` for normal operation. If set to `true`, it allows bypassing admin/override verification checks.
- **Fun Commands**: Enable or disable commands like `:sit`, `:jump`, etc.
- **Plugins Enabled**: Set to `true` if you want to enable custom plugins.
- **Auto Update**: Keep this set to `true` to ensure the system stays up to date with the latest version.
- **Component Verification**: When set to `true`, the system will automatically fix broken components and replace them with correct ones.
- **Banned Users**: A list of hard-banned users. To unban a user, remove them from this list.
- **Whitelist**: Users in this list are allowed when whitelist mode is enabled.
- **Override**: Users with override permissions who can run high-level commands like `:reboot`.
- **Admins**: Hard-coded admins. Temporary admins can be added with the `:admin user` command.

---

## 3. Plugins
To add your own plugins to JamarcusAdmin, refer to the `example_plugin` ModuleScript file. It provides detailed instructions for creating and adding custom plugins.

---

## 4. Support
If you encounter any issues during configuration or need assistance, please join our support server on Discord. You can also report issues or suggest new features on our GitHub repository.

- **Discord Support Server**: [Join here](https://discord.gg/yhTNzJre76).
- **GitHub Repository**: [Visit here](https://github.com/NickanatorYT/jamarcus_admin).

---

This configuration guide should help you set up JamarcusAdmin and understand key settings. If you have further questions or require additional support, don't hesitate to reach out to us through Discord or GitHub.
