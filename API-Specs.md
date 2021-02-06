# Game Configuration
By default the file `scripts/config.lua` will be loaded and that script file will be available from the game instance. The following configuration is available to be defined in the configuration:
* `window_width:number` - The initial width of the game window
* `window_height:number` - The initial height of the game window
* `aspect_ratio:string` - The aspect ratio of the game window in the format of **"A:B"** e.g. "16:9", "4:3"

More configuration can be added as needed, and should be documented here

# Core functions
* `print(message:string)` - Prints a message to the default logger, currently the in game console as well as the OS console

# Callbacks
* `update(delta:number)` - Called every game loop with the amount of time passed (delta) since the last call

# OS
The following functions are used to get information about or interact with the host OS and are namespaced under the OS name.
* `OS.quit()` or `OS.exit()` - Stops the game
* `OS.get_window_width() -> int` - Get the width of the game window
* `OS.get_window_height() -> int` - Get the height of the game window
* `OS.get_mouse_x() -> double` - Get the X position of the mouse
* `OS.get_mouse_y() -> double` - Get the Y position of the mouse