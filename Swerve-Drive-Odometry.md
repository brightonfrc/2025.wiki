# 🛞 Swerve Drive Odometry

* Useful links:

<https://github.wpilib.org/allwpilib/docs/release/java/edu/wpi/first/math/kinematics/package-summary.html>

<https://github.wpilib.org/allwpilib/docs/release/java/edu/wpi/first/math/kinematics/SwerveDriveOdometry.html>

<https://docs.wpilib.org/en/stable/docs/software/hardware-apis/sensors/gyros-software.html>

1. What is odometry?
> Odometry is the process of using data from sensors to allow the robot to know where its current position is. 
For example, if the robot knows that it is moving at heading 0 at 1m/s. After 1s, it must therefore know that it is currently at coordinate (0,1). (this is assuming that bearing 0 is corresponding to the x-axis)
2. How to set up odometry in the code?
> First, intialise a `SwerveDriveKinematics` class, a list of all `SwerveModulePosition` classes of the motors.
*Do note that the gyro angle will have to be provided by your IMU's gyroscope.*
Input the necessary variables to create a new `SwerveDriveOdometry` class. 
3. What are the methods of `SwerveDriveOdometry`:
> "className"`.getPoseMeters()` essentially returns the current x and y coordinate of your robot, as well as its current heading.

> "className"`.update()` essentially returns the new heading, x coordinate and y coordinate of the robot using the time that has passed.

