This page features a class not included with the engine, but instead in the [WrathUtils Library](http://www.github.com/nixfanboy/wrathutils)(JavaDocs can be found [here](http://nixfanboy.github.io/WrathUtils)).

# Table of Contents

* [About the Config class](https://github.com/nixfanboy/WrathEngine/wiki/Game-Config#about-the-config-class)
* [File Format](https://github.com/nixfanboy/WrathEngine/wiki/Game-Config#file-format)
* [Config Options and Defaults](https://github.com/nixfanboy/WrathEngine/wiki/Game-Config#config-options-and-defaults)

# About the Config class

The [Config](http://nixfanboy.github.io/WrathUtils/javadoc/wrath/util/Config.html) class is a class featured in the [WrathUtils Library](http://www.github.com/nixfanboy/wrathutils) that can read and write .cfg files in the 'etc/configs' directory. The built-in Config object can be obtained by calling the [getConfig() method](http://nixfanboy.github.io/WrathEngine/javadoc/wrath/client/Game.html#getConfig--) in the [Game](http://nixfanboy.github.io/WrathEngine/javadoc/wrath/client/Game.html) class. The class is very easy to use and is explained thoroughly in the [JavaDocs](http://nixfanboy.github.io/WrathUtils/javadoc/wrath/util/Config.html).

# File Format

The file format is rather primitive, but this makes it quite simple and easy to understand! A config file follows a simple 'Key: Value' format. Keys are **not** allowed more than one value and the 'Key' and 'Value' Strings **must** be on the same line. If a value is in the form of a list (a list counts as one value) then it must be denoted as 'Key: value1,value2,value3,etc'. Notice that there are no spaces between the values!

Comments can be denoted with a simple '#' at the beginning of the line you wish to be commented, though comments will not be saved after the config file is written to again by the engine.

# Config Options and Defaults

All of the config options packaged with the default engine can be located in the [ConfigExplained.txt](https://github.com/nixfanboy/WrathEngine/blob/master/src/ConfigExplained.txt) file in the default package of the source code.

Default values are listed below for convenience:

* DisplayVsync: false
* WindowState: fullscreen_windowed
* Width: 800
* Height: 600
* DisplayRefreshRate: 0
* DisplaySamples: 0
* WindowResizable: true
* FullscreenUsesResolution: false
* PersistentInputChecksPerSecond: 10.0
* APIForwardCompatMode: false
* DebugMode: false