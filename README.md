# Modular Train-Inspired Line Follower

A two-car line-following robot built for **Mechatronics Laboratory 1** at Kyoto University of Advanced Science (KUAS). It is a team project with four members.

![The robot](images/robot.jpg)

## What it does

- Follows a line using **5 IR sensors** and **PID control**.
- Stops when the **ultrasonic sensor** (HC-SR04) detects an obstacle, then drives a fixed avoidance route around it.
- Has a **train-style body**: a front car and a rear car joined by a 3D-printed **universal joint**, so it can bend through turns.

| Front car | Rear car |
|---|---|
| Microcontroller, IR sensors, ultrasonic sensor, motor driver, motors and wheels | Batteries only (kept light) |

<p>
  <img src="images/design-bent.jpg" width="45%" alt="Robot bent through a turn">
  <img src="images/design-straight.jpg" width="28%" alt="Robot straight">
</p>

## Hardware

- **Microcontroller:** STM32F303K8
- **Motor driver:** DRV8835 (2 DC motors)
- **Sensors:** 5 IR sensors (hand-soldered board), HC-SR04 ultrasonic sensor
- **Power:** 9V for the logic, 2.4V battery pack for the motors
- **CAD:** Fusion 360 (universal joint, mounts, chassis)

## My role

- **Control software:** I led the control algorithm and fine-tuned the robot's program, mainly the PID line following.
- **Circuits:** I built the circuits together with Senesh.
- **Concept:** I worked with the team on the overall two-car design.

## Team

| Member | Main work |
|---|---|
| Colin Kohchet-Chua | Control algorithm, PID tuning, circuits, concept |
| Senesh Jayawickrama | Circuits |
| Kyi Sin Lin | Chassis, 3D modeling, assembly |
| Zaur Nabiiev | Circuit and chassis support |

## Build process

1. **Sketch:** We drew the parts by hand to set the sizes and check that the joint could work.
2. **CAD:** We modeled the universal joint and two mounts in Fusion 360. We glued the Y–Z axis so the robot turns more accurately.
3. **Refine:** The 3D-printed parts were not perfect, so we used metal bolts as shafts and nuts as fasteners. We also cut the front chassis so the wheels could turn freely.
4. **Circuits:** We hand-soldered two boards on perfboard: a 5-IR sensor board and a main board with the microcontroller and motor driver.

<p>
  <img src="images/joint-cad.jpg" width="32%" alt="Universal joint CAD">
  <img src="images/chassis-cad.jpg" width="32%" alt="Chassis with joint mounts">
  <img src="images/joint-bolts.jpg" width="32%" alt="Joint with bolts and nuts">
</p>

<p>
  <img src="images/ir-sensor-board.jpg" width="48%" alt="IR sensor board">
  <img src="images/main-board.jpg" width="40%" alt="Main board">
</p>

**Circuit diagram**

![Circuit diagram](images/circuit-diagram.png)

## Problems and fixes

| Problem | Fix |
|---|---|
| **Drag and inertia from the rear car.** The rear car's wheels added friction and weight that the front motors had to drag along, which made movement and turning less smooth. | Replaced the rear wheels with a single **ball caster** to cut friction, and switched to a **gearbox with more torque** so the front motors could pull the rear car easily. |
| **Loose connections** on the IR sensor board and the motor driver. Wires could lose contact while the robot moved, making sensor readings and motor control unreliable. | **Re-soldered** the weak joints on both perfboards so the connections stayed solid during runs. |
| **PID values were hard to tune.** Finding the right K constants (Kp, Ki, Kd) took many tries, and each change could only be checked with a full run on the track. | Tuned the constants **step by step through repeated test runs**: change one value, run the track, watch the result, and adjust again until the robot followed the line smoothly. |
| **Measuring the obstacle-avoidance route.** The robot follows a fixed route around the obstacle, so the turn angles and distances had to be just right for it to find the line again. | Worked out the route's turn and distance corrections **through trial and measurement**, testing until the robot could go around the obstacle and return to the line. |

## Results

- The robot followed the line well in tests before the final day.
- On presentation day it performed poorly. Likely causes were the room lighting (IR sensor thresholds), a loose joint, and battery level.
- Budget: we spent ¥1,622 (3D printing ¥402, IR sensors ¥1,220) leaving ¥8,378 of the ¥10,000 budget. We mostly used parts provided by the university.

## What I learned

- **Calibrate sensors in the real environment** before a run. Lighting changes IR readings.
- **Test more, under real conditions.** Lab tests passing does not mean it will work on the day.
- **PID tuning is a feedback loop of its own:** change one value, test, and repeat.
