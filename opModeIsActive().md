public final boolean opModeIsActive()\
Determine whether this OpMode is in the Run phase (meaning it has been started and not yet told to stop). For safety reasons, the Run phase is the only time that the robot should move freely, so if this method returns false, the robot should not make any significant movements.\
If this method returns false after waitForStart() has previously been called, you should break out of any loops and allow the OpMode to exit at its earliest convenience.\
Note that this method calls idle() internally.\

Returns:\
Whether the OpMode is in the Run phase and the robot is allowed to move freely.