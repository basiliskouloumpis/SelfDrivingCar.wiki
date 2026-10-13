Welcome to the SelfDrivingCar wiki!


<img width="1448" height="1086" alt="340416db-65ab-492f-a7e2-873d241d9c1e" src="https://github.com/user-attachments/assets/df4f3344-a517-4bdb-8ab0-d73d45cfcfd1" />


<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Autonomous / Self-Driving Robotic Car</h1><h2>Overview</h2><p>This project is an <strong>autonomous robotic car</strong> based on an Arduino-compatible platform. The car uses a four-wheel chassis, DC motors, a motor driver shield, a battery pack, and optional sensors to move independently, avoid obstacles, and perform basic self-driving behaviours.</p><p>The model shown in the project uses a compact 4-wheel robotic car chassis with an Arduino Uno-style controller, a motor driver board, and a wireless communication module. It can be expanded with ultrasonic sensors, infrared sensors, Bluetooth control, line-following modules, or camera-based AI control.</p><p>This project is suitable for robotics education, STEM workshops, Arduino programming, automation experiments, and introductory autonomous vehicle concepts.</p><hr><h2>Project Goals</h2><p>The main goal of the project is to build a small robotic vehicle that can:</p><ul><li><p>Move forward, backward, left, and right</p></li><li><p>Stop safely</p></li><li><p>Avoid obstacles</p></li><li><p>Follow simple movement rules</p></li><li><p>Receive commands wirelessly</p></li><li><p>Be upgraded into a more advanced autonomous vehicle</p></li></ul><p>The project introduces students to the basic principles of self-driving systems, including sensing, decision-making, and motor control.</p><hr><h2>Main Features</h2><ul><li><p>Arduino-based robotic car</p></li><li><p>Four-wheel chassis with DC motors</p></li><li><p>Motor driver shield for motor control</p></li><li><p>External battery power</p></li><li><p>Optional Bluetooth control</p></li><li><p>Optional ultrasonic obstacle detection</p></li><li><p>Optional line-following mode</p></li><li><p>Simple autonomous driving logic</p></li><li><p>Expandable design for AI and computer vision experiments</p></li></ul><hr><h2>Hardware Components</h2><p>A typical version of this robotic car includes:</p>
Component | Description
-- | --
Arduino Uno or compatible board | Main controller of the car
Motor driver shield | Controls the DC motors
4WD robot chassis | Mechanical base with four wheels
DC motors | Provide movement
Battery holder | Powers the motors and electronics
Jumper wires | Used for connections
Bluetooth module, optional | Allows wireless control
Ultrasonic sensor, optional | Detects obstacles in front of the car
Line tracking sensors, optional | Allow the car to follow a black line
Servo motor, optional | Can rotate an ultrasonic sensor left and right

<p>If a motor shield is used, the pins may already be fixed by the shield design.</p><hr><h2>Power Supply</h2><p>The car should use a battery pack suitable for the motors and controller.</p><p>Important notes:</p><ul><li><p>Do not power motors directly from the Arduino 5V pin.</p></li><li><p>Motors require more current than the Arduino can provide.</p></li><li><p>Use a dedicated battery pack for the motor driver.</p></li><li><p>Make sure the Arduino GND and motor power GND are connected together.</p></li><li><p>If the Arduino resets when the motors start, the power supply is probably too weak.</p></li></ul><p>Recommended power options:</p><pre><code class="language-text">4 x AA battery pack
or
2 x 18650 Li-ion battery pack
or
6V–9V rechargeable battery pack
</code></pre><p>The correct choice depends on the motors and motor driver.</p><hr><h2>Software Requirements</h2><ul><li><p>Arduino IDE</p></li><li><p>Arduino board package</p></li><li><p>Servo library, if a rotating sensor is used</p></li><li><p>SoftwareSerial library, if Bluetooth is connected through software serial pins</p></li></ul><p>Most required libraries are included by default in the Arduino IDE.</p><hr><h2>Example Modes</h2><h3>Manual Mode</h3><p>In manual mode, the user controls the car directly through Bluetooth or serial commands.</p><p>Example:</p><pre><code class="language-text">F → Forward
L → Left
R → Right
S → Stop
</code></pre><h3>Autonomous Mode</h3><p>In autonomous mode, the car makes simple decisions using sensor data.</p><p>Example:</p><pre><code class="language-text">If distance &gt; 30 cm:
    Move forward
Else:
    Stop
    Reverse
    Turn
