
# GATHERING PERTINENT INFORMATION
Pertinent Information about Industrial Robots
Coordinate systems used to control movements
A Robot's motion can be controlled via various equipment and mainly 4 configurations:

Cartesian Coordinates: These robots have mainly linear principle axis controls ie they can move in straight lines than rotations. They are mainly controlled by 3 mutually perpendicular P joints that correspond to X,Y and Z axes. These robots are highly reliable to work in a 3D space. Source: https://en.wikipedia.org/wiki/Cartesian_coordinate_robot

Cylindrical Coordinates: Here a cylindrical coordinate system is used and the axes of the robot are aligned in the same way. The motion of the main arm is mainly up and down. Source: http://www.robotpark.com/academy/all-types-of-robots/stationary-robots/cylindirical-robots/#:~:text=Cylindrical%20Coordinate%20Robots%20are%20robots,%2Dspot%20welding%2C%20and

Polar Coordinate: In this case, the coordinates of the robotic parts are measured via the distance and angle from a given reference. These are mainly used for rotational applications. The arm consists of two rotatory joints, one for the arm movement and the other for the rotation of the palm. Source: https://processsolutions.com/what-are-the-different-types-of-industrial-robots-and-their-applications/#:~:text=Polar%20Robots%2C%20or%20spherical%20robots,have%20a%20spherical%20work%20envelope.

Jointed arm (Articulated) robots: An articulated robot uses all the three revolute joints to access its work space. Usually the joints are arranged in a “chain”, so that one joint supports another further in the chain. This enables the robot to use a continuous path as per the requirement source: https://en.wikipedia.org/wiki/Articulated_robot
## The basic components of a robot

|Sl.No|Components| Description |Links|Picture|
|-----|---------------------|------------------|---------|--------|
|1|Grippers|They help the robot to pick up and hold object. They come under manipulator Linkages|https://www.universal-robots.com/blog/types-of-grippers-used-in-manufacturing/#:~:text=What%20is%20a%20gripper%3F,pick%20%26%20place%20and%20machine%20tending.|![](https://www.automate.org/images/ogImages/RIA-blog-Industrial-robot-arm-877026152_594x594.jpeg)
|2|Actuators(Motors)|Used to provide motion to the required components in the robot. They are powered by electricity and mainly covert it to mechanical power|https://www.futurelearn.com/info/courses/begin-robotics/0/steps/2860#:~:text=An%20actuator%20is%20a%20device,a%20robot%20arm%20to%20rotate.|![](https://www.elprocus.com/wp-content/uploads/Robot-Actuator.jpg)
|3|Sensors|They are used to sense any kind of change in the surroundings to which the robot can respond|https://www.futurelearn.com/info/courses/begin-robotics/0/steps/2860#:~:text=An%20actuator%20is%20a%20device,a%20robot%20arm%20to%20rotate.|![](https://upload.wikimedia.org/wikipedia/commons/d/de/%D0%A0%D0%BE%D0%B1%D0%BE%D1%82%D0%B8%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D1%96_%D0%B4%D0%B0%D1%82%D1%87%D0%B8%D0%BA%D0%B8.jpg)
|4|Transmission|This is used between actuator and grippers and is used to control/maintain the speed of motors|https://en.wikipedia.org/wiki/Transmission_(mechanical_device)|![](https://www.researchgate.net/publication/224224811/figure/fig3/AS:667774326145026@1536221214106/Robot-and-transmission-mechanism-a-Links-comprising-MABEL-Csp-T-Csh-Th-and-Sh.png)
|5|Controllers (ex. Arduino)|They provide intelligence to the entire robotic system and use the necessary software to make the robot funtion as per the need|https://robotsdoneright.com/Articles/robotic-controller.html|![](https://upload.wikimedia.org/wikipedia/commons/3/38/Arduino_Uno_-_R3.jpg)
The general information has been taken from the following source: https://www.youtube.com/watch?v=JD9v2zR_MRw&t=20s&ab_channel=PooriPadhai
|  6 |    Electric Actuators   |     DC Motors: 1)Steppers :A stepper motor, also known as step motor or stepping motor, is a brushless DC electric motor that divides a full rotation into a number of equal steps. The motor's position can be commanded to move and hold at one of these steps without any position sensor for feedback (an open-loop controller), as long as the motor is correctly sized to the application in respect to torque and speed. |https://en.wikipedia.org/wiki/Main_Page|
| 7  ||BLDC motors :A brushless DC electric motor (BLDC), also known as an electronically commutated motor, is a synchronous motor using a direct current (DC) electric power supply. It uses an electronic controller to switch DC currents to the motor windings producing magnetic fields which effectively rotate in space and which the permanent magnet rotor follows.|https://en.wikipedia.org/wiki/Main_Page|
| 8  ||H-Bridge: A H-bridge is an electronic circuit that switches the polarity of a voltage applied to a load. These circuits are often used in robotics and other applications to allow DC motors to run forwards or backwards.|https://en.wikipedia.org/wiki/Main_Page|
| 9  ||Brushed DC Motors: A brushed DC electric motor is an internally commutated electric motor designed to be run from a direct current power source and utilizing an electric brush for contact.|https://en.wikipedia.org/wiki/Main_Page|
| 10   ||Drivers:Motor drivers acts as an interface between the motors and the control circuits. Motor require high amount of current whereas the controller circuit works on low current signals. So the function of motor drivers is to take a low-current control signal and then turn it into a higher-current signal that can drive a motor.|https://en.wikipedia.org/wiki/Main_Page|






