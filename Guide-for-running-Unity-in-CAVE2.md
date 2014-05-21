> **Last revision:** 27 April 2014</p>

## Overview of CAVE2
The CAVE2(TM) Hybid-Reality Environment consists of 36 display nodes, one master node, and a tracking computer. Each display node is connected to two screens. Each display node runs a separate instance of Unity which is controlled and synchronized by the Unity instance running on the master node. CAVE2 also uses a 14 camera infrared tracking system and supports 7.1 channel audio output from Unity.

[CAVE2 image]

### Tracking System and Input Devices
CAVE2 using a Vicon infrared optical tracking system to track one or more tracked objects. Each object consists of a unique arrangement of retro-reflective markers. These markers allows the tracking system to determine the position and orientation of the object within CAVE2.
[image of head tracker and/or Wand here]

Typically there are at least two objects that are tracked in CAVE2: The head and a wand controller. The head tracker is used to calculate the viewing perspective in CAVE2 allowing for an immersive virtual reality experience. Objects within the virtual space will be drawn at 1:1 scale and displayed based on the position of the tracked user.

The wand consists of a similar tracked pattern to allow the game to know the position and orientation of the user's hand. The wand can also has a series of buttons and analog controls for user input. Currently CAVE2 uses Xbox 360, PS3 Six-axis, or the PS3 Navigation controllers.

[controllers with button labels here]

### getReal3D for Unity
Synchronization is done using getReal3D developed by Mechdyne. getReal3D consists of the following components:
* getReal3D for Unity Plugin - Imported into your Unity project. This will be the focus of this guide.
* getReal3D for Unity Launcher - Configures Unity to run and display across the CAVE2 computing cluster.
* getReal3D for Unity Daemon - Service controlling getReal3D for Unity applications
* getReal3D for Unity Configuration Editor - User interface for editing configuration files

getReal3D for Unity for use on CAVE2 requires the following:
* Microsoft Windows XP or Windows 7 (preferred)
* DirectX 9.0c or above
* Unity Pro 4.2 or above (Currently tested up to 4.3.4) - getReal3D is a native code plugin requiring a Unity Pro license

For development on a personal machine:
* After getReal3D hooks are added for CAVE2, you will have to use Unity Pro since the native code functions will cause an error in the free version
* A getReal3D developer license is required it you want to use the getReal3D launcher to test cluster synchronization
* Otherwise you can develop within a Unity Pro editor

## Camera Setup in CAVE2
To setup a Unity application to display correctly in CAVE2, you will need to import a getReal3D plugin.
* Open your Unity project and go to Assets/Import Package/Custom Packages and select the getReal3D .unitypackage and import.
* You should now have a getReal3D folder in your assets
* Add the getRealCameraUpdater.cs script to your main camera
 * You should not attached anything or directly move the Main Camera GameObject or create any child objects.
 * If you need to have something attached to the camera, create a new GameObject and make the Main Camera GameObject a child of that one. You can safely add scripts or move the parent GameObject of the Main Camera.

[Example image of a CameraController Gameobject]

## Basic Interaction
### Default getReal3D Controller Configuration for CAVE2

[Image of tracked Xbox 360 controller]

### getReal3D Character Controller Prefab

### Converting a Unity Standard Character Controller

## Running on CAVE2 for the first time

## Synchronizing Unity Components

## Appendix A: Omicron-Unity package
### Omicron Manager and CAVE2 Manager
### Omicron Player Controller
### CAVE2 Screen Simulator