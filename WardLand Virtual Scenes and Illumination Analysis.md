We randomly generate 3D Virtual Scenes, render them, and analyze the illumination in the renderings.  Here is an overview of our process with images, pointers to code, and some description of each step.

Our Virtual Scene generation and analysis code is [here at RenderToolboxDevelop](https://github.com/DavidBrainard/RenderToolboxDevelop/tree/master/VirtualScenes).  This relies on [RenderToolbox3](https://github.com/DavidBrainard/RenderToolbox3) and [Psychtoolbox](http://psychtoolbox.org/).

### What is a Virutal Scene?
What we mean by "Virtual Scene" is a 3D-modeled base scene (like a room) that contains 3D-modeled objects objects (like a xylophone and a plant).  We get our base scenes and objects from a repository that we created of [base scenes](https://github.com/DavidBrainard/RenderToolboxDevelop/tree/master/VirtualScenes/BaseScenes) and [objects](https://github.com/DavidBrainard/RenderToolboxDevelop/tree/master/VirtualScenes/Objects).  These represent free 3D models that we downloaded and then cleaned up or "tamed" to make them easier for our code to work with.

An important feature of Virtual Scenes is that we can generate lots of them automatically.  Each scene will have a unique combination of object geometries, lighting spectra, and object reflectances.

### Random Scene Generation
Each time we generate a Virtual Scene, we do the following:
 * We choose one base scene from our repository.
 * We choose how many objects to insert into the base scene, and which ones.  Duplicate objects are allowed.
 * We choose an arbitrary illuminant spectrum to assign to each light source in the base scene. 
 * We choose an arbitrary Ward model material to assign to each object in the base scene, and to each inserted object.  We choose the diffuse and specular reflectances for the Ward material arbitrarily.

We "pack up" all of the choices above into a RenderToolbox3 [Recipe](https://github.com/DavidBrainard/RenderToolbox3/wiki/Recipe-API).  This allows us to remember our choices later, during analysis.  It also allows us to reconstruct and re-render the same Virtual Scene later if we want.

### Rendering
Once we have the Virtual Scene recipe, we can render the scene.  We actually make several rendering passes for each recipe, in order to enable certain analyses.

#### Main Rendering
The "main" scene rendering is the rendering you might expect in the first place.  It uses all of the objects, lights, and colors chosen above.  For example, here is a main rendering for out Indoor Plant base scene, with four inserted objects (3 barrels and a children's ring toy):

[[http://davidbrainard.github.com/RenderToolboxDevelop/VirtualScenes/images/Mitsuba/radiance/main.png]]

The main rendering uses path tracing light integration, 31 spectral planes, and enough lighting samples to "look good".  This image was rendered by the Mitsuba renderer and converted to sRGB for visualization.  The same is true of other renderings below.

#### Matte Rendering
We repeat the "main" rendering for each scene, but this time we use only the diffuse reflectance component of each Ward material.  Ignoring the randomness of the rendering process, this "matte" rendering should be equal to the main rendering minus the illumination due to specular reflectances.

[[http://davidbrainard.github.com/RenderToolboxDevelop/VirtualScenes/images/Mitsuba/radiance/diffuse.png]]

#### Boring Rendering
As a check on our intuition, we also render a "boring" variation on the main rendering.  For this rendering we clobber all of the materials in the scene and assign a boring matte material with 50% reflectance at all wavelengths.  This rendering should resemble the matte rendering in terms of lighting and geometry, but not in terms of interesting object reflectances.

[[http://davidbrainard.github.com/RenderToolboxDevelop/VirtualScenes/images/Mitsuba/radiance/boring.png]]

#### Mask Rendering
For later analyses, we want to know which 3D-modeled object is located behind each pixel in the output image.  We can determine this if we assign a unique, easy-to-identify reflectance to each object.  So for the "mask" rendering we clobber all of the materials in the scene and assign a unique single-band reflectance to each object.  We also clobber all of the lighting spectra and assign unit intensity at all wavelengths.  This enables us to produce pixel objects masks, below.

[[http://davidbrainard.github.com/RenderToolboxDevelop/VirtualScenes/images/Mitsuba/radiance/mask-1.png]]

In this example, we have fewer than 31 objects in the scene.  Since we're rendering with 31 spectral planes, we have enough single-band reflectances to go around.  When we have more than 31 objects, we perform multiple mask renderings and stack them up during analysis.

Sequence of representative images. For each:
 * where it came from and how we computed it
 * why we computed it

radiance images:
 - radiance main - the "main" rendering of the scene
 - radiance diffuse - same, but ignoring specular reflectances for analysis for now
 - radiance boring - all materials clobbered to matte gray as intuition check

mask images:
 - mask 1 - all materials clobbered to unique single-band matte for object identification 
 - mask coverage - computed summary of where we identified objects and where ambiguous

reflectance images:
 - reflectance diffuse raw - reflectance "seen" by each pixel, "rendered" under spatially and spectrally flat, unit illuminant
 - reflectance diffuse interp - fill in the gaps by taking mean over sliding window

illumination images:
 - illumination diffuse interp - divide out the reflectance image from the matte rendering, what's left is incident illumination, should resemble boring radiance rendering, except for colorful interreflections
 - illumination diffuse mean interp - flatten illumination within each object by taking means under each object mask 

lms images:
 - lms diffuseIlluminationInterp l - convert multi-spectral illumination image to lms cone responses
 - lms diffuseIlluminationInterp m
 - lms diffuseIlluminationInterp s

dkl images:
 - dkl diffuseIlluminationInterp d - convert lms image to dkl space with luminance and color pairs
 - dkl diffuseIlluminationInterp k
 - dkl diffuseIlluminationInterp l
