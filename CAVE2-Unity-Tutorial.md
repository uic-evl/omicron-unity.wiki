> **Last revision:** 7 February 2016 (WIP) </p>

**Unity Version:** 5.2.3

**getReal3D Version:** 3.2.x

## Overview
This tutorial will provide step-by-step instructions for building a simple Unity3D environment on a desktop/laptop development machine for deployment on a CAVE2(TM) system using the Omicron-Unity package.

In general, you do not need Omicron-Unity to deploy to CAVE2. The core of this uses the getReal3D plugin by Mechdyne described in the [Guide for running Unity in CAVE2](https://github.com/arthurnishimoto/omicron-unity/wiki/Guide-for-running-Unity-in-CAVE2). The Omicron-Unity is designed to streamline development workflow by proving a series of tools to simulate the CAVE2 environment using stock Unity3D (no pro license or Windows platform requirements)

By the end of this tutorial you should be able to:
* Configure a Unity project for use with the CAVE2 Simulator
* Build a CAVE2 supported camera setup
* Build a simple head-tracked player controller for CAVE2
* Add basic movement to the player controller using the CAVE2 simulator
* Build a basic wand controller to have a virtual object appear where the wand is
* Build and run your project in CAVE2

As of January 2016, Unity 5.2.3 is the latest version of Unity supported by getReal3D (v3.2) for use in CAVE2. Older versions of Unity are available at https://unity3d.com/get-unity/download/archive.

The following tutorial can be downloaded from Omicron-Unity GitHub repository which contains a complete Unity project and all the steps as separate scenes in the Tutorial folder.

## Configure a Unity project for use with the CAVE2 Simulator (WIP: 2016-2-6)
1 [Create new project/open existing one - if downloaded release binary, skip to 3]
2 [Add the module-omicron submodule - either via git or direct download of module-omicron repo]
3 [Remove some of the conflicting default Unity mappings (i.e. arrow keys and left shift)]
4 [Add the CAVE2-Manager prefab to scene]

## Create a CAVE2 Player Controller
The purpose of this exercise is to get you familiar with the various components of the CAVE2-Unity interface: How the camera works, how to map CAVE2 input controls, and how to map tracked objects to virtual objects.

If you are more interested in quickly dropping a player controller and building to CAVE2, you can skip this section and instead use the provided OmicronPlayerController prefab instead.

### Create a CAVE2 Camera Controller
To setup a Unity application to display correctly in CAVE2, you will need to configure your camera setup:

1. Create a new GameObject and make the Main Camera GameObject a child of that one. You can safely add scripts or move the parent GameObject of the Main Camera.
2. Add the OmicronCameraController.cs script to your CameraController GameObject
  * Technical note: When getReal3D is enabled, this script is used to automatically add the getReal3D cameraUpdater  script to your main camera

* You should not attached anything or directly move the Main Camera GameObject or create any child objects.
* If you need to have something attached to the camera, 
* Also you should not use 'Camera.main' in your scripts. I suggest you tag your parent 'CameraController' object as MainCamera and use GameObject.FindGameObjectWithTag("MainCamera") instead.
* Technical note: Which displaying on CAVE2, the getReal3D cameraUpdater script will duplicate the main camera several times and use a custom viewport. There are limited customization you can do the camera, but that will require some special setup which is described in the [CAVE2 Unity Tips and Examples](https://github.com/arthurnishimoto/omicron-unity/wiki/CAVE2-Unity-Tips-and-Examples).

![](https://raw.githubusercontent.com/wiki/arthurnishimoto/omicron-unity/images/OmicronCameraController.jpg)

### Build a simple head-tracked player controller for CAVE2
[Thing 1]

### Add basic movement to the player controller using the CAVE2 simulator
[Thing 2]

### Build a basic wand controller to have a virtual object appear where the wand is
[Thing 3]

## Omicron Player Controller
[Overview of controller more advanced features

## Building on CAVE2
Once you're ready to build your project on CAVE2 you have to copy your project to the CAVE2 master node.

All project files should be placed in the following location:
`F:/DATA/Unity Projects/`

You should add your project into a subfolder of that directory with your name. Students in a class using CAVE2 should add their projects into the directory with their course number (i.e. 'CS 426 Spring 2016')

### Adding the getReal3D Plugin
The getReal3D plugin has to be enabled before creating build for CAVE2. In preparing for this you must enable the USING_GETREAL3D define flags present in the omicron-unity code. This is accomplished through the following steps:

![Setting the DEFINE Symbols](https://raw.githubusercontent.com/wiki/arthurnishimoto/omicron-unity/images/DEFINE_getReal3D.jpg)

1. From the Unity editor, go to File/Build Settings
2. Select Player Settings
3. In the Inspector, scroll down to Configuration/Scripting Define Symbols and add USING_GETREAL3D
4. Press enter to save changes (if you click out before that, the text box will clear)
5. You should now see some Errors related to 'getReal3D' not being found.

![Adding the getReal3D unitypackage](https://raw.githubusercontent.com/wiki/arthurnishimoto/omicron-unity/images/CustomPackage.jpg)

6. From the Unity editor, go to Assets/Import Package/Custom Package
7. Navigate to `F:/DATA/Unity Packages`
8. Select the latest getReal3D plugin 'getReal3D_Plugin_x.x.x.xxx.unitypackage' 

Warning: If you already have a Standard Assets folder with Character Controllers, getReal3D contains its own CharacterMotor.js (under Standard Assets/Character Controllers/Sources/Scripts) so if you made modifications to that script, be sure you have a backup and uncheck that file from the import.

At this points those 'getReal3D' not found Errors should be gone. You may have some warnings, but that is normal.

You are now ready to build!

### Building
Building the executable for CAVE2 is no different than any other Desktop build.

![Unity Executable Build](https://raw.githubusercontent.com/wiki/arthurnishimoto/omicron-unity/images/UnityBuild.jpg)

1. From the Unity editor, go to File/Build Settings
2. Select Build
3. Save your build in the following location `F:/DATA/.....(TODO: Check path)`

## Running on CAVE2
### getReal3D Launcher
### getReal3D Configuration
### Adding and Running your Project
[Stuff where stuff goes in]