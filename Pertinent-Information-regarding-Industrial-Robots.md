GATHERING PERTINENT INFORMATION

Pertinent Information about Industrial Robots Coordinate systems used to control movements A Robot's motion can be controlled via various equipment and mainly 4 configurations:

Cartesian Coordinates: These robots have mainly linear principle axis controls ie they can move in straight lines than rotations. They are mainly controlled by 3 mutually perpendicular P joints that correspond to X,Y and Z axes. These robots are highly reliable to work in a 3D space. Source: https://en.wikipedia.org/wiki/Cartesian_coordinate_robot

Cylindrical Coordinates: Here a cylindrical coordinate system is used and the axes of the robot are aligned in the same way. The motion of the main arm is mainly up and down. Source: http://www.robotpark.com/academy/all-types-of-robots/stationary-robots/cylindirical-robots/#:~:text=Cylindrical%20Coordinate%20Robots%20are%20robots,%2Dspot%20welding%2C%20and

Polar Coordinate: In this case, the coordinates of the robotic parts are measured via the distance and angle from a given reference. These are mainly used for rotational applications. The arm consists of two rotatory joints, one for the arm movement and the other for the rotation of the palm. Source: https://processsolutions.com/what-are-the-different-types-of-industrial-robots-and-their-applications/#:~:text=Polar%20Robots%2C%20or%20spherical%20robots,have%20a%20spherical%20work%20envelope.

Jointed arm (Articulated) robots: An articulated robot uses all the three revolute joints to access its work space. Usually the joints are arranged in a “chain”, so that one joint supports another further in the chain. This enables the robot to use a continuous path as per the requirement source: https://en.wikipedia.org/wiki/Articulated_robot

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Table with Empty Boxes</title>
    <style>
        table {
            width: 100%;
            border-collapse: collapse;
            margin: 20px 0;
        }
        table, th, td {
            border: 1px solid black;
        }
        th, td {
            padding: 10px;
            text-align: center;
        }
        input {
            width: 100%;
            height: 20px;
            text-align: center;
        }
    </style>
</head>
<body>
    <h2>Components Table</h2>
    <table>
        <thead>
            <tr>
                <th>Sl. No.</th>
                <th>Component</th>
                <th>Description</th>
                <th></th>
            </tr>
        </thead>
        <tbody>
            <!-- Row 1 -->
            <tr>
                <td>1</td>
                <td>Grippers</td>
                <td>They help the robot to pick up and hold object. They come under manipulator Linkages </td>
                <td>https://www.universal-robots.com/blog/types-of-grippers-used-in-manufacturing/#:~:text=What%20is%20a%20gripper%3F,pick%20%26%20place%20and%20machine%20tending.<https://www.universal-robots.com/blog/types-of-grippers-used-in-manufacturing/#:~:text=What%20is%20a%20gripper%3F,pick%20%26%20place%20and%20machine%20tending.></td>
            </tr>
            <!-- Row 2 -->
            <tr>
                <td>2</td>
                <td>Actuators(Motors)</td>
                <td><html>
<body>
<!--StartFragment-->Used to provide motion to the required components in the robot. They are powered by electricity and mainly covert it to mechanical power


<!--EndFragment-->
</body>
</html https://www.futurelearn.com/info/courses/begin-robotics/0/steps/2860#:~:text=An%20actuator%20is%20a%20device,a%20robot%20arm%20to%20rotate. ></td>
                <td>https://www.futurelearn.com/info/courses/begin-robotics/0/steps/2860#:~:text=An%20actuator%20is%20a%20device,a%20robot%20arm%20to%20rotate.<input type="text" placeholder="Enter Value"></td>
            </tr>
            <!-- Row 3 -->
            <tr>
                <td>3</td>
                <td>Sensors</td>
                <td>They are used to sense any kind of change in the surroundings to which the robot can respond</td>
                <td>https://www.futurelearn.com/info/courses/begin-robotics/0/steps/2860#:~:text=An%20actuator%20is%20a%20device,a%20robot%20arm%20to%20rotate.<input type="" placeholder=""></td>
            </tr>
            <!-- Row 4 -->
            <tr>
                <td>4</td>
                <td>Transmission</td>
                <td>This is used between actuator and grippers and is used to control/maintain the speed of motors</td>
                <td>https://en.wikipedia.org/wiki/Transmission_(mechanical_device)<input type="text" placeholder="Enter Value"></td>
            </tr>
            <!-- Row 5 -->
            <tr>
                <td>5</td>
                <td>Controllers (ex. Arduino)</td>
                <td>They provide intelligence to the entire robotic system and use the necessary software to make the robot funtion as per the need</td>
                <td>https://robotsdoneright.com/Articles/robotic-controller.html<input type="text" placeholder="Enter Value"></td>
            </tr>
            <!-- Row 6 -->
            <tr>
                <td>6</td>
                <td>Electric Actuators</td>
                <td>DC Motors: 1)Steppers :A stepper motor, also known as step motor or stepping motor, is a brushless DC electric motor that divides a full rotation into a number of equal steps. The motor's position can be commanded to move and hold at one of these steps without any position sensor for feedback (an open-loop controller), as long as the motor is correctly sized to the application in respect to torque and speed.</td>
                <td>https://en.wikipedia.org/wiki/Main_Page<input type="text" placeholder="Enter Value"></td>
            </tr>
            <!-- Row 7 -->
            <tr>
                <td>7</td>
                <td></td>
                <td>BLDC motors :A brushless DC electric motor (BLDC), also known as an electronically commutated motor, is a synchronous motor using a direct current (DC) electric power supply. It uses an electronic controller to switch DC currents to the motor windings producing magnetic fields which effectively rotate in space and which the permanent magnet rotor follows.</td>
                <td>https://en.wikipedia.org/wiki/Main_Page<input type="text" placeholder="Enter Value"></td>
            </tr>
            <!-- Row 8 -->
            <tr>
                <td>8</td>
                <td></td>
                <td>H-Bridge: A H-bridge is an electronic circuit that switches the polarity of a voltage applied to a load. These circuits are often used in robotics and other applications to allow DC motors to run forwards or backwards.</td>
                <td>https://en.wikipedia.org/wiki/Main_Page<input type="text" placeholder="Enter Value"></td>
            </tr>
            <!-- Row 9 -->
            <tr>
                <td>9</td>
                <td></td>
                <td>Brushed DC Motors: A brushed DC electric motor is an internally commutated electric motor designed to be run from a direct current power source and utilizing an electric brush for contact.</td>
                <td>https://en.wikipedia.org/wiki/Main_Page<input type="text" placeholder="Enter Value"></td>
            </tr>
            <!-- Row 10 -->
            <tr>
                <td>10</td>
                <td></td>
                <td>Drivers:Motor drivers acts as an interface between the motors and the control circuits. Motor require high amount of current whereas the controller circuit works on low current signals. So the function of motor drivers is to take a low-current control signal and then turn it into a higher-current signal that can drive a motor.</td>
                <td>https://en.wikipedia.org/wiki/Main_Page<input type="text" placeholder="Enter Value"></td>
            </tr>
        </tbody>
    </table>
</body>
</html>































