# Final Report

## Executive Summary

## Introduction

#### Project Description
Robot Soccer is an international phenomenon, with elite teams from all over the world gather to pit technique, strategy, and brawn against each other to earn victory on the soccer field. There are currently two international organizations that regulate robot soccer competitions: The [Federation of International Robot-soccer Association](http://en.wikipedia.org/wiki/Federation_of_International_Robot-soccer_Association) (FIRA) and [RoboCup](http://en.wikipedia.org/wiki/RoboCup). Both of these organizations were founded in 1997 and have continued to gain international popularity.

Brigham Young University also hosts a robot soccer competition. Our robot soccer project is designed to be a dominant and competitive team in the BYU competition. This project is the second iteration of the senior project since it was put on hiatus and will involve completely new hardware components. Note that this semester, the final competition will be 1v1 rather than the original 2v2 to allow us time to properly develop and explore the new hardware components.

Robot soccer requires true system-level design. Our team had to integrate a wireless communication system, computer vision, feedback control, real-time programming, artificial intelligence, and mechanical design. Second, the overall project was much too ambitious for a single student, so teamwork was essential.

The overall layout of the project is shown in the figure below.

[[/images/block-diagram.jpg]]

The robots will be competing 1 vs. 1 on a small, walled soccer field. The field will be approximately 5 feet wide by 10 feed long. Goals will be 2 feet wide. An overhead IP camera will provide a video stream to each team's base computer to allow vision algorithms to compute the location and orientation of the two robots and the ball. This information will then be streamed via WiFi to the individual robots, who posses the artificial intelligence to analyze the data and make a competitive play.

Our project was to design the robot system, as well as the computer vision software. These robots will be completely autonomous and will require no human interaction after being activated and placed on the playing field. The scope of our project will involve mechanical design, computer vision, motion control systems, artificial intelligence, and system architecture. Most importantly, all of these systems will work seamlessly together while following the pre-programmed game rules.

Our robot consists of several subsystems. Processing was done on an [ODROID-U3](http://www.hardkernel.com/main/products/prdt_info.php?g_code=g138745696275) running Ubuntu Linux from a microSD card. We used Robot Operating System (ROS) to allow inter-process communication. Our robot was equipped with a USB WiFi adapter to allow communication. Our robot is powered by two 7.2 V NiMH batteries connected in series. Mobility is provided by 3 omnidirectional wheels driven by motors. The [Roboclaw 2x5A board](https://www.pololu.com/product/1495) is used to control the motors. Finally, the robot includes a solenoid-powered kicker to allow it to shoot the ball at a distance.

#### Purpose
The purpose of this document is to detail the results of the work that Team Vektor Krum did over the course of Winter Semester 2015. It will include detailed descriptions of the results of the project, review some of the challenges incountered and lessons learned, and discuss what we would do differently if we were approaching this project again.

#### BYU Competition Rules
[TODO: add all of the rules here, including the new ones Dr. Archibald sent]

#### Block Diagram of Final Design
###### System Architecture
The overall system architecture is outline by the block diagram below.
[[/images/functional_diagram.png]]

###### Software Architecture
Within the system architecture, software played an important role in the function of our robot. To maximize our ability to develop robust artificial intelligence algorithms, we utilized the software architecture below.
[[/images/software_architecture.png]]

## Project Breakdown

#### Mechanical System

#### Computer Vision

#### Motion Control

#### Artificial Intelligence

## Conclusion

## Appendix A: Functional Specification Document

## Appendix B: Concept Generation & Selection Document

## Appendix C: Project Schedule

## Appendix D: Outline of GitHub Repository and Platform