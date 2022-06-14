![Logo](https://github.com/nis1902/DS_MP_redundant_vehicle_control/blob/master/Figures/Logo.png)

DS_MP_redundant_vehicle_control is a .... [function description]. This project is based on the HANCoder_TTA repository from @[pineapplezex]. The focus of this project was to improve and expand the TMR functions that already existed in the HANCoder_TTA. One of the biggest changes was to adding a fourth board in the TMR function and have it act as an backup board.

# Goal
* Implementing the system which has high availability.
* Developing the effective Triple redundant module.
* Detecting the fault or failure in the system.  

# Introduction 
This document provides the brief overview about the work carried out for developing redundant vehicle control with MATLAB Simulink and HANtune. The system is designed to have high availability. This is achieved by adding and extra board, which acts as the backup board. System has three sections input, controller and output. The controller has TMR boards, if there is any fault in this section, the fourth board takes over and keeps the functionality of the system going. Also, the system is made fault tolerant by continuously monitoring the possible error that could occur in TMR.


# Definition of Roles
For the revised TMR 4 roles are defined, master, value voter, slave and backup. In the figure down below an overview is given of each feature that is allocated per role.
Master:
The master controls one or more other devices or process and serves as the communication hub. Master is selected by the systems which are acting in the role of slave.  

<a href="url"><img src="https://github.com/nis1902/DS_MP_redundant_vehicle_control/blob/master/Figures/Overview%20Functions%20per%20Role.png" align="left" width="500" ></a>

