# Possible Exam Questions Robotics

## Task 1

What is the difference between the following programs A and B?

**Program A**
```python
1  from mbrobot_plusV2 import*
2
3
4  motL.rotate(30)
5  motR.rotate(30)
6  delay(3000)
7  motL.rotate(0)
8  motR.rotate(0)
9  setLED(1)
10 delay(2000)
11 setLED(0)
```

**Program B**
```python
1  from mbrobot_plusV2 import*
2
3
4  motL.rotate(30)
5  motR.rotate(30)
6  delay(3000)
7  setLED(1)
8  delay(2000)
9  setLED(0)
10 motL.rotate(0)
11 motR.rotate(0)
```

---

## Task 2

The robot should avoid two objects, each on a circular arc. Write a corresponding program.

*(Diagram shows a path with two rectangular obstacles that the robot needs to navigate around)*

---

## Task 3

Check the correct answer. The infrared sensor measures:
- [ ] The distance
- [ ] Whether it is on a black surface
- [ ] The heat

---

## Task 4

The following program should make a robot run on the drawn track indefinitely while counting the number of laps.

a) Fill in the gaps so that the program runs smoothly.

b) Why are lines 4 and 5 necessary?

c) Why is line 6 needed?

```python
1  from _______ import *
2  _______________________
3
4  right()
5  delay(550)
6  n = 0
7
8  repeat:
9      repeat __:
10         _________
11         delay(2000)
12         leftArc(0.2)
13         delay(5400)
14     n += __
15     print(n)
16 stop()
```

---

## Task 5

What shape does the robot trace here? Draw and describe in words.

```python
1  from mbrobot_plusV2 import*
2
3
4
5  r = 0.3
6  setSpeed(70)
7  repeat 10:
8      leftArc(r)
9      delay(1800)
10     r -= 0.03
11 left()
12 delay(3600)
13 stop()
```

---

## Task 6

What happens when you press the corresponding buttons in the program? Hint: Pay attention to is/was, and the indentation. Remember that the count for button.x_was_pressed() restarts once it has been queried in the program.

```python
from microbit import*
sleep(3000)
if button_a.was_pressed() :
    display.show(Image.HAPPY)
    sleep(3000)
if button_b.was_pressed() :
    display.show(Image.SAD)
    sleep(3000)
if button_a.was_pressed() and button_b.was_pressed() :
    display.show(Image.CONFUSED)
    sleep(3000)
```

---

# Solutions:

## Task 1

In Program A, the LEDs are turned on after the robot has stopped. In Program B, the LEDs are turned on during driving 3 seconds after the start, and after another 2 seconds they are turned off simultaneously with both motors.

## Task 2

```python
from mbrobot_plusV2 import *

def avoid():
    left()
    delay(550)
    rightArc(0.2)
    delay(5400)
    left()
    delay(550)

while True:
    d=getDistance()
    print d
    if d>5:
        forward()
        delay(10)
    else:
        avoid()
```

## Task 3

The ultrasonic sensor measures the distance.

## Task 4

a)
```python
1  from mbrobot_plusV2 import *
2
3
4  right()
5  delay(550)
6  n = 0
7
8  repeat:
9      repeat 2:
10         forward()
11         delay(2000)
12         leftArc(0.2)
13         delay(5400)
14     n += 1
15     print(n)
16 stop()
```

b) The robot must first drive straight on the track, for this it must be aligned to the right or left.

c) The variable for counting must be initialized. This happens here.

## Task 5

The robot starts a circle with a radius of 30cm, then drives spirally inward for 9 rounds, and finally just rotates around its own axis.

*(Diagram shows an inward spiral pattern)*

## Task 6

HAPPY/SAD/HAPPY+SAD/HAPPY+SAD
