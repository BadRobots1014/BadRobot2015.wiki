**The Final Robot**

This is a description of the final 2015 robot with regards to programming and we learned building the robot.

**The Build** 

The robot features 4 VEX pro mecanum wheels in nearly a square. The wheels are direct driven with normal cim motors connected to Talon speed controllers connected to the roboRIO by PWM.  There are two lifts on the front and back of the robot.  One is a single reduction 3 cim gearbox connected to three talons to the roboRIO on a sliding lead screw that lifts totes.  The other is a winch system that can lift either totes or recycling bins with one cim to a Talon connected to the roboRIO. Sensors feature a nav6 MXP which was used as gyro. It has two LIDAR's (Laser Range Finder) on the sliding lifter side.  There may possibly two ultrasonics on the winch side for recycling bin lifting.

**The Drive Train** 

The drive train has four mecanum wheels orientated in a way that lends easily to Java Robot programming.  The ROLLER AXES of the wheels form an X across the robot.  This makes it very easy to program; one can simply give raw Xbox controller inputs to the RobotDrive mecanum_drive_cartesian library(deadzoned, of course) for field orientated drive.  All of these being true(wheels orientated properly and forming a square in the robot, using librarys and the motors are setInverted as needed), this produces a robot drive that can strafe in any direction at full speed without changing orientation-theoretically.

This was problematic during development.  First of all, the prototypes wheels were not set correctly (rollers) so it made all attempts and all variations of using libraries to drive.  Wheels would fight each other and nothing would give me proper drive output.  There are many problems after you having working code for mecanum: If the wheels don't form a square, if the wheels don't have equal weight on them, if the aren't EXACTLY the right height, the robot won't drive properly.  Even with all these things working, mecanum is still VERY bouncy and if you picking up things(Like in 2015 FRC), the change in weight will make the mecanum drive askew. Mecanum has major benefits, but honestly, does not have much torque or accuracy.  

**Nav6 MXP**

The KauiLabs Nav6 MXP.  This sesnor can act as a gyro, accelerometer,or a magnetometer.  And it works.    