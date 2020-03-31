## Starting to code
Now that you should perfectly know the concepts of the MiniGameAPI, let's have a look at how you start a project

* You have to set up your project as a normal plugin, by extending your main class to JavaPlugin and overriding `onEnable()` method

* Wherever you need, create an instance of MiniGameCore using the default constructor

* If you want to add a feature, just instanciate it and add it in the MiniGameCore by calling `addAsFeature()`

* If you want to add sub features, make sure that you add the parent feature in the core before linking the sub feature

Here is a simple example of how you can create your project : 

```java
public class MiniGameMain extends JavaPlugin {
    
    @Override
    public void onEnable() {
        
        MiniGameCore core = new MiniGameCore();
        TeamManager tManager = new TeamManager(core);
        tManager.addAsFeature();

        tManager.addNewTeam(new Team("Red team", ChatColor.RED, core));
    }
}
```

* We created a MiniGameCore in the `onEnable()` (It can be created anywhere)
* We added the StandartFeature TeamManager as a feature
* We added a new Team in the TeamManager (Remember, `Team` is **not** a feature)

***
The parameter in the method `link` is in fact an optional MultiLinkable. The parameter can be set to a MultiLinkable in case the sub feature's parent is not a StandardFeature. See [How does the API work](https://github.com/lolilolulolilol/MiniGameAPI/wiki/How-does-MIniGameAPI-work-%3F) for further information. In our example, the team's parent feature is a StandardFeature, so we set the param to null
***

Let's now take an example using multi sub featuring, in other words an example that contains a sub feature's parent which is not a StandardFeature

```java
public class MiniGameMain extends JavaPlugin {
    
    @Override
    public void onEnable() {
        
        // instance of the MiniGameCore
	MiniGameCore core = new MiniGameCore();
		
	// creation of the StandardFeature
	TeamManager tManager = new TeamManager(core);
	// Adding as feature
	tManager.addAsFeature();

	// Creating a Team (note : Team implements MultiLinkable, it is NOT a feature)
	Team reds = new Team("Red team", ChatColor.RED, core);

	// TeamOption is the SubFeature of Team, we have a multi sub feature architecture
	new TeamOption(this, core) {

		@Override
		public void manageFriendlyFire(EntityDamageByEntityEvent event) {

			((Player) event).getPlayer().sendMessage("A Team mate punched you");
		}
	}.link(reds);
		
	tManager.addNewTeam(reds);
    }
}
```