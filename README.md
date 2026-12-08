# OpenPLC-ladder-logic-for-basic-control-
Aim 
To implement NO/NC contacts, AND/OR logic, latch control and a simple motor permissive rung in OpenPLC Ladder Logic. 
Learning Objectives 
•	Create Boolean variables and location mappings. 
•	Build AND and OR logic. 
•	Use a Start/Stop latch. 
•	Understand normally-open and normally-closed contacts. 
Required Components / Software 
•	PC with OpenPLC 
•	OpenPLC Editor/Runtime 
•	Optional digital I/O trainer or simulator 
Theory 
Ladder Logic represents control relationships using contacts and coils. The same Boolean rules used in relay logic can be modeled in a soft PLC. A latch/selfhold circuit is common in industrial motor-start applications, but real machinery additionally requires safety circuits, interlocks and appropriately rated hardware. 
 
 
 
Connection / Tag Table 
Point 	Connection / Tag 	Purpose 
START 	Input %IX0.0 	NO contact 
STOP 	Input %IX0.1 	NC contact in logic 
MOTOR 	Output %QX0.0 	Coil 
PERMISSIVE 	Input %IX0.2 	Safety/interlock condition 
 
Procedure 
1)	Create variables START, STOP, PERMISSIVE and MOTOR. 
2)	Build the following self-hold logic. 
3)	Compile and run the project. 
4)	Test start, stop and permissive behavior. 
5)	Add an interlock that prevents MOTOR when PERMISSIVE is false. 
Program / Logic
<img width="1428" height="193" alt="image" src="https://github.com/user-attachments/assets/ac9391af-59e9-4c5e-adf2-b0340e3d8642" />
<img width="1408" height="267" alt="image" src="https://github.com/user-attachments/assets/1b555a4a-4588-46e3-867a-f2a4d4f0b87d" />
Result 
A basic OpenPLC ladder control with start/stop and permissive logic is implemented and tested. 
 
