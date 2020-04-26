Welcome to the Red Legs MQP Wiki - A platform for bipedal robotics research and development.

# Overview 

## Mechanical System
For an in-depth study of the mechanical structure of the robot, take a look at the project report written by Chernyak, the fellow who originally began building Red Legs in 2011.

The metal frame of the robot has a non-conductive coating - a shrewd idea since the robot is strung all over with electrical wiring.

Really, much of the thought that went into designing the mechanical aspects of the robot can certainly be left out of this wiki as they are either obvious to the observer, or they need not be understood in order to proceed with the Red Legs journey. Of course, some of the stress analysis and such will need to be studied for gait calculations, and so that the system can be calibrated.

The main thing to be discussed in this wiki page is one of the main mechanical principles used in Red Legs. Red Legs is built with a series elastic actuator (SEA) system. The idea behind SEA in a robot is that rather than having to engage the joint motors to both bend and unbend the limbs, the motors will only have to bend the limbs. The work of unbending the limbs is done mechanically by, at least in Red Legs' case, springs and strings. When the motor bends a limb, the spring attached to that limb will stretch, putting tension on the limb to straighten back out. When Red Legs wants to straighten his limb again, he needs only to gently and gradually decrease the torque in the working motor, allowing the spring to steadily straighten the limb. This method decreases the amount of work the motors have to do, which results in less draw on the battery. This in turn makes it possible to run Red Legs longer, and with a smaller battery.

## Electrical System

The electrical system begins with the battery. This is a 36 volt, 10 Ah LiMnO2 battery, selected by the MQP team that worked on Red Legs in 2017. The MQP team from 2017 selected this battery over other selections because of it is lightweight, because it has a sturdy aluminum shell, and because they calculated that it has the capability to sustain the robot's power needs for two hours with a depth of discharge equal to 50%.

This battery is wired directly to the power distribution board, which channels the current drawn from the battery to the individual motors. Because the motors will constantly be adjusting the position of the joints in order to walk, each motor will have an ever changing power need. This means that the amount of current put out by the battery will constantly be fluctuating, and the amount of current flowing through any given trace on the power distribution board is constantly subject to change as well. Thus, for the safety of operators as well as the robot itself, a fuse rated for asd has been installed on the power distribution board before the current begins to branch to the individual motors. In addition, fuses rated for asd have been installed on the power distribution board before each individual connector to ensure that none of the motors draw an unsafe amount of current. asd... get schematic from Nam ...asd The schematic for the power distribution board is at the bottom of this page.

There is also a main control board which is used to receive and process sensory data, and then to, based off of this sensory information, to control the microcontrollers. The main control board is built with asd... information needed from Nam at this point ...asd

Each microcontroller is an off the shelf part, and has been included in the electrical system in order to regulate power to each motor. Thus, each motor is paired with a microcontroller. Each microcontroller receives instructions from the main control board telling it how much current to tell the motor it is paired with to draw. asd... part numbers/better way to describe the relationship that the microcontroller has with the motors or with the main control board ...asd

The motors can be controlled, simply put, by regulating the amount of current directed to them.