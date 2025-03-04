# Probotics Reference

Description of the [[Probotics]] language: syntax, built-in commands, caveats

# Built-in commands

## builtins

`builtins()`

Returns a list of all of the built-in commands

## collect

`collect()`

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

`give(amount, to_whom)`

Give an amount of crystals to another player
- the target player must be immediately in front of the current player, and they most be facing each other (opposite orientation)
- 
## inspect

- `inspect(x, y)`

Gives information about the grid cell at a specific location, e.g.:
```go
>>> inspect(0,0)
{'x': 0, 'y': 0, 'crystals': 0, 'probot': None}
```

- `inspect(name)`

can also be used with a player name instead of a location, but it will return the result based on where that player is:
```go
>>> inspect("xyzzy")
{'x': 2, 'y': 5, 'crystals': 553, 'probot': {'name': 'xyzzy', 'state': 'collecting', ... }}
```

## me

Gives info about the current player / probot

This is a little different in that it is not actually a command (callable), but rather an object with properties

## move

`move([dir])`
 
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



 