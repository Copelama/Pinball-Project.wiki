## Introduction

My group and I implemented a version of pinball using a cardboard frame and a series of electromechanical embedded systems. Specifically, the theme of our game was based on the Celtic Football Club. For this system, I developed a ball return system to return the ball from behind the flippers to the launcher. I designed the hardware and software for this system.

---

Below are images of the return pipe system and the wiring diagram for the solenoid. 

<p align="center">
<img src="https://core-electronics.com.au/media/wysiwyg/tutorials/aidan/Solenoid-Fritz-2.png" height=50% width=35%>
<img src="https://github.com/Copelama/Pinball-Project/blob/main/FinalProjectAssets/PipingSystem.png" height=35% width=35%>
</p>

--- 

## Pipe System

The pipe system was simulated in Fusion Autodesk. It consists of PVC piping of varying lengths and an inner diameter of 16mm. This diameter was selected as the ball is 15.3mm on average, the 16mm value ensures that the ball will fit through the pipes. The pipe is meant to get the ball from the return slot below to the small hole on the top right side of the machine as shown below. 

<p align="center">
<img src="https://github.com/ChrisLalloMiami/ECE484-Final-Individual-Project/assets/118037135/810a6765-e1dd-4360-a01b-92ed8cbd95cb" height=35% width=35%>
<p>

To enter this system, the ball goes behind the paddles and down a small slot that funnels it into a slot where the solenoid can launch it when a button is pressed. 

---

## Wiring 

The wiring for the system is very simple as seen above, consisting of a button that is connected to an Arduino Uno analog input pin and ground, and the solenoid which is wired to the button and a digital output of the Arduino Uno. The resistor and diode are used for current protection to prevent the solenoid from being damaged. 

---
## Design Process
---

## Struggles

The main issue with this design is that a five volt solenoid will not have enough power to launch the ball through the system, meaning that it cannot be powered under the given design parameters.