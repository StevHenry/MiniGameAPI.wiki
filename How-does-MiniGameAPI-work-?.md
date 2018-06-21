If you understand what StandardFearue, SubFeature, PolyvalentFeature and MultiLinkableFeature are, you basically understand how MiniGameAPI works.

***
Here is an explanation of what they are : 

### StandardFeature 

A StandardFeature is a content that you instantiate then add as a feature in the MiniGameCore instance. For example, you can create a `TeamManager` (which is a StandardFeature) in order to manage teams

A StandardFeature can also contains SubFeatures, their utility will be explained below

### SubFeature

A SubFeature cannot be added as a feature in the core, obviously because it is not a StandardFeature. It only adds precise content in the define Feature. The method `link(MultiLinkableFeature optional)` **must** be called to add the SubFeature into the StandardFeature. 

In this case (A SubFeature added in a StandardFeature), the parameter in the `link` method will **always** be set to null.

As an example, let's look at `TeamChat` (which is a SubFeature of TeamManager). Obviously, you cannot add a TeamChat as a feature in the core independently, if no team is created it doesn't make sense. So, by default a TeamManager doesn't manage the chat, but you can add this SubFeature by calling the `link` method in the TeamChat instance.

###PolyvalentFeature

A PolyvalentFeature is an object that can be a StandardFeature (in this case you have to call `addAsFeature()`) **or** 
a SubFeature (in this case you have to call the `link` method.
Let's see an example of a PolyvalentFeature : JoinLeaveManager. This PolyvalentFeature allows you to manage the entrances and exits of the players.

You could be interested in two options : 

1. You want to manage the entrances / exit in a uniform way. Whatever can happens, if a player join the server an action `x` will be executed, and if a player leaves an action `y` will be executed. In this case you want to use a StandardFeature and add it as a feature in the MiniGameCore

2. You want to manage the entrances / exit **depending of the state of the game**. In this case, JoinLeaveManager can be used as a SubFeature, directly linked to GameDivision (GameDivision is a StandardFeature that create states in your games, e.g "Waiting", "Playing", "End"). Why ? Simply because the join and exit actions will depend of the state of the game. The API know that JoinLeaveManager can be linked to GameDivision, so everything is going to be done automatically. To know how to finish this example, see the [examples](https://github.com/lolilolulolilol/MiniGameAPI/wiki/How-does-MiniGameAPI-work-%3F)
