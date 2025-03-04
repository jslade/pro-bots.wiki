# Probotics

a custom scripting language used in the game -- the point of the game, really.

- [Getting Started](Probotics-Getting-Started)
- [Language Reference](Probotics-Reference)

## Vision vs Reality
NB: The rest of this page presents the original vision of what the language was meant to be. Most of what is described below is what I actually implemented.

The biggest difference is with "simple commands", i.e. calling functions without `()` -- I haven't gotten that to work with the grammar yet.

See the [[Probotics-Reference]] for details on what is actually implemented

# Principles

It is single-line, command oriented -- a la bash. Interactive command-line is the initial starting point
```
> move 1
> turn right
> inspect front
: crystals

```

loosely object-oriented, using `.` notation to access properties
```
> what := inspect
what.crystals.count

> me.energy
95

> me.score
12345

> me.color.head := green
```

variables are just symbols like any other
```
x := "hello"
> print x
"hello"
```

define routines by assignment
```
jazz_square := {
  move left
  move back
  move right
  move
}
```

with arguments
```
emote := { message, color
  # Change colors 
  if color
    old_color := me.color.head
    me.color.head = color
  end

  say message
  jazz_square

  # Restore original color
  if old_color {
    me.color.head := old_color
  }
}
```

flow control
```
while true {
  if me.energy < 10 {
    rest 5
  }
  if inspect.crystals.count > 0 {
    harvest
  }
  if (inspect front).crystals {
    move
  } else if (inspect left).crystals {
    turn left
    move
  } else if (inspect right).crystals {
    turn right
    move
  }
}

```
