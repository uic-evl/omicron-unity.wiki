> **Last revision:** 14 January 2016</p>

**Unity Version:** 5.2.3

**getReal3D Version:** 3.2.x

## Overview
This tutorial will provide step-by-step instructions for building a simple Unity3D environment on a desktop/laptop development machine for deployment on a CAVE2(TM) system using the Omicron-Unity package.

In general, you do not need Omicron-Unity to deploy to CAVE2. The core of this uses the getReal3D plugin by Mechdyne described in the [Guide for running Unity in CAVE2](https://github.com/arthurnishimoto/omicron-unity/wiki/Guide-for-running-Unity-in-CAVE2). The Omicron-Unity is designed to streamline development workflow by proving a series of tools to simulate the CAVE2 environment using stock Unity3D (no pro license or Windows platform requirements)

By the end of this tutorial you should be able to:
* Build a simple Unity3D scene
* Build a CAVE2-supported Player Controller
* Navigate through the scene using classic game controller interaction
* Navigate through the scene using CAVE2 wand interaction
* Test your scene using the CAVE2 simulator
* Prepare for scene for deployment to CAVE2
* Running your scene in CAVE2

As of January 2016, Unity 5.2.3 is the latest version of Unity supported by getReal3D (v3.2) for use in CAVE2. Older versions of Unity are available at https://unity3d.com/get-unity/download/archive.

The following tutorial can be downloaded from Omicron-Unity GitHub repository which contains a complete Unity project and all the steps as separate scenes in the Tutorial folder.

Go to https://github.com/arthurnishimoto/omicron-unity and click 'Download ZIP'.

## Building a Simple Unity3D Scene

Create a new Unity Project (alternatively download the Omicron-Unity 