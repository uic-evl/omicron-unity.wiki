> **Last revision:** 23 February 2016 (WIP) </p>

**Unity Version:** 5.4.3

**getReal3D Version:** 3.3.4

**UNDER REVISION:**
I recommend referencing [Guide for running Unity in CAVE2](https://github.com/arthurnishimoto/omicron-unity/wiki/Guide-for-running-Unity-in-CAVE2) until further notice.

## Overview
This tutorial will provide step-by-step instructions for building a simple Unity3D environment on a desktop/laptop development machine for deployment on a CAVE2(TM) system using the Omicron-Unity package.

In general, you do not need Omicron-Unity to deploy to CAVE2. The core of this uses the getReal3D plugin by Mechdyne described in the [Guide for running Unity in CAVE2](https://github.com/arthurnishimoto/omicron-unity/wiki/Guide-for-running-Unity-in-CAVE2). The Omicron-Unity is designed to streamline development workflow by proving a series of tools to simulate the CAVE2 environment using stock Unity3D (no pro license or Windows platform requirements)

Using either the getReal3D plugin directly or Omicron-Unity, the main things to consider when porting an existing Unity application to CAVE2 are:
* Modifications to the Main Camera setup needed to create the stereoscopic 3D, 320-degree view for CAVE2.
* Replacing Unity Inputs commands with the CAVE2 version. For example:

A simple Unity movement code snippet:
```
void Update() {
  float forward = Input.GetAxis("Vertical") * 5;
  float strafe = Input.GetAxis("Horizontal") * 5;

  transform.Translate( forward * Vector3.forward * Time.deltaTime );
  transform.Translate( strafe * Vector3.right * Time.deltaTime );

  if( Input.GetButtonDown("Fire1") )
  {
    // Fire
  }
}
```

The CAVE2-Omicron Equivalent:
```
int wandID = 1; // Wand 1

void Update() {
  float forward = CAVE2.Input.GetAxis(wandID, CAVE2Manager.Axis.LeftAnalogStickUD) * 5;
  float strafe = CAVE2.Input.GetAxis(wandID, CAVE2Manager.Axis.LeftAnalogStickLR) * 5;

  transform.Translate( forward * Vector3.forward * Time.deltaTime );
  transform.Translate( strafe * Vector3.right * Time.deltaTime );

  if( CAVE2.Input.GetButtonDown(wandID, CAVE2Manager.Button.Button3) )
  {
    // Fire
  }
}
```

A full list of input mappings is available under [Basic Interaction](https://github.com/uic-evl/omicron-unity/wiki/Guide-for-running-Unity-in-CAVE2#default-getreal3d-controller-configuration-for-cave2) in the Guide for Running Unity in CAVE2.

* In more complex situations, you may need to use RPC calls to calculate a result on the master node and send that result to the display nodes instead of the display nodes calculating their own result and potentially behaving differently across displays.
  * These will be described in detail later.

Getting your application to display in CAVE2 is relatively easy. Adding basic navigation controls require some code modifications or use of the provided prefabs. The more complex interactions in your project, the more potential synchronization issues that may occur.

By the end of this tutorial you should be able to:
* Configure a Unity project for use with the CAVE2 Simulator
* Build a CAVE2 supported camera setup
* Build a simple head-tracked player controller for CAVE2
* Add basic movement to the player controller using the CAVE2 simulator
* Build a basic wand controller to have a virtual object appear where the wand is
* Build and run your project in CAVE2

As of February 2016, Unity 5.4.3 is the latest version of Unity supported by getReal3D (v3.3.4) for use in CAVE2. Older versions of Unity are available at https://unity3d.com/get-unity/download/archive. Unity 5.5.0 is functioning, but given that 5.5 projects are incompatible with 5.4, we advise not moving to 5.5 until further testing is done.

The following tutorial can be downloaded from Omicron-Unity GitHub repository which contains a complete Unity project and all the steps as separate scenes in the Tutorial folder.

## Configure a Unity project for use with the CAVE2 Simulator (WIP: 2016-2-6)
1. [Create new project/open existing one - if downloaded release binary, skip to 3]
2. [Add the module-omicron submodule - either via git or direct download of module-omicron repo]
3. [Remove some of the conflicting default Unity mappings (i.e. arrow keys and left shift)]
4. [Add the CAVE2-Manager prefab to scene]

## Create a CAVE2 Player Controller
The purpose of this exercise is to get you familiar with the various components of the CAVE2-Unity interface: How the camera works, how to map CAVE2 input controls, and how to map tracked objects to virtual objects.

If you are more interested in quickly dropping a player controller and building to CAVE2, you can skip this section and instead use the provided OmicronPlayerController prefab instead.

### Create a CAVE2 Camera Controller
To setup a Unity application to display correctly in CAVE2, you will need to configure your camera setup:

1. Create a new GameObject and make the Main Camera GameObject a child of that one. We'll refer to this parent object as the CameraController.
2. Add the OmicronCameraController.cs script to your CameraController GameObject
  * Technical note: When getReal3D is enabled, this script is used to automatically add the getReal3D cameraUpdater  script to your main camera

* You should not attached anything or directly move the Main Camera GameObject.
* If you need to have something attached to the camera, add it as a child of the camera controller.
* Also you should not use 'Camera.main' in your scripts. I suggest you tag the CameraController object as MainCamera and use GameObject.FindGameObjectWithTag("MainCamera") instead.
  * Note: By default the Main Camera is tagged "MainCamera", you will want to untag it.
* Technical note: Which displaying on CAVE2, the getReal3D cameraUpdater script will duplicate the main camera several times and use a custom viewport. Moving an individual camera manually will result in the stereoscopic view and/or seamless windows across CAVE2 to break. There are limited customization you can do the camera, but that will require some special setup which is described in the [CAVE2 Unity Tips and Examples](https://github.com/arthurnishimoto/omicron-unity/wiki/CAVE2-Unity-Tips-and-Examples).

![](https://raw.githubusercontent.com/wiki/arthurnishimoto/omicron-unity/images/OmicronCameraController.jpg)

### Build a simple head-tracked player controller for CAVE2
[Thing 1]

### Add basic movement to the player controller using the CAVE2 simulator
[Thing 2]

### Build a basic wand controller to have a virtual object appear where the wand is
[Thing 3]

## Omicron Player Controller
[Overview of controller more advanced features]

## Building on CAVE2
Once you're ready to build your project on CAVE2 you have to copy your project to the CAVE2 master node.

All project files should be placed in the following location in the DATA drive (E:):
`E:/Unity Projects/`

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
7. Navigate to `E:/Unity Packages`
8. Select the latest getReal3D plugin. As of Feb. 2016: 'getReal3D_Plugin_3.2.3.657.unitypackage' 

Warning: If you already have a Standard Assets folder with Character Controllers, getReal3D contains its own CharacterMotor.js (under Standard Assets/Character Controllers/Sources/Scripts) so if you made modifications to that script, be sure you have a backup and uncheck that file from the import.

At this points those 'getReal3D' not found Errors should be gone. You may have some warnings, but that is normal.

You are now ready to build!

### Building
Building the executable for CAVE2 is no different than any other Desktop build.

![Unity Executable Build](https://raw.githubusercontent.com/wiki/arthurnishimoto/omicron-unity/images/UnityBuild.jpg)

1. From the Unity editor, go to File/Build Settings
2. Select Build
3. Save your build in the following location `E:/Unity Binaries/CAVE2 Test Applications`
 * This is also linked to Favorites on the left toolbar of the Windows Explorer window
 * As before, create a directory with your name or if part of a class [class number]/[Team name]
 
## Running on CAVE2
### Switching the CAVE2 Cluster to Windows

CAVE2 is typically running in Linux. Before you can run your Unity application, you will have to reboot the cluser into Windows. This is done by the iPad interface on the left of the CAVE2 entrance.

![CAVE2 Sabi Interface Home](https://raw.githubusercontent.com/wiki/arthurnishimoto/omicron-unity/images/CAVE2_Sabi_Home.jpg)
 
![CAVE2 Sabi Interface Windows](https://raw.githubusercontent.com/wiki/arthurnishimoto/omicron-unity/images/CAVE2_Sabi_WindowsBoot.jpg)
 
1. If not already on the Home page, click Home
2. Click on Linux_Windows at the bottom of the Home page
3. Click on Windows under Setup at the top of the page
 * If you are the last one to use CAVE2 in Windows, switch it back to Linux before you leave!
 * Also turn off the screens when you leave (Home/Admin/Displays OFF)
4. The cluster will take about 2-3 minutes to boot into Windows
 * Once loaded the CAVE2 to screens should look like the image below
 * A grey background with CAVE2/EVL logo, no CAVE2 image

![CAVE2 Windows](https://raw.githubusercontent.com/wiki/arthurnishimoto/omicron-unity/images/CAVE2_Windows.jpg)
 
### getReal3D Launcher

![CAVE2 Master Desktop](https://raw.githubusercontent.com/wiki/arthurnishimoto/omicron-unity/images/CAVE2_MasterDesktop.jpg)

After your executable is built, open up the getReal3D 3.x Launcher. This is usually always open on the desktop, but if not check the task bar of the getReal3D icon (1) or open the desktop shortcut (2). Note that there is a version 2.2 and version 3.x of getReal3D. Make sure you're using 3.x version.

Also make sure trackD is running (3). If you find head tracking isn't working, it may not be running. In this case open the desktop shortcut for trackD (4)

![getReal3D Launcher](https://raw.githubusercontent.com/wiki/arthurnishimoto/omicron-unity/images/getReal3DLauncher-GameList.jpg)

There are three tabs in the getReal3D launcher: Configration, Status, and Cluster Games List.

#### Status
Once CAVE2 is booted into Windows, the status window should show green checkboxes for all 37 nodes. If all of the screens are showing the Windows desktop in the CAVE and some checkboxes are red, wait a minute for the network to reinitialize. Closing and restarting the Launcher may help the status window refresh.

![getReal3D Launcher](https://raw.githubusercontent.com/wiki/arthurnishimoto/omicron-unity/images/getReal3DLauncher-Status.jpg)

After all nodes are green you will be able to modify the Cluster Games List.

#### Configration
Before running your application, make sure the correct configuration file is loaded. In general there are three different config files that could be used - all dealing with which mocap marker is used as the primary controller.
* Typically the PS3 Navigation Wand is used in CAVE2, but the tracked Xbox360 or PS3 SixAxis controller are also options.

Make sure the controller you want is selected before moving on to the Cluster Games List.

![getReal3D Launcher](https://raw.githubusercontent.com/wiki/arthurnishimoto/omicron-unity/images/getReal3DLauncher-Config.jpg)

#### Cluster Games List
This windows lists all the currently loaded games on the CAVE2 cluster. A green thumbs up denotes that the game is up to date and synchronized on the cluster. Red thumbs down shows that the version of the plugin on that game is either out of date or not current across the cluster.

![getReal3D Launcher](https://raw.githubusercontent.com/wiki/arthurnishimoto/omicron-unity/images/getReal3DLauncher-GameList.jpg)

To add you game to the list:

1. Click on the blue plus at the bottom of the launcher and select your game in the explorer window.
  * Depending on the size of your application this will take a several seconds to a few minutes to load and copy the game across the cluster.

2. Once the game is loaded, you game should be listed with a green thumbs up and the Launch button in the lower left should be active
3. Click launch to start your game in CAVE2!