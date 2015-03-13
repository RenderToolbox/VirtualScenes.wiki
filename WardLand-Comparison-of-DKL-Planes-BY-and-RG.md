We added some analyses to the the [WardLandFourier](https://github.com/DavidBrainard/RenderToolboxDevelop/tree/master/VirtualScenesToolbox/Examples/WardLandFourier) example folder.

They extend spatial frequency analysis we did earlier: [WardLand Spatial Frequency Analysis](https://github.com/DavidBrainard/RenderToolboxDevelop/wiki/WardLand-Spatial-Frequency-Analysis)

These analyses look at "BY" (blue-yellow) and "RG" (red-green) planes of DKL imgaes that we calculate based on renderings.  See [WardLand-Virtual-Scenes-and-Illumination-Analysis](https://github.com/DavidBrainard/RenderToolboxDevelop/wiki/WardLand-Virtual-Scenes-and-Illumination-Analysis) for more about these calculated images.

#### Overview of Images
We analyzed renderings from our four WardLand reference recipes.  See [WardLandFrozen](https://github.com/DavidBrainard/RenderToolboxDevelop/tree/master/VirtualScenesToolbox/Examples/WardLandFrozen).  The four recipes are called "blobbies", "plant", "warehouse" and "mondrian".

We used the "diffuseReflectanceInterp" variant of each DKL image plane.  The diffuseReflectanceInterp images are based on computed reflectance images, which in turn are based on renderings with all matte materials.  They have been "smoothed out" to eliminate awkward border artifacts between objects.

#### Spatial Frequency Analysis
Here is a figure that traces the whole analysis.

The first four rows show our BY channels from the computed DKL images.  Each row includes two redundant grayscale representations of the BY channel, a spatial frequency representation of the same channel, and a distribution of amplitudes over spatial frequencies.

The first four rows show our RG channels from the computed DKL images.  Again, each row includes two redundant grayscale representations of the RG channel, a spatial frequency representation of the same channel, and a distribution of amplitudes over spatial frequencies.

[[http://davidbrainard.github.com/RenderToolboxDevelop/VirtualScenes/images/WardLandFourier/dkl-all.png]]


#### Summary of Spatial Frequencies
Here is a figure that brings together all the spatial frequency distributions for visual comparison.  The line colors are the same as above.

There is a lot of overlap among frequency distributions from the illumination (reddish-orange lines) and reflectance (gray lines) images.

There are perhaps three outliers:

The warehouse illumination curve is shifted vertically well above the others.  What does it mean for a frequency distribution to show higher amplitude at all frequencies?  Should this ever happen?  Does it indicate a bug in the code?

At high frequencies, the mondrian reflectance curve is shifted below the others.  In broad terms, this seems sensible because the mondrian scene is made of flat checkers, each with constant reflectance.  So variations in reflectance should occur infrequently, about "once per checker". 

At low frequencies, the mondrian illumination curve is shifted below the others.  It seems sensible that the mondrian illumination curve would be shifted downwards because the mondrian scene is totally flat.  There are no interesting objects to cause interesting spatial variations in illumination.  But why should this downward shift occur only at low frequencies?

[[http://davidbrainard.github.com/RenderToolboxDevelop/VirtualScenes/images/WardLandFourier/dkl-summary.png]]
