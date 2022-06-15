Talk about the added functions here


# Initialization
The initialization is mainly kept the same as the template. Only the fourth board was added, the rest of the functionality was kept the same. The initialization assigns one master and the other boards as slaves. Only after the first matrix cycle the other other roles are assigned by the decision voter, or the membership if an fault is detected. More about these functions in .... REFERENCE
<a href="url"><img src="https://github.com/nis1902/DS_MP_redundant_vehicle_control/blob/master/Figures/Added%20Features/Initialization.png" align="left" ></a>

# Matrix Cycle Overview
The controller contains 3 different matrix cycles, controller, input generator and vehicle emulator. The input and vehicle generator were mainly taken from [HANCoder_TTA](https://github.com/pineapplezex/HANCoder_TTA) to generate a input values and an board to receive the calculated values. This was done because it was not the main focus of this project. Refer to [Software Documentation](https://github.com/pineapplezex/HANCoder_TTA/blob/main/TTA_software/documentation/software_documentation.pdf) for more detail about the input and vehicle emulator time windows.


<a href="url"><img src="https://github.com/nis1902/DS_MP_redundant_vehicle_control/blob/master/Figures/Added%20Features/Overview%20Matrix%20Cycles.png" align="left" ></a>


Here the basic cycles of the controller can be seen. This matrix cycle is the most important of all because it contains the TMR functionality, which is the goal of the project. In REFERENCE these basic cycles are discussed further.
<a href="url"><img src="https://github.com/nis1902/DS_MP_redundant_vehicle_control/blob/master/Figures/Added%20Features/Overview%20Basic%20Cycles.png" align="left" ></a>


## Dynamic Scheduler
This is not a system of the controller but more a property of the matrix cycle. Based on the roles the scheduler decides at run time which task is to be executed next. This decision can also be influenced based on the occurrence of a significant event. One of the most important instructions the scheduler gives are for the backup role. For this role a lot of functions are left out. Refer to ... (FUNCTION OVERVIEW).



- Adaptation of 4th board (functionality did not change), Transmitting Own Vote x4)

## Basic Cycle 0
Functions located in bc 0, which functions are added, adapted certain time windows from Diego
Main contents of basic cycle 0:
- Own Decision Vote
- New Master

In basic cycle 0 the main TMR functions are implemented which are own decision vote and new master. In new master the decision voter and membership are located. 

### Own Decision Vote
The own decision vote was expanded upon to fit the fourth board. The original functionality was kept.
<a href="url"><img src="https://github.com/nis1902/DS_MP_redundant_vehicle_control/blob/master/Figures/Added%20Features/Own%20Decision%20Vote.png
" align="left" ></a>

### Sending Own Vote
When the own decision votes are calculated they need to be sent into the can bus, this also needed to happen for the 4th board. Therefore the system below was replicated.
![Sending Own Vote](https://github.com/nis1902/DS_MP_redundant_vehicle_control/blob/master/Figures/Added%20Features/Sending%20Own%20Vote.png)

### New Master
First a diagram is given which describes the decision tree the dynamic scheduler goes trough to decide if decision voter needs to be executed or the membership. Note that there is a second decision which is currently not implemented in the system. It distinguishes between a temporal and transitory fault (severity of the fault). Currently only transients faults are considered. It is advised to add this functionality in the future. A transitory fault would put the system in a critical state because a board would have permanently failed. This can only be fixed when physical action is undertaken, such as replacing the failed board, restoring the can channel or restarting the system.
![Dynamic Scheduler](https://github.com/nis1902/DS_MP_redundant_vehicle_control/blob/master/Figures/Added%20Features/Choises%20Dynamic%20Scheduler.drawio.svg)

***
#### Receiving Error Log


#### Decision Voter


#### Membership
The membership is a newly developed function and handles the role assignment when a fault has occurred. It considers the following scenarios, master failure, value voter failure and slave failure. Backup failure is not considered as this role does not play an active role in the matrix cycle, because it does not calculate and send any values. When transitory faults are considered a backup failure should also be considered. This is because the system would go in the critical state in that case.

In the diagram below the earlier discussed scenarios are drawn in a flowchart manner. In each scenario a certain role fails and the membership is supposed to switch the roles based on the current assignment. The failed role becomes by standard the backup and the slave picks up the role that has to be replaced. Whilst the backup becomes the slave. Note that when the master fails the slave role is supposed to handle this scenario.
![Scenarios TMR](https://github.com/nis1902/DS_MP_redundant_vehicle_control/blob/master/Figures/Added%20Features/Scenario%20TMR%20CS%20MP.png)





## Basic Cycle 1
In the basic cycle the receiving, calculating and sending the values happen. The value voter is also located in this basic cycle. Most of the recieving, calculating and sending time windows were taken from [Software Documentation](https://github.com/pineapplezex/HANCoder_TTA/blob/main/TTA_software/documentation/software_documentation.pdf).

### Receiving, calculating and Sending


### Sending Error log in Value Voter
The value voter is only enabled for the value voter role and this is also the place DIEGO created the error log to be sent into the can bus.



