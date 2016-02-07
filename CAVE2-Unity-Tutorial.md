> **Last revision:** 6 February 2016 (WIP) </p>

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
New Game Object, child main camera, add OmicronCameraController script
Move this object, not the main camera, do not use Camera.main as there will be multiple cameras in cave2

### Build a simple head-tracked player controller for CAVE2
[Thing 1]

### Add basic movement to the player controller using the CAVE2 simulator
[Thing 2]

### Build a basic wand controller to have a virtual object appear where the wand is
[Thing 3]

## Omicron Player Controller
[Overview of controller more advanced features

## Building and Running in CAVE2
[Stuff where stuff goes in]