A Command can have a permission to specify which player can use it. By default, a command does not have a permission.

There are 3 permission modes available: AUTO, MANUAL and INHERIT (default). The INHERIT mode specifies that a subcommand should inherits its mode from its parent.

## Auto mode

Commands in auto mode will have a permission set to the command name. The permission will be a child permission of the parent command. For example:
```java
@Command(permission = @Perm(mode = Perm.Mode.AUTO))
class MoneyCommand extends CommandContext {

    @Command // Inherit permission mode by default
    void give() {
    }
}
```
- `/money` will have the permission `money`
- `/money give` will have the permission `money.give`

The permission value can be overridden with `@Perm(value = "myPermission", mode = Perm.Mode.AUTO).

## Manual mode

Commands in manual mode have explicitly set permission. The permission will be a child permission of the parent command, unless it is an absolute permission. For example:
```java
@Command(permission = @Perm(mode = Perm.Mode.MANUAL, value = "money"))
class MoneyCommand extends CommandContext {

    @Command // Inherit permission mode by default
    void give() {
    }

    @Command(permission = @Perm(absolute = true, value = "foo"))
    void foo() {
    }
}
```
- `/money` will have the permission `money`
- `/money give` will have the permission `money` as no permission is set. If a value were set, then the permission would be `money.{value}`
- `/money foo` will have the permission `foo`.

# Permission checks

Permissions are recursive. For example, let's consider a command with permission "a.b". To check if a player can use the command, the following permissions will be tested on the player until one is set (to either true or false):
- "a.b"
- "a.*"
- "a"
- false

Child permissions have precedence over their parent. Examples: 
- `a: false, a.b: true` the player can use `/a b` but not `/a`
- `a: true, a.*: false, a.b: true` the player can use `/a` but not its subcommands, except `/a b`

