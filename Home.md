Please use the tabs on the side to navigate to tutorials of your choice.

There are 3 tutorial lines:
- A: ROS
- B: Python SDK
- C: Choregraphe

To get started with the real robot: B is recommended.

## Getting started
### Step 1: 
To get started first turn on the robot by pressing the power button under its tablet.  
### Step 2: 
After the robot finish starting up, press the power button again to obtain its **IP address**.  
### Step 3a: 
To launch ROS (Pepper driver and MoveIt), follow **Tutorial A.1**.  
### Step 3b: 
To access robot terminal: Open a new terminal, in the terminal, **ssh** into the robot `ssh -X nao@<ROBOT_IP>`  
### Step 3c: 
To access and move files to and from Pepper robot, files can be access from ubuntu **file explorer network**.
### Step 3d: 
To run NaoQi Framework without downloading on PC. Copy and paste desired python files to the robot storage space. Then, in pepper's terminal, type (replace file name with name of file):
```
python <file_name>.py
```
If files are not running make sure to edit files to have the correct robot IP.
### Step 3e: 
To run NaoQi Framework on your PC. Follow **tutorial B.1**.
