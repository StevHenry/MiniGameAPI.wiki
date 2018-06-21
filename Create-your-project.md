## Starting coding
Now that you perfectly know how to use the MiniGameAPI, let's look at how you start a project

* You have to set up your project as a normal plugin, by extending your main class to JavaPlugin and overriding `onEnable()` method

* Wherever you need, create an instance of MiniGameCore using the default constructor

* If you want to add a feature, just instanciate it and add it in the MiniGameCore by calling `addAsFeature()`

* If you want to add sub features, make sure that you add the parent feature in the core before linking the sub feature

Here is a simple example of what you can create your project :