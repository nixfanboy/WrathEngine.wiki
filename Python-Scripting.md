# Table of Contents

* [Launching with Python](https://github.com/EpicTaco/WrathEngine/wiki/Python-Scripting#launching-with-python)

# Launching with Python

One of the rather 'cool' features of the Wrath Engine is its ability to launch the game in multiple ways without programming in anything additional. As of right now, only two modes are supported: Launching with a user-defined Java class (More information on that in [[Getting Started]]) or launching with the 'assets/initscript.py' Python script. By Default, the engine is set to launch the game using the 'assets/initscript.py' Python script (located in the assets folder of the engine) as an entry-point. [An example script is provided in the source code](https://github.com/EpicTaco/WrathEngine/blob/master/assets/initscript.py) for this situation. In order to launch in 'Python initscript' mode, ensure that the first line of the 'assets/init' file reads:
> wrath.client.PythonEntryObject

For more information on the initialization of the engine, visit [[Program Initialization]].

Examples:
* [initscript.py](https://github.com/EpicTaco/WrathEngine/blob/master/assets/initscript.py)
* [init file](https://github.com/EpicTaco/WrathEngine/blob/master/assets/init)
