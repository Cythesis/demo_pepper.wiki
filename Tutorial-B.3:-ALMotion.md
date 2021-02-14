## ALMotion Tutorial
ALMotion provides methods that help make the robot move. It contains commands allowing you to manipulate joint stiffness, joint angles, and a higher level API allowing you to control the walk.

## Locomotion Tutorial
First import qi module. For how to import qi module, look here. Then create the module.
```
motion = app.session("ALMotion")
motion.moveTo(0,0,1)
```
The tutorial above moves the Pepper by 1 radian.

