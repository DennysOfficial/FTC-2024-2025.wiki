**com.qualcomm.robotcore.eventloop.opmode.OpMode**\
Basic opmode import that tells ds that the file is a OpMode\
Base class for user-defined iterative operation modes

**com.qualcomm.robotcore.eventloop.opmode.LinearOpMode**\
public abstract class LinearOpMode extends OpMode\
Base class for user-defined linear operation modes

**com.qualcomm.robotcore.hardware.DcMotor**\
public interface DcMotor extends DcMotorSimple\
DcMotor interface provides access to full-featured motor functionality.

**com.qualcomm.robotcore.hardware.DcMotorSimple**\
public interface DcMotorSimple extends HardwareDevice\
Instances of DcMotorSimple interface provide a most basic motor-like functionality

**com.qualcomm.robotcore.util.ElapsedTime**\
public class ElapsedTime extends Object\
The ElapsedTime class provides a simple handy timer to measure elapsed time intervals.\
The timer does not provide events or callbacks, as some other timers do. Rather, at an application- determined juncture, one can reset() the timer. Thereafter, one can query the interval of wall-clock time that has subsequently elapsed by calling the time(), seconds(), or milliseconds() methods.\
The timer has nanosecond internal accuracy. The precision reported by the time() method is either seconds or milliseconds, depending on how the timer is initially constructed. This class is thread-safe.

**com.qualcomm.robotcore.hardware.HardwareMap**\
public class HardwareMap extends Object\
HardwareMap provides a means of retrieving runtime HardwareDevice instances according to the names with which the corresponding physical devices were associated during robot configuration.\
A HardwareMap also contains an associated application context in which it was instantiated. Through their hardwareMap, this provides access to a Context   for OpModes, as such an appropriate instance is needed by various system APIs.\
Retrieving devices from a HardwareMap will initialize them if they have not already been initialized, which may take some time. As a result, you should ONLY access a HardwareMap from the Init phase of your OpMode.

**com.qualcomm.robotcore.hardware.PIDCoefficients**\
public class PIDCoefficients extends Object\
PIDCoefficients conveys a set of configuration parameters for a PID algorithm.\

**com.qualcomm.robotcore.hardware.PIDFCoefficients**\
public class PIDFCoefficients extends Object\
PIDFCoefficients conveys a set of configuration parameters for a PIDF algorithm, a PID algorithm which includes an additional feed-forward term. Optionally, coefficients for the original Expansion Hub "Legacy PID" alogrithm may also be indicated.

**com.qualcomm.robotcore.hardware.configuration.typecontainers.MotorConfigurationType**\
public final class MotorConfigurationType extends UserConfigurationType\
MotorConfigurationType contains the amalgamated set of information that is known about a given type of motor.\

**com.qualcomm.robotcore.hardware.DcMotorController**\
public interface DcMotorController extends HardwareDevice\
Interface for working with DC Motor Controllers\
Different DC motor controllers will implement this interface.

**com.qualcomm.robotcore.hardware.DcMotorEx**\
public interface DcMotorEx extends DcMotor\
The DcMotorEx interface provides enhanced motor functionality which is available with some hardware devices. The DcMotorEx interface is typically used as a second interface on an object whose primary interface is DcMotor. To access it, cast your DcMotor object to DcMotorEx. However, it is perhaps prudent to first test whether the cast will succeed by testing using 'instanceof'.

**com.qualcomm.robotcore.eventloop.opmode.TeleOp**\
Provides an easy and non-centralized way of determining the OpMode list shown on an FTC Driver Station. Put an TeleOp annotation on your teleop OpModes that you want to show up in the driver station display.\
If you want to temporarily disable an OpMode from showing up, then set then also add a Disabled annotation to it.

**com.qualcomm.hardware.lynx.LynxModule**\
public class LynxModule extends LynxCommExceptionHandler\
LynxModule represents the connection between the host and a particular Lynx controller module. Multiple Lynx controller modules may be chained together over RS-485 and share a common USB connection.

**com.qualcomm.robotcore.hardware.Servo**\
public interface Servo extends HardwareDevice\
Instances of Servo interface provide access to servo hardware devices.

**com.qualcomm.robotcore.hardware.Gamepad**\
public class Gamepad extends RobocolParsableBase\
Monitor a hardware gamepad.\
The buttons, analog sticks, and triggers are represented a public member variables that can be read from or written to directly.\
Analog sticks are represented as floats that range from -1.0 to +1.0. They will be 0.0 while at rest. The horizontal axis is labeled x, and the vertical axis is labeled y.\
Triggers are represented as floats that range from 0.0 to 1.0. They will be at 0.0 while at rest.\
Buttons are boolean values. They will be true if the button is pressed, otherwise they will be false.\
The codes KEYCODE_BUTTON_SELECT and KEYCODE_BACK are both be handled as a "back" button event. Older Android devices (Kit Kat) map a Logitech F310 "back" button press to a KEYCODE_BUTTON_SELECT event. Newer Android devices (Marshmallow or greater) map this "back" button press to a KEYCODE_BACK event. Also, the REV Robotics Gamepad (REV-31-1159) has a "select" button instead of a "back" button on the gamepad.\
The dpad is represented as 4 buttons, dpad_up, dpad_down, dpad_left, and dpad_right

