# Introduction

This guide assumes that you already have some level of experience with the standard Qualcomm program layout. At the moment, this library mostly exists to remove some of the annoyances that are common when dealing with Qualcomm's OpMode structure.

# Installation

### By git

TODO because aar doesn't work

### By aar

1. Download the .aar file from the [latest release](https://github.com/addonovan/ftc-ext/releases)
2. Place it in your `FtcRobotController/libs` directory (there should be other aar files here)
3. Add the following line to your `build.gradle (Module: FtcRobotController)` beneath the similar looking lines:  
    - `compile(name: '<ftcext aar file name>', ext: 'aar')`
    - Note: do not write the `.aar` on the in the `name` value. 

Open up `com.qualcomm.ftcrobotcontroller.FtcRobotControllerActivity` and find the line in `requestRobotSetup()` that says:
```java
eventLoop = new FtcEventLoop(factory, new FtcOpModeRegister(), callback, this);
```
and change it to
```java
eventLoop = new FtcEventLoop(factory, new com.addonovan.ftcext.control.OpModeRegistrar(), callback, this);
```