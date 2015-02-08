We took a [Ward Land](https://github.com/DavidBrainard/RenderToolboxDevelop/wiki/WardLand-Virtual-Scenes-and-Illumination-Analysis) scene and did a few rendering sweeps that each varied one 3D scene parameter.  We looked at the effect of each sweep on the multi-spectral image RMSE relative to a reference.  Then we chose a target RMSE and visually compared the renderings with RMSE closest to the target.

We did four independent rendering sweeps.  Each began with the reference condition, then varied one 3D scene parameter in regular steps.  The sweeps were:
 * **reflectance** - Vary the diffuse surface reflectance spectrum of a [Blobbie](https://github.com/DavidBrainard/RenderToolboxDevelop/tree/master/Blobbies) of interest from purplish to pinkish.
 * **illumination** - Vary the illumination spectrum of the overhead area light from a dim, yellowish "Sun" light to a bright, blueish "Sky" light.
 * **camera** - Slightly translate the camera.
 * **scale** - Apply a scale factor to the Blobbie of interest.

We looked two different flavors of RMSE.  The "global" RMSE considers all image pixels.  The "local" RMSE considers only the pixels above the Blobbie of interest, with these pixels computed once in the reference condition and then held fixed across the sweeps.

The Blobbie of interest was always the middle, purplish Blobbie on the right of the image.
### The Renderings
Here is a montage with sRGB representations of all the renderings we used in this analysis.

Each column shows one rendering sweep.  From left to right, its reflectance, illumination, camera, and scale.

Each row has a fixed "lambda" value.  The top row has lambda = 0, which is always the reference condition.  Lambda always increases downwards.  The bottom row has lambda = 1, which is always the most extreme condition for each sweep.

[[http://davidbrainard.github.com/RenderToolboxDevelop/VirtualScenes/images/MatchRMSE/MatchedRMSEs.png]]

### RMSE vs Lambda
For each sweep, we looked at the effect of lambda value on RMSE.  We did this for both flavors of RMSE.

Here is "global" RMSE against lambda, for all four sweeps:

[[http://davidbrainard.github.com/RenderToolboxDevelop/VirtualScenes/images/MatchRMSE/rmse-global-vs-lambda.png]]

And here is "local" RMSE against lambda, for all four sweeps:

[[http://davidbrainard.github.com/RenderToolboxDevelop/VirtualScenes/images/MatchRMSE/rmse-local-vs-lambda.png]]

As we expected, global and local RMSE look different.  Some informal observations:

Blobbie reflectance had a weak effect on global RMSE but a big effect on local RMSE.  This seems right because the reflectance change was concentrated at the Blobbie of interest.

Overhead illumination spectrum dominated the global RMSE.  This seems right because overhead illumination touches every pixel.  The effect is diminished for local RMSE.  This seems right because the Blobbie of interest is "darker" than other objects in the scene and multiplication by small numbers compresses the effect of changes in illumination.

Camera movement has roughly the same effect on local and global RMSE.

Blobbie scale had a weak effect on global RMSE.  Like Blobbie reflectance, the scale change is concentrated at the Blobbie of interest.

Blobbie scale also had a weak effect of local RMSE.  Since the scale sweep causes the Blobbie to grow, the pixels in the region of interest remained purplish.  If instead the scale sweep had caused the Blobbie to shrink, this would have introduced background into the region of interest, and the effect might have been greater.

### Target Renderings
We chose an arbitrary target RMSE and looked up renderings with RMSE closest to this target.  For visual comparison, we converted to sRGB and juxtaposed the target with the reference.

Here are four target images that all have approximately the same global RMSE.

[[http://davidbrainard.github.com/RenderToolboxDevelop/VirtualScenes/images/MatchRMSE/rmse-global-images.png]]

And here are four target images that all have approximately the same local RMSE.

[[http://davidbrainard.github.com/RenderToolboxDevelop/VirtualScenes/images/MatchRMSE/rmse-local-images.png]]

In these figures, the top row always has the reference image.  The bottom row has the target image.

During sRGB conversion, we applied a single common scale factor to all of these images.  This should facilitate visual comparisons.

### Running the Code
These images come from our [Virtual Scenes Toolbox](https://github.com/DavidBrainard/RenderToolboxDevelop/tree/master/VirtualScenesToolbox).  Once the toolbox is set up, you should be able to reproduce these images and figures by running the function [TryMatchRMSERecipe](https://github.com/DavidBrainard/RenderToolboxDevelop/blob/master/VirtualScenesToolbox/Examples/MatchRMSE/TryMatchRMSERecipe.m).

Note that as of 6 February 2014, the choice of global vs local RMSE is buried way down at [line 90](https://github.com/DavidBrainard/RenderToolboxDevelop/blob/master/VirtualScenesToolbox/Examples/MatchRMSE/TryMatchRMSERecipe.m#L90).