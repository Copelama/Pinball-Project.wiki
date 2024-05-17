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

To start this design, I measured the distances that a system would need to cover and the diameter of a pinball in order to determine how wide the pipe should be, the results of these measurements are shown above. I then modelled the system in Fusion Autodesk to determine the scale of this system and the parts needed. I then worked to attempt to acquire the PVC pipe needed to make the design, then the system would have been assembled and tested, only to discover that a five volt solenoid would not have enough power to launch the ball through the pipes. I also attempted to make a conveyer system to bring the ball back to the launcher, however there was not enough space to implement that design. What makes this solution unique is that it is the most space conscious and least power hungry solution out of all possible options, since it only requires a length of pipe and a solenoid, which only requires five volts to power. This reduces its footprint on the machine and its power consumption, allow it to be used with an Arduino Uno, which can only supply a maximum of five volts to any given device. 

---

## Struggles

The main issue with this design is that a five volt solenoid will not have enough power to launch the ball through the system, meaning that it cannot be powered under the given design parameters. I also was not able to get ahold of PVC piping as I do not have a car or any way to get to a hardware store that had PVC piping. I was also assigned this project last minute, with my group assigning it to me despite originally going to design the setup for the goalie moving back and forth. They also always met when the lab for this class was going on, despite me telling them I could not make it, them having my class schedule, and offering other times I could meet and offering my assistance if needed (which they never asked). So I had to get this design together near the end. I was also not allocated any space on any of the microcontrollers used and nowhere to get power from. I originally attempted to use a belt system to move the ball from the return slot to the input for the launcher, but that was not going to work as there was not enough space. I also found that given the low output of the solenoid, designing the system would be difficult as it would not work to begin with given the path that the ball must go down. I also would have had no way to power the system as no space on the Arduino Uno was allocated for my design, leaving me to have to figure out anything. So the main struggles for this project were hardware limitations and group disorganization and an uncooperative group.