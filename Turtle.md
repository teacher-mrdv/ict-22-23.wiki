# Lesson 1

In the [turtle folder](https://github.com/teacher-mrdv/ict-g2-22/tree/main/python/turtle), you will find what we did today.
We started writing code to draw a [square](https://github.com/teacher-mrdv/ict-g2-22/blob/main/python/turtle/square.py).
Most ICT exam questions state that the turtle starts facing up/north, so we add that at the beginning of each one of our programs, after the necessary lines of code to import (enable) the turtle module in Python, then we create a turtle (I named mine ).
```python
import turtle         # allows us to use the turtle and turtle commands/functions
bob = turtle.Turtle() # my turtle's name is bob (we skip the name and the dot in the exam)
bob.shape("turtle")   # makes the turtle look like a turtle, useless otherwise
bob.color("green")    # sets the turtle --and therefore drawing colour-- to green.
bob.left(90)          # we start with the turtle facing north/up
```
We used a _loop_ to avoid mindless repetition of code. In exams, you enclose the steps to be repeated between a **repeat** statement, followed by the number of times you want the enclosed steps to be repeated. In Python, we have to use the **for** loop, with a counter, _sides_ in this case, and a **range** function with the number of times to repeat the steps as a parameter:
```python
for sides in range(4): # equivalent in exam: repeat 4
    bob.forward(50)
    bob.left(90)
```
Then, we tried to draw a [right triangle](https://github.com/teacher-mrdv/ict-g2-22/blob/main/python/turtle/triangle.py). Our repetition did not work as the hypothenuse is longer than the other sides, so we had to calculate the length of the hypotenuse if the sides are 100 long (141.42). We do not really care about the units here, they could be millimetres, pixels, steps, etc.

Finally, we wrote code to draw a hexagon and an octagon. How could we draw any similar [polygon](https://github.com/teacher-mrdv/ict-g2-22/blob/main/python/turtle/polygons.py)? By drawing the sides and the exterior angle would be 360/sides:
```python
sides = 8
length= 40

for s in range(sides):
    bob.forward(length)
    bob.right(360/sides)
```
If you dig deepen in this repository, you will find further examples of a 5 point star and a spiral. Think of other shapes and how to draw them, like rectangles, different types of triangles, circles, and perhaps drawing your name on the screen with the turtle?

You may also want to look at past paper turtle/Logo questions, read the corresponding [BBC Bytesize page](https://www.bbc.co.uk/bitesize/guides/zsqxsbk/revision/1), and take [this quiz](https://quizizz.com/admin/quiz/5ea6829d65da00001b7dfa45/igcse-ict-turtle-graphics), too.

Back [Home](https://github.com/teacher-mrdv/ict-g2-22/wiki)?