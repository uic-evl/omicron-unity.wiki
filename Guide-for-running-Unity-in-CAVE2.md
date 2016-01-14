> **Last revision:** 14 January 2016</p>

**Unity Version:** 5.2.3

**getReal3D Version:** 3.2.x

## Overview of CAVE2
The CAVE2(TM) Hybrid-Reality Environment consists of 36 display nodes, one master node, and a tracking computer. Each display node is connected to two screens. Each display node runs a separate instance of Unity which is controlled and synchronized by the Unity instance running on the master node. CAVE2 also uses a 14 camera infrared tracking system and supports 7.1 channel audio output from Unity.

![CAVE2 Coordinate System also showing tracking cameras and speakers](https://raw.githubusercontent.com/wiki/arthurnishimoto/omicron-unity/images/CAVE2%20Coordinate%20System.png)

### Tracking System and Input Devices
CAVE2 using a Vicon infrared optical tracking system to track one or more tracked objects. Each object consists of a unique arrangement of retro-reflective markers. These markers allows the tracking system to determine the position and orientation of the object within CAVE2.

![CAVE2 Tracked Objects](https://raw.githubusercontent.com/wiki/arthurnishimoto/omicron-unity/images/CAVE2_TrackedObjects.jpg)

Typically there are at least two objects that are tracked in CAVE2: The head and a wand controller. The head tracker is used to calculate the viewing perspective in CAVE2 allowing for an immersive virtual reality experience. Objects within the virtual space will be drawn at 1:1 scale and displayed based on the position of the tracked user.

The wand consists of a similar tracked pattern to allow the game to know the position and orientation of the user's hand. The wand can also has a series of buttons and analog controls for user input. Currently CAVE2 uses Xbox 360, PS3 Six-axis, or the PS3 Navigation controllers. CAVE2 uses the [Omicron Input Abstraction Library](https://github.com/uic-evl/omicron) to combine mocap and controller data into a single 'wand' event. Additional details on Omicron's [XInputService](https://github.com/uic-evl/omicron/wiki/XInputService) which manages the button mappings.

![CAVE2 PS3 Navigation Controller Button Mappings](https://camo.githubusercontent.com/1b5abe179ac0396b3bf49f67540a6da96f72a1e4/68747470733a2f2f7261772e6769746875622e636f6d2f77696b692f7569632d65766c2f6f6d6567616c69622f4576656e745265666572656e63652f436170747572652e504e47)

### getReal3D for Unity
Synchronization is done using getReal3D developed by Mechdyne. getReal3D consists of the following components:
* getReal3D for Unity Plugin - Imported into your Unity project. This will be the focus of this guide.
* getReal3D for Unity Launcher - Configures Unity to run and display across the CAVE2 computing cluster.
* getReal3D for Unity Daemon - Service controlling getReal3D for Unity applications
* getReal3D for Unity Configuration Editor - User interface for editing configuration files

getReal3D for Unity for use on CAVE2 requires the following:
* Microsoft Windows XP or Windows 7 (preferred)
* DirectX 9.0c or above
* Unity 4.6 (Pro) or Unity 5.x (Personal/pro) - getReal3D is a native code plugin requiring a Unity 4.x Pro license. The Free/Personal version of Unity 5.x includes native code plugin support.

For development on a personal machine:
* In general you can develop your Unity application without having to add the getReal3D plugin until you are ready to build to CAVE2. There are two options for offline development:
 * Acquire a getReal3D developer license from Mechdyne to directly test getReal3D on your own machine (Windows only)
 * Use the Omicron-Unity package to simulate the CAVE2 environment (multi-platform, no 4.x pro required)


* When preparing an application for deployment on CAVE2 (or using the getReal3D plugin in general), there are a few considerations to keep in mind (these will be explained in detail below):
  * The getReal3D CameraUpdater script will duplicate the Main Camera so custom camera setup is required.
  * Any Inputs will need to be remapped for use in CAVE2.
  * CAVE2 will be running 37 instances of Unity and will be synchronized using the getReal3D plugin. However certain cases like random numbers can get out of sync if a different number is generated on each instance. RPC calls will be needed to generate the number on the master node and send the result to the other 36 instances.

* A getReal3D developer license is required it you want to use the getReal3D launcher to test cluster synchronization.
* You can still develop a CAVE2 application without a Unity Pro license or Windows operating system (you will still need a copy of the getReal3D plugin).
* Most getReal3D functions will work fine without a valid getReal3D environment (i.e. Windows with Unity Pro) some common examples include:
 * getReal3D.Cluster.isMaster
 * getReal3D.ClusterView.Instantiate
 * getReal3D.ClusterView.Destroy

* However any scripts using a ClusterView component for RPC calls will not work. Here is a workaround:
```
if( Application.HasProLicense() && Application.platform == RuntimePlatform.WindowsPlayer )
	clusterView.RPC("InitializeJoints", jointCount);
else
	InitializeJoints(jointCount);
```
Simply checking if 'clusterView != null' is not enough if using the free version of Unity.

## Camera Setup in CAVE2
To setup a Unity application to display correctly in CAVE2, you will need to import a getReal3D plugin.
* Open your Unity project and go to Assets/Import Package/Custom Packages and select the getReal3D .unitypackage and import.
* You should now have a getReal3D folder in your assets
* Add the getRealCameraUpdater.cs script to your main camera
 * You should not attached anything or directly move the Main Camera GameObject or create any child objects.
 * If you need to have something attached to the camera, create a new GameObject and make the Main Camera GameObject a child of that one. You can safely add scripts or move the parent GameObject of the Main Camera.
 * Also you should not use 'Camera.main' in your scripts. I suggest you tag your parent 'CameraController' object as MainCamera and use GameObject.FindGameObjectWithTag("MainCamera") instead.

![](https://raw.githubusercontent.com/wiki/arthurnishimoto/omicron-unity/images/CameraController.png)

At this point you should have a viewable application in CAVE2. You won't be able to interact or move in the environment, but you should be able to view your scene across all 72 displays.

## Basic Interaction
### Default getReal3D Controller Configuration for CAVE2

The following button mappings can be customized based on how the respective systems are configured, but these are the defaults for getReal3D and CAVE2 in general. Xbox mappings are based on default Windows XInput configurations. PS3 is based on XInput 360 mapping via BetterDS3.

PS3|Xbox|TrackD|getReal3D|Omicron
|---|---|---|---|---|
Left Analog -L +R|Same as PS3|1|Yaw|Analog 2
Left Analog -U +D|Same as PS3|2|Forward|Analog 1
Right Analog -L +R|Same as PS3|3|Strafe|Analog 0
Right Analog -U +D|Same as PS3|4|Pitch|Analog 3
Circle|B|1|WandButton|Button 2
Square|X|2|ChangeWand|Button 4
Cross|A|3|Reset|Button 3
Triangle|Y|4|Jump|Button 1
R1|RB|5|WandLook|Button 8
L1|LB|6|NavSpeed|Button 5
L3|L3|9|L3*|Button 6
R3|R3|10|R3*|Button 9
Select|Back|11|Back*|Special Button 1
Start|Start|12|Start*|Special Button 2
L2|LT|-|-|Analog 4 / Button 7
R2|RT|-|-|Analog 5
DPad Up|DPad Up|-|-|ButtonUp
DPad Down|DPad Down|-|-|ButtonDown
DPad Left|DPad Left|-|-|ButtonLeft
DPad Right|DPad Right|-|-|ButtonRight

* * Additional inputs added to the CAVE2 config that are not part of the default getReal3D configuration.

### getReal3D Character Controller Prefab

To quickly fly around your scene in CAVE2, you can use getReal3D's provided character controller prefab (Assets/getReal3D/Prefabs/getRealPlayerController.prefab).

![](https://raw.githubusercontent.com/wiki/arthurnishimoto/omicron-unity/images/getRealPlayerController.jpg)

getRealPlayerController in the Unity editor showing the head (yellow) and wand (red)

There are a number of scripts to handle getReal3D's standard navigation:
* getRealWalkthruController - Joystick FPS style navigation with collision detection and gravity
* getRealAimAndGoController - Free fly version of the getRealWalkthruController
* getRealWandDriveController - Uses the controller mocap to drive (Standard CAVE2 Wand navigation)
* getRealWandLook
* getRealJoyLook

More details on these can be found in Mechdyne's getReal3D Developer Guide

### Converting a Unity Standard Character Controller
If you already have an existing player controller you want to convert for use in getReal3D, there are two basic steps - mapping the controls and managing the camera look.

For this example, we're going to look at the Unity Character Controller Standard Asset.

**getReal3D has its own copy of CharacterMotor.js, so if you made modifications to that file create a backup**

#### Remapping Inputs
In order to use the controller in getReal3D/CAVE2 you'll need to replace Unity's Input functions with getReal3D versions. The functions are the same so you just need to replace Input with getReal3D.Input. Here are some suggestions - see the getReal configuration or the above table to make adjustments depending on what interaction you're looking for.

In FPSInputController.js:
* Change Input.GetAxis(“Horizontal”) to getReal3D.Input.GetAxis(“Strafe”)
* Change Input.GetAxis(“Vertical”) to  getReal3D.Input.GetAxis(“Forward”)
* Change Input.GetButton(“Jump”) to  getReal3D.Input.GetButton(“Jump”)

In MouseLook.js (Assets/Standard Assets/Character Controllers/Sources/Scripts)
* Change Input.GetAxis(“Mouse X”) to  getReal3D.Input.GetAxis(“Yaw”)
* Change Input.GetAxis(“Mouse Y”) to  getReal3D.Input.GetAxis(“Pitch”)

Button Mappings:
* Change Input.GetKeyDown(“q”) to  getReal3D.Input.GetButtonDown(“ChangeWand”)
* Change Input.GetKeyDown(“e”) to  getReal3D.Input.GetButtonDown(“Reset”)
* Input.GetMouseButtonDown(0) to getReal3D.Input.GetButtonDown(“WandButton”)

Like Unity's Input API, there are also corresponding GetButton for hold and GetButtonUp for release events.

## Running on CAVE2 for the first time

[getReal3D launcher image + config description]

## Synchronizing Unity Components (getReal3D v3.x)
CAVE2 is essentially running 37 different instances of Unity. A major function of getReal3D is synchronizing anything in the game that could potentially behave differently between machines. This includes user inputs, objects that move, anything that uses a random function, physics collision detection, and particle systems.


getReal3D prior to v3.0 provided synchronization through two methods using the ClusterView script: Serialization and Remote Procedure Calls (RPC). Details on this has been left as Appendix B later in this document.


Version 3.x handles most synchronizations automatically. A few exceptions are 2D GUI windows and keyboard/mouse inputs from the master node game window. Specific synchronization issues like this can be handed using RPC calls.

### Random
As system clocks can differ across cluster nodes, Unity's Random function can have different results per machine causing synchronization issues such as objects appear/disappearing between display nodes. One solution to this is to specify the random seed in Unity.

```
void Start()
{
   Random.seed = 13;
}
```

It may also be useful to make sure the script which sets the Random seed is called before a script that uses it. This can be done using the [Script Execution Order Settings](http://docs.unity3d.com/Manual/class-ScriptExecution.html) under Edit > Project Settings > Script Execution Order.

### RPC Calls
Classes using RPC calls must inherit the getReal3D.MonoBehaviourWithRpc class. Unlike v2.0, RPC function names must be unique across your entire application.

```
public class ToggleUsingKeyboard : getReal3D.MonoBehaviourWithRpc
{
  public GameObject target;
  public KeyCode keyCode;
  void Update()
  {
    if(target != null && getReal3D.Cluster.isMaster &&                 
       UnityEngine.Input.GetKeyDown(keyCode)) {
      getReal3D.RpcManager.call("toggleActive"); // RPC call with no parameters

      getReal3D.RpcManager.call("setParam", true, Vector3.up); // RPC call with two parameters
    }
  }
  [getReal3D.RPC]
  void toggleActive()
  {
    target.SetActive(!target.activeSelf);
  }

  [getReal3D.RPC]
  void setParam(bool b, Vector3 v)
  {
    ....
  }
}
```

RPC allow the following types to be passed as parameters:
* Primitive types: **enum**, bool, byte, char, short, int, uint, float, string
* Unity types: Vector2, Vector3, Quaternion, Color, Color32
* Enum is a new type supported in v3.0

### Testing Offline
This section has a few useful tips for testing either on development system, or just testing the application on the CAVE2 head node.

#### getReal3D Editor Config
The editor_config.xml (Assets/getReal3D/Resources) contains the getReal configuration used when running you Unity application from the editor. At least while testing on just the head node using the tracking system (with the head tracker typically on a tripod in CAVE2), the default editor config has a number of offsets that moves the camera perspective away from the head position.

This can be found on ~line 28 under Devices:
```
<devices>
    <tracker key="4126">
      <head index="0" y="5.5"/>
      <left_eye  x="-1.375"/>
      <right_eye x=" 1.375"/>
      <wand index="1" y="3.5" z="1"/>
    </tracker>
    <controller key="4127"/>
</devices>
```

At least for CAVE2 testing, it may be useful to set the head y ="0" as well as the wand y and z. Also that for CAVE2 the current tracking objects are as follows:

* Head_Tracker (Head 0)
* Xbox360 (Wand 1)
* Wand_Batman (Wand 2 - Default PS3 Navigation controller for CAVE2)

## Appendix A: Omicron-Unity package
### OmicronManager and CAVE2Manager

The OmicronManager script handles connection with an [Omicron](https://github.com/uic-evl/omicron) input server, parses events and then broadcast those events to registered Omicron clients (OmicronEventClient.cs). The current Omicron-Unity package can handle the following Omicron inputs:

* Mocap
* Wand/Controller
* Kinect

The Omicron Manager also works with the CAVE2Manager to help simplify event handling for head and wand inputs. The CAVE2Manager also provides some basic keyboard emulation of tracking and wand inputs for development systems.

![InputManager](https://raw.githubusercontent.com/wiki/arthurnishimoto/omicron-unity/images/InputManager.jpg)

Both OmicronManager and CAVE2Manager are packaged into the CAVE2-InputManager prefab for easy integration into a CAVE2 Unity project. Other than toggling CAVE2 simulator mode no other setup is required when using this prefab.

### Omicron Player Controller

We've developed our own player controller with similar functionality to the getRealPlayerController. This was done so we could more easily integrate custom interactions with our player controller as well as provide some useful tools for CAVE2 development that does not require Unity Pro until building on CAVE2.

![OmicronPlayerController](https://raw.githubusercontent.com/wiki/arthurnishimoto/omicron-unity/images/OmicronPlayerController.jpg)

The OmicronPlayerController also includes the CAVE2 screen geometry, allowing users to preview what parts of the scene will be viewable on the CAVE2 system.

![CAVE2ScreenSimulator](https://raw.githubusercontent.com/wiki/arthurnishimoto/omicron-unity/images/CAVE2ScreenSimulator.jpg)

Additional information on these components and how to use them can be found on the [Module-omicron wiki](https://github.com/arthurnishimoto/module-omicron/wiki).

## Specific Examples
### Particle Systems
Depending on what you're using a particle system for, you may or may not use a cluster view. For a fly-by starfield or dust storm the performance cost of syncing the particles may be too high.

Also by default Unity's Particle System Renderer Max Particle Size is 0.5 (i.e. half the viewport). Considering a viewport is a single display in CAVE2, if you want a large particle cloud filling up the scene you will need to set this to a larger value like 20.

![](https://raw.githubusercontent.com/wiki/arthurnishimoto/omicron-unity/images/ParticleSystem.png)

### Customizing the Camera
Some applications may require multiple depth layers on their cameras to deal with z-fighting or viewing a very large scene. For example a space scene where there's a space ship 10 meters from the camera and a full scale planet 100,000,000 meters in the background.

For a regular Unity application you would use multiple camera with different clipping planes, depth layers, and clear flags. Since getReal3D's camera updater controls the viewer centered perspective and stereoscopic, there are limited things you can do with the camera. However, we've come up with a few tools to help with some of these issues.

#### Depth Levels and Clipping Planes
[clippy and depth stuff]

## Appendix B: Synchronizing Unity Components (getReal3D v2.x)
CAVE2 is essentially running 37 different instances of Unity. A major function of getReal3D is synchronizing anything in the game that could potentially behave differently between machines. This includes user inputs, objects that move, anything that uses a random function, physics collision detection, and particle systems.

getReal3D provides synchronization through two methods using the ClusterView script: Serialization and Remote Procedure Calls (RPC).

### Serialization
```
// Standard getReal3D Code Block ----------------------------------------------
getReal3D.ClusterView clusterView;
public void Awake()
{
	// Adds a cluster view to this script
	clusterView = gameObject.AddComponent<getReal3D.ClusterView>();
	clusterView.observed = this;
}
public void OnSerializeClusterView(getReal3D.ClusterStream stream)
{
	// These variables are constantly synced across the cluster
	// and are based on input events handled in Update()
	stream.Serialize( ref myVariable);
}
// ----------------------------------------------------------------------------
```

Above is my generic cut-and-paste code block for adding scripting synchronization. In Awake() the getReal3D ClusterView object is added to this gameobject and observed is set to this (i.e. the script). If this object also moves in the world, you may also want to add an additional ClusterView observing this object's transform.

```
gameObject.AddComponent<getReal3D.ClusterView>().observed = transform;
```

Note: If you have multiple scripts that need to be synchronized in the same gameObject, it may be better to manually add a ClusterView to the gameObject from the Inspector.

OnSerializeClusterView() streams the state of serialized variables from the master node to the client nodes. This is the easiest and quickest way to make sure variables in your scripts are synchronized across CAVE2. The drawback of this is that these variables are updated multiple times per frame and can reduce performance. The alternative is using RPC calls to send messages from the master to the clients as needed.

The following variable types and be serialized:
* Primitive types: bool, byte, char, short, int, uint, float, string
* Unity types: Vector2, Vector3, Quaternion, Color, Color32
* getReal3D types: ClusterView

### RPC Calls
Note: The following code example is using Omicron input rather than getReal3D, but the syntax is similar.
```
void Update()
{
	if( getReal3D.Cluster.isMaster )
	{
		// Checking inputs should only be done on master node
		// The getReal3D equivalent would look like:
		// if( getReal3D.Input.GetButton("Fire")	)
		if( cave2Manager.getWand(wandID).GetButtonDown(CAVE2Manager.Button.Button3) )
		{
			// Check if getReal3D is enabled (i.e. Running on a getReal3D supported platform)
			if( Application.HasProLicense() && Application.platform == RuntimePlatform.WindowsPlayer )
				clusterView.RPC ("Fire",0);
			else
				Fire(0);
		}
	}
}

[getReal3D.RPC]
void Fire( int weaponType )
{
	...
}
```

The previous code block shows how you should organize your scripts for CAVE2. In Update functions and Physics callbacks (i.e. OnCollisionEnter or OnTriggerEnter), you should have two sections of code. One that only runs on the master node (contained in the isMaster if) and the other than runs on all nodes.

In that example on Update() we're checking the input of the wand on the master node. If the button 3 is pressed, we call the Fire() function one of two ways. The first one checks if Unity is currently running with a Unity Pro license and on Windows. As getReal3D is a Windows-based native library, clusterView.RPC() will only be called on a Windows platform using Unity Pro. The else allows you to still test your scripts on a non-Windows machine or the free version of Unity.

RPC allow the following types to be passed as parameters:
* Primitive types: bool, byte, char, short, int, uint, float, string
* Unity types: Vector2, Vector3, Quaternion, Color, Color32
* getReal3D types: ClusterView