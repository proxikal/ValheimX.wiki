# ValheimX Table of Contents
> Learn how to create a mod with no coding required!  
  
| Link  | Information  |
| :--:  | :--:  |
| [Starting your first Project](https://github.com/proxikal/ValheimX/wiki/About)  | Learn how to start your first mod.  |
| [Adding Features & More](https://github.com/proxikal/ValheimX/wiki/FirstMod)  | Learn how to add features and services to your mod.  |
| [Smelter Recipes](https://github.com/proxikal/ValheimX/wiki/Smelter)  | Learn how to add\remove smelter recipes!  |
| [Trader Items & System](https://github.com/proxikal/ValheimX/wiki/Trader)  | Learn how to add\remove Trader items & more!  |
| [Chat Bot](https://github.com/proxikal/ValheimX/wiki/Chat)  | Learn how to use the Chat Bot System.  |
| [Auto Pickup Helper](https://github.com/proxikal/ValheimX/wiki/AutoPickup)  | Learn how to use the Auto Pickup System.  |
  
  
# ValheimX Developer Section
> Learn how to create Features and Plugins in this section.  
  
| Link  | Information  |
| :--:  | :--:  |
| [Creating Features](https://github.com/proxikal/ValheimX/wiki/CreateFeature)  | Learn how to create your own feature.  |
| [VXFramework](https://github.com/proxikal/ValheimX/wiki/VXFramework)  | Learn how to write a plugin for ValheimX with the Built in Framework.  |
| [Code Snippets](https://github.com/proxikal/ValheimX/wiki/Snippets)  | Create and Manage Code snippets for Chat Bot, Features and Actions  |
  
  
## Dependencies & their differences.
> This section is for developers.  
  
There are two different points in ValheimX for **Dependencies** and ValheimX takes them very seriously.  
Messing up a dependency will mean ValheimX will not run properly or at all. So make sure to learn  
the difference between **Feature & Plugin** Dependencies.  

Depending on what you're building is to know where you need to put any special dependencies  
your feature or plugin may use. Let's go over the two different types of dependencies 

## Runtime Dependencies.
This means Plugins Dependencies, All plugins are initiated when you open ValheimX.  
That means all of your special plugin Dependencies need to be initiated  
when ValheimX opens up. All of these dependencies are placed in  
`ValheimX/Managed/core/libs/`  
  
## Compiling Dependencies.
This is your Features. ValheimX has no connection to any of these dependencies  
these will be appended directly to the users mod when Compiling.  
All of these dependencies are placed in `ValheimX/Managed/references/` and DO NOT affect Runtime.  

