Note that all code example on this page are in the Java programming language. For Python examples, refer to the [[Python Scripting]] page.

# Table of Contents
* [Scripting API](https://github.com/EpicTaco/WrathEngine/wiki/Scripting#scripting-api)
* [|--->General Scripting API](https://github.com/EpicTaco/WrathEngine/wiki/Scripting#general-scripting-api)
* [|------>The parentObject Variable](https://github.com/EpicTaco/WrathEngine/wiki/Scripting#the-parentobject-variable)
* [Loading Scripts](https://github.com/EpicTaco/WrathEngine/wiki/Scripting#loading-scripts)
* [Launching with Python](https://github.com/EpicTaco/WrathEngine/wiki/Scripting#launching-with-python)
* [How to make scripts](https://github.com/EpicTaco/WrathEngine/wiki/Scripting#how-to-make-scripts)
* [Allowing Scripting in your Game](https://github.com/EpicTaco/WrathEngine/wiki/Scripting#allowing-scripting-in-your-game)
* [Script Config](https://github.com/EpicTaco/WrathEngine/wiki/Scripting#script-config)
      
# Scripting API

Wrath Engine comes with an intuitive and powerful Scripting API that supports any scripting language (as long as a module is developed for said language). Wrath Engine does, however, support Python right out of the box using the powerful [Jython Library](http://jython.org).

## General Scripting API

If another scripting language besides Python is to be used with the engine, the Scripting API must be utilized by extending the wrath.common.scripts.ScriptManager (refer to the [JavaDocs](http://epictaco.github.io/WrathEngine/javadoc/wrath/common/scripts/ScriptManager.html)) and overriding **at least** [compileScript(Script)](http://epictaco.github.io/WrathEngine/javadoc/wrath/common/scripts/ScriptManager.html#compileScript-wrath.common.scripts.Script-) and the [executeObject(Object, boolean)](http://epictaco.github.io/WrathEngine/javadoc/wrath/common/scripts/ScriptManager.html#executeObject-java.lang.Object-boolean-) methods and execute code with the given information accordingly. To see a good example, refer to the built-in [PythonScriptManager](https://github.com/EpicTaco/WrathEngine/blob/master/src/wrath/common/scripts/PythonScriptManager.java). Do note that the Object argument in [executeObject(Object, boolean)](http://epictaco.github.io/WrathEngine/javadoc/wrath/common/scripts/ScriptManager.html#executeObject-java.lang.Object-boolean-) and the return Object in [compileScript(Script)](http://epictaco.github.io/WrathEngine/javadoc/wrath/common/scripts/ScriptManager.html#compileScript-wrath.common.scripts.Script-) can be a String of script-code if the scripting language does not compile objects!

Example: [PythonScriptManager.java](https://github.com/EpicTaco/WrathEngine/blob/master/src/wrath/common/scripts/PythonScriptManager.java)

### The parentObject variable

It is important that scripts have a way of accessing the current java game instance. In order to do this, a global variable named 'parentObject' is set to the object that extends the [Game Class](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/Game.html) in the script's global environment. An example of setting up this variable in Python is available in the [initscript example](https://github.com/EpicTaco/WrathEngine/blob/master/assets/initscript.py). Do note that the 'parentObject' variable **MUST** be a subclass of the [Game Class](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/Game.html).

Examples:
* [initscript.py, Line 56](https://github.com/EpicTaco/WrathEngine/blob/master/etc/scripts/autoexec/inputhandler.py#L56)
* [CustomGame.java, Line 51 (this keyword in constructor)](https://github.com/EpicTaco/WrathEngine/blob/master/src/wrath/test/client/CustomGame.java#L51)

# Loading scripts

There are two ways of loading and executing scripts in the game engine. The easiest way is to drop script files into the 'etc/scripts/autoexec' directory in the engine's file system (assuming the proper [ScriptManager](http://epictaco.github.io/WrathEngine/javadoc/wrath/common/scripts/ScriptManager.html) has been loaded into the instance), or scripts can be loaded and executed with more control using the [loadScript(File, boolean, boolean)](http://epictaco.github.io/WrathEngine/javadoc/wrath/common/scripts/ScriptManager.html#loadScript-java.io.File-boolean-boolean-) method in the [ScriptManager class](http://epictaco.github.io/WrathEngine/javadoc/wrath/common/scripts/ScriptManager.html).
An Example of a script being loaded and executed with a [PythonScriptManager](http://epictaco.github.io/WrathEngine/javadoc/wrath/common/scripts/PythonScriptManager.html):

> PythonScriptManager mgr = new PythonScriptManager(myGame);

> Script script = mgr.loadScript(new File("etc/scripts/myscript.py"), true, false);

> script.execute();

# Launching with Python

One of the rather 'cool' features of the Wrath Engine is its ability to launch the game in multiple ways without programming in anything additional. As of right now, only two modes are supported: Launching with a user-defined Java class (More information on that in [[Getting Started]]) or launching with the 'assets/initscript.py' Python script. By Default, the engine is set to launch the game using the 'assets/initscript.py' Python script (located in the assets folder of the engine) as an entry-point. [An example script is provided in the source code](https://github.com/EpicTaco/WrathEngine/blob/master/assets/initscript.py) for this situation. In order to launch in 'Python initscript' mode, ensure that the first line of the 'assets/init' file reads:
> wrath.client.PythonEntryObject

For more information on the initialization of the engine, visit [[Program Initialization]].

Examples:
* [initscript.py](https://github.com/EpicTaco/WrathEngine/blob/master/etc/scripts/autoexec/inputhandler.py)
* [init file](https://github.com/EpicTaco/WrathEngine/blob/master/assets/init)

# How to make scripts

Scripts are very easy to make in this engine! There is already [an example](https://github.com/EpicTaco/WrathEngine/blob/master/etc/scripts/autoexec/inputhandler.py) in the source code, but it will be explained in a little more detail here.

There are two possible pre-defined global variables:

* parentObject - The primary object of the application. In this case, a Game object. This is always present unless the engine was launched in 'Python initscript' mode, in which case this variable MUST be assigned before loading other scripts. Refer to [Launching with Python](https://github.com/EpicTaco/WrathEngine/wiki/Scripting#launching-with-python).
* scriptsManager - The ScriptManager class that loaded said script. This is always present.

If you are writing scripts in Python, refer to [[Python Scripting]]. If you are using any other language, the concepts should still remain the same. If you are having issues with a scripting language not natively supported by the engine (Python is the only one natively supported), contact the developer of the ScriptManager responsible for loading scripts of said language. If all else fails, you can contact me (the engine developer) via [Steam](http://steamcommunity.com/id/xEpicTaco) and I will attempt to help.

Examples:
* [inputhandler.py](https://github.com/EpicTaco/WrathEngine/blob/master/etc/scripts/autoexec/inputhandler.py)
* [initscript.py](https://github.com/EpicTaco/WrathEngine/tree/master/assets/initscript.py)

# Allowing Scripting in your Game

Scripting is very easy to add to your game. All you need to do is simply create a new instance of a [ScriptManager](http://epictaco.github.io/WrathEngine/javadoc/wrath/common/scripts/ScriptManager.html) in your program. Make sure the parentObject argument is a subclass of the Game class! For example:
> PythonScriptManager manager = new PythonScriptManager(myGame);

The benefits of allowing scripting is the following:
* More mod-able game
* More versatile game
* More support from community
* Easy to write scripts quickly for hotfixes or even adding full features!

There are mainly only two reasons for NOT allowing scripting in your game. First, it takes longer for your game to launch as the scripting environment has to be loaded on top of the JVM. This, however, does not appear to effect the performance of the engine in any way (though it does take slightly more memory).
Second, it does make cheating/hacking in your game much easier. However, do not assume that disabling scripting will make your game "secure", as hack/cheat developers can still **very easily** modify the game itself or even add their own [[Java Plugins]]. The second reason is, therefore, very minor and should not affect your decision on whether or not to allow scripting in your game.

Also note that you do not need to worry about calling the [close() method](http://epictaco.github.io/WrathEngine/javadoc/wrath/common/scripts/ScriptManager.html#close--) for the manager, as this is automatically done by the [Game class](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/Game.html) on the [stop() method](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/Game.html#stop--)

Example: [CustomGame.java, Line 51](https://github.com/EpicTaco/WrathEngine/blob/master/src/wrath/test/client/CustomGame.java#L51)

# Script Config

The [ScriptManager](http://epictaco.github.io/WrathEngine/javadoc/wrath/common/scripts/ScriptManager.html) class contains a Config object from the [WrathUtils Library](http://github.com/epictaco/wrathutils)(JavaDocs can be located [here](http://epictaco.github.io/WrathUtils)) that contains a few options for loading, compiling and executing scripts. 

The script file is located in the 'etc/configs' directory and the Config object linked to scripting can be retrieved using the [getScriptConfig() method](http://epictaco.github.io/WrathEngine/javadoc/wrath/common/scripts/ScriptManager.html#getScriptConfig--).

There are currently only three options in the configuration (values are default in this list):
* AutoLoadFromDirectory: true
* AutoLoadDirectory: etc/scripts/autoexec
* AssignParentObject: true

When 'AutoLoadFromDirectory' is 'true', the ScriptManager will load all scripts corresponding to it's set file extension from a configurable directory, as defined by the 'AutoLoadDirectory' option. It is recommended that you DO NOT change 'AssignParentObject' to 'false', as this option is automatically handled by the engine and changing it would cause issues with script code.