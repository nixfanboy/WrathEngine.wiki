# Table of Contents

* [The Key Class](https://github.com/EpicTaco/WrathEngine/wiki/Input#the-key-class)
* [Key Modifiers](https://github.com/EpicTaco/WrathEngine/wiki/Input#key-modifiers)
* [Key Actions](https://github.com/EpicTaco/WrathEngine/wiki/Input#key-actions)
* [Binding Keys](https://github.com/EpicTaco/WrathEngine/wiki/Input#binding-keys)
* [Default Key Bindings](https://github.com/EpicTaco/WrathEngine/wiki/Input#default-key-bindings)
* [--->Engine Default Keys](https://github.com/EpicTaco/WrathEngine/wiki/Input#engine-default-keys)
* [Saving Keys](https://github.com/EpicTaco/WrathEngine/wiki/Input#saving-keys)

# The Key Class

The [Key Class](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/input/Key.html) is a class filled with constants representing keys on the keyboard, mouse and joystick. The Key class also contains constants that also represents different types of cursors, as well as constants representing key modifiers.

Constants representing Keyboard keys will be denoted with KEY_, 

Constants representing Mouse keys will be denoted with MOUSE_, 

Constants representing Joystick keys will be denoted with JOYSTICK_, 

Constants representing Cursors keys will be denoted with CURSOR_,

Constants representing Key Modifiers keys will be denoted with MOD_. 
 
# Key Modifiers

Key modifiers occur when additional 'functional' keys are being held down while a key is being pressed, released or held down. For example, the key modifiers for Ctrl+Alt+Delete would be [Key.MOD_CTRL](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/input/Key.html#MOD_CTRL) + [Key.MOD_ALT](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/input/Key.html#MOD_ALT).

# Key Actions

Key Actions are described in an enum in the wrath.client.input package under the [KeyAction class](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/input/KeyAction.html). There are only three entries.

* KEY_HOLD_DOWN
This describes when a key is actively being held down by the user.
* KEY_PRESS
This describes when a key was pressed down by the user.
* KEY_RELEASE
This describes when a key that was pressed/being held down was released by the user.

# Binding Keys

Binding keys is a very simple process, once you know what you are doing.

First off, all key operations are handled through the [InputManager class](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/input/InputManager.html). The game's InputManager can be obtained using the [getInputManager() method](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/Game.html#getInputManager--) in the [Game class](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/Game.html). Also, all key bindings and key binding operations should be managed in your [GameEventHandler](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/events/GameEventHandler.html)'s [onGameOpen() function](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/events/GameEventHandler.html#onGameOpen--).

The most basic way to bind keys is by using the [bindKey(int, int, KeyAction, Runnable) method](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/input/InputManager.html#bindKey-int-int-wrath.client.input.KeyAction-java.lang.Runnable-), though this is certainly not the *best* way. An example of this method is as follows:
> game.getInputManager().bindKey(Key.KEY_ESCAPE, Key.MOD_NONE, KeyAction.KEY_PRESS, () -> {stop();});

This example would bind the ESCAPE key (with no modifiers) to stop the game when *pressed*.

A better way to setup your game's input is by first using the [InputManager.addSavedFunction(String, Runnable) method](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/input/InputManager.html#addSavedFunction-java.lang.String-java.lang.Runnable-) method to give your key-binding actions a name, then binding them using the [bindKey(int, int, KeyAction, String) method](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/input/InputManager.html#bindKey-int-int-wrath.client.input.KeyAction-java.lang.String-), the String representing the name you gave to your function. This is the better way to bind keys because **using saved functions is the only way to save keybinds**.

Example: [CustomGame.java, Line 76](https://github.com/EpicTaco/WrathEngine/blob/master/src/wrath/test/client/CustomGame.java#L76)

# Default Key Bindings

The single best way to handle key bindings in your game is by implementing Default Keys. If the key-binds file cannot be found/read, the engine will assign all key bindings to the game developer-set defaults. Note that this means that ll the default keys will be assigned on first launch and saved as such unless modified by another developer or the player.

Default keys assigned with [addDefaultKeyBinding(int, int, KeyAction, Runnable)](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/input/InputManager.html#addDefaultKeyBinding-int-int-wrath.client.input.KeyAction-java.lang.Runnable-), [addDefaultKeyBinding(int, KeyAction, Runnable)](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/input/InputManager.html#addDefaultKeyBinding-int-wrath.client.input.KeyAction-java.lang.Runnable-) or [addDefaultKeyBinding(int, Runnable)](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/input/InputManager.html#addDefaultKeyBinding-
int-java.lang.Runnable-) methods can NOT be saved!

To add a default key binding, first add a saved function [as described in the 'Binding Keys' section](https://github.com/EpicTaco/WrathEngine/wiki/Input#binding-keys), then call the [addDefaultKeyBinding(int, int, KeyAction, String) method](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/input/InputManager.html#addDefaultKeyBinding-int-int-wrath.client.input.KeyAction-java.lang.String-), as shown below:
>game.getInputManager().addDefaultKeyBinding(Key.KEY_ESCAPE, Key.MOD_NONE, KeyAction.KEY_PRESS, "mysavedfunc");

Examples:
* [CustomGame.java, Line 76](https://github.com/EpicTaco/WrathEngine/blob/master/src/wrath/test/client/CustomGame.java#L76)
* [inputhandler.py](https://github.com/EpicTaco/WrathEngine/blob/master/etc/scripts/autoexec/inputhandler.py) with [initscript.py, Line 32](https://github.com/EpicTaco/WrathEngine/blob/master/assets/initscript.py#L32)

### Engine Default Keys

A chart of the engine's default key bindings and their function can be found in the [DefaultKeyBindings.txt](https://github.com/EpicTaco/WrathEngine/blob/master/src/DefaultKeyBindings.txt) file in the default package. These keys can NOT be saved and can be added to a game by called the [bindDefaultEngineKeys() method](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/input/InputManager.html#bindDefaultEngineKeys--) from the [InputHandler class](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/input/InputManager.html) in the [onGameOpen() method](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/events/GameEventHandler.html#onGameClose--) from your [GameEventHandler](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/events/GameEventHandler.html).

# Saving Keys

Keys that are savable are saved automatically when the game closes, or can be saved with the [saveKeys() method](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/input/InputManager.html#saveKeys--) in the [InputManager class](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/input/InputManager.html).