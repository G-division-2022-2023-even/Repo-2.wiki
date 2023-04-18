# Pertinent Information about Industrial Robots
## Coordinate systems used to control movements

A Robot's motion can be controlled via various equipment and mainly 4 configurations:
1) Cartesian Coordinates: These robots have mainly linear principle axis controls ie they can move in straight lines than rotations. They are mainly controlled by 3 mutually perpendicular P joints that correspond to X,Y and Z axes. These robots are highly reliable to work in a 3D space.
Source: https://en.wikipedia.org/wiki/Cartesian_coordinate_robot

2) Cylindrical Coordinates: Here a cylindrical coordinate system is used and the axes of the robot are aligned in the same way. The motion of the main arm is mainly up and down. Source: http://www.robotpark.com/academy/all-types-of-robots/stationary-robots/cylindirical-robots/#:~:text=Cylindrical%20Coordinate%20Robots%20are%20robots,%2Dspot%20welding%2C%20and

3) Polar Coordinate: In this case, the coordinates of the robotic parts are measured via the distance and angle from a given reference. These are mainly used for rotational applications. The arm consists of two rotatory joints, one for the arm movement and the other for the rotation of the palm.
Source: https://processsolutions.com/what-are-the-different-types-of-industrial-robots-and-their-applications/#:~:text=Polar%20Robots%2C%20or%20spherical%20robots,have%20a%20spherical%20work%20envelope.

4) Jointed arm (Articulated) robots: An articulated robot uses all the three revolute joints to access its work space. Usually the joints are arranged in a “chain”, so that one joint supports another further in the chain. This enables the robot to use a continuous path as per the requirement
source: https://en.wikipedia.org/wiki/Articulated_robot 

## The basic components of a robot

|Sl.No|Components| Description |Links|Picture|
|-----|---------------------|------------------|---------|--------|
|1|Grippers|They help the robot to pick up and hold object. They come under manipulator Linkages|https://www.universal-robots.com/blog/types-of-grippers-used-in-manufacturing/#:~:text=What%20is%20a%20gripper%3F,pick%20%26%20place%20and%20machine%20tending.|![](https://www.automate.org/images/ogImages/RIA-blog-Industrial-robot-arm-877026152_594x594.jpeg)
|2|Actuators(Motors)|Used to provide motion to the required components in the robot. They are powered by electricity and mainly covert it to mechanical power|https://www.futurelearn.com/info/courses/begin-robotics/0/steps/2860#:~:text=An%20actuator%20is%20a%20device,a%20robot%20arm%20to%20rotate.|![](https://www.elprocus.com/wp-content/uploads/Robot-Actuator.jpg)
|3|Sensors|They are used to sense any kind of change in the surroundings to which the robot can respond|https://www.futurelearn.com/info/courses/begin-robotics/0/steps/2860#:~:text=An%20actuator%20is%20a%20device,a%20robot%20arm%20to%20rotate.|![](https://upload.wikimedia.org/wikipedia/commons/d/de/%D0%A0%D0%BE%D0%B1%D0%BE%D1%82%D0%B8%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D1%96_%D0%B4%D0%B0%D1%82%D1%87%D0%B8%D0%BA%D0%B8.jpg)
|4|Transmission|This is used between actuator and grippers and is used to control/maintain the speed of motors|https://en.wikipedia.org/wiki/Transmission_(mechanical_device)|![](https://www.researchgate.net/publication/224224811/figure/fig3/AS:667774326145026@1536221214106/Robot-and-transmission-mechanism-a-Links-comprising-MABEL-Csp-T-Csh-Th-and-Sh.png)
|5|Controllers (ex. Arduino)|They provide intelligence to the entire robotic system and use the necessary software to make the robot funtion as per the need|https://robotsdoneright.com/Articles/robotic-controller.html|![](https://upload.wikimedia.org/wikipedia/commons/3/38/Arduino_Uno_-_R3.jpg)
The general information has been taken from the following source: https://www.youtube.com/watch?v=JD9v2zR_MRw&t=20s&ab_channel=PooriPadhai



               



