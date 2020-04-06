# Overview    

The Red Legs robot is an integration of mechanical and electrical parts which are controlled by software. Essentially, it is a pair of legs connected by a pelvis. There are three joints per leg - the hip joint, the knee joint, and the ankle joint. The legs are controlled by Maxon motors mounted on the legs and pelvis - there is one motor assigned to each hip and knee joint, and there are two motors assigned to each ankle joint, making a total of eight motors. 


The motors control each joint by means of hefty strings or thin ropes which are wound at one end around the motor spindle, and at the other around a pulley or a shaft which is a part of the joint. By means of these ropes, power can be transferred from each motor to each joint, and this power can be modulated to control the joints in any way desired.

Each joint has a digital encoder affixed to it. These encoders essentially measure the rotational angles of the joints. For example, when the left knee bends, the digital encoder will send a signal which can be decoded to determine exactly how much the left knee bent (60 degrees, for instance). The digital encoders send all of their signals directly to the main control board.

There is also a pressure sensor on the bottom of the corner of each foot. These send back data which can be decoded to determine how the robot's weight is distributed over its feet, and adjustments can be made as necessary to ensure that the robot stays balanced. The pressure sensors also send all of their signals directly to the main control board.

For each motor, there is a microcontroller - a little circuit board which takes orders from the main control board, and regulates the amount of current flowing from the power distribution board to each motor based off of those orders.

The main control board is the part which takes the data from the sensors, and from the Attitude and Heading Reference System (AHRS). The main control board is programmed to manipulate the joints (first through the microcontrollers, and then through the motors) based off of all of this sensory data it constantly receives.



The software used to control the robot is.......................................................



The power for the entire system comes from a 36 volt battery which is mounted on top of the pelvis, and is directly wired to the power distribution board. The power distribution board simply splits the current drawn from the battery, channeling it to each motor. It does not have anything to do with determining how much power goes to each motor, that is the task of the main control board, again, the power distribution board is just a set of channels for current to flow through.

Finally, there is an electrical contactor installed on the pelvis. This is wired to an emergency stop switch so that at any time, if anything goes wrong and causes the robot to become dangerous, the operator need only push the emergency stop switch, and the contactor switch will open cutting off all power to the robot.

The other pages in the wiki contain a more in depth look at the components and operation of the robot.