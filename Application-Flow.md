The starting point of the application is main.js, which resides in the root directory

Once main.js is run in nodeJS it does a few key things
* Requires electron by calling `const electron = require('electron);`
* Initializes the IPC protocol by calling `const {ipcMain} = require('electron');`
* And launches the main launcher window by running `createLauncherWindow()` method inside the `app.on('ready')` callback

Inside the `createLauncherWindow()` method it creates a new `BrowserWindow` (Think of it like a chrome tab) pointing to the "launcher/launcher.html" file.

Inside the new Launcher BrowserWindow everything works pretty much the same as any webpage. The main difference is that we have access to node, which allows use to communicate with and use node modules.

The launcher window requires in `const {ipcRenderer} = require('electron');` which allows us to communicate back with `ipcMain` in main.js. `ipcMain` inside main.js will be listening for a message called `"launch_profile"`. This message will be sent from the launcher window when a user opens either of the KotOR games, or the modding suite.

When ipcMain receives the message `"launch_profile"` it will run `createWindowFromProfile();`, which will hide the launcher BrowserWindow and start a new BrowserWindow with the supplied profile config sent from the launcher window.