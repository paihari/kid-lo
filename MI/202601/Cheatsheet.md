# Micro:Bit Commands

| Command | Description |
|---------|-------------|
| `from microbit import *` | Imports all following commands so they can be used. |
| `sleep(<duration>)` | Makes the Microbit sleep for the specified duration in milliseconds. Blocks the program progress for this time period. |
| `sleep(500)` | Example: sleeps for 500ms |
| `<var> = running_time()` | Measures the time in milliseconds since the Micro:Bit was turned on and returns it as an integer. |
| `t = running_time()` | Example usage |
| `<var> = temperature()` | Measures the temperature of the Micro:Bit in degrees and returns the result as an integer. |
| `t = temperature()` | Example usage |

## Display Commands:

| Command | Description |
|---------|-------------|
| `<var> = Image.<NAME>` | Creates a predefined image. Available: HEART, HEART_SMALL, HAPPY, SMILE, SAD, CONFUSED, ANGRY, ASLEEP, SURPRISED, SILLY, HOUSE, FABULOUS, YES, NO, MEH, DUCK, GIRAFFE, PACMAN, GHOST, SKULL, DIAMOND. |
| `img = Image.HEART` | Example usage |
| `<var> = Image(<pixeltext>)` | Creates a custom image. The image needs a number from 0 to 9 for each pixel. 0 means off, 9 means brightest, the numbers in between are dimming levels. After each row of pixels a colon is needed. If everything is written on one line, a single string is sufficient. |
| `img = Image("00300:" + "03630:" + "36963:" + "03630:" + "00300:")` | Example: creates a star pattern |
| `display.show(<image/text/number>)` | Shows an image (variable), a text or a number on the Micro:Bit display. If the number or text is too long, it shows each character or digit one after another and blocks for this time. Otherwise (and for all images) it does not block. |
| `display.show(Image.HEART)` | Example usage |
| `display.show(img)` | Example usage |
| `display.show("Hello")` | Example usage |
| `display.show(5)` | Example usage |
| `display.scroll(<text/number>)` | Scrolls the text or number across the display (from left to right). Blocks until the content has completely scrolled through. |
| `display.scroll("Hello")` | Example usage |
| `display.scroll(2026)` | Example usage |
| `display.set_pixel(<x>,<y>,<h>)` | Sets a single pixel at position (x,y) to brightness h. First value is x position (left to right: 0 to 4). Second value is y position (top to bottom: 0 to 4). Last value is brightness (from 0 (off) to 9 (brightest)). All other pixels remain unchanged. |
| `display.set_pixel(4,2,9)` | Example usage |
| `<v>=display.get_pixel(<x>,<y>)` | Queries the brightness of the pixel at position (x,y) and returns the result. (Positions can be 0 to 4. x goes from left to right, y from top to bottom. The returned brightness is an integer from 0 to 9.) |
| `h = display.get_pixel(3,4)` | Example usage |
| `display.clear()` | Clears everything on the display (pixels no longer light up). |
| `<v>=display.read_light_level()` | Uses the LEDs of the screen to measure ambient brightness. Returns an integer from 0 (dark) to 255 (bright). |
| `h = display.read_light_level()` | Example usage |

## Microphone Commands:

| Command | Description |
|---------|-------------|
| `microphone.set_threshold(SoundEvent.LOUD, 50)` | Sets the threshold of the microphone for loud sounds to value 50. (0 is absolute silence, 255 is the loudest). |
| `<var>=microphone.was_event(SoundEvent.LOUD)` | Asks the Microbit whether a loud sound was detected since last asking. If yes, True is returned, otherwise False. |
| `<e>= microphone.get_events()` | Asks the microbit for all loud and quiet events since last asking. Returns a list of all heard sounds. |
| `e = microphone.get_events()` | Example usage |
| `SoundEvent.LOUD in <e>` | Asks if a loud sound occurs in the list of sounds named <e>. If yes, True is returned, otherwise False. |
| `if SoundEvent.LOUD in e:` | Example usage |
| `x=<e>.count(SoundEvent.LOUD)` | Counts how often a loud sound occurs in the list of sounds named <e> and stores the answer in x. |

