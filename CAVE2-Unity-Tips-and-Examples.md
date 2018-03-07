> **Last revision:** 5 March 2018</p>

**Unity Version:** 5.4.2

**getReal3D Version:** 3.4.x

# CAVE2 Unity Tips and Specific Examples

## Contents
* [LoadScene](https://github.com/uic-evl/omicron-unity/wiki/CAVE2-Unity-Tips-and-Examples#loadscene)
* [Tracking System and Input](https://github.com/uic-evl/omicron-unity/wiki/CAVE2-Unity-Tips-and-Examples#particle-systems)
* [Depth Levels and Clipping Planes](https://github.com/uic-evl/omicron-unity/wiki/CAVE2-Unity-Tips-and-Examples#depth-levels-and-clipping-planes)

### LoadScene
When loading a different scene file in Unity, typically you use something like this:
```
UnityEngine.SceneManagement.SceneManager.LoadScene("Scene Name");
```
However since CAVE2 is a cluster of machines, running just this code can cause the level to load only on a few machines or just on the master node. Instead you can use the following code which is also included in the tutorial scripts (module-omicron/CAVE2/Tutorial/Scripts):
```
using UnityEngine;
using System.Collections;

public class CAVE2LoadScene : MonoBehaviour {

    [SerializeField]
    string nextLevelName = "Cube World Example";
    private void OnTriggerEnter(Collider other)
    {
        // When using the CAVE2 Player Controller, the Head Sphere (child of Head)
        // is the trigger, not the body/capsule collider or center of CAVE2
        if(other.CompareTag("Player"))
        {
            // Normally to load a scene in Unity use use this:
            // UnityEngine.SceneManagement.SceneManager.LoadScene("Cube World Example"); // Or using the scene build index (int) 

            // To properly load a scene on the CAVE2 cluster use this instead:
            CAVE2.LoadScene(nextLevelName);
        }
    }
}
```


### Particle Systems
Depending on what you're using a particle system for, you may or may not use a cluster view. For a fly-by starfield or dust storm the performance cost of syncing the particles may be too high.

Also by default Unity's Particle System Renderer Max Particle Size is 0.5 (i.e. half the viewport). Considering a viewport is a single display in CAVE2, if you want a large particle cloud filling up the scene you will need to set this to a larger value like 20.

![](https://raw.githubusercontent.com/wiki/arthurnishimoto/omicron-unity/images/ParticleSystem.png)

### Customizing the Camera
In general the camera perspective and field of view are completely overridden by the getReal3D plugin. Most of the other options such as clipping planes, culling mask, and clear background are duplicated by the getReal3D CameraUpdater on startup.

However if you want to change these settings at runtime, you will need to add some custom scripting. For some options like the Culling Mask, you can just add additional scripts. The Near/Far clipping planes are saved in the getReal3D CameraUpdater script and will require modifications to that script. Be careful when updating getReal3D as this will likely overwrite your changes.

#### Culling Mask
The Culling Mask specifies which layers are visible to the camera. Check [Layers in the Unity Manual](http://docs.unity3d.com/Manual/Layers.html) for more details.

By controlling which layers are visible to a camera at a given time, you can save on rendering cost. For example lets say you have a large exterior scene and a building with a complex interior. You could use the Culling Mask to only draw the interior of the building once the player enters the building.

Since you cannot simply use Camera.Main to get the camera in CAVE2, one implementation would be to add a script to your main camera. This script will be duplicated with the Main Camera Game Object.

    public class CameraLayerController : MonoBehaviour {
	    RequireComponent Camera;
	    void SetCameraCullingMask( int layerMask )
	    {
	    	GetComponent<Camera>().cullingMask = layerMask;
	    }
    }

You would then control the culling mask using the following call from another script:

    void SetExteriorCameraCullingMask( int layerMask )
    {
        if( currentLocationType == LocationType.Exterior )
            GameObject.FindGameObjectWithTag("CameraController").BroadcastMessage("SetCameraCullingMask", layerMask);
    }

#### Depth Levels and Clipping Planes
Some applications may require multiple depth layers on their cameras to deal with z-fighting or viewing a very large scene. For example a space scene where there's a space ship 10 meters from the camera and a full scale planet 100,000,000 meters in the background.

For a regular Unity application you would use multiple camera with different clipping planes, depth layers, and clear flags. Since getReal3D's camera updater controls the viewer centered perspective and stereoscopic, there are limited things you can do with the camera. However, we've come up with a few tools to help with some of these issues.

[clippy and depth stuff]