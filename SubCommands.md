# SubCommands

Subcommands are used to define different behaviours for a command, whereas arguments are just variables. For example, let's consider a `MoneyCommand` to manage the money of a player. We could have different usages :
- `/money {pseudo}`: See the money of a player
- `/money {pseudo} give {amount}`: Give money to a player
- `/money {pseudo} take {amount}`: Take money from a player
Here, `pseudo` and `amount` are arguments, whereas `give` and `take` are sub commands. We will keep the same example in the rest of this page.

A subcommand can itself have subcommands. This behaviour is recursive, so you can have as many layers as you want.

## Declaring a sub command

### Annotation way
```java

```