</code></pre><h3>Line Following Mode</h3><p>With infrared line sensors, the car can follow a black line on a white surface.</p><p>Example:</p><pre><code class="language-text">If left sensor sees black:
    Turn left
If right sensor sees black:
    Turn right
If both sensors see white:
    Move forward
</code></pre><hr><h2>Educational Value</h2><p>This project can be used to teach:</p><ul><li><p>Arduino programming</p></li><li><p>Motor control</p></li><li><p>Sensors and actuators</p></li><li><p>Autonomous systems</p></li><li><p>Robotics logic</p></li><li><p>Basic electronics</p></li><li><p>Power management</p></li><li><p>Serial communication</p></li><li><p>Bluetooth communication</p></li><li><p>Introduction to self-driving vehicles</p></li></ul><p>It helps students understand how real autonomous vehicles combine sensors, control systems, and decision-making algorithms.</p><hr><h2>Possible Extensions</h2><p>The robotic car can be improved with additional features:</p><ul><li><p>Ultrasonic obstacle avoidance</p></li><li><p>Bluetooth mobile app control</p></li><li><p>Infrared line-following</p></li><li><p>Servo-mounted distance sensor</p></li><li><p>Speed control using PWM</p></li><li><p>Buzzer and LED indicators</p></li><li><p>Camera module</p></li><li><p>Raspberry Pi integration</p></li><li><p>OpenCV object detection</p></li><li><p>AI-based path planning</p></li><li><p>Voice control</p></li><li><p>GPS navigation</p></li><li><p>Wi-Fi dashboard</p></li><li><p>Remote control through a web interface</p></li></ul><hr><h2>Example Project Scenario</h2><p>A useful classroom scenario is to create a rescue robot simulation.</p><p>The car must move through a simple maze, avoid obstacles, and reach a target area. Students can test different algorithms and compare which one performs best.</p><p>Possible challenges:</p><ul><li><p>Avoid all obstacles</p></li><li><p>Complete the path in the shortest time</p></li><li><p>Follow a line track</p></li><li><p>Stop when an object is detected</p></li><li><p>Send a signal when the target is reached</p></li></ul><hr><h2>Troubleshooting</h2><h3>The car does not move</h3><p>Possible causes:</p><ul><li><p>Batteries are empty</p></li><li><p>Motor wires are disconnected</p></li><li><p>Motor driver is not powered</p></li><li><p>Incorrect pin mapping</p></li><li><p>Arduino code not uploaded correctly</p></li></ul><h3>The Arduino resets when motors start</h3><p>Possible causes:</p><ul><li><p>Motors are drawing too much current</p></li><li><p>Weak battery pack</p></li><li><p>Motors are powered from Arduino 5V</p></li></ul><p>Solution:</p><p>Use a separate power supply for the motors and connect all grounds together.</p><h3>The car moves in the wrong direction</h3><p>Possible causes:</p><ul><li><p>Motor wires are reversed</p></li><li><p>Left and right motors are connected incorrectly</p></li><li><p>Direction pins are reversed in the code</p></li></ul><p>Solution:</p><p>Swap the motor wires or change the direction logic in the code.</p><h3>Bluetooth does not work</h3><p>Possible causes:</p><ul><li><p>RX and TX wires are reversed</p></li><li><p>Wrong baud rate</p></li><li><p>Bluetooth module not paired</p></li><li><p>Serial pins conflict with USB programming</p></li></ul><p>Solution:</p><p>Check wiring, pair the module again, and avoid using hardware serial pins during upload if necessary.</p><hr><h2>Safety Notes</h2><ul><li><p>Do not leave the car powered on unattended.</p></li><li><p>Keep wires away from the wheels.</p></li><li><p>Do not short-circuit the battery terminals.</p></li><li><p>Use rechargeable batteries carefully.</p></li><li><p>Disconnect the battery when the project is not in use.</p></li><li><p>Test the car on the floor, not on a table, to prevent falls.</p></li><li><p>Avoid using high voltage batteries unless the motor driver supports them.</p></li></ul><hr><h2>Project Summary</h2><p>The Autonomous / Self-Driving Robotic Car is a practical Arduino robotics project that demonstrates how a small vehicle can move, sense its environment, and make simple decisions. Starting from basic motor control, the project can gradually evolve into a more advanced autonomous system using sensors, Bluetooth, cameras, or artificial intelligence.</p><p>It is an excellent project for students who want to understand the foundations of robotics and self-driving vehicle technology.</p></body></html><!--EndFragment-->
</body>
</html>