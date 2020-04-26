# Battery
Red Legs is powered by a 36V, 10.4Ah Li-ion battery. The battery is meant for electric scooter applications, and could be found on [Amazon](https://www.amazon.com/dp/B00XP531VW?tag=outdoorgearco2-20&linkCode=ogi&th=1&psc=1) and [TaiwanTrade](https://www.taiwantrade.com/product/bottle-battery-pack-lithium-li-ion-battery-36v-e-bike-lithium-ion-battery-1427858.html#). Battery voltage ranges from 28V to 42V, according to manufacturer specs, though voltage can reach 50V at full charge.

# E-Stop

An emergency stop button mechanism was installed in order to stop power to the robot in case of malfunctions. The E-stop was ordered from [Amazon](https://www.amazon.com/Nxtop-Position-Momentary-Emergency-Mushroom/dp/B07G76MMMZ) and is rated for 10A. Since the robot can pull up to 30A of power, an additional contactor rated for 30A was added to the system as a relay to the E-stop. The contactor can be found at [White-Rodgers](https://www.mouser.com/ProductDetail/White-Rodgers/70-120224?qs=oTUMjHQZwx0uhry3UvzJBg%3D%3D). 

# Power Distribution PCB
[[https://github.com/bmwaugh/red_legs20/blob/master/assets/wiki/powerboard_pcb.jpg|alt=powerboard]]

Power was distributed to peripherals (motors/control board) using a custom PCB. This is a simple parallel power circuit, and the schematic can be found in [pcb/RedLegs_pwrbrd](https://github.com/bmwaugh/red_legs20/tree/master/pcb/RedLegs_pwrbrd). There are 12 connectors, 1 for each of the 10 motors, 1 for power board, along with a spare connector for future peripherals. 

Included on the power board is an power indicator LED. 

## Fuses
As a safety feature, fuses are implemented to stop the battery from being overdrawn. A hard limit of 30A was placed using the main fuse on the power board, and each individual connector was given at most 3A. 

The fuses are mini bladed automotive fuses for ease of installation and replacement. 