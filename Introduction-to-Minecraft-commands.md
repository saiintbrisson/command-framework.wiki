The three important classes introduced by this framework are: [CommandFrame][CommandFrame], [Command][Command], and [Context][Context].

### CommandFrame

This class has a different implementation for each platform supported, we will work with [BukkitFrame][BukkitFrame] for now.

CommandFrame is our main class, it's used to **register your commands, completers, and adapters**. There are many other functionalities such as setting the executor to be used in async commands and creating your own [custom messages][Custom-messages].

> Creating a CommandFrame:
```java
import me.saiintbrisson.bukkit.command.BukkitFrame;

public class YourPlugin extends JavaPlugin {

    public void onEnable() {
        BukkitFrame frame = new BukkitFrame(plugin); // Creates a BukkitFrame with the default adapters
        
        BukkitFrame frame = new BukkitFrame(plugin, false); // Creates a BukkitFrame without the default adapters
            
        BukkitFrame frame = new BukkitFrame(plugin, adapterMap); // Creates a BukkitFrame with the adapters registered in your AdapterMap
    }

}
```

### Adapters

Adapters are used to convert the received argument string into the type defined in your method. 

The framework has support for all primitive types (and their wrappers) built-in, but this is not enough in most cases, the CommandFrame class provides a way to register custom adapters or overwrite existing ones. You can create a default adapter list with [AdapterMap][AdapterMap].

```java
BukkitFrame frame = new BukkitFrame(plugin);

frame.registerAdapter(Integer.TYPE, argument -> Integer.parseInt(argument) * 2);
frame.registerAdapter(YourObject.class, YourObject::new);
```

[CommandFrame]: https://github.com/SaiintBrisson/command-framework/blob/master/shared/src/main/java/me/saiintbrisson/minecraft/command/CommandFrame.java
[Command]: https://github.com/SaiintBrisson/command-framework/blob/master/shared/src/main/java/me/saiintbrisson/minecraft/command/annotation/Command.java
[Context]: https://github.com/SaiintBrisson/command-framework/blob/master/shared/src/main/java/me/saiintbrisson/minecraft/command/command/Context.java

[BukkitFrame]: https://github.com/SaiintBrisson/command-framework/blob/master/bukkit/src/main/java/me/saiintbrisson/bukkit/command/BukkitFrame.java
[Custom-messages]: https://github.com/SaiintBrisson/command-framework/wiki/Custom-messages

[AdapterMap]: https://github.com/SaiintBrisson/command-framework/blob/master/shared/src/main/java/me/saiintbrisson/minecraft/command/argument/AdapterMap.java