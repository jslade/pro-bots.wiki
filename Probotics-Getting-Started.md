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
