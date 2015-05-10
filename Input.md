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

First off, all key operations are handled through the [InputManager class](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/input/InputManager.html). The game's InputManager can be obtained using the [getInputManager() method](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/Game.html#getInputManager--) in the [Game class](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/Game.html).

The most basic way to bind keys is by using the [bindKey(int, int, KeyAction, Runnable) method](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/input/InputManager.html#bindKey-int-int-wrath.client.input.KeyAction-java.lang.Runnable-), though this is certainly not the *best* way. An example of this method is as follows:
> game.getInputManager().bindKey(Key.KEY_ESCAPE, Key.MOD_NONE, KeyAction.KEY_PRESS, () -> {stop();});

# Default Key Bindings

### Engine Default Keys

# Saving Keys
