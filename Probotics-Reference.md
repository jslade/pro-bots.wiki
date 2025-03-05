# Probotics Reference

Description of the [[Probotics]] language: syntax, built-in commands, caveats

# Built-in commands

## builtins

Usage: `builtins()`

Returns a list of all of the built-in commands

## collect

Usage: `collect()`

Gather crystals from the current space:
- if there are crystals present
- if the player has sufficient energy

If collection is successful, the return value will be `true`. If collection can't be done (no crystals, or not enough energy), return value will be `false`
 
### What are crystals?

Crystals are good for two things:
- Increasing energy recovery rate
- Giving to others (see `give()`)

As long as the player has non-zero crystal count (see `me.crystals`), the rate at which energy is recovered (while idle) is significantly increased. But crystals are also consumed in the process (acting like fuel), so it's a balance

### Where are crystals?

The lighter the color of a cell in the grid / map, the more crystals it has. Higher crystal count also means faster / easier to collect. Look at `inspect()` to see the crystal count for a given location.

## give

Usage: `give(amount, to_whom)`
- `amount`: integer value of number of crystals
- `to_whom`: string value player name to receive the gift

Give an amount of crystals to another player
- the target player must be immediately in front of the current player, and they most be facing each other (opposite orientation)
- the giving player must have sufficient crystals -- the amount to give, plus a cost (`10`)
- the giving player must also have sufficient energy to do the transfer
- both the giver and receiver must be idle.

If giving can't be done for any reason, the result of the `give()` command will be `false`. If successful, returns `true`.

## inspect

Usage: `inspect(x, y)`
- `x`: integer value of the `x` position (horizontal / column)
- `y`: integer value of the `y` position (vertical / row)

Gives information about the grid cell at a specific location, e.g.:
```go
>>> inspect(0,0)
{'x': 0, 'y': 0, 'crystals': 0, 'probot': None}
```

Usage: `inspect(name)`
- `name`: name of another player to inspect

If used with a player name instead of a location, it will return the result based on where that player is located:
```go
>>> inspect("xyzzy")
{'x': 2, 'y': 5, 'crystals': 553, 'probot': {'name': 'xyzzy', 'state': 'collecting', ... }}
```

## is_idle

Usage: `is_idle()`

Returns true if the current player's `state` (see `me.state`) is `idle`, otherwise `false`.

Essentially the same as `me.state == "idle"`

## me

Usage: `me`

Gives info about the current player / probot

This is a little different in that it is not actually a command (callable), but rather an object with properties

Properties:
- `name`: name of the current player (as seen by others, "display name"). [settable]
- `x`: current `x` position of the player [not settable]
- `y`: current `y` position of the player [not settable]
- `orientation`: current orientation (`N`, `S`, `E`, `W`) of the player [not settable]
- `state`: current operating state of the player [not settable]

## move

Usage:
- `move()`
- `move(dir)`
 
Move one space, if allowed (in bounds, and not currently occupied), and if the player has sufficient energy

By default (no arguments), moves forward, same as:
```go
move("forward")
```

Other options for the `dir` parameter:
- forward
- left
- right
- backward

Note: The `dir` parameter should be a string value, e.g. "forward". For convenience, those string values have also been defined as built-in values:
- `forward := "forward"`
- `left := "left"`
- `right := "right"`
- `backward := "backward"`

That allows writing `move(left)` instead of `move("left")`, which is just more convenient, especially why typing commands in the terminal

## players

Usage: `players()`

Returns a list of all the players. Each item in the list is an object with similar details as can be obtained via `inspect()`


## print

Usage: `print(what)`
- `what` - what to print (any string value)

Print a message to the terminal output. This is only visible to the current player. Very useful for tracking / debugging what's going on during program execution

Example:
```go
>>> print("test")
test

>>> x := me.name
>>> print(x)
xyzzy

>>> print("I am currently at (" + str(me.x) + "," + str(me.y) + ")")
I am currently at (3,4)
```

## say

Usage: `say(what, to_whom)`
- `msg` - the message to send (any string value)
- `to_whom` - the name of the target player to receive the message

Send a message to another player.
- the target player must be immediately in front of the sending player, though it doesn't matter what direction they are facing.
- both the sender and receiver must be currently idle

If the message can be sent, returns true, otherwise false.

If the message is successfully sent, the sending player will receive a `on_said` event callbacks, and the receiving player will receive a `on_message` callback.

## turn

Usage: `turn(dir)`
- `dir` - either `left` or `right`

Causes the player to rotate in place 90 degrees, either to the left (counter-clockwise) or to the right (clockwise)

# Event callbacks

Certain events that occur in the game will cause a "callback" function to be invoked, if the player has defined a callback with the matching name. 

For example, when you `say()` something to another player, that player can know they received a message by creating a function called `on_message()`, like this:

```go
on_message := { (what, from_whom) 
  print("got a message from " + from_whom +": "+what)
}
```

## on_said

Definition: `on_said(what, to_whom)`
- `what` - the message that was sent (string)
` `to_whom` - that name of the player that received it (string)

## on_message

Definition: `on_message(what, from_whom)`
- `what` - the message that was received (string)
- `from_whom` - the name of the player that sent it (string)

## on_gave

Definition: `on_gave(amount, to_whom)`
- `amount` - the amount of crystals given (not including the cost of giving) (integer)
` `to_whom` - that name of the player that received it

## on_received

Definition: `on_message(what, from_whom)`
- `amount` - the amount of crystals received (integer)
- `from_whom` - the name of the player that gave it

## on_wakeup

Definition: `on_wakeup()`

Called periodically (~5 seconds or so) on a bot that is not doing anything.


## on_idle

Definition: `on_idle()`

Called whenever the bot returns to the `idle` state