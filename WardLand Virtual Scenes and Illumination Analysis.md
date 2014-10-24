General characterization of what a "virtual scene" is and why we make them
 * 3D modeled base scene
 * 3D modeled inserted objects

Description of how random scene elements are chosen and combined
 * choose a base scene from our repository
 * choose some objects to insert from our repository
 * choose several light spectra
 * choose several Ward materials
 * randomly deal out light spectra to known emitters
 * randomly deal out Ward materials to known objects 
Description of each rendering pass and why we render it
 * main scene [[http://davidbrainard.github.com/RenderToolboxDevelop/VirtualScenes/images/Mitsuba/radiance/main.png]]
 * matte-only scene
 * boring scene
 * mask scene(s)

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
