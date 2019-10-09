### Table of Contents:
 - [Telemetry](#telemetry)
 - [Gamepads](#gamepads)
 - [Servos](#servos)
 - [Motors](#motors)
 - [IMU (Integrated Motion Unit)](#imu)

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
   - Ex: `telemetry.addData("Random number: ", 42);` --> `Random number: 42`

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
 - Servos (Class `Servo` or `CRServo`) can either be a 180, limited rotation servo or a continuous rotation servo. Normally, you declare a limited rotation servo (black head) as a `Servo` and a continuous rotation servo (white head) as a `CRServo`. REV Smart Robot Servos can be used as either and should be programmed according to their use case.

### Declaration
```java
// private Servo <variable_name>;
private Servo servo;
// private CRServo <variable_name>;
private CRServo crServo;

...
public void init() { ...
```

### Initialization
```java
public void init() {
...
  // <variable_name> = hardwareMap.servo.get("<exact name on robot configuration>");
  servo = hardwareMap.servo.get("test servo");
  // <variable_name> = hardwareMap.crServo.get("<exact name on robot configuration>");
  crServo = hardwareMap.crServo.get("test crservo");
...
}
```

### Methods
 - For limited rotation servos, you set the position as a double from -1 to 1. This normally requires trial and error to find the correct position for a specific use case.
 - For continuous rotation servos, you set the power (speed) as a double from -1 to 1.
 - These are asynchronous (you set them and the code does not wait for them to get there or finish moving).
```java
  // Servo::setPosition(double position);
  servo.setPosition(1);
  // CRServo::setPower(double power);
  crServo.setPower(1);
```

# Motors
 - Motors (Class `DcMotor`) are the most complicated so far since there are so many different modes a motor can be in. A DcMotor encompasses both tetrix encoder-less motors and the NeverRest or REV motors with built in encoders. When used with a tetrix motor, simply ignore anything related to encoders or position and the only available mode is `RUN_WITHOUT_ENCODER` since there is no encoder.

### Declaration
```java
// private DcMotor <variable_name>;
private DcMotor motor;

...
public void init() { ...
```

### Initialization
```java
public void init() {
...
  // <variable_name> = hardwareMap.dcMotor.get("<exact name on robot configuration>");
  motor = hardwareMap.dcMotor.get("test servo");

...
}
```


### Methods
```java
// DcMotor::setPower(double power);
motor.setPower(1);
```
 - Used to set the power or speed (see [Modes](#modes)) of the motor. This is the simplest method to control a motor.

```java
// DcMotor::setMode(DcMotor.RunMode mode);
motor.setMode(DcMotor.RunMode.RUN_WITHOUT_ENCODER);
```
 - Used to change the mode of a motor (see [Modes](#modes)). This is often used during the init method to set the mode before the loop begins and this should not be run repeatedly within a loop unnecessarily.

```java
// DcMotor::getCurrentPosition();
int encoderPosition = motor.getCurrentPosition();
```
 - Used to get the current encoder position (in encoder ticks) from the motor. The number of encoder ticks per rotation varies with the gear ratio, so the translation of this to any useful measurement must be experimentally determined. Note this gives whole number increments of encoder ticks, so this defines most of the accuracy of the motor.

```java
// DcMotor::setTargetPosition(int position);
motor.setTargetPosition(1000 + motor.getCurrentPosition);
```
 - Used to set the target position only when in `RUN_TO_POSITION` mode and is ignored in any other mode. Note that this just defines the target position. The power must also be non-zero for the motor to move to this position. This is often used in conjunction with `motor.getCurrentPosition()` to move relative distances since zero position is reset whenever the robot restarts and is not a reliable reference point.

### Modes
 - `RUN_WITHOUT_ENCODER`: The simplest mode and does not require an encoder. In this mode, the `DcMotor::setPower(double power)` method directly sets the percent of possible power sent to the motor. However, you can still read encoder input by using `DcMotor::getCurrentPosition()`. 
 - `RUN_WITH_ENCODER`: This mode regulates the speed of the motor using a default PID system (go google PID motor control if you're curious). In this mode, `motor.setPower(double power)` sets the speed-ish of the motor. It's not quite the speed since there are no consistent units, but instead of powering the motor directly, some of the power is reserved for if the motor is not moving quickly enough. This works well when motors must push harder if they encounter resistance or on large arms where advanced PID control is necessary (see the FTC docs on PID control in their SkyStone repository). 
 - `RUN_TO_POSITION`: This mode also regulates the speed of the motor, but now we have full PID control since there is a target position. This is best where PID control is necessary and there's a target position. Fine-tuning of the PID constants can reduce or remove oscillation in a heavily-loaded motor. The motor will run at the speed (absolute value of the value sent to `motor.setPower(double power)` so the domain is essentially [0, 1] instead of [-1, 1]) given to the target encoder position set with `motor.setTargetPosition()`. It will also actively work to get to that exact encoder position if it cannot quite make it there which is a dangerous cause for motor barbecue. If a motor is left in this mode too long and the motor cannot reach the target position, it will heat up quickly. Do not leave motors in this mode with an unattainable target position for longer than necessary (but it does have its uses if used sparingly).

# IMU
 - The IMU (Class `BNO055IMU`) is the integrated motion unit inside of the REV Expansion Hub. It is a gyroscope, accelerometer, and compass in one which allows it to be much more accurate. It internally combines these measurements and we just have to ask it where it is.
### Declaration
```java
// private BNO055IMU <variable_name>;
private BNO055IMU imu;

...
public void init() { ...
```
 - The IMU has a very different class name from every other piece of hardware we've worked with so far. I have no clue why it's so specific or what that stands for, but that is the class of an imu. Don't try to memorize it.

### Initialization
```java
public void init() {
...
  // Create the parameters to pass set the angle unit of the IMU
  BNO055IMU.Parameters parameters = new BNO055IMU.Parameters();
  // Set the angle unit to degrees (instead of radians)
  parameters.angleUnit            = BNO055IMU.AngleUnit.DEGREES;

  // More advanced method of getting a hardware device from the hardwareMap:
  // there is no shortcut for the IMU as in hardwareMap.servo.get or hardwareMap.dcMotor.get
  // so we have to ask it for the hardware device named "imu" (or whatever's on the robot configuration)
  // and tell it is a BNO055IMU (the .class is a reference to the class itself so the 
  //   hardwareMap knows what it's getting for you
  imu = hardwareMap.get(BNO055IMU.class, "imu");

  // The IMU is special and requires extra initialization. 
  // This is where we set the parameters we created above
  imu.initialize(parameters);

  // This tells the IMU to start processing the position.
  // It takes an initial position and velocity as arguments for which we'll always 
  //  pass empty Position and Velocity instances.
  // The last parameter is the integration speed (in this case 50ms per update). That might be reducible for higher accuracy, but 50ms has seemed to work well in the past
  imu.startAccelerationIntegration(new Position(), new Velocity(), 50);


...
}
```
 - This is much, much more complicated than initializing a motor or servo since the IMU is more complicated. Read the comments for information about each part of the initialization and know that this has to be done once and only once per OpMode that uses the IMU. If you get strange numbers for the angle, make sure you set the `AngleUnit` in the `BNO055IMU.Parameters` instance to `DEGREES`.

### Methods
```java
  // imu.getAngularOrientation(AxesReference reference, AxesOrder order, AngleUnit angle unit);
  imu.getAngularOrientation(AxesReference.INTRINSIC, AxesOrder.XYZ, AngleUnit.DEGREES).thirdAngle;
```
 - To read the IMU's orientation, you have to give it the axes reference (I don't remember what exactly this meant, clicking go to definition in Android Studio will give you a better explanation), the order of the axes (you will reference these as first, second, and third angle, so this determines which axes is first, second, and third when you reference it later), and the angle unit which should be the same as what you initialized the IMU with. To get an angle from this orientation, there are three properties `firstAngle`, `secondAngle`, and `thirdAngle`. Each of these is a `double` in the units specified giving the IMU's relative angle to where it was initialized. These are generally used as relative measurements based off of an initial measurement. Don't trust the initialization position to be consistent.







