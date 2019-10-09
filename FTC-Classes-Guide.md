### Table of Contents:
 - [Telemetry](#telemetry)
 - [Gamepads](#gamepads)
 - [Servos](#servos)
 - [Motors](#motors)

# Telemetry
 - Telemetry (Class `Telemetry`) is used to output information to the driver station. When you add data or lines to telemetry, the data is not sent immediately to the driver station. Rather, all the added lines will be sent as one to the driver station when `telemetry.update()` is called. OpModes come with an instance of `Telemetry` as `telemetry`.
```java
telemetry.addLine(String line);
```
 - Used to add a line of text to the telemetry buffer
   - Ex: `telemetry.addLine("Hello World!");` --> `Hello World!`
```java
telemetry.addData(String caption, ?? data);
```
 - Used to add some value (it accepts many different types) with a caption to the telemetry buffer. Note that a colon and space are added between the caption and the value. This is often used to display raw data from sensors or motors for debugging.
   - Ex: `telemetry.addData("Random number", 42);` --> `Random number: 42`

```java
telemetry.update();
```
 - Used to send the telemetry buffer to the Driver Station, *replacing* the text already on the Driver Station since the last call to `telemetry.update()`. This is built in to run after every OpMode method completes including the loop.
   - Ex: `telemetry.update();` --> Driver Station telemetry reloads with current buffer

# Gamepads
 - The Gamepads (Class `Gamepad`) are the main method of input and are only allowed during the TeleOp part of a match. There are two gamepads that can be connected to the phone, accessible from the running OpMode as `gamepad1` and `gamepad2`, both instances of `Gamepad`.
 - To connect a gamepad to the phone, plug it into the Driver Station with the appropriate adapter, hold the start button and press A or B (A sets that gamepad as User/Gamepad 1 and B sets that gamepad as User/Gamepad 2). The currently connected gamepads are shown at the top of the Driver Station screen.
 - The Gamepad class has no usable methods. Rather, it has one property for each part of the gamepad you might want to know about. 
   - For buttons: `dpad_left`, `dpad_right`, `dpad_up`, `dpad_down`, `a`, `b`, `x`, `y`, `left_bumper`, `right_bumper`, `left_stick_button`, and `right_stick_button` (Push down on the joysticks and you'll hear a click. Those are the stick buttons.), they are boolean values: `true` if they are currently pressed (down) and `false` if they are currently released (up). 
   - The non-buttons are all doubles. The joysticks each have an X and Y axis: `right_stick_x`, `right_stick_y`, `left_stick_x`, and `left_stick_y`. Generally, these are oriented as a coordinate axis, so fully up is 1, fully down is -1, left is -1 and right is 1. However, for some reason the Y-axis seems to be negated on some gamepads, so use telemetry to ensure you are getting the expected input. The other two doubles are the right and left triggers: `right_trigger` and `left_trigger`. These are from 0 to 1, 0 being fully released to 1 being fully pressed.
 - These will be updated by FTC in between each call to the `OpMode::loop()` method.


# Servos


# Motors


