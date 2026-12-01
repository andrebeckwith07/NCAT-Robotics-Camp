<img src="images/cover.png" alt="Design and Robotics Camp: a robotic arm, a gear, and a small mBot robot" width="700">

# NC A&T Advanced Manufacturing and Robotics Summer Camp

The summer after my freshman year, I spent a week at **North Carolina A&T State University** learning engineering design and robotics. The camp was funded by the U.S. **Department of Energy** and **Department of Education**. It was split into two tracks: 3D design in Autodesk Inventor, and robotics with a small mBot robot. By the end I had built **six 3D models** and programmed the robot to do **seven different tasks** with its sensors.

| | |
|---|---|
| **Where** | North Carolina A&T State University |
| **When** | Summer 2022 (freshman year) |
| **Funded by** | U.S. Department of Energy and U.S. Department of Education |
| **Track 1** | Advanced manufacturing: 3D design in Autodesk Inventor Professional |
| **Track 2** | Robotics: block coding in mBlock on a Makeblock mBot |

## Overview

<img src="images/camp-overview.png" alt="Two tracks: six 3D models in Inventor and seven sensor programs in mBlock" width="800">

---

## Track 1: Advanced Manufacturing (Autodesk Inventor)

In the design track I used **Autodesk Inventor Professional** to build 3D models of six mechanical projects. I learned how to design single parts and then put them together into one working system. Most models started as a 2D sketch that I extruded into 3D, and some used patterns to repeat a shape all the way around.

<img src="images/cad-gallery.png" alt="My six Inventor models: turbine blades, robotic arm, wind turbine, tube notch, turbocharger impeller, and heat exchanger" width="800">

### The six models

**1. Turbine blades** — Made a circle and extruded it, started a new plane to draw one blade, then repeated the blade all the way around the circle.

**2. Robotic arm** — Five separate parts: a black base, the first and second arm sections, the pins that connect the joints, and the hand. Then I assembled all five into one arm.

**3. Wind turbine** — Built the shaft it stands on, the hub the blades sit on, and the blades, then assembled the pieces so it can spin like a real turbine.

<img src="images/models/wind-turbine-inventor.jpg" alt="The wind turbine assembly open in Autodesk Inventor, showing the parts tree" width="650">

*The wind turbine assembly open in Inventor. The panel on the left is the tree of parts that make up the model.*

**4. Tube notch** — Drew a plane with a straight line, added a second plane with a line connected to the first, then extruded it and checked that the segments and dimensions came out right.

**5. Turbocharger impeller** — Drew a circle, shaped one blade inside it, extruded the blade and the circle so they connect, then used a tool to repeat the blade all the way around.

**6. Heat exchanger** — Built the cooling plate the pipes pass through, the end plates on both sides, and all the pipes, then assembled the pipes through the plates and connected the plates together.

### What I learned from Inventor
- How to create single parts that combine into one whole creation
- How to assemble separate parts so they work together as one
- To be patient and careful, because one small mistake can mess up the whole model

---

## Track 2: Robotics (mBlock and mBot)

In the robotics track I used **mBlock** (block-based coding) to program a **Makeblock mBot** to do seven tasks using its sensors. Every program follows the same idea: **read a sensor, check a rule, then act** by driving the motors, flashing the LEDs, or playing a sound.

<img src="images/mbot-logic.png" alt="A table of all seven mBot programs: the sensor, the rule, and the action for each" width="800">

<img src="images/robot-gallery.png" alt="My mBot running each of the seven programs" width="800">

### The seven programs

**1. Line following** — The line-follower sensor under the robot reads where a black line is, and the robot drives forward, turns, or backs up to stay on it, at any speed I set.

<img src="images/code/code-line-following.png" alt="mBlock code for line following" width="520">

**2. Pick-up alarm** — If both sensor eyes read "nothing under the robot" (it's been picked up off a surface), it sounds a 700 Hz alarm until it's set back down. I can set how loud and how long.

<img src="images/code/code-alarm.png" alt="mBlock code for the pick-up alarm" width="520">

**3. Cliff detection** — Using the same sensor, the robot stops when it doesn't sense a surface ahead, so it won't drive off a table and damage itself.

<img src="images/code/code-cliff-detection.png" alt="mBlock code for cliff detection" width="520">

**4. Obstacle avoiding** — The ultrasonic sensor measures how far away an object is in centimeters. If something is closer than 10 cm, the robot turns right for about half a second to go around it. I used the on-board button to start the program.

<img src="images/code/code-obstacle-avoiding.png" alt="mBlock code for obstacle avoiding" width="560">

**5. Solar car** — The light sensor checks for a light source. When the light intensity is over 600, the robot moves at 40% power. Turn the light off and it stops.

<img src="images/code/code-solar-car.png" alt="mBlock code for the solar car" width="560">

**6. Distance measuring** — I added a text-to-speech extension so my computer could talk. The robot drives forward and uses the ultrasonic sensor to measure the distance to the object in front of it, and the computer reads the distance out loud as it gets closer.

<img src="images/code/code-distance-measuring-sensor.png" alt="mBlock code that reads the distance from the ultrasonic sensor" width="540"> <img src="images/code/code-distance-measuring-speech.png" alt="mBlock code that speaks the distance out loud" width="290">

**7. Square movement** — The robot waits for the on-board button, then repeats four times: drive forward 2 seconds, turn right 1 second, with teal and purple LEDs. When it finishes it plays a note and turns its lights green.

<img src="images/code/code-square-movement.png" alt="mBlock code for driving in a square" width="460">

### What I learned from robotics
- Every part of the code has to be in the right order and position for the robot to do what you want
- It introduced me to a different kind of programming than I was used to
- It pushed me to think outside the box

---

## What I took away from the whole camp
- **Creativity.** Some projects made me find different ways to get something to work.
- **Teamwork.** I learned to work with my peers to solve problems, record data, and give presentations.
- **Using my resources.** I taught myself a lot from things like YouTube to understand the software I was using.

## Why this camp matters to me
This was my first real look at how code can control physical machines. It taught me to pay attention to small details, solve problems when things don't work, and learn new software on my own.

## Acknowledgements
With thanks to the Department of Energy and the Department of Education, North Carolina A&T State University, and the camp's instructors and teaching assistants who ran the program.

---
*Built from my own 2022 camp presentation. Images are my Inventor models, my mBot, and my mBlock code.*
