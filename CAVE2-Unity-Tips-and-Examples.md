> **Last revision:** 14 January 2016</p>

**Unity Version:** 5.2.3

**getReal3D Version:** 3.2.x

## CAVE2 Unity Tips and Specific Examples

### Particle Systems
Depending on what you're using a particle system for, you may or may not use a cluster view. For a fly-by starfield or dust storm the performance cost of syncing the particles may be too high.

Also by default Unity's Particle System Renderer Max Particle Size is 0.5 (i.e. half the viewport). Considering a viewport is a single display in CAVE2, if you want a large particle cloud filling up the scene you will need to set this to a larger value like 20.

![](https://raw.githubusercontent.com/wiki/arthurnishimoto/omicron-unity/images/ParticleSystem.png)

### Customizing the Camera
Some applications may require multiple depth layers on their cameras to deal with z-fighting or viewing a very large scene. For example a space scene where there's a space ship 10 meters from the camera and a full scale planet 100,000,000 meters in the background.

For a regular Unity application you would use multiple camera with different clipping planes, depth layers, and clear flags. Since getReal3D's camera updater controls the viewer centered perspective and stereoscopic, there are limited things you can do with the camera. However, we've come up with a few tools to help with some of these issues.

#### Depth Levels and Clipping Planes
[clippy and depth stuff]