#Project Overview
Authors: Grant Watkins & Troy Thabthimthong

Class: ECE 287 - Digital Systems Design

Project Topic: Continuous Traffic game with increasing difficulty

Description of Project:

The aim of this project is to use the FPGA board to create an ongoing game where the blue block represents a car that is avoiding traffic, represented by the red blocks, via VGA. The game is played by pressing the keys to move the blue block either left or right to avoid the red blocks. As time goes on, the speed at which the red blocks approach the player increases, making the game harder over time.

Background Information:

This game is fundamentally similar to Subway Surfers or Temple Run, where the user is stationary and the environment is what moves and approaches the player. We took that concept and implemented it as a traffic game where the blue block (the car) avoids the red blocks (the traffic), which approach randomly. The traffic could appear in any of the three lanes that are available for the user to move within. As time progresses, the traffic approaches the user at an increasing speed, increasing the urgency for the player, making the game more difficult and engaging. The user presses two keys to move the car left or right to avoid the oncoming traffic. The goal of the game is to avoid colliding with any of the oncoming traffic for as long as possible.

#Project Design
cars_gam_vga.v: This module sets up the clock and instantiates the background.

car_background.v: This module holds all instantiations and the basic outline and coloring of the car and the traffic.

my_car_positions.v: This module holds the car positions depending on the input pressed and tells the car_background module which lane the car should be drawn in. The car's movement is designed so that, if it is in the left or right lane, it must pass through the middle lane to reach the opposite lane.

traffic_controller.v: This module controls the movement of the traffic and determines whether a lane is visible. This is done by the lsfr module. The lsfr generates a random value based on a seed. This value is then passed to the traffic_controller module to randomly assign an active column. "Active" means that the lane is chosen based on the random value. This value is then implemented in the traffic_visual module to visualize the traffic block in that lane.

traffic_visual.v: This module checks if the traffic is in that lane. If it is, the traffic block is colored red. The random column that is activated in the traffic_controller module is passed into this module, where the block is colored according to the lane it occupies. If the random column equals 00, it will be placed in the left lane, which has its own starting horizontal position. This process is repeated for all three lanes.

lsfr.v: This module randomly generates a number based on a seed value. This code is used to generate the traffic blocks. The module takes a 16-bit value (seed) and mixes each of the bits to generate a new value. At some point, the pattern will repeat, but it takes a significant amount of time.

collision_detector.v: This module detects whether the car collides with the traffic. It compares the coordinates and area of the car and traffic, tracking whether they overlap or pass each other (indicating a collision).

vga_driver: This module implements a VGA driver for a 640x480 resolution. It generates horizontal and vertical sync signals (hsync and vsync) based on the timing parameters, while also keeping track of the current pixel (h_count) and line (v_count) positions.

#Gameplay
To play the game:

Make sure all switches are in the off position before you start.
Flip SW[9] into the on position, then use KEY[1] and KEY[0] to move left and right.
Use KEY[1] and KEY[0] to avoid traffic for as long as possible.
Once the game ends, flip SW[9] to the off position to turn off the game, or press KEY[3] to reset it.
#Citations
The formatting of our README.md file is based on the template from https://github.com/liamogw/guitar-hero.git

We received the vga_driver, lsfr, traffic_controller, and traffic_visual modules from Liam O'Grady-Walsh and Michael Skidmore, as mentioned in the project link above.

#Conclusions
Unfortunately, we were unable to complete our game because we couldn’t get the collision module to work alongside the lsfr module, and vice versa. Since the base game wasn't fully functional, we were unable to implement a scoring system or difficulty setting. The Verilog files attached show the version of our game where the lsfr module works correctly, but the collision module does not. Aside from the inactive collision detection, the base game is complete.

Lsfr module working: https://youtube.com/shorts/lO6nqEbiQUU?si=D2uqKx0go5QUwBBA
Collision module working (car movement shown here): https://youtube.com/shorts/KkzICEbJ2gI?si=4Y-N4ZVZLFoBy9Uw