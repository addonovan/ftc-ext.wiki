This guide assumes that you already have some level of experience with the standard Qualcomm program layout. At the moment, this library mostly exists to remove some of the annoyances that are common when dealing with Qualcomm's OpMode structure.

# Setting up an OpMode

A major difference between the standard way and this library is that the ftcext OpModes are completely separate from Qualcomm's. What does this mean? Well, for starters, this means that instead of extending `com.qualcomm.robotcore.eventloop.opmode.OpMode` or `com.qualcomm.robotcore.eventloop.opmode.LinearOpMode`, you must extend either `com.addonovan.ftcext.control.OpMode` or `com.addonovan.ftcext.control.LinearOpMode`. These classes perform the exact same way that their Qualcomm counterparts do, in that OpMode is loop and update-based, while LinearOpMode runs sequentially.

Another caveat is the `Register` annotation that must be on an OpMode. In order for the `OpModeRegistrar` to find your OpModes, it must have `@Register( name )` annotation on the class. `name` is a `String` that serves as the name that the OpMode is registered as, this is what shows up on the Driver Station device during OpMode selection. This can be almost any string; however, there are a few exceptions:
1. `name` is "Stop Robot" - This name is dedicated to a specific OpMode on the Robot Controller that cannot be modified, and so the Robot Controller app will pitch a fit if you try to use it, so don't
2. `name` is "" (an empty string) - The Robot Controller app will also pitch a fit if you try to use this, so don't
3. `name` contains "=" - I thought equals signs were stupid. Literally no other reason.

And finally, the class must be *instantiable*, meaning:
1. It's not `abstract`
2. It is `public` (Kotlin: no visibility modifier is necessary, `public` is the default)

Note: Since these are phones we're dealing with, emojis are acceptable and *do* work, feel free to look up the unicode character chains for whatever emoji your heart desires and use the "\uXXXX" escape sequence to insert them into a string.

This is a working OpMode that would automatically get registered by ftcext (granted, it doesn't do anything):

**Java**
```java
import com.addonovan.ftcext.control.OpMode;
import com.addonovan.ftcext.control.Register;

@Register( "Testing!" )
public class TestingOpMode extends OpMode
{
    @Override
    public void loop() {}
    
    @Override
    public void init() {}
}
```
**Kotlin**
```kotlin
import com.addonovan.ftcext.control.OpMode
import com.addonovan.ftcext.control.Regsiter

@Register( "Testing!" )
class TestingOpMode : OpMode()
{
    override fun loop() {}
    override fun init() {}
}
```
___

# Hardware Initialization

At least for me, the life cycle for the Qualcomm OpModes were a little odd. First, your OpMode is created, then you must wait until `init()` is called to even access `hardwareMap` because it is `null` before then, forcing all of your hardware objects to have separate declaration and instantiation. This reads rather poorly and also opens the OpMode up to `NullPointerException`s if you forgot to assign the variable during the `init` *or* if the hardware configuration was done incorrectly.

The life cycle for ftcext's OpModes is much simpler. The moment that your OpMode is created, you already have access to `hardwareMap` via `getHardwareMap()` (or simply `hardwareMap` in Kotlin), along with the telemetry and gamepads (accessible via `getTelemetry()`, `getGamepad1()`, and `getGamepad2()` respectively, or `telemetry`, `gamepad1`, and `gamepad2` in Kotlin). This means you can immediately assign values to your hardware devices (motors, sensors, etc.) the moment that they are declared.

A useful function, and better than direct `hardwareMap` access, is the `getDevice< T >( String name )` function available to both `OpMode` and `LinearOpMode`. This works by finding the correct device mapping in the hardware map based off what is placed in the type parameters (i.e. `getDevice< DcMotor >( name )` is equivalent to `hardwareMap.dcMotor.get( name )`). Another advantage of using this method (vs direct device mapping access via `hardwareMap`) is that if there is a problem with finding the device given the information, it fails *immediately* on initialization via either a `NullPointerException` or an `IllegalArgumentException`. This means that the OpMode won't run unless everything is set up correctly, so you don't hit it whenever the device is used for the first time.

**`NullPointerException`** during device initialization means that *no hardware device of that type with the given name could be found*. This can be solved by either fixing the name passed to the method or by fixing the robot configuration.

**`IllegalArgumentException`** means that the given type argument (`T`) did not have it's own device mapping in the hardware map. This can be solved by making `T` more generic. If it isn't the type of object you'd get straight out of the `hardwareMap.whatever`, then *don't use it*, use what you would get out of it.

Here are some examples:
**Java**
```java
private final DcMotor motor_left = getDevice< DcMotor >( "left_motor" );
private final DcMotor motor_right = getDevice< DcMotor >( "right_motor" );
private final AccelerationSensor sensor_acceleration = getDevice< AccelerationSensor >( "acceleration" );
```
**Kotlin**
```kotlin
private val motor_left = getDevice< DcMotor >( "left_motor" );
private val motor_right = getDevice< DcMotor >( "right_motor" );
private val sensor_acceleration = getDevice< AccelerationSensor >( "acceleration" );
```

















