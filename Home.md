![Logo](https://github.com/nis1902/DS_MP_redundant_vehicle_control/blob/master/Figures/Logo.png)

DS_MP_redundant_vehicle_control is to control the front and back movement of two axel vehicle . This project is based on the HANCoder_TTA repository from @[pineapplezex]. The focus of this project was to improve and expand the TMR functions that already existed in the HANCoder_TTA. One of the biggest changes was to adding a fourth board in the TMR function and have it act as an backup board.

# Goal
* Implementing the system which has high availability.
* Developing the effective Triple redundant module.
* Detecting the fault or failure in the system.  

# Introduction 
This document provides the brief overview about the work carried out for developing redundant vehicle control with MATLAB Simulink and HANtune. The system is designed to have high availability. This is achieved by adding and extra board, which acts as the backup board. System has three sections input, controller and output. The controller has TMR boards, if there is any fault in this section, the fourth board takes over and keeps the functionality of the system going. Also, the system is made fault tolerant by continuously monitoring the possible error that could occur in TMR.


# Definition of Roles
For the revised TMR four roles are defined, such as master membership, value voter, slave and backup. Figure below depicts an overview of each role and their characteristics.

The master controls one or more other devices or process and serves as the communication hub. Master is selected by the systems which are acting in the role of slave. The master membership is in charge of time and each of the boards will sync with it. It continuously monitors the state of every board, i.e. slave or value voter and assigns its role depending upon the decision voter and the membership function.

The value voter, on the other hand, verifies the correctness of the controller values from all the TMR boards and returns the results to the error handler.

The slave board monitors the state of the other boards and can become a master membership if the current one is in faulty state.

The last role represents the back-up role. The board with this role is in sync with global time and runs in a background. This board can become a TMR board in case of the boards fails. 

<!-- <a href="url"><img src="https://github.com/nis1902/DS_MP_redundant_vehicle_control/blob/master/Figures/Board_roles.svg" align="left" width="500" ></a>  -->

![Board_roles](https://user-images.githubusercontent.com/104035797/173669696-8faf2da9-70be-4eb9-9c88-ff45989ffcf0.svg)

