The plugin system in Aye Chat is designed to be highly modular, allowing developers to extend functionality (like custom LLMs, shell execution, or auto-completion) without modifying the core codebase. 

--- 

## Plugin Manager 
At the heart of this system is the **Plugin Manager**, which handles the discovery, loading, and routing of commands to individual plugins. 

- Core Role: Acts as the main entry point, central registry, and dispatcher for the plugin ecosystem (located at `src/aye/controller/plugin_manager.py`).
- Automatic Discovery: Automatically finds and loads plugins during Aye Chat's startup sequence.
- Scan Locations: Scans for `.py` files in two primary directories:
  * `src/aye/plugins/` (Bundled core plugins)
  * `~/.aye/plugins/` (Downloaded or user-created plugins)
- Validation: Inspects the loaded modules to find any class that properly inherits from the abstract `Plugin` base class.
- Initialization: Once a valid class is found, it:
  * Creates an instance of the plugin.
  * Checks if the plugin's premium tier is allowed.
  * Calls the plugin's `init(cfg)` method, passing in the current configuration.

--- 

## Plugin Structure (The Base Class) 

Every plugin *must inherit* from the abstract base class `Plugin` located in `src/aye/plugins/plugin_base.py`. 

### **Required** Properties & Methods: 

- `name` (str): A unique identifier for the plugin. 

- `init(self, cfg: Dict[str, Any])`: Called by the `PluginManager` upon loading. It passes an initial configuration dictionary (e.g., `verbose` flag). Plugins should call `super().init(cfg)` to set up base properties. 

- `on_command(self, command_name: str, params: Dict[str, Any]) -> Optional[Dict[str, Any]]`: The main entry point for execution. The manager calls this method on every registered plugin. If the plugin knows how to handle the `command_name`, it executes its logic and returns a dictionary with the results. 

- If it cannot handle the command, it must return **`None`**. 

NOTE: If your plugin returns an empty dictionary (e.g., `{}`) or `True` for a command it doesn't handle, the `PluginManager` will assume your plugin successfully processed it and will immediately stop checking the other plugins. This will "swallow" the command and break the functionality for whatever plugin was actually supposed to handle it.

### Optional Properties (with defaults)
- `version: str` (default: `"1.0.0"`): Used to track the version of your plugin.
- `verbose: bool` (default: `False`): A flag indicating whether the user has enabled verbose mode. This is automatically set during the `init()` method based on the configuration passed by the Plugin Manager.

### Example Plugin Template: 

```python 

from typing import Any, Dict, Optional 

from aye.plugins.plugin_base import Plugin 

  

class MyCustomPlugin(Plugin): 

    name = "my_custom_plugin" 

    version = "1.0.0" 

    premium = "free" 

  

    def init(self, cfg: Dict[str, Any]) -> None: 

        super().init(cfg) 

        # Custom initialization logic here 

  

    def on_command(self, command_name: str, params: Dict[str, Any]) -> Optional[Dict[str, Any]]: 

        if command_name == "my_special_command": 

            # Handle the command 

            return {"status": "success", "data": "Hello World"} 

  

        # Return None if the command is not recognized 

        return None 

``` 

--- 

## Test and Debug
1. Restart your Aye Chat session (`aye chat`).
2. To verify your plugin is loading, run Aye Chat with verbose mode enabled: `verbose on`.
3. You should see your plugin name listed in the `Plugins loaded: ...` console output during startup.

## Helpful Tips:
* **Error Handling**: Do not let your `on_command` method throw unhandled exceptions. Wrap risky operations in `try/except` blocks and return error details in the dictionary (e.g., `return {"error": str(e)}`).
* **First-Match-Wins**: If you are overriding an existing command (like `execute_shell_command`), ensure your plugin's logic accurately determines if it should handle the command before returning a dictionary. If you return a dictionary, no other plugin will get a chance to process that command.