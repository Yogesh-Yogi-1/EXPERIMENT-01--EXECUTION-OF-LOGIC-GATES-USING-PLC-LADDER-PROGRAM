 # EXP1: EXECUTION-OF-LOGIC-GATES-USING-PLC-LADDER-PROGRAM
 #### NAME : YOGESH.V
 #### REGISTER NUMBER : 212223230250
 #### DEPARTMENT : AIDS
 #### YEAR : IV
 #### DATE : 
 
# Aim:
To implement and verify the functioning of basic logic gates (AND, OR, NOT, NAND, NOR, XOR) using a PLC ladder program and simulate the outputs.

# Apparatus Required:
Programmable Logic Controller (PLC) - A PLC with support for ladder logic programming.
PLC Programming Software - Software like RSLogix, TIA Portal, or CX-Programmer.
Computer System - To run the PLC programming software and perform simulations.
Input Devices - Push buttons or switches to simulate inputs (I/O modules).
Output Devices - LEDs or any indicator to visualize the output of logic gates (I/O modules).
Wires and Connectors - For connecting input/output devices to the PLC.
Power Supply - Appropriate power supply for PLC and peripherals.


# Theory:
Logic gates are the fundamental building blocks of digital circuits, and they process binary inputs to produce a binary output. In PLC programming, these logic gates can be implemented using ladder logic, which is a graphical programming language resembling electrical relay logic.

# Basic Logic Gates:
AND Gate:

Function: Outputs HIGH only when all inputs are HIGH.
Ladder Logic: Represented by two or more normally open contacts in series.
OR Gate:

Function: Outputs HIGH when at least one input is HIGH.
Ladder Logic: Represented by two or more normally open contacts in parallel.
NOT Gate:

Function: Outputs the inverse of the input signal.
Ladder Logic: Represented by a normally closed contact.
NAND Gate:

Function: Outputs LOW only when all inputs are HIGH.
Ladder Logic: An AND gate followed by a NOT gate.
NOR Gate:

Function: Outputs LOW when at least one input is HIGH.
Ladder Logic: An OR gate followed by a NOT gate.
XOR Gate:

Function: Outputs HIGH when an odd number of inputs are HIGH.
Ladder Logic: Represented by a combination of AND, OR, and NOT gates.
# Truth Tables:
## AND GATE:
 <img width="327" height="250" alt="image" src="https://github.com/user-attachments/assets/5cf9dd15-a6e2-4d1e-880d-d113ef1f2d0d" />
 
## OR GATE:
 <img width="324" height="254" alt="image" src="https://github.com/user-attachments/assets/1e6935d4-47f8-4452-aecb-05fe4197dac7" />
 
## NOT GATE:
 <img width="214" height="159" alt="image" src="https://github.com/user-attachments/assets/8321a8ed-43b3-4e1b-88de-a151e3f22772" />
 
## NAND GATE:
 <img width="333" height="250" alt="image" src="https://github.com/user-attachments/assets/ebaa3105-cfe5-474e-b809-6c83415a019a" />
 
## NOR GATE:
 <img width="330" height="249" alt="image" src="https://github.com/user-attachments/assets/7fc0c378-9e21-42bb-bd6a-e950b9323c17" />
 
## XOR GATE:
 <img width="326" height="248" alt="image" src="https://github.com/user-attachments/assets/99d7a304-789c-4570-91a9-685e225d0996" />

# Procedure:
Setup the PLC Programming Environment:

Connect the PLC to the computer system and launch the PLC programming software.
Ensure all input and output devices are correctly connected to the PLC’s I/O modules.
Create Ladder Logic Programs:

For each logic gate, create a ladder logic rung that corresponds to the truth table of the gate.
Use normally open (NO) and normally closed (NC) contacts to implement AND, OR, and NOT logic.
For NAND, NOR, and XOR gates, combine the basic gates appropriately in the ladder diagram.
Simulate the Ladder Logic:

Simulate the ladder logic programs in the PLC software.
Toggle the input states and observe the output corresponding to each gate’s truth table.
# Download and Execute:

If available, download the ladder logic program to the PLC and run it.
Verify the outputs by changing the input states using the connected switches and observing the LEDs or output indicators.
Output of Simulation:
For each logic gate, when the inputs are changed according to the truth tables, the corresponding outputs should be observed as follows:
AND Gate: The output LED or indicator should light up only when both inputs are HIGH.
OR Gate: The output should light up when any one or both inputs are HIGH.
NOT Gate: The output should be the inverse of the input state.
NAND Gate: The output should be HIGH except when both inputs are HIGH.
NOR Gate: The output should be HIGH only when both inputs are LOW.
XOR Gate: The output should light up when exactly one input is HIGH.


# SIMULATION RESULTS:
## AND GATE:
<img width="586" height="107" alt="image" src="https://github.com/user-attachments/assets/bfcb25e5-26e3-4b25-b122-6144fabcfdb5" />


## OR GATE:
<img width="473" height="150" alt="image" src="https://github.com/user-attachments/assets/4a992c0d-6979-45d1-8891-857d478bb444" />



## NOT GATE:
<img width="476" height="65" alt="image" src="https://github.com/user-attachments/assets/f951a8c0-e3e0-43ea-9df9-c3d595365b7a" />


## NAND GATE:
<img width="488" height="60" alt="image" src="https://github.com/user-attachments/assets/6d7632ad-95ea-4eea-a0cd-4dac50c3d190" />



## NOR GATE:
<img width="445" height="70" alt="image" src="https://github.com/user-attachments/assets/cea39ca5-4b16-4439-b26d-cca0dad992eb" />



## XOR GATE:
<img width="617" height="133" alt="image" src="https://github.com/user-attachments/assets/a6bd05c7-6946-4773-b118-193c4aff33dd" />

## XNOR GATE:
<img width="495" height="81" alt="image" src="https://github.com/user-attachments/assets/98892456-3d8a-4607-8d9a-d10ae4b81cb7" />




## DEVICE MONITOR TABLE:

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/3955f651-9704-4806-921b-9ff9b89bb954" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/2937178a-b98c-437d-a4ee-f487e9da3e03" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/295fb78c-5164-40f0-b5a6-238a05ee4722" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/65de4766-10a4-46f2-bf0a-ad161500003b" />



# Results:
The ladder logic programs for each logic gate were successfully implemented and simulated.
The outputs observed matched the expected results as per the truth tables of the respective logic gates.
This experiment demonstrates the effective use of PLCs in executing digital logic operations, which are fundamental to industrial control systems.
