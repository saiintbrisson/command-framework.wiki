The three important classes introduced by this framework are: [CommandFrame](https://github.com/SaiintBrisson/command-framework/blob/master/shared/src/main/java/me/saiintbrisson/minecraft/command/CommandFrame.java), [Command](https://github.com/SaiintBrisson/command-framework/blob/master/shared/src/main/java/me/saiintbrisson/minecraft/command/annotation/Command.java), and [Context](https://github.com/SaiintBrisson/command-framework/blob/master/shared/src/main/java/me/saiintbrisson/minecraft/command/command/Context.java).

### CommandFrame

This class has a different implementation for each platform supported, we will work with [BukkitFrame](https://github.com/SaiintBrisson/command-framework/blob/master/bukkit/src/main/java/me/saiintbrisson/bukkit/command/BukkitFrame.java) for now.

CommandFrame is our main class, it's used to **register your commands, completers, and adapters**. There are many other functionalities such as setting the executor to be used in async commands and creating your own [custom messages](https://github.com/SaiintBrisson/command-framework/wiki/Custom-messages).

#### Creating a CommandFrame:
```java
BukkitFrame frame = new BukkitFrame(plugin);
```