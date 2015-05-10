# Table of Contents

* [Setting up the Environment](https://github.com/EpicTaco/WrathEngine/wiki/Getting-Started#setting-up-the-environment)
* [Picking a Language](https://github.com/EpicTaco/WrathEngine/wiki/Getting-Started#setting-up-the-environment)
* [Using Java](https://github.com/EpicTaco/WrathEngine/wiki/Getting-Started#using-java)
* [--->Java for Game Development](https://github.com/EpicTaco/WrathEngine/wiki/Getting-Started#java-for-game-development)
* [--->Java for Modding](https://github.com/EpicTaco/WrathEngine/wiki/Getting-Started#java-for-modding)
* [Using Python](https://github.com/EpicTaco/WrathEngine/wiki/Getting-Started#using-python)
* [Using another scripting language](https://github.com/EpicTaco/WrathEngine/wiki/Getting-Started#using-another-scripting-language)

# Setting up the Environment

All you need to do is download the [Core Engine](http://epictaco.github.io/WrathEngine/WrathEngine-redist.zip)! The engine is ready to run/be developed off of!

# Picking a language

This step can either be the easiest or the most difficult. I will not tell you that one language is superior to another because it simply is not true. The facts, however, are that only two languages come natively supported with the engine: Java and Python. If you wish to use another scripting language, [refer to that section on this page](https://github.com/EpicTaco/WrathEngine/wiki/Getting-Started#using-another-scripting-language). If you desire to use another non-scripting programming language, things start to get complicated. You will not receive support from any developer involved in this project. 

**If you wish to use a non-supported programming language (or scripting language), you will not receive official support!**

However, if you know what you are doing and are capable of accessing all the Java code in the JVM environment of the engine, feel free! As far as Java and Python go, I will provide personal support if anything goes wrong with either of those languages.

**If you are choosing between either Java or Python**, then the best choice would simply be the language you are most familiar with. According to the profiler, both languages will run the engine at very similar rates (Python is only some 0.6% slower on average) with the exception of startup time (the Python environment takes usually 1.5-2 seconds to load while the engine launches).

If you decide to use Java, refer to the [Using Java](https://github.com/EpicTaco/WrathEngine/wiki/Getting-Started#using-java) section of this page.

If you decide to use Python, refer to the [Using Python](https://github.com/EpicTaco/WrathEngine/wiki/Getting-Started#using-python) section of this page.

# Using Java

If you already have the JDK installed (**MUST BE 1.8 OR LATER**) and the [Core Engine](http://epictaco.github.io/WrathEngine/WrathEngine-redist.zip) downloaded then you have already completed the bare-bones setup. If you are a more experienced developer then you may move on to [the next section](https://github.com/EpicTaco/WrathEngine/wiki/Getting-Started#java-for-game-development) after adding the 'WrathEngine.jar' to your program's build path.

If you DO require more detailed instructions then continue reading this section.

First, if you haven't yet, you must download and install the [JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html). Pick the option appropriate to your system and run the executable file.

For any kind of Java programming, I would *personally* recommend the [Netbeans IDE](https://netbeans.org/downloads/index.html)(Literally any of the options will work equally well). If you are scoffing at my personal choices or want to know WHY?!?!, there is an explanation on the [project's webpage](http://epictaco.github.io/WrathEngine) in the "About the Developer" section.

### Java for Game Development

Note: This tutorial is based around the NetBeans IDE. If you wish to create your own tutorial for another IDE, please do so and contact me via [Steam](http://steamcommunity.com/id/xEpicTaco).

**Also, anything BOLD is instruction specific to this engine and not only for beginners. EVERYONE should read the steps starting with a bold word or phrase!**

1. In NetBeans, click on the 'File' tab and Select 'New Project...' [as shown](http://puu.sh/hGDUL/fb261cf0f3.png).
2. From the Categories area, select 'Java' and choose the 'Java Application' option from the Projects area [as shown](http://puu.sh/hGDVC/125fd45b78.png).
3. Name your project (this can be anything, with a few character exceptions built into the IDE), [as shown here](http://puu.sh/hGDWw/096e5e099d.png).
4. Next, add the 'WrathEngine.jar' file from the [Core Engine](http://epictaco.github.io/WrathEngine/WrathEngine-redist.zip) as a library, [as shown here](http://puu.sh/hHinp/e31df506e4.png) [and here](http://puu.sh/hGE7j/1bfd82ec1f.png).
5. Then create your Java Package that will contain all of your game's programming, [as shown here](http://puu.sh/hGDXV/2529e5a42d.png) [and here](http://puu.sh/hGE0J/c2d9f6869a.png). Note that you can (and should!) change the package name to fit you and your project.
6. Next, create your 'Game class'. This can be named anything! You create new Classes by Right-clicking the project, hovering over 'New...' and selecting 'Java Class' (similar to how you created the package). The dialogue is shown [here](http://puu.sh/hGE1Y/29bde52394.png).
7. **There are three requirements for your custom game class.** First, it must extend the Game class and have the game's information filled in in the constructor (using the 'super' keyword). Second, it must implement the EntryObject interface and must Override the [init(String[]) function](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/JavaEntryObject.html#init-java.lang.String:A-). Third, there must be one constructor with NO ARGUMENTS. This is the constructor that is to be called by the loader. You may have multiple constructors (with arguments) if you like, but one with no arguments must be present. The final product should look similar to [this](http://puu.sh/hGEi7/e3c4f36873.png). Also note that you should **NEVER** call either [start() function](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/Game.html#start--) from the constructor, as it should be called from the [init(String[]) function](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/JavaEntryObject.html#init-java.lang.String:A-), as it was shown in the example.
8. Once you are done programming the first edition of your game, click the 'Clean and Build Project' button on the top taskbar. It is located right next to the 'Run' button and is represented by a picture of a hammer and a broom.
9. **Next, go to where your project is [as shown here](http://puu.sh/hGEm1/3d0ad5f5ff.png) and [locate the 'dist' folder](http://puu.sh/hGEpy/66ac08e745.png).** In there should be a JAR file named whatever you named your project in NetBeans. Right click the JAR file and select 'Cut' from [the menu](http://puu.sh/hGEqV/e64fd4ac59.png).
10. **Navigate to your Core Engine download and enter [the assets folder](http://puu.sh/hGGNR/336f30d29e.png)**. In there, paste your game's JAR file. The folder should now look similar to [this]. After is has been pasted, [rename the jar file](http://puu.sh/hGGQX/463aa530a0.png) to ['game'](http://puu.sh/hGGRY/945c25340d.png).
11. **Next, open the [file named 'init'](http://puu.sh/hGGSB/a7abb6fafd.png) [with Notepad](http://puu.sh/hGGTa/9eea9d6bd0.png).** Change the only line in it [from 'Python'](http://puu.sh/hGGTB/e43b5a6e23.png) to the name of your package plus the name of your Game class (excluding the .Java), [as shown here](http://puu.sh/hGGV5/c7c4a7aee8.png).
12. Finally, go to the Core Engine and [run the RunWindows file](http://puu.sh/hGGW2/215c7cb2ad.png). Your game is now running!

Note: If the game is fullscreen and you have no keys bound, press Alt+F4 to force exit the game. If that does not work, try Alt+Tab and right-clicking on the engine in the Taskbar, and selecting 'Close Window'.

### Java for Modding

After you have finished setting up the development environment, visit the [[Java Plugins]] page.

# Using Python

Python has a very simple setup process. All that is required is that the [Core Engine](http://epictaco.github.io/WrathEngine/WrathEngine-redist.zip) is downloaded. Even the Python software isn't required or used in this process. Simply pick your favorite text editor, write a Python script and drop it into the 'etc/scripts/autoexec' folder.

For more information on using Python with this engine, refer to the [[Python Scripting]] page.

# Using another scripting language

**WARNING:** While I do encourage modification and addition to my engine, I can do very little in this area as far as support goes. I will help you with anything involving the engine's code, anything included with the engine or answer questions on the structure of the engine because that is what my knowledge is limited to. I have not worked with any other scripting languages in the Java environment and will not attempt to do so until the engine becomes more developed. As I said, I may not be able to help you, but [Google](http://www.google.com) certainly can! You must know what you are doing in both the Java and your scripting language's environment to be able to do this!

First, you must make or find an extension of the [ScriptManager class](http://epictaco.github.io/WrathEngine/javadoc/wrath/common/scripts/ScriptManager.html) that corresponds to the scripting language you are attempting to use. In order to register correctly with the Java environment, the extension must be a .JAR. After the ScriptManager is loaded, it should automatically read, compile and execute all scripts in the '/etc/scripts/autoexec' (or otherwise user-configured) directory!

Note: While programming your custom script manager, do your very best to set a global variable named 'parentObject' assigned to the object that extends the [Game class](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/Game.html) in the scripting language's environment.

Example: [PythonScriptManager.java](https://github.com/EpicTaco/WrathEngine/blob/master/src/wrath/common/scripts/PythonScriptManager.java)