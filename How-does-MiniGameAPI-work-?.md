If you understand what StandardFeature, SubFeature, PolyvalentFeature and MultiLinkable are, you basically understand how MiniGameAPI works.

***
Here is an explanation of what they are : 

### StandardFeature 

In the mini games, there are mechanics that you see all the time. Systems to use teams, Division of the mini game in steps (e.g "Waiting", "Playing", "End"), A Content that manages join / exit actions, all of thems are always almost the same in all mini games. Here comes the idea of StandartFeature.

A StandardFeature is an object that represents one of these mechanics. For example, you can create a `TeamManager` (which is a StandardFeature) in order to manage teams. Or maybe a GameDivision, object that manage game steps. There can **only be one StandardFeature by type**, so you cannot instantiate 2 `TeamManager` for example.

A StandardFeature can also contains SubFeatures, their utility will be explained below

### SubFeature

A SubFeature cannot be added as a feature in the core, obviously because it is not a StandardFeature, it is not independent. It only adds precise content in the define StandardFeature. The method `link(MultiLinkableFeature optional)` **must** be called to add the SubFeature into the StandardFeature. 

In this case (A SubFeature added in a StandardFeature), the parameter in the `link` method will **always** be set to null, but we will see other different cases later.

As an example, let's look at `TeamChat` (which is a SubFeature of TeamManager). Obviously, you cannot add a TeamChat as a feature in the core independently, if no team is created it doesn't make sense. So, by default a TeamManager doesn't manage the chat, but you can add this SubFeature by calling the `link` method in the TeamChat instance.

### PolyvalentFeature

A PolyvalentFeature is an object that can be a StandardFeature (in this case you have to call `addAsFeature()`) **or** 
a SubFeature (in this case you have to call the `link` method.
Let's see an example of a PolyvalentFeature : JoinLeaveManager. This PolyvalentFeature allows you to manage the entrances and exits of the players.

You could be interested in two options : 

1. You want to manage the entrances / exit in a uniform way. Whatever can happens, if a player join the server an action `x` will be executed, and if a player leaves an action `y` will be executed. In this case you want to use a StandardFeature and add it as a feature in the MiniGameCore

2. You want to manage the entrances / exit **depending of the state of the game**. In this case, JoinLeaveManager can be used as a SubFeature, directly linked to GameDivision (GameDivision is a StandardFeature that create states in your games, e.g "Waiting", "Playing", "End"). Why ? Simply because the join and exit actions will depend of the state of the game. The API know that JoinLeaveManager can be linked to GameDivision, so everything is going to be done automatically. To see a complete example, see the [examples](https://github.com/lolilolulolilol/MiniGameAPI/wiki/Create-your-project)

### MultiLinkable

Well, MultiLinkable is probably the most difficult term to understand. As we saw above, we can easily link a SubFeature to a StandardFeature. But in some cases, we may also need to link a SubFeature to an object that isn't a StandardFeature (a MultiLinkable as we will see below).

Let's look at an example to understand better this concept : 

We create a `TeamManager` that contains `Team`s. And in a specific team, we want to add a SubFeature called `TeamOption`. Although, `Team` is not a StandardFeature but a MultiLinkable. You may wonder why is not Team a SubFeature, for the answer check `To not mix up` below. So, we cannot link directly this SubFeature to the Feature Team, because there are many teams, this is why we have to precise which Team, by completing the parameter in the method `link(MultiLinkable)`. Again, see the [examples](https://github.com/lolilolulolilol/MiniGameAPI/wiki/Create-your-project) for further information

## To not mix up
Here is the common mistakes you could do : 

* `Team` is not a SubFeature. Why ? Because if it was, the concept of Features wouldn't be respected. In fact, the purpose of a Feature is to be **optional**. You add a Feature only if you want. Although, if you create a `TeamManager` you have to create Teams, it's not optional anymore otherwise it wouldn't make any sense to have a TeamManager without teams. And the inverse is the same. You can not create a `Team` without a `TeamManager`. This is why Team is not a Feature (So it's not a SubFeature). This explains why the interface is named `MultiLinkable` and not `MultiSubFeature` as well.

* `StateChangeAction` is not a SubFeature, for exactly the same reasons as `Team`

* `Respawn` **is** a SubFeature. We can say that a RespawnManager doesn't make any sense without some Respawns, but a Respawn doesn't really belong to a RespawnManager, except if RespawnManager is used as a StandardFeature (It is a PolyvalentFeature). In fact, a Respawn can be linked to a StateChangeAction.

* `ItemActionnable`, `JoinLeaveAction` and `RespawnAction` are **neither Features nor MultiLinkable**. They are just interfaces that you implement when you link `ItemInteraction`, `JoinLeaveManager` or `RespawnManager` and then add a specific `StateChangeAction`. This example can help : 

``` 
public class PlayingStateExample implements StateChangeAction, ItemActionnable {

	private List<CustomItem> items;
	
	public PlayingStateExample(MiniGameCore core) {
		
		this.items = new ArrayList<CustomItem>();
		createItem();
	}
	
	private void createItem() {
		
		ItemStack endItem = new ItemStack(Material.NETHER_STAR);
		
		new CustomItem(core, endItem, (Action) null) {
			
			@Override
			public void execute(PlayerInteractEvent event) {
                           // Actions to do
			}

                // "this" refers to the StateChangeExample
		}.link(this);
	}

	@Override
	public void executeWhenSet() {

		System.out.println("The State has changed !");
	}

	@Override
	public List<CustomItem> getItems() {
		return items;
	}
}
```
These interfaces are just used to say "I have actions to execute that are linked to my StateChangeAction". If the ItemInteraction (in this example) is correctly linked, the program will automatically prepare the interactions with the defined items if the State is enabled. In other terms, as soon as PlayingStateExample is enabled, if a click occurs with a nether star, `execute(PlayerInteractEvent)` will be called