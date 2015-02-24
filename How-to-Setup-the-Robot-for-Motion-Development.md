## Prerequisites:

### How do I charge the batteries?
  unplug them and plug them into the charger. With the regular setting, hold E until it "sings".
  again unplug when it "sings" again.

### How do I boot up the robot and connect to the network?
  push the button on the side of the robot. connect to Robot Soccer Wifi. 
    terminal: ssh odroid@192.168.1.42
    folder: open a folder, click on the "connect to server" under network. sftp://odroid@192.168.1.42/home/odroid is the server name.

## Doing Motion Development:

### Where are the source files located?
  ~/home/odroid/catkin_ws/src/robot_soccer/scripts

### How do I run ROS on the robots?

```
  $ catmake
  $ rossetup
  $ rosrun robot_soccer motion_control 
```

## Shutdown

### How do I shut everything down safely when I'm done?
  save your work and push the button again.