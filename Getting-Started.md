## How does (name here) actually work ?

Well, it's really simple. All you have to do is create an instance of a MiniGameCore, and then add the features you want. The list of different features is present in the Welcome page.
Here is an example of how you can create a part of your mini game :

`public class GameCreator {`

    `public void init() {`

        `MiniGameCore core = new MiniGameCore();`
        `TeamManager tManager = new TeamManager(core);`
        `manager.addAsFeature();`

        `// TODO : complete the example with the teams`
    `}`
`}`
