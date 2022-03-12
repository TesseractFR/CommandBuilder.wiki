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
```
In the same manner of `@CommandBody`, methods annotated with `@Parser` and `@TabCompleter` allow for injecting the CommandEnvironment, CommandSender, Player for player only commands, and env variables with `@Env`

# Adding the argument to the command

## Using the builder
```java
myCommand.withArg(new MyArgument("argName"));
```

## Using annotations
### On classes
```java
@Command(args = {
    @Argument(name = "argName", clazz = MyArgument.class)
}
class MyCommand extends CommandContext {}
```
Adding an argument on a class with sub commands will require the player to provide the argument for every subcommands.  
For example : `/myCommand argName subCommand1`, `/myCommand argName subCommand2`, ...
### On sub commands
```java
@Command
class MyCommand extends CommandContext {
    @Command(name = "subCommand1")
    void aSubCommand(@Argument(name = "argName", clazz = MyArgument.class) int argValue) {
    }
}
```
Adding an argument on a sub command will require the player to provide the argument for this sub command only.  
For example : `/myCommand subCommand1 argName`

# Depending on other arguments

The command environment is passed to tab completers and parsers/suppliers. Therefore, it is possible to make the parsing of an argument depend on a previous argument
```java
myCommand.withArg(new CountryCommandArgument("country")) // Custom argument class
         .withArg(new CommandArgument("city", City.class)
                  .supplier((cityName, env) -> {
                      City city = env.get("country", Country.class).getCity(cityName);
                      if (city == null)
                          throw new CityNotFoundException();
                      return city;
                  })
                  .error(CityNotFoundException.class, "There is no such city in this country")
                  .tabCompletion((sender, env) -> env.get("country", Country.class).getCities().map(City::getName)));

// Annotation way (in the argument class)
@Parser
City parse(String input, Env(label = "country") Country country)
{
    City city = country.getCity(cityName);
    if (city == null)
        throw new CityNotFoundException();
    return city;
}
```
