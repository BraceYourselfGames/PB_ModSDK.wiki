Custom libraries is an extremely powerful tool that can facilitate nearly any modification to Phantom Brigade. The game is powered by Unity/C# and reads IL (interpreted language) at runtime. The IL code is modifiable at runtime, which means that it's possible to patch game logic and execute new code from mods. This tutorial will cover the full process of creating a library mod, from setting up the project to building and exporting your mod. 

The tutorial will additionally cover setting up a Git repository for your code. Any code project can benefit from version control, but a public repository also a mandatory requirement for any downloadable code mod under the [Modding Guidelines](https://wiki.braceyourselfgames.com/en/PhantomBrigade/Modding/ModGuidelines).

We strongly recommend reading through the following articles before you begin:
- [[Mod projects|Mod-projects]]
- [Basics](https://harmony.pardeike.net/articles/basics.html) and [Patching](https://harmony.pardeike.net/articles/patching.html) articles from the Harmony documentation
- If you're new to C# or haven't interacted with the Reflection feature before, check out [Introduction to Reflection](https://dotnetcademy.net/Learn/4/Pages/1)

You'll need an IDE software capable of creating and compiling solutions that are `.NET 4.7.2 Class Libraries`. We strongly recommend using [JetBrains Rider](https://www.jetbrains.com/rider/) (even if you're familiar with other IDEs). It's free for non-commercial use and features a built-in decompiler letting you explore C#/IL code in the Unity and Phantom Brigade assemblies, which is essential when developing mods.