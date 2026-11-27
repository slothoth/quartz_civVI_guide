Javascript is the programming language used to manipulate the User Interface of the game. There are a lot functions available in Javascript that a programmer can use to achieve their goals, if they want to change a given UI element, or add a new one. Unlike Civ VI, a lot of Javascript functions can affect the game state. It can also be used to make procedurally generated maps.

If you already have experience with programming languages, a good guide to Javascript specific quirks and syntax is here:
> https://learnxinyminutes.com/javascript/

## Context
There are 3, possibly 4 Javascript contexts. Theres the regular UI context which modders have easy access to, theres a Firetuner context which is an expanded version of the UI context ( I think), theres the mapbuilder context, which adds additional stuff to adjust the terrain, resources, biomes. Lastly, theres the age transition context, which is used at the start of a new age. TODO: provide globals.d.ts for each base UI context, and then diff on the other contexts.

# Implementation
TODO give a JS example.
When you add a Javascript file, normally through UIScripts:
```xml
<ActionGroup id="my-cool-ui" scope="game" criteria="always">  
    <Properties>  
       <LoadOrder>10</LoadOrder>  
    </Properties>  
    <Actions>  
       <UIScripts>  
          <Item>my-cool-script.js</Item>  
       </UIScripts>  
    </Actions>  
</ActionGroup>
```
 it will read your file and execute it on loading into a game. Often, you want your javascript run  after that, or even re-run. This is where functions come in, and Engine events. A function runs some code you defined, often using input values when its called. And engine events are basically signals that the game engine sends that you can plug your function to listen to. So anytime it sends a specific signal, like LocalPlayerTurnStarted, your function could be wired to listen to it, and run when it sees that. Heres an example using DiplomacyDeclareWar:
```js
function my_cool_function(){
console.error('oh no!')
}
engine.on("DiplomacyDeclareWar", my_cool_function);
```

# Imports
You can import functions and variables from other files, both from the base game and from your own mod. An import looks like this: 
```js
import LeaderModelManager from '../diplomacy/leader-model-manager.js';
```
An important note when looking at base game files, is they will use relative imports. This is available to them because of the file system. That code snippet is from `base-standard/ui/diplomacy-actions/panel-other-diplomacy.js`, and the import is from `base-standard/ui/diplomacy/diplomacy-manager.js`. What the `../` means in the import is, go up a folder. So go up from the diplomacy-actions folder to the UI folder, and then it can navigate to that file. Unfortunately from a mod context, its a whole different file system, so we use the full import:
```js
import LeaderModelManager from '/base-standard/ui/diplomacy/diplomacy-manager.js';
```
AN IMPORTANT NOTE: if you write a bad import that would fail, your file will not run! Even if you put your imports below a test logging message like `Console.error('file started')`, that will not show because the JS is smart enough to gather all the imports first.
# Workflow
Programming should be an iterative process, particularly when you are just starting out. It's a huge pain after writing a ton of code,  and seeing that it doesn't work and having to go line-by-line seeing what the problem is. For writing a new piece of code, I would encourage using the [[Firetuner]] console to write each line, confirm you are getting what you expect back, and then proceeding to the next line.

This can become impractical when designing large pieces of code, or ones that rely on information from Events. There is no way to step through JS code running in the game with a debugger, and there is no easy way to emulate the return values in external debuggers. So your best bet is to use print statements to confirm your assumptions about your code:
```js
console.error(Players.get(0), 'Hello World')
```
A line like this will show up in your UI.log:
`object, Hello World`

An additional way to speed up your code writing is to use a code editor with code completion and linting. For this tutorial we will use Sublime, but tools like PyCharm or Visual Studio Code would work well. The appeal of such an editor is that it lets you get Completions, which basically means you can see what functions or values are available in a given object. We can use the globals.d.ts that I have provided to do so. TODO, PICTURE AND LINK TO globals.d.ts. ALSO LINK TUTORIAL FOR SETTING UP Completitions.

![[lua_library_completion.png]]
You can see here the power of code completion. The editor has read the contents of the library file, which defines the return value of objects in the Players table, and so knows what methods are available for that object. Saves a ton of time referring to the base files.