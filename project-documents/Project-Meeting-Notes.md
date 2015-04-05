# Project Meeting Notes #
This page contains minutes for all the team's project meetings, organized by date.  

---
## 2 April 2015 ##
We lost a competition for the first time this week! We have the kicker implemented, and it is pretty smooth and powerful. However, the algorithm does not allow our robot to defend as aggressively, giving other teams enough time to score w/ their more basic algorithms. We've also finalized the decision that the last competition will be 1 v 1.

To Do:
* [ ] Improve our tactics to be more competitive.
* [ ] Add ball prediction to the location management (we don't want to miss the ball like last time!)
* [ ] Trim down our metrics to adapt for the change in the final competition (moving to 1v1).
* [ ] Create Final Presentation
* [ ] Create Final Report

## 31 March 2015 ##
It's been too long since we've met. We're still the #1 spot, but we have some high priority tasks to accomplish in order to keep it that way.

HIGH PRIORITY To Do:
* [x] Refactor Python code (use subfolders)
* [ ] Add ball prediction to the location management (we don't want to miss the ball like last time!)
* [x] Implement the kicker (nearly done)
* [x] Vision: give coordinates of the center of the robots
* [x] Fine tune behavior when robot/ball is right next to goal (add angle!)


## 12 March 2015 ##
Design Review 2 is done. Andrew has done a lot of work with the Kalman filters and has significantly enhanced our calibration scripts. We also were able to win at the first 1v1 robot competition! 

Completed:

To Do:
* [ ] Luke: Add home/away and saving settings to Vision Code, then *optimize like crazy*.
* [ ] Andrew: Kicker & Kalman Filters (synchronize clocks)
* [ ] Luna: Enhance movement libraries in Python in prep for next competition
* [x] TEAM: Make another backup of the Odroid SD Card

## 10 March 2015 ##
As a class, we've progressed to the point of nearly having well-defined jersey specifications. We've decided the general space and the individual colors for each. 

At this point, our challenge is getting everything moving correctly, and working on the [software architecture](https://www.lucidchart.com/invitations/accept/87cf4f97-4e40-42c8-8853-15a71f461e4e).

Completed:
* [x] Luke: Added code for multiple robots and fine-tuned camera undistortion
* [x] Andrew: Created code to pull timestamps from images and improved PID calibration.
* [x] TEAM: Finish Test Plan for Business Lecture
* [x] Ammon: Create strategy for 1v1 based on Luna's skills
To Do:
* [ ] Luke: Study Kalman filters and gain a basic understanding of what everyone else is working on.
* [ ] Andrew: Kicker & Kalman Filters (synchronize clocks)
* [ ] Luna: Enhance movement libraries in Python in prep for next competition

## 3 March 2015 ##
Today was pivotal in that we established the structure of our software architecture. We've split into three primary levels of abstraction:
  * Kalman Filter (Andrew): In charge of moving to a given point and a given angle accurately. Then, provided the best possible predicted values to the higher levels
  * Skills (Luna): In charge of path-finding and basic skills (e.g. move behind ball, or go to point)
  * Plays (Ammon & Clover): Utilize the skills to develop strategies and plays on a high level.

We've created a chart (in progress) which can be found here: [Robot Soccer AI](https://www.lucidchart.com/invitations/accept/87cf4f97-4e40-42c8-8853-15a71f461e4e)

Completed:
* [x] Andrew: First implementation of Kalman filter is done

To Do:
* [ ] TEAM: Finish Test Plan for Business Lecture
* [ ] Luke: Study Kalman filters and gain a basic understanding of what everyone else is working on.
* [ ] Ammon: Launch file for ROS nodes. Start working w/ AI.
* [ ] Andrew: Kicker & Kalman Filters (synchronize clocks
* [ ] Luna: Enhance movement libraries in Python in prep for next competition

## 26 February 2015 ##
Tomorrow is the skills competition, but due to the somewhat ridiculous lack of organization for the class, the cameras have been a huge bottleneck for development. 

Completed:


To Do:
* [ ] Andrew: Send in Business Homework Discussion Questions
* [ ] TEAM: Finish Test Plan for Business Lecture
* [ ] Luke: Study Kalman filters and gain a basic understanding of what everyone else is working on.
* [ ] Ammon: Launch file for ROS nodes. Start working w/ AI.
* [ ] Andrew: Kicker & Kalman Filters
* [ ] Luna: Enhance movement libraries in Python in prep for next competition

## 24 February 2015 ##
Tomorrow is the skills competition, but due to the somewhat ridiculous lack of organization for the class, the cameras have been a huge bottleneck for development. 

Completed:
* [x] Luna: Created a how to page for motion development on the Wiki
* [x] Luke: Fixed vision bug that caused the ball/robot coordinates to get out of sync sometimes
* [x] Luke & Clover: Implemented a calibration routine at the startup of the vision code to allow us to easily tune the colors and filters for runtime.
* [x] Luke: Created Wiki page on how to get internet and SSH into the odroid/rpi
* [x] Luke: Added several issues and solutions (e.g. how to update ROS if the odroid IP changes)
* [x] Ammon/Andrew: Find the timestamp in ROS messages

To Do:
* [ ] Luke: Study Kalman filters and gain a basic understanding of what everyone else is working on.
* [ ] Ammon: Camera streaming, launch file for ROS nodes. Start working w/ AI.
* [ ] Ammon: Find the timestamp in ROS messages
* [ ] Andrew: Kicker & Kalman Filters
* [ ] Luna: Movement libraries in Python.

## 10 February 2015 ##
To Do:
* [x] Team: Gantt Chart for 490 Business Lecture
* [x] Clover: Learn how to do camera calibration to correct for the fish-eye effect.
* [ ] Luke: Correct Fish-eye
* [ ] Ammon: Camera streaming, launch file for ROS nodes. Start working w/ AI.
* [ ] Andrew: Kicker
* [ ] Luna: Movement libraries in Python.


## 23 January 2015 ##
Ammon: ROS demo.
Luke & Clover : OpenCV installed and got some basic programming.
Luna: Got all 3 motors working in coordination
Andrew: Working on power levels. 

To Do:
* [x] Luke & Clover: Recognize the middle of the field.
* [x] Team: Create the CG&S Document for business class.
* [x] Ammon: Work on ROS. We want software to be able to communicate with the motors.
* [x] Andrew: Make voltage working, get package components done and charge batteries.
* [x] Luna: Work on the motion control.


## 22 January 2015 ##
Today we worked on trying to fit in the parts of the robot into a single layer. We will need to polish and finalize our FSD for the 490 Business Class, and email >5 Concepts. Skill TOurnament is **4 February 2015** so we want to have all our skills polished by **31 January 2015**.  That is, we want everything assembled and tested on the actual field by the 31st! 

Also, Clover Wu has joined our team from China!  Welcome Clover!

To Accomplish all the skills, we need these things to be working:
* [x] Computer Vision: Be able to identify our robot, the center of the field, and the location of the goal.
* [x] Motion Control: Needs to be able to take software commands to spin and move to a direction.
* [x] System Architecture: Communication must work and basic software must be setup to allow us to send different commands (e.g., spin, move to center, move in a box.
* [x] Mechanics: Robot must be completely assembled and have the correct top colors to be recognized by computer vision.

To Do:
* [x] Luke: Work on OpenCV Programs
* [x] Luke: Finalize FSD and update webpage
* [x] Team: Create >5 Concepts to email to Doug Clifford.
* [X] Luke: Make a tab to keep track of the spendings. HERE:[[Expenses]]
* [x] Luna: Get all 3 motors working in coordination.
* [x] Ammon: Work on ROS. We want software to be able to communicate with the motors.
* [x] Andrew: Finish Robot Assembly and pass on to Luna for her development.


## 20 January 2015 ##
In the meeting today we watched a simulation test we did with another team and reflected on the results. Talked about what kinds of the kicker/solenoid we will use.
* [x] Complete [[Preliminary Functional specifications|Functional Specification]].
* [x] Decided to move on to working on the hardware.

To Do:
* [x] Andrew: Assemble the robot layers
* [x] Ammon: Fine-tune simulator and investigate ROS (**VICTORY!!!**)
* [x] Luke: Create sample OpenCV programs
* [x] Luke: Complete preliminary FSD (then email Andrew)
* [x] Luna: Work on getting motors to spin.


## 15 January 2015 ##
Meeting today was used to work on "Team Discussion Assignment" as well as the simulation in preparation for next week's competition.
* [x] Complete Team Discussion Assignment.


## 13 January 2015 ##
Meeting today was primarily to work on simulation and Wiki pages.
* [x] Write the body of facts. 
* [x] Merge individual modifications into the github master branch.
* [x] Start working on [[FSD|Functional Specification]] on the website Wiki.


## 8 January 2015 ##
This initial meeting was used to discuss roles, and organize our team. Luke will manage the GitHub pages, and Ammon will manage the [Trello Page](https://trello.com/b/nw9WNrz2/robot-soccer). We also began preparing for the simulink competition.
* [x] Team Name: **Vektor Krum**
* [x] Weekly team meetings: **Tuesday 1pm, Thursday 10am**
* [x] Team Leader: Andrew Keller
* [x] Finished Business Lecture's "Team Assignment Sheet"
* [x] Began working on simulation. Added defensive skill.


## 6 January 2015 ##
Decided to use GitHub for project management and created the organization, repository, and wiki.