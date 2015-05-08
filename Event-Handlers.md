# Table of Contents

* [Client Event Handlers](https://github.com/EpicTaco/WrathEngine/wiki/Event-Handlers#client-event-handlers)
* [Common Event Handlers](https://github.com/EpicTaco/WrathEngine/wiki/Event-Handlers#common-event-handlers)
* [Implementing Event Handlers](https://github.com/EpicTaco/WrathEngine/wiki/Event-Handlers#implementing-event-handlers)
* [--->In Java](https://github.com/EpicTaco/WrathEngine/wiki/Event-Handlers#in-java)
* [--->In Python](https://github.com/EpicTaco/WrathEngine/wiki/Event-Handlers#in-python)
* [Structure](https://github.com/EpicTaco/WrathEngine/wiki/Event-Handlers#structure)

# Client Event Handlers

Here is a list of Event Handlers exclusively for the Game Client:
* [GameEventHandler](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/events/GameEventHandler.html)
This handler is used to receive general events regarding the client, such as when the game opens and closes. This also handles all window events.
[Source](https://github.com/EpicTaco/WrathEngine/blob/master/src/wrath/client/events/GameEventHandler.java)
* [InputEventHandler](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/events/InputEventHandler.html)
This handler is used to receive general events regarding client input, such as when the cursor is moved. This is not, however, how to bind a key. For information on Input handling, visit the [[Input]] page.
[Source](https://github.com/EpicTaco/WrathEngine/blob/master/src/wrath/client/events/InputEventHandler.java)
* [PlayerEventHandler](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/events/PlayerEventHandler.html)
This handler is not yet developed, but it will be used to receive general events regarding [[The Player]].
[Source](https://github.com/EpicTaco/WrathEngine/blob/master/src/wrath/client/events/PlayerEventHandler.java)

All of these handlers correspond to the [Game EventManager class](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/Game.EventManager.html), which is retrieved with the [getEventManager() method](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/Game.html#getEventManager--) in the [Game class](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/Game.html).

# Common Event Handlers

Here is a list of handlers that can be used for any application (Including outside the engine!):
* [SchedulerEventHandler](http://epictaco.github.io/WrathEngine/javadoc/wrath/common/scheduler/SchedulerEventHandler.html)
This handler is used to receive events regarding [[The Scheduler]], such as when a task is executed. This handler corresponds to the [Scheduler class](http://epictaco.github.io/WrathEngine/javadoc/wrath/common/scheduler/Scheduler.html).
[Source](https://github.com/EpicTaco/WrathEngine/blob/master/src/wrath/common/scheduler/SchedulerEventHandler.java)
* [ScriptEventHandler](http://epictaco.github.io/WrathEngine/javadoc/wrath/common/scripts/ScriptEventHandler.html)
This handler is used to receive events regarding [[Scripting]], such as when a script is loaded, or when a script is executed. This handler corresponds to the [ScriptManager class](http://epictaco.github.io/WrathEngine/javadoc/wrath/common/scripts/ScriptManager.html).
[Source](https://github.com/EpicTaco/WrathEngine/blob/master/src/wrath/common/scripts/ScriptEventHandler.java)
* [WorldEventHandler](http://epictaco.github.io/WrathEngine/javadoc/wrath/common/world/WorldEventHandler.html)
This handler is not yet developed, but will be used to receive general [[World]] events, such as entities spawning in. This handler corresponds to the [World class](http://epictaco.github.io/WrathEngine/javadoc/wrath/common/world/World.html).
[Source](https://github.com/EpicTaco/WrathEngine/blob/master/src/wrath/common/world/WorldEventHandler.java)

# Implementing Event Handlers

Implementing event handlers is quite easy. The first step would be to make an object that implements/extends an Event Handler (which are all listed above) and implement all methods in the interface. Next, simply add the handler object to the list of listeners in the implementation class (which is mentioned in the JavaDocs linked above).

### In Java

For this example, we will be using the [GameEventHandler](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/events/GameEventHandler.html)([Source](https://github.com/EpicTaco/WrathEngine/blob/master/src/wrath/client/events/GameEventHandler.java))

In Java, you must simply implement the Event Handler interface into your class, as demonstrated below:
> public class MyEventHandlerClass implements GameEventHandler {

Next, implement all of the methods defined in the interface. They do not *need* to do anything, but they **must** be present. This is demonstrated in the [CustomGame.java](https://github.com/EpicTaco/WrathEngine/blob/master/src/wrath/test/client/CustomGame.java) file. As you can see in the file, the class is made to respond to the [onGameClose()](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/events/GameEventHandler.html#onGameClose--), [onGameOpen()](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/events/GameEventHandler.html#onGameOpen--) and [onWindowOpen()](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/events/GameEventHandler.html#onWindowOpen--) events, but does not respond to the [onResolutionChange(int, int, int, int)](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/events/GameEventHandler.html#onResolutionChange-int-int-int-int-) and [onTick()](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/events/GameEventHandler.html#onTick--) events. This is perfectly acceptable!

After your Event-handling class is written, we must now add an instance of it to the appropriate list of handlers so your handler can receive events from the engine! For all [Client Event Handlers](https://github.com/EpicTaco/WrathEngine/wiki/Event-Handlers#client-event-handlers), this method can be found in the [Game Event Manager](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/Game.EventManager.html), accessible using the [getEventManager() method](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/Game.html#getEventManager--) from [[The Game Class]]. Your handler can be added in either of two ways. The method used in the [CustomGame.java](https://github.com/EpicTaco/WrathEngine/blob/master/src/wrath/test/client/CustomGame.java) file is adding an instance of the event handler (which happened to be the CustomGame instance itself) in the constructor, [as shown here](https://github.com/EpicTaco/WrathEngine/blob/master/src/wrath/test/client/CustomGame.java#L53). The second possible method is by retrieving the "Parent Object" from the [[Java Plugins]] API (if this class is running as a plugin) and calling the aforementioned method through that, as demonstrated below: 
>Game game = ((Game) getPluginManager().getParentObject());

>game.getEventManager().addGameEventHandler(new MyEventHandlerClass());

If you implemented an Event Handler from the [Common Event Handlers](https://github.com/EpicTaco/WrathEngine/wiki/Event-Handlers#common-event-handlers), then the 'addHandler' method would be found with the object itself. For example, the [ScriptEventHandler](http://epictaco.github.io/WrathEngine/javadoc/wrath/common/scripts/ScriptEventHandler.html) would pair with the [ScriptManager class](http://epictaco.github.io/WrathEngine/javadoc/wrath/common/scripts/ScriptManager.html#addScriptEventHandler-wrath.common.scripts.ScriptEventHandler-). An good example would be with [[The Scheduler]]. To add a [SchedulerEventHandler](http://epictaco.github.io/WrathEngine/javadoc/wrath/common/scheduler/SchedulerEventHandler.html) to the game's [Scheduler](http://epictaco.github.io/WrathEngine/javadoc/wrath/common/scheduler/Scheduler.html), simply invoke the [addSchedulerEventHandler(SchedulerEventHandler) method](http://epictaco.github.io/WrathEngine/javadoc/wrath/common/scheduler/Scheduler.html#addSchedulerEventHandler-wrath.common.scheduler.SchedulerEventHandler-) in the [Scheduler class](http://epictaco.github.io/WrathEngine/javadoc/wrath/common/scheduler/Scheduler.html). The scheduler can be obtained from the [Game object](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/Game.html) as demonstrated below:
>Game game = ((Game) getPluginManager().getParentObject());

>game.getScheduler().addSchedulerEventHandler(new MySchedulerEventHandlerClass());

After you have completed this, you are done! When the described events are executed, your Event Handler will execute the code you set for it!

Example: [CustomGame.java](https://github.com/EpicTaco/WrathEngine/blob/master/src/wrath/test/client/CustomGame.java)

### In Python

If you have not yet *at least* started to read the [[Python Scripting]] page, I would **HIGHLY** recommend that you do so.

For this example, we will be using the [GameEventHandler](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/events/GameEventHandler.html)([Source](https://github.com/EpicTaco/WrathEngine/blob/master/src/wrath/client/events/GameEventHandler.java))

In Python, you must first import the Event Handler you wish to implement, which is shown on the [[Python Scripting]] page. In this case, we will be importing the [GameEventHandler](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/events/GameEventHandler.html), as demonstrated below:
> from wrath.client.events import GameEventHandler

Next, we must create a class that extends the handler and implement all of the methods in it. These methods can be found on the handler's [JavaDoc](http://epictaco.github.io/WrathEngine/javadoc/index.html).
> class MyEventHandler(GameEventHandler):

Next, implement all of the methods defined in the interface. They do not *need* to do anything, but they **must** be present. This is demonstrated in the [initscript.py](https://github.com/EpicTaco/WrathEngine/blob/master/assets/initscript.py) file. As you can see in the file, the class is made to respond to the [onGameClose()](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/events/GameEventHandler.html#onGameClose--), [onGameOpen()](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/events/GameEventHandler.html#onGameOpen--), [onResolutionChange(int, int, int, int)](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/events/GameEventHandler.html#onResolutionChange-int-int-int-int-) and [onWindowOpen()](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/events/GameEventHandler.html#onWindowOpen--) events, but does not respond to the [onTick()](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/events/GameEventHandler.html#onTick--) event. This is perfectly acceptable!

After your Event-handling class is written, we must now add an instance of it to the appropriate list of handlers so your handler can receive events from the engine! For all [Client Event Handlers](https://github.com/EpicTaco/WrathEngine/wiki/Event-Handlers#client-event-handlers), this method can be found in the [Game Event Manager](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/Game.EventManager.html), accessible using the [getEventManager() method](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/Game.html#getEventManager--) from [[The Game Class]]. Your handler can be added in either of two ways. The method used in the [initscript.py](https://github.com/EpicTaco/WrathEngine/blob/master/assets/initscript.py) file is adding an instance of the event handler in the constructor, [as shown here](https://github.com/EpicTaco/WrathEngine/blob/master/assets/initscript.py#L54). The second possible method is by retrieving the "parentObject" from the [[Scripting]] API and calling the aforementioned method through that, as demonstrated below: 
>parentObject.getEventManager().addGameEventHandler(MyEventHandler())

If you implemented an Event Handler from the [Common Event Handlers](https://github.com/EpicTaco/WrathEngine/wiki/Event-Handlers#common-event-handlers), then the 'addHandler' method would be found with the object itself. For example, the [ScriptEventHandler](http://epictaco.github.io/WrathEngine/javadoc/wrath/common/scripts/ScriptEventHandler.html) would pair with the [ScriptManager class](http://epictaco.github.io/WrathEngine/javadoc/wrath/common/scripts/ScriptManager.html#addScriptEventHandler-wrath.common.scripts.ScriptEventHandler-). An good example would be with [[The Scheduler]]. To add a [SchedulerEventHandler](http://epictaco.github.io/WrathEngine/javadoc/wrath/common/scheduler/SchedulerEventHandler.html) to the game's [Scheduler](http://epictaco.github.io/WrathEngine/javadoc/wrath/common/scheduler/Scheduler.html), simply invoke the [addSchedulerEventHandler(SchedulerEventHandler) method](http://epictaco.github.io/WrathEngine/javadoc/wrath/common/scheduler/Scheduler.html#addSchedulerEventHandler-wrath.common.scheduler.SchedulerEventHandler-) in the [Scheduler class](http://epictaco.github.io/WrathEngine/javadoc/wrath/common/scheduler/Scheduler.html). The scheduler can be obtained from the [Game object](http://epictaco.github.io/WrathEngine/javadoc/wrath/client/Game.html)(in this case the parentObject) as demonstrated below:
>parentObject.getScheduler().addSchedulerEventHandler(MySchedulerEventHandler())

After you have completed this, you are done! When the described events are executed, your Event Handler will execute the code you set for it!

Example: [initscript.py](https://github.com/EpicTaco/WrathEngine/blob/master/assets/initscript.py)

# Structure

This information is not necessary to implement Event Handlers, but is simply here to explain how the even system works for those who are curious. The Event System starts with the actual implementation of the Event Handlers (for example InputHandler for InputEventHandler, or Game for GameEventHandler). When a described event occurs, the "Root Event Handler" is called [(for example in the Game class)](https://github.com/EpicTaco/WrathEngine/blob/master/src/wrath/client/Game.java#L617) and that handler then goes on to iterate through all of the registered handlers, where the user-written code is then executed.