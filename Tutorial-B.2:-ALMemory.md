## ALMemory tutorial 
This tutorial goes into how to use the basic module ALMemory

ALMemory is a centralized memory used to store all the key information related to the hardwate configuration of your robot.

More specifically, ALMeory prociedes information about the current state of the ACtuatoer and the sensors. For further details, see [Actuators & Sensors List](http://doc.aldebaran.com/2-5/family/pepper_technical/pepper_dcm/actuator_sensor_names.html#actuator-sensor-list-pepper)

## How it works
ALMemory is a mutexed and unordered boost map. The map contains variant (ALValue).

Mutex are read/write mutex and for performance, can protect:
- The map
- A value
- The value history (only for events)
For example:
- Remove a data blocks all readers/writers.
- Insert an existing data only blocks the modified data.
- Read data blocks only writers of read data.
The notifications are managed by a threadpool (in local) or by a unique notification thread (in remote).

## Event and MicroEvent
An Event us a MicroEvent which stores his history into ALMemory. THey are basically the same but a MicroEvent is faster.
You can access to event history using ALMemoryProxy::getEventHistory.

Furthermore a Module can autostart when someone subscribe to an Event. This feature is accessible using ALMemoryProxy::declareEvent with two parameters.

## Basic usage: Inserting Data
```
from naoqi import ALProxy

try:
  # create proxy on ALMemory
  memProxy = ALProxy("ALMemory","localhost",9559)

  #insertData. Value can be int, float, list, string
  memProxy.insertData("myValueName1", "myValue1")

  #getData
  print "The value of myValueName1 is", memProxy.getData("myValueName1")

except RuntimeError,e:
  # catch exception
  print "error insert data", e
```

## Basic Usage: Getting Data
from naoqi import ALProxy

# create proxy on ALMemory
```
memProxy = ALProxy("ALMemory","localhost",9559)

#get data. Val can be int, float, list, string
val = memProxy.getData("myValueName1")
```
## Basic Usage: Raising an event
```
from naoqi import ALProxy

# create proxy on ALMemory
memProxy = ALProxy("ALMemory","localhost",9559)

#raise event. Data can be int, float, list, string
memProxy.raiseEvent("My event", "data")
```
