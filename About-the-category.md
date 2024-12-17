# What is a sumo robot?
A sumo robot is a form of competition robot, in this category, the robots will battle and try to get each other out of the ring called "Dohyo", the sumo robots have a size of 200mm * 200mm and a weight of 3kg.

# What is a minisumo robot
The minisumo robot was born as an alternative to the previously mentioned sumo category, these types of robots are much easier to build and way less expensive
They are one of the most popular categories (if not the most popular) in the competition robot world. There are many competitions around the globe, in countries like Japan, Mexico, Brazil, Romania, Turkey, etc.
## Specifications of a minisumo robot
* size: 100mm * 100mm (or less)
* weight: 500g (or less)
* has to move physically (can't stay just in one place of the dohyo)
* has to be autonomous

# Rules of the category
The rules change depending on the tournament organizer, but in the majority of the cases the battle sequence is pretty similar.
Usually the combat will develop as follows:
1. Place the robot in the dohyo
2. Activate the robot using a start module
3. Battle until a robot it's out of the dohyo
4. Repeat until a winner is decided

## The dohyo
The dohyo is the ring where the robots will battle, this is a circular arena, usually made from wood, it's 77cm in diameter. This dohyo is black with a white border, the border is called "Tawara" and has a thickness of 25mm
![Minisumo Dohyo](https://github.com/user-attachments/assets/39eb45a3-48e6-4f3c-a6fb-0c6057f3a6fc)

## The start module
In most of the tournaments, you will have to use what is called a "Start module" this module is an IR receiver, that, get IR signals from what we call "Judge controller" which is a IR remote that send different signals to the start module so the robot can perform certain actions, these actions are usually *bind* *go* and *stop*. These remotes are used so that the robots can be activated simultaneously and without the intervention of the robot makers, that way, the fight is more equal.\\
The most common start modules are:\\
* Jsumo: used in brazil, all japan sumo tournament, turkey, etc. probably the most used start module around the world.
* RobotStartModule: used in most of european competitions, like RoboChallenge. There are guides of how to implement and make your own in [their page](https://p1r.se/startmodule/).
* IngenieroMaker: used in mexican competitions.
