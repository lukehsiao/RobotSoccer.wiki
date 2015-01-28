# Concept Generation & Selection Document #
Robot Soccer | Team Vektor Krum

## Introduction ##
The goal of this project is to develop two autonomous soccer-playing robots. These two-robot teams will compete with each other on a 10 feet by 5 feet field. Both sides of the field will contain goals that are 2 feet wide. 

Robot soccer requires true system-level design. Our team must integrate a wireless communication system, computer vision, feedback control, real-time programming, artificial intelligence, and mechanical design. Second, the overall project is much too ambitious for a single student, so teamwork is essential.

### Purpose ###
The purpose of this document is to outline the process we used to make important design decisions regarding our team of Robots. This document also specifies the facts and the critical assumption we made while creating our design. We incorporated the priorities and specifications we outlined in the Functional Specification Document. For critical design areas like the kicking system and materials, we evaluated several different options, weighed each criteria on it's importance, and compared alternative concepts to a baseline. This document contains the reasoning behind our decisions and explanations of how we made our final design choices.

### Process Description ###
For each of the critical design areas of our robot, we determined a set of criteria from our functional specifications and customer needs. We used these criteria to weigh various metrics and how well they met our specifications. We then compared several different alternative designs using the same set of criteria. From this data, we generated a scoring matrix to visually show which criteria was used, what baseline was used, and how effective each alternative was. The alternative concept with the highest score based on our criteria was selected and used in our final product.

## Body of Facts ##
This section contains both facts and assumptions that were made during the design of our Robot.
### Facts ###
To compete in BYU's Robot Soccer Competition:  
  * Build a pair of competitive autonomous robots.
  * Develop a computer vision algorithm that takes frames from an overhead camera of the entire playing field and be able to extract important location information.
  * Compete on a 10ft x 5ft, walled soccer field.
  * Ensure robots fit within an 8"x8"x10" cylinder.
  * Design a jersey that can accept a home or away team color. Each team will be assigned a different color.
  * Robots will not observe the off sides rule.
  * Robots must be robust. Parts being dropped on the field is a violation.
  * Robots cannot damage other robots, the ball, field, or spectators.
  * Control the ball without glue, tape or other adhesives.
  * Robots cannot hold the ball. 80% of the ball must be visible by the camera.
  * Software must be run on Linux install on an ODROID-U3 developer board.
  * Computer Vision PCs will communicate to Robots via WiFi.
  * No human interaction is allowed after the initial set up.
  * Goals will be 2ft wide.

In order to accomplish this we will need subsystems that support the following:
**Mechanical System**:  
  * Able to move omni-directionally.
  * Meet sizing requirements.
  * Contain competitive features (e.g., a kicking system) to give an advantage during play.
 
**Motion Control**:  
  * Be able to translate a desired destination and path into accuracy motor motions.
  * Interpret the encoders on the RoboClaw to allow precise movements.
  * Plan and execute routes quickly.
  
**Computer Vision**:  
Using the camera feed from the overhead camera, be able to:
  * Identify the location and orientation of both enemy team robots.
  * Identify the location and orientation of both home team robots.
  * Identify the location of the ball.
  * Identify the boundaries of the playing field.
  * Be able to differentiate between home and away teams, as well and the two robots on each time.
  
**System Architecture and Artificial Intelligence**:  
  * Coordinate motion between the two robots productively.
  * Be able to intelligently determine the best strategy to take given the score and computer vision data.
  * Outperform opponents.
  * Use filters to estimate state positions of the field.
  * Make decisions very efficiently and quickly.

### Assumptions ###
To aid in our design, we made several assumptions:  
  * Robots will be allowed to kick the ball so that it becomes airborne.
  * We will be provided with the necessary parts and tools to build the robot.
  * Batteries are high enough capacity to last the duration of an active game.
  * All hardware we are provided is tested an working.
  * The $50 of funding we have for the robot will be sufficient to fund the project fully.
  * The ODROID-U3 will be able to run Linux and ROS effectively.
  * The power provided by the batteries is enough to run all peripheral components as well as the ODROID.
  * The sides of the field will be angled so that the ball cannot get stuck against the sides or in a corner.

## Block Diagram ##
The design that we propose to use is shown below.

[[/images/functional_diagram.png]]

As shown, the camera will be connected to a dedicated PC. This Computer Vision PC will determine the robot locations/orientations and the location of the ball. Then, the Vision PC will transmit this data over WiFi to the ODROID-U3 housed on each robot. The ODROID-U3 will use Robot Operating System (ROS) to communicate between subsystems and make high-level strategic choices. For example, the artificial intelligence will have functions to move, spin, dribble, kick, and pass. It will also have the data and algorithms necessary to determine playing strategies and communicate with the other robot. The main board will then communicate with the motors via UART to the RoboClaw boards. The RoboClaw will then control the actual motors.

### Alternatives ###

TODO: Are there any other alternatives we can list here???