## Music Commands:

| Command | Description |
|---------|-------------|
| `import music` | Imports the music module so the following commands can be used. |
| `<var> = music.<NAME>` | Stores a sequence of predefined tones in a variable. Predefined songs are: ODE, BA_DING, PRELUDE, FUNK |
| `melody = music.ODE` | Example usage |
| `<var> = [<noteTexts>]` | Stores a self-created list of comma-separated tones. Individual notes are texts of the form: "Note Octave : Duration". For rests use R as note. |
| `melody = ["C1:3", "R:2", "E4:1"]` | Example usage |
| `music.play(<noteText/List>)` | Plays a tone, a list of tones or a sequence. Notes are texts of the form: "Note Octave : Duration". For rests use R as note. This command blocks until the tones are finished playing. With optional wait=False, the tone plays but the program continues immediately. |
| `music.play(music.ODE)` | Example usage |
| `music.play("C1:3")` | Example usage |
| `music.play(melody)` | Example usage |
| `music.play("A3:1", wait=False)` | Example with non-blocking |
| `music.pitch(<freq>, <duration>)` | Plays a tone with frequency <freq> Hz for <duration> milliseconds. The command blocks until the tone duration is finished. With wait=False the program continues immediately while the tone plays. |
| `music.pitch(500, 1000)` | Example usage |
| `music.pitch(10, 5, wait=False)` | Example with non-blocking |
| `music.stop()` | Stops all tones still being output by the speaker. |

## Button Commands:

| Command | Description |
|---------|-------------|
| `x = button_a.is_pressed()` | Asks the Microbit whether button A or button B is pressed at this moment. If yes, True is returned, otherwise False. |
| `y = button_b.is_pressed()` | Example for button B |
| `x = button_a.was_pressed()` | Asks the Microbit whether button A or button B was pressed and released at any time since last asking (calling). If yes, True is returned, otherwise False. |
| `y = button_b.was_pressed()` | Example for button B |
| `n = button_a.get_presses()` | Asks the Microbit how often button A or button B was pressed & released since last asking (calling). Returns this count and then starts counting from 0 again. |
| `c = button_b.get_presses()` | Example for button B |
| `x = pin_logo.is_touched()` | Asks whether the microbit logo is being touched at this moment. If yes, True is returned, otherwise False. |

---

# Maqueen Robot Commands

| Command | Description |
|---------|-------------|
| `from mbrobot_plusV2 import *` | Imports the mbrobot_plusV2 module so all following commands can be used. |
| `sleep(<duration>)` / `delay(<duration>)` | Makes the Microbit sleep/delay for the specified duration in milliseconds. Blocks the program progress (to the next line) for this time period. The robot is not affected by this. |
| `delay(500)` | Example usage |

## Single Motor Control

| Command | Description |
|---------|-------------|
| `motL.rotate(<directionSpeed>)` | Changes only the state of the left or right motor. The parameter can go from -100 to 100 and indicates the rotation speed in percent. If the number is negative, the wheel rotates backwards (counterclockwise), otherwise forwards. |
| `motR.rotate(<directionSpeed>)` | Right motor version |
| `motL.rotate(30)` | Example: left motor forward at 30% |
| `motR.rotate(-70)` | Example: right motor backward at 70% |

## Driving Commands (Both Motors)

