# Probotics Reference

Description of the [[Probotics]] language: syntax, built-in commands, caveats

# Built-in commands

## builtins

`builtins()`

Returns a list of all of the built-in commands

## inspect

- `inspect(x,y)`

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


 