**com.qualcomm.robotcore.hardware.VoltageSensor**\
public interface VoltageSensor extends HardwareDevice\

**com.qualcomm.robotcore.hardware.IMU**\
public interface IMU extends HardwareDevice\
An Inertial Measurement Unit that provides robot-centric orientation and angular velocity.\
All measurements are in the Robot Coordinate System. In the Robot Coordinate System, the X axis extends horizontally from your robot to the right, parallel to the ground. The Y axis extends horizontally from your robot straight ahead, parallel to the ground. The Z axis extends vertically from your robot, towards the ceiling.\
The Robot Coordinate System is right-handed, which means that if you point the thumb of a typical human right hand in the direction of an axis, rotation around that axis is defined as positive in the direction that the fingers curl.\
Orientation values are relative to the robot's position the last time that resetYaw() was called, as if the robot was perfectly level at that time.\
The recommended way to read the orientation is as yaw, pitch, and roll angles, via getRobotYawPitchRollAngles(). See the YawPitchRollAngles documentation for a full description of how the angles get applied to each other. That class's documentation will duplicate some information found here, but will not cover how yaw, pitch, and roll work in the specific context of an IMU that implements this interface.\
Yaw is the side-to-side lateral rotation of the robot. In terms of the Robot Coordinate System, it is defined as how far the robot has turned around the Z axis. Sometimes yaw is also referred to as "heading". The yaw can drift slowly over time, because most implementations do not use a magnetometer as an absolute reference (magnetometer readings are disrupted by nearby motors). The yaw reference is preserved between OpMode runs, unless the Robot Controller application is restarted, the Restart Robot option is selected, or the second OpMode calls resetYaw(). This means that your yaw reference point can remain consistent through both the Autonomous and TeleOp phases of the match.\
Pitch is the front-to-back rotation of the robot. In terms of the Robot Coordinate System, it is how far the robot has turned around the X axis. Pitch uses gravity as an absolute reference, and will not drift over time.\
Roll is the side-to-side tilt of the robot. In terms of the Robot Coordinate System, it is defined as how far the robot has turned around the Y axis. Roll uses gravity as an absolute reference, and will not drift over time.\
All angles are in the range of -180 degrees to 180 degrees.\
The default orientation of the IMU on the robot will be implementation-specific. For the BNO055 and BHI260AP implementations, the default is for a REV Control or Expansion Hub that is oriented with the USB ports facing the front of the robot and the REV logo facing the ceiling. To specify a non-default orientation on the robot, you need to call initialize(Parameters).\

**com.qualcomm.hardware.bosch.BNO055IMU**\
public interface BNO055IMU\
BNO055IMU interface abstracts the functionality of the Bosch/ Sensortec BNO055 Intelligent 9-axis absolute orientation sensor. The BNO055 can output the following sensor data (as described in AdaFruit Absolute Orientation Sensor).\
Absolute Orientation (Euler Vector, 100Hz) Three axis orientation data based on a 360° sphere
Absolute Orientation (Quaterion, 100Hz) Four point quaternion output for more accurate data manipulation
Angular Velocity Vector (100Hz) Three axis of 'rotation speed' in rad/s\
Acceleration Vector (100Hz) Three axis of acceleration (gravity + linear motion) in m/ s^2\
Magnetic Field Strength Vector (20Hz) Three axis of magnetic field sensing in micro Tesla (uT)\
Linear Acceleration Vector (100Hz) Three axis of linear acceleration data (acceleration minus gravity) in m/ s^2\
Gravity Vector (100Hz) Three axis of gravitational acceleration (minus any movement) in m/ s^2\
Temperature (1Hz) Ambient temperature in degrees celsius\
Of those, the first (the gravity-corrected absolute orientation vector) is arguably the most useful in FTC robot design. It's really handy.\
The coordinate axes match the specification figure under section 3.4 Axis remap (at the bottom of page 26 in Revision 1.8) with the x-axis and y-axis flipped, and angles are measured with the right-hand rule. This convention matches the REV Hub documentation.\

**com.qualcomm.robotcore.hardware.CRServo**\
public interface CRServo extends DcMotorSimple\
CRServo is the central interface supported by continuous rotation servos

**com.qualcomm.robotcore.hardware.ServoController**\
public interface ServoController extends HardwareDevice\
Interface for working with Servo Controllers\
Different servo controllers will implement this interface.

**com.qualcomm.robotcore.eventloop.opmode.Disabled**\
Provides a way to temporarily disable an OpMode annotated with Autonomous or TeleOp from showing up on the driver station OpMode list.