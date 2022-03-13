# Creating the command

Creating a new command is done either by extending the `CommandContext` class and adding the `Command` annotation, or by instantiating a new CommandBuilder.
```java
// Annotation way
@Command(name = "money", description = "Manage your money", permission = "money", playerOnly = true)
public class MoneyCommand extends CommandContext {
}

// Legacy way
CommandBuilder moneyCommand = new CommandBuilder("money");
// Optional settings
moneyCommand.permission("money")
            .playerOnly(true)
            .description("Manage your money");
```

Parameter | required | description
--- | --- | :--
name | false | Name of the command. If not provided, it is derived from the class name by removing any 'Command' suffix and converting the first letter in lowercase (ex: MoneyCommand --> money)
description | false | Description shown in help messages
permission | false | Permission to test before executing the command. Player's who don't have the permission won't see the command in help messages and tab completions, and won't be able to execute it
playerOnly | false | If true, the command can't be executing from the console. False by default

> The annotations are used to provide information about the command you are building. Extending the CommandContext class triggers a scan to build a legacy CommandBuilder from the annotations found in the class.

# Defining behaviors

```java
// Annotation way
@Command(name = "money", description = "Manage your money", permission = "money", playerOnly = true)
public class MoneyCommand extends CommandContext {

    @CommandBody
    void command(CommandEnvironment env) {
        // Do stuff...
        env.getSender().sendMessage("Hello world!");
    }
}

// Legacy way
moneyCommand.command(env -> {
    // Command logic
    env.getSender().sendMessage("Hello world!");
});
```

### About the annotation way
It is possible to add more parameters to the method annotated with `@CommandBody`. For example, you can add a parameter CommandSender (or Player for player-only commands) instead of getting it from the env. CommandEnvironment is itself optional. You can also get values stored in the env with the `@Env` annotation.
```java
@CommandBody
void command(Player player, @Env(key="myVariable") String message)
{
    player.sendMessage(message);
}
```

# CommandEnvironment

When a player performs a command (or when tab completion is used), a new command environment is instantiated. The environment stores informations like the sender of the command and the parsed command arguments that can then be retrieved as env variables with `commandEnvironment.get("myArgName", MyArgClass.class);`  
For more information about arguments, refer to the corresponding page.

# Linking the command with Bukkit

Now that your command is created, you need to give it to Bukkit.

**Annotation way**
```java
moneyCommand = new MoneyCommand(); // CommandContext inherits CommandExecutor and TabCompleter
myPlugin.getCommand("money").setExecutor(moneyCommand);
myPlugin.getCommand("money").setTabCompleter(moneyCommand);
```

**Legacy way**
```java
class MoneyCommand implements CommandExecutor, TabCompleter {
    CommandBuilder builder;

    public MoneyCommand() {
        builder = new CommandBuilder("money");
        // Other settings
    }

    @Override
    public boolean onCommand(@NotNull CommandSender sender, @NotNull Command command, @NotNull String label, String[] args) {
        builder.execute(sender, args);
        return true;
    }

    @Override
    public List<String> onTabComplete(@NotNull CommandSender sender, @NotNull Command command, @NotNull String alias,
                                      @NotNull String[] args)
    {
        return builder.tabComplete(sender, args);
    }
}

moneyCommand = new MoneyCommand();
myPlugin.getCommand("money").setExecutor(moneyCommand);
myPlugin.getCommand("money").setTabCompleter(moneyCommand);

```