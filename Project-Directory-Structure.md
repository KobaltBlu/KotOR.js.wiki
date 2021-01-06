
**KotOR.js Directory Structure**
```
├── apps	    #Apps that the launcher can launch
├── build
├── css		    #Css files for launcher.html, game.html, and editor.html
├── images	    #Image resources for the project
├── js		    #All the source code for the game and editor
│   ├── audio		#Audio Engine class files
│   ├── aurora		#Aurora Model specific class files
│   ├── editor		#Forge specific code files
│   ├── effects		#Game effect classes (EffectDeath, EffectVisualEffect, EffectAssuredHit, etc...)
│   ├── engine		#THREE.js objects, effects, and utilities
│   ├── game		#Game specific code files
│   ├── gui		#Menu and GUI class files used by both games
│   ├── libs		#External js libraries
│   ├── module		#Module class files (Module, ModuleArea, ModuleCreatre, etc...)
│   ├── nwscript	#NWScript code files
│   ├── plugins		#jQuery plugin scripts
│   ├── resource	#Resource files and Resource Loading files
│   └── talents		#Talent objects used by KotOR
├── launcher        #Launcher html and js
├── shaders	    #THREE.js compatible shader files
├── templates	    #Html template for the tabs and modals in the Forge Editor
├── worker	    #Js workers used by Forge to do some heavy lifting
├── main.js	    #The main js file called by nodeJS to start the program
└── README.md	    #The project's README file
```