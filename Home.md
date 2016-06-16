# Installation

1. Download the .aar file from the [latest release](https://github.com/addonovan/ftc-ext/releases)
2. Place it in your `FtcRobotController/libs` directory (there should be other aar files here)
3. Add the following line to your `build.gradle (Module: FtcRobotController)` beneath the similar looking lines:  
    - `compile(name: 'ftc-ext b1.0', ext: 'aar')`

Open up `com.qualcomm.ftcrobotcontroller.FtcRobotControllerActivity` and find the line in `requestRobotSetup()` that says:
```java
eventLoop = new FtcEventLoop(factory, new FtcOpModeRegister(), callback, this);
```
and change it to
```java
eventLoop = new FtcEventLoop(factory, new com.addonovan.ftcext.control.OpModeRegistrar(), callback, this);
```