| Command | Description |
|---------|-------------|
| `forward()` | The robot drives forward from now on. |
| `backward()` | The robot drives backward from now on. |
| `left()` | The robot turns left from now on. (Around its own axis) |
| `right()` | The robot turns right from now on. (Around its own axis) |
| `stop()` | The robot stops and stands still. |
| `setSpeed(<number>)` | Sets the speed of the robot to the desired number as a percentage. Allowed are 0 to 100. Default (without this command is 50). Takes effect from the next concrete driving command (e.g. forward()) |
| `setSpeed(40)` | Example usage |
| `leftArc(<radius>)` / `rightArc(<radius>)` | The robot drives a circular arc with radius <radius> in meters in the corresponding direction from now on. The radius must be a decimal number from 0.05 to 1.5 meters. |
| `leftArc(0.2)` | Example usage |
| `calibrate(<offset>,<diff>, <arcScale>)` | Used for fine-tuning the driving behavior. <offset> can be a number from -10 to 50, to allow the robot to start moving even at slow speeds. For example with low battery. <diff> can be from -100 to 100 and corrects for the problem when a robot drifts left or right when driving straight (forward()). <arcScale> can be from -50 to 50 and adjusts the size of the arc for left- and rightArc() commands if the physical radius doesn't match the parameter value. By default all values are 0. |
| `calibrate(0, 15, 3)` | Example usage |

## Additional Motor Control (for Forklifts, Gripper Arms, etc.)

| Command | Description |
|---------|-------------|
| `setServo(<servo>,<angle>)` | Sets the servo motor connected at position "P0", "P1" or "P2" to the specified angle position (0 to 180 degrees, more is not possible). |
| `setServo("P0", 150)` | Example usage |
| `setMinServoDuty(<number>)` / `setMaxServoDuty(<number>)` | Used for fine-tuning servo motors if the servo motors cannot rotate a full 180 degrees. The minimum is set to 25 by default and the maximum to 125. Make adjustments carefully in steps of 1! |
| `setMinServoDuty(24)` | Example usage |
| `setMaxServoDuty(126)` | Example usage |

## Sensors

| Command | Description |
|---------|-------------|
| `<dist> = getDistance()` | Measures the distance at this moment using the ultrasonic sensor and returns the result in cm. Valid values are from 3 to 500cm. |
| `x = getDistance()` | Example usage |
| `<var> = <irSensor>.read_digital()` | Measures the reflected brightness at this moment with the selected infrared sensor. The return value is 0 for dark surfaces or 1 for bright surfaces. Front sensors: irLeft/irL, irM, irRight/irR, and rear: irL2, irR2 |
| `vl = irL.read_digital()` | Example: left front sensor |
| `vr = irRight.read_digital()` | Example: right front sensor |
| `vm = irM.read_digital()` | Example: middle front sensor |
| `<var> = <irSensor>.read_analog()` | Measures the reflected brightness at this moment with the selected infrared sensor. The return value is an integer in the range from 0 (dark) to 255 (bright). Front sensors: irLeft/irL, irM, irRight/irR, and rear: irL2, irR2 |
| `bL = irL.read_analog()` | Example usage |
| `bRhinten = irR2.read_analog()` | Example: right rear sensor |

## Signaling Commands (Lights and Sounds)

| Command | Description |
|---------|-------------|
| `setLED(<both>)` | Turns both front red LED lights on (1) or off (0). With two numbers as parameters, each light can be controlled individually. |
| `setLED(0)` | Turn both off |
| `setLED(1)` | Turn both on |
| `setLED(<left>, <right>)` | Individual control |
| `setLED(0,1)` | Example: left off, right on |
| `setAlarm(<state>)` | Turns the alarm on (1) or off (0). The alarm only stops when it is turned off again. This command does not block. |
| `setAlarm(0)` | Turn alarm off |
| `setAlarm(1)` | Turn alarm on |
| `beep()` | A short "beep" tone sounds. Does not block. |
| `fillRGB(<red>,<green>,<blue>)` | Sets all bottom RGB-LED lights to the selected color. Each of the 3 color components must be a number from 0 (none of it) to 255 (maximum). |
| `fillRGB(255, 0, 50)` | Example usage |
| `setRGB(<position>,<red>,<green>,<blue>)` | Sets only the single RGB-LED light at <position> to the selected color. Positions are: 0 = front left, 1 = rear left, 2 = rear right, 3 = front right. Color components are each in the range 0 to 255. |
| `setRGB(1, 0, 255, 0)` | Example: rear left, green |
| `clearRGB()` | Turns off all RGB-LED lights. |
