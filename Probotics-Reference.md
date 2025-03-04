# Probotics Reference

Description of the [[Probotics]] language: syntax, built-in commands, caveats

# Built-in commands

## builtins()

Returns a list of all of the built-in commands

## inspect()

Gives information about the grid cell at a specific location, e.g.:
```go
>>> inspect(0,0)
{'x': 0, 'y': 0, 'crystals': 0, 'probot': None}
```

can also be used with a player name instead of a location, but it will return the result based on where that player is:
```go
>>> inspect("xyzzy")
{'x': 2, 'y': 5, 'crystals': 553, 'probot': {'name': 'xyzzy', 'state': 'collecting', ... }}
```

## me

Gives info about the current player / probot

This is a little different in that it is not actually a command (callable), but rather an object with properties

## move()
 


 