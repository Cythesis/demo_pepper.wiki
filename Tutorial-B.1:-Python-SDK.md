## Usage
The Python API for Aldebaran robots allows you to:
- Use all of the C++ API from a remote machine, or
- Create Python modules that can run remotely or on the robot.
Using Python is one of the easiest ways to program with Pepper robots.

## Installation
The python SDK file can be installed [here](https://developer.softbankrobotics.com/pepper-naoqi-25-downloads-linux).  
The installation instruction for Linux/Mac/Windows can be found [here](https://developer.softbankrobotics.com/pepper-naoqi-25/naoqi-developer-guide/sdks/python-sdk/python-sdk-installation-guide).

## Key Concept
The basic approach is:
- Import qi
- Create app object
- Call a method

This can be seen in the following example which adds a tts module to the robot:
```
import qi
app = qi.Application(url='tcp://<ROBOT_IP>:9559')
app.start()
tts = app.session("ALTextToSpeech")
tts.say("Hello, world")
```

## How to import qi/naoqi
### Qi (Recommended)
```
import qi
try:
    app = qi.Application(url='tcp://<ROBOT_IP>:9559')
except RuntimeError:
    print ("Can't connect to Pepper")
    sys.exit(1)
app.start()
session = app.session
```
### NAOqi
```
from naoqi import *
try:

  pythonModule = myModule("pythonModule")

except Exception,e:
  print "error"
  print e
  exit(1)

```


## Important Modules
- ALMemory: A centralized memory used to store all key information related to the hardware configuration of your robot.
- ALMotion: Provides methods which facilitate making the robot move.
- ALTextToSpeech: Allows the robot to speak.
- ALRobotPosture: ALRobotPosture module allows you to make the robot go to different predefined postures.
- ALAutonomousLife: Module that makes the robot alive (or not) at all times.
