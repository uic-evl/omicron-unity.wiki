> **Last revision:** 14 January 2016</p>

**Unity Version:** 5.2.3

**getReal3D Version:** 3.2.x

## Overview
This tutorial will provide step-by-step instructions for building a simple Unity3D environment on a desktop/laptop development machine for deployment on a CAVE2(TM) system using the Omicron-Unity package.

In general, you do not need Omicron-Unity to deploy to CAVE2. The core of this uses the getReal3D plugin by Mechdyne described in the [Guide for running Unity in CAVE2](https://github.com/arthurnishimoto/omicron-unity/wiki/Guide-for-running-Unity-in-CAVE2). The Omicron-Unity is designed to streamline development workflow by proving a series of tools to simulate the CAVE2 environment using stock Unity3D (no pro license or Windows platform requirements)

By the end of this tutorial you should be able to:
* Configure a Unity project for use with the CAVE2 Simulator
* Build a CAVE2 supported camera setup
* Modify a Standard Asset First Person Character Controller for CAVE2
* Load and run your first CAVE2 Unity application
* Use the Omicron Player Controller prefab to simulate the CAVE2 environment

As of January 2016, Unity 5.2.3 is the latest version of Unity supported by getReal3D (v3.2) for use in CAVE2. Older versions of Unity are available at https://unity3d.com/get-unity/download/archive.

The following tutorial can be downloaded from Omicron-Unity GitHub repository which contains a complete Unity project and all the steps as separate scenes in the Tutorial folder.

## Overview of CAVE2
The CAVE2(TM) Hybrid-Reality Environment consists of 36 display nodes, one master node, and a tracking computer. Each display node is connected to two screens. Each display node runs a separate instance of Unity which is controlled and synchronized by the Unity instance running on the master node. CAVE2 also uses a 14 camera infrared tracking system and supports 7.1 channel audio output from Unity.

![CAVE2 Coordinate System also showing tracking cameras and speakers](https://raw.githubusercontent.com/wiki/arthurnishimoto/omicron-unity/images/CAVE2%20Coordinate%20System.png)

The getReal3D plugin for Unity by Mechdyne Corporation coordinates the user inputs and game logic across the cluster to maintain synchronization between the 37 instances of Unity running across CAVE2. The plugin is a native code plugin requiring Unity 4 Pro or Unity 5 Personal on a Windows PC to use.

This Omicron-Unity module is designed to act as a wrapper around the getReal3D plugin only using stock Unity features allowing development on platforms other than Windows. The module also provides a series of tools to help development of CAVE2 applications by providing a simulator mode to translate some basic virtual reality interactions such as head tracking, 6-degree-of-freedom (6-DOF) wand movement, and buttons into keyboard and mouse controls.

### Tracking System and Input Devices
CAVE2 uses a Vicon infrared optical tracking system to track one or more tracked objects. Each object consists of a unique arrangement of retro-reflective markers. These markers allows the tracking system to determine the position and orientation of the object within CAVE2.

![CAVE2 Tracked Objects](https://raw.githubusercontent.com/wiki/arthurnishimoto/omicron-unity/images/CAVE2_TrackedObjects.jpg)

Typically there are at least two objects that are tracked in CAVE2: The head and a wand controller. The head tracker is used to calculate the viewing perspective in CAVE2 allowing for an immersive virtual reality experience. Objects within the virtual space will be drawn at 1:1 scale and displayed based on the position of the tracked user.

The wand consists of a similar tracked pattern to allow the game to know the position and orientation of the user's hand. The wand can also has a series of buttons and analog controls for user input. Currently CAVE2 uses Xbox 360, PS3 Six-axis, or the PS3 Navigation controllers. CAVE2 uses the [Omicron Input Abstraction Library](https://github.com/uic-evl/omicron) to combine mocap and controller data into a single 'wand' event. Additional details on Omicron's [XInputService](https://github.com/uic-evl/omicron/wiki/XInputService) which manages the button mappings. The PS3 Navigation controller is the primary interaction controller used for CAVE2 and will be referred to as 'the wand' for the remainder of this tutorial.

![CAVE2 PS3 Navigation Controller Button Mappings](https://camo.githubusercontent.com/1b5abe179ac0396b3bf49f67540a6da96f72a1e4/68747470733a2f2f7261772e6769746875622e636f6d2f77696b692f7569632d65766c2f6f6d6567616c69622f4576656e745265666572656e63652f436170747572652e504e47)

## Omicron Player Controller
A typical first person video game has the main camera location on the player's head and uses the analog stick used to move the character around with the camera remaining fixed on the player's head.

The CAVE2 environment is different in that the player wearing the tracked glasses can physically move inside the CAVE2 space independently from moving the CAVE through the environment using the analog stick.

## CAVE2 Simulator
Within the CAVE2 simulator mode, a combination of mouse and keyboard interactions are converted to wand interactions. There are currently two different modes for emulating wand movement:
* Pointer
* Translate Forward

### Pointer Mode
Pointer mode is similar to what you would expect from a first person shooter. The wand position remains fixed while the mouse pointer specifies the direction the wand points at.

![Firing a laser (Left Mouse Button) while in Pointer Mode](https://raw.githubusercontent.com/wiki/arthurnishimoto/omicron-unity/images/WandPointerMode.jpg)

Wand|Mouse
|---|---|
Moving the wand left/right|Moving the mouse left/right
Moving the wand forward/back|Moving the mouse forward/back
Moving the wand up/down|Scrolling the mouse wheel
Wand Analog Stick|WASD keys
PS3 Cross Button|Left Mouse Button
PS3 Circle Button|Right Mouse Button
PS3 DPad|Arrow keys
PS3 L2 Trigger|Left Shift
PS3 L1 Trigger|Space Bar

