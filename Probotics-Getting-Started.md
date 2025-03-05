# Getting Started

## First Steps - Interactive terminal

Try a few things in the terminal (command window):

- move forward one space
```go
move()
```

- turn left or right
```go
turn(left)
turn(right)
```

- get some information about yourself
```go
me
```

- change your name
```go
me.name := "George"
```

# Coding and scoring

Since the point of the game is to learn some coding skills, executing code earns you points.

All commands result in some points. Certain commands (especially those the involve interacting with other players) can earn you a lot more points. See `say()` and `give()`.

# Sample Program

This sample illustrates some of the basics of the language:

```go
on_idle := {
  print("not doing anything")
}

while true {
  here := inspect()
  if me.energy < 500 and here.crystals >= 100 {
    collect()
  } else {
    wait()
  }
}
```

- Syntax combines elements of python and javascript
- assignment is done via `:=`
- blocks are enclosed in '{' and '}'
- a function / callable is just a block assigned to a variable

# Some things to try:

- write a function that turns the probot 180 degrees
  - Hint: using the `turn()` command
- write a function that makes a u-turn
  - Hint: using the `move()` and `turn()` commands
- write a function that moves forward until a space with crystals is found, then collect
  - Hint: a combination of `move()`, `inspect()`, `collect()`

# Some complex examples

A lot of programming is based off of learning from others. Some sample code you might look at in the code viewer (Add `/code` to the end of the url)
- `bot-walker`
- `bot-giver`
- `bot-tagger`



