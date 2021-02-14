## Usage
The Python API for Aldebaran robots allows you to:
- Use all of the C++ API from a remote machine, or
- Create Python modules that can run remotely or on the robot.
Using Python is one of the easiest ways to program with Pepper robots.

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
### NAOqi
```
from naoqi import *
try:

  pythonModule = myModule("pythonModule")
  prox = ALProxy("ALMemory")
  #prox.insertData("val",1) # forbidden, data is optimized and doesn't manage callback
  prox.subscribeToEvent("FaceDetected","pythonModule", "pythondatachanged") #  event is case sensitive !

except Exception,e:
  print "error"
  print e
  exit(1)

```
### Qi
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
