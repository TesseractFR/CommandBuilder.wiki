# Defining an argument

There are two ways to create an argument. You can either instantiate a `CommandArgument` and use its builder methods, or create a new class extending CommandArgument, and then either use the builder methods or the annotations.  
Directly instantiating a CommandArgument can be simpler, but isn't compatible with annotation-based commands. Moreover, creating a new class allows you to reuse arguments across several commands.

## Using the builder
```java
new CommandArgument("myArg", Integer.class)
                  // Parser
                  .supplier((input, env) -> Integer.parseInt(input))
                  .error(NumberFormatException.class, "This number is not valid")
                  .tabCompletion((sender, env) -> List.of("1", "2", "3");

// Or, using a class
class MyArgument extends CommandArgument {
    MyArgument(String name) {
        super(name);
        supplier((input, env) -> Integer.parseInt(input));
        error(NumberFormatException.class, "This number is not valid");
        tabCompletion((sender, env) -> List.of("1", "2", "3");
    }
}
```

## Using annotations
```java
public class MyArgument extends CommandArgument {
    public MyArgument(final String name)
    {
        super(name);
    }

    @Parser
    Integer parse(String input)
    {
        return Integer.parseInt(input);
    }

    @ErrorHandler(NumberFormatException.class)
    String onError()
    {
        return "Invalid number";
    }

    @TabCompleter
    List<String> tabCompletion(CommandSender sender, CommandEnvironment environment)
    {
        return List.of("1", "2", "3");
    }
}
In the same manner of `@CommandBody`, methods annotated with `@Parser` and `@TabCompleter` allow for injecting the CommandEnvironment, CommandSender, Player for player only commands, and env variables with `@Env`
