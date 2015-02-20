We took several [Ward Land](https://github.com/DavidBrainard/RenderToolboxDevelop/wiki/WardLand-Virtual-Scenes-and-Illumination-Analysis) scenes and did some spatial frequency analysis.

#### Overview
We used our four standard WardLand recipes.  These are called "Blobbies", "Mondrian", "NearFarWarehouse", and "PlantAndBarrel".  See [ExecuteWardLandReferenceRecipes](https://github.com/DavidBrainard/RenderToolboxDevelop/blob/master/VirtualScenesToolbox/Examples/WardLandFrozen/ExecuteWardLandReferenceRecipes.m) for how to generate these renderings.

For each recipe, we took a multi-spectral image and converted to CIE XYZ space.  We used the luminance / Y image plane for this spatial frequency analysis.

The spatial frequency used Matlab's fft2() and fftshift() functions.  These give us a 2D frequency domain images of our luminance images.  We ignore the phase component of these images and consider only the amplitude.  We also normalized each image by its mean value.

We summarized the spatial frequency distributions by considering concentric "rings" about the center of each frequency domain image.  Each pixel belongs to a particular ring.  For each ring we plot the mean spatial frequency (i.e. distance to center) and mean amplitude.  Since we're using rings, our analysis ignores orientation in the 2D images.

#### 

[[http://davidbrainard.github.com/RenderToolboxDevelop/VirtualScenes/images/WardLandFourier/ward.png]]

[[http://davidbrainard.github.com/RenderToolboxDevelop/VirtualScenes/images/WardLandFourier/boring.png]]

[[http://davidbrainard.github.com/RenderToolboxDevelop/VirtualScenes/images/WardLandFourier/mask-1.png]]

[[http://davidbrainard.github.com/RenderToolboxDevelop/VirtualScenes/images/WardLandFourier/blurred-ward.png]]

[[http://davidbrainard.github.com/RenderToolboxDevelop/VirtualScenes/images/WardLandFourier/distribution-comparisons.png]]