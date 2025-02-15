Welcome to COLTech9059's 2025Competition-Swerve wiki!
This will be a home for all our active branch information, roadmap, and general documentation for the season.

**Resources:**

[COLTech Website](https://www.coltech9059.org/)

[COLTech Github](https://github.com/COLTech9059)

**Active branches:**

_main_ - This is the default branch, and houses the latest tested version of our program. This branch requires pull requests, and only receives merges when the new features have been thoroughly tested and deemed functional.

_dev_ - This is the branch we use for adding and testing new code, and all changes on this branch will either be removed or merged into _main_. Most of our time will be spent on this branch, as it houses every iteration of our program.

_cage-training_ - This is a temporary branch designed for training our newer programmers on a simple subsystem. A detailed description of the criteria, constraints, and other necessary information has been written in the subsystem file for guidance. Changes will only be pushed to this branch once a more experienced programmer has reviewed them to make sure the new team members are learning smoothly.

_elevator-testbed_ - This branch contains our experimental code for the rack & pinion elevator. This branch may or may not be pushed to dev, as we have not finished our elevator yet, and haven't had an opportunity to test.

_backup-coral_ - This is the branch housing our backup manipulator code, just in case something goes wrong with the elevator. This branch will likely not be merged into main at any point, as it is intended to be a last resort if things go awry.


**Roadmap**

Functional Swerve by 1/28/25: _Completed_

Swerve Tested & Optimized by 2/1/2025: _Completed 2/3/35_

LED Testing from 1/11/25 - ???: _TBD_

LEDs Functional by ???: _TBD_

Elevator Functional by ???: _TBD_

PathPlanner Autonomous Testing by 2/3/25: _Began 2/5/2025_ , Finished 2/15/25

PathPlanner Autonomous Functional by 2/15/25: Completed 2/15/25

PathPlanner Teleop Testing by ???: _TBD_

PathPlanner Teleop Functional by ???: _TBD_


**General Documentation**

New Subsystems:

_elevator_: A motor driven elevator mechanism that contains the additional systems required to manipulate game pieces

      -Elevator - Contains the highest level, abstracted methods that the rest of the program uses

      -ElevatorIO - Class architecture meant to be overridden by the hardware classes

      -ElevatorIOSpark - Contains method overrides for the IO class, and uses a SparkMax motor controller 


_cage_: A simple motor driven mechanism to lift the robot off the deep cage

      -Cage - Contains the highest level, abstracted methods that the rest of the program uses

      -CageIO - This file has not been made yet

      -CageIOSpark - This file has not been made yet


_leds_: A basic LED interface subsystem that uses the REV Blinkin to control a 5V LED strip

      -LEDs - Contains the highest level, abstracted methods that the rest of the program uses

      -LEDsIO - Class architecture meant to be overridden by the hardware classes

      -LEDsIOBlinkin - Contains method overrides for the IO class, and uses a Spark motor controller to represent the Blinkin



Tasks In Progress: 

Robot Frame Reconstruction - The frame is being reconstructed to a new size, and the swerve modules are being cleaned & reassembled (Completed)

Basic Swerve Testing - We are currently testing basic swerve functionality, data logging, and calculation of PID gains (Completed)

LED Testing - The LED strips and Blinkin LED driver are being tested without the program, though we plan to incorporate it later

CAD Modeling - The CAD model of the robot is being actively worked on, and will be approaching completion soon

Elevator Prototype Construction - A functional prototype of the elevator mechanism is being constructed