## Critical Design Areas ##
We determined that the following three subsystems were critical to the success of the our robots. These were (1) the kicking system, (2) the materials used, and (3) the structure of our artificial intelligence. These are explained below.

### Kicking System ###
The kicking system can provide a significant advantage during play due to the ability to move the ball quickly for passes or shots. 

#### Concept Definitions ####
The problem we had to solve with the kicking system was how to power it. We considered several alternatives.

1. Pneumatic Kicker
    * This option consists of a canister of CO2 and a holding chamber.  The holding chamber is filled with air and then quickly released which generates a burst of motion.
2. Spring-based Kicker
    * This option would consist of a motor connected to a system of gears that would wind up and latch a spring which could be released to cause a burst of motion.
3. Spinning Paddle Kicker
    * A motor spins a paddle which would produce the kicking motion when the paddle came in contact with the ball.
4. Solenoid-based Kicker
    * A solenoid is connected to a kick plate, and when current is supplied the solenoid produces a burst of kicking motion.

#### Concept Evaluation Methodology ####
We evaluated each concept against a standard set of criteria. We based the following criteria on our specifications outlined in our Functional Specification Document. We used the pneumatic kicker as a baseline.

1. Accuracy
    * How accurate a kicking system when considering it's consistency and how it delivers power in a smooth burst of motion. This criteria was based on the specification that our robot would be able to make a goal from any location on the field with high percentage of success. Higher accuracy is better.

2. Ball Speed
    * This is a measure of how fast the kicker will be able to shoot the ball. The faster the ball can be shot, the less time an opponent will have to react. 

3. Adjustability
    * This is a measure of how easy it is to adjust the speed of the kicker. For example, can the driving mechanism produce both a slow and a fast kick? The more adjustable, the more versatile our robot will be on offense.
    
4. Complexity
    * This is a measure of the how complex the mechanical system would be. The less complex, the better.

5. Cost
    * In order to minimize the total cost of the project, the less expensive, the better.

#### Concept Evaluation Table ####
[[/images/kicking-system.png]]

#### Chosen Design Concept ####

### Materials ###

#### Concept Definitions ####
We considered several different materials for the body of the robot to make sure it was strong enough to withstand collisions, but cheap and easy to manufacture.

1. Acrylic
    * This option is a stiff plastic-like material that is manufactured with CAD tools and a laser cutter
2. Aluminum
    * This option is a light-weight metal that can be cut with simple shop tools
3. Wood
    * This option consists of thin wood platforms that can be easily bought and cut.
4. K'NEX
    * This option consists of plastic pieces that connect together forming different shapes.  It must be bought.

#### Concept Evaluation Methodology ####
1. Weight
    * In order to maximize our battery life and aid in agility, the lighter the material of the robot is, the better.
2. Strength
    * Our robot must be robust and durable. The stronger the material the better.
3. Ease of Construction
    * We may need to go several prototypes. We want a material that is quick and easy to cut/construct. Ideally, we can just use a laser cutter. The easier the material is to work with, the better.
4. Cost
    * In order to minimize the total cost of the project, the less expensive, the better.
    
#### Concept Evaluation Table ####
[[/images/materials.png]]

#### Chosen Design Concept ####
Based on the concept evaluation table, we decided to use aluminum to build the body of our robot. We will cut our three hexagonal pieces of aluminum to use as layers, separated by metal standoffs. This will provide us with a rigid structure with plenty of room in the middle to add subcomponents. Although we cannot use the laser cutter, we have access to both aluminum and a metal cutter in our department shop. Aluminum was relatively cheap and also is light enough to meet our specifications.

### Artificial Intelligence ###

#### Concept Definitions ####
We considered different strategies for the artificial intelligence of our robots.  They range between simple logical commands based only on current robot and ball positions to complex plays that depend on predictions and play state machines.

1. Logical
    * This option consists of a series of condition statements that determine game state and produce commands
2. Reactive
    * This options consists of behaviors that change based on game state.  As soon as the game state changes, so does the behavior
3. Deliberative
    * This option consists of a hierarchy of skills and plays that have an internal state.
4. Hybrid
    * This option consists of a mixture of Hybrid and Deliberative strategies.

#### Concept Evaluation Methodology ####
1. Speed of Response
    * This is a measure of how quickly our AI can make decisions and respond to changes in strategy. The faster it can respond, the better.
2. Predictive Capability
    * This is a measure of how well the robots can anticipate the future behavior of the ball and other robots. This allows us to anticipate attacks, and better plan offensive strategies. The more predictive capability, the better.
3. Modularity
    * This is a measure of how modular and easy to change our code is. For example, we want to be able to adjust strategies or tactics easily without having to refactor a large amount of code. The more modular the AI is, the better.
4. Complexity
    * To aid in code maintenance and upgrades, the simpler the AI system is the better.

#### Concept Evaluation Table ####
[[/images/ai.png]]

#### Chosen Design Concept ####

## Non-critical Design Areas ##

### Computer Vision ###

### Robot Layout ###

### Hardware Selection ###

## Summary ##



