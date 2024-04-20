# <span style="color: #9B59B6;">&#x1F50E;</span> Plugins Guide for JamarcusAdmin

Welcome to the JamarcusAdmin Plugins Guide. This page explains how to create, install, and manage plugins for JamarcusAdmin, including a sample plugin script to help you get started.

---

## <span style="color: #F39C12;">&#x1F527;</span> What Are Plugins?

Plugins are custom scripts that allow you to extend the functionality of JamarcusAdmin. They work as custom commands, letting you add unique behavior or features to your Roblox game administration system.

---

## <span style="color: #2ECC71;">&#x1F4BB;</span> Creating a Plugin

To create a new plugin, follow these steps:

1. **Create a ModuleScript**
   - In Roblox Studio, create a new ModuleScript inside the "Plugins" folder of JamarcusAdmin.

2. **Define the Command**
   - In the ModuleScript, set the "command" field to the desired command name. This will be the name used to trigger the plugin in-game.

3. **Override Permissions**
   - If the command should only be available to override users, set "override_only" to `true`. Otherwise, set it to `false`.

4. **Player Name Handling**
   - Set "closest_name" to `true` if the plugin should find the closest matching player name. This is helpful when player names are partial or case-insensitive.

5. **Define the Command Function**
   - Create a function named "commandFunction" with parameters for any command arguments. This function contains the logic for what the command does.

---

## <span style="color: #E67E22;">&#x1F4A1;</span> Sample Plugin Script

Here's an example plugin script that demonstrates the basic structure and functionality:

```lua
local plugin_ = {
    ["command"] = "example",
    ["override_only"] = false,
    ["closest_name"] = true,
}

function plugin_.commandFunction(playername)
    -- Example: Kills the given player
    local playerService = game:GetService("Players")
    playerService[playername].Character:FindFirstChild("Humanoid").Health = 0

    -- Optional: Set a notification message for the command execution
    plugin_.notification = false  -- Or set to a message like "Killed playername."
end

return plugin_
```

This example defines a plugin that kills a player when the command is executed. The "commandFunction" is the main function that performs the action based on the provided arguments. You can modify it to create custom commands or additional behaviors.

---

## <span style="color: #3498DB;">&#x1F4C5;</span> Managing Plugins

To install a new plugin, place the ModuleScript into the "Plugins" folder. To remove a plugin, simply delete the corresponding ModuleScript. Ensure that the "plugins_enabled" setting in the JamarcusAdmin configuration is set to `true` for plugins to work.

---

That's it for the Plugins Guide. If you have any questions or need further assistance with creating plugins, visit our [Support Page](https://github.com/NickanatorYT/jamarcus_admin/wiki/Support) or join our [Discord Server](https://discord.gg/yhTNzJre76) for additional help.