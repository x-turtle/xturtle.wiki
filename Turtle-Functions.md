## Witch functions Turtle have and how to use them

### Forward
The method signature is `forward(value)`. This method draws a line forward the size passed as the value argument.

### Backward
The method signature is `backward(value)`. This method draws a line backward the size passed as the value argument.

### Set Line Color
The method signature is `setLineColor(color)`. This method changes the color of the line to the one that passes as the color argument. The color can be passed as Hex color such as `#A74C38` or using the name of the color defined here on js colors names http://www.javascripter.net/faq/colornam.htm.

### Circle
The method signature is `circle(radius, arc)`. This method creates an arc starting from the left of the turtle with the passed radius, drawing until it reaches the angle in radians passed as the arc parameter. For example, `circle(100, 180)` will draw a semi-circle with 100 of radius length.

### Rectangle
The method signature is `rectangle(width, height)`. This method creates a rectangle on the screen with the passed arguments' width and height.

### Speed
The method signature is `speed(value)`. This method changes the speed of the turtle.

### Right
The method signature is `right(angle)`. This method turtle the turtle to the right in the amount passed as angle argument.

### Left
The method signature is `left(angle)`. This method turtle the turtle to the left in the amount passed as angle argument.

### Set Position
The method signature is `setPosition(x, y)`. This method changes the turtle position to the one passed as x and y arguments.

### Pen Up
The method signature is `penUp()`. This method disables the drawing mode, the turtle will move normally but the path she moves will not be drawn.

### Pen Down
The method signature is `penDown()`. This method sets the drawing mode, with means that the path the turtle move will be drawn.

### Turtle Commands List
The method signature is turtleCommandsList(actionList). This method receives a Json list of commands. The list mus be in this format:
```
[
  { action: 'forwardAction',
    parameters: [100]
  },
  {
    action: 'leftAction',
    parameters: [90]
  },
  { action: 'forwardAction',
    parameters: [100]
  },
  {
    action: 'leftAction',
    parameters: [90]
  },
  { action: 'forwardAction',
    parameters: [100]
  },
  {
    action: 'leftAction',
    parameters: [90]
  },
  { action: 'forwardAction',
    parameters: [100]
  },
]
```

The action tells which method will be triggered and the parameters are the arguments passed to the method. Note that the action has the same name as the method with the suffix `Action`. Passing the list correctly, it'll be executed command by command in the same order as they are passed on the array.

To more details about the implementation check the examples code here: https://github.com/x-turtle/xturtle/blob/master/examples.js