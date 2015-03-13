We added some analyses to the the [WardLandFourier](https://github.com/DavidBrainard/RenderToolboxDevelop/tree/master/VirtualScenesToolbox/Examples/WardLandFourier) example folder.

They extend spatial frequency analysis we did earlier: [WardLand Spatial Frequency Analysis](https://github.com/DavidBrainard/RenderToolboxDevelop/wiki/WardLand-Spatial-Frequency-Analysis)

These analyses look at "reflectance" and "illumination" images that we calculate based on renderings.  See [WardLand-Virtual-Scenes-and-Illumination-Analysis](https://github.com/DavidBrainard/RenderToolboxDevelop/wiki/WardLand-Virtual-Scenes-and-Illumination-Analysis) for more about these calculated images.

#### Overview of Images
We analyzed renderings from our four WardLand reference recipes.  See [WardLandFrozen](https://github.com/DavidBrainard/RenderToolboxDevelop/tree/master/VirtualScenesToolbox/Examples/WardLandFrozen).  The four recipes are called "blobbies", "plant", "warehouse" and "mondrian".

We used the "diffuse-interp" variant of each illumination or reflectance image.  The diffuse-interp images are based on renderings with all matte materials.  They have been "smoothed out" to eliminate awkward border artifacts between objects.

For all images, we used a single-channel luminance representation.

#### Spatial Frequency Analysis
Here is a figure that traces the whole analysis.

Each row includes an sRGB representation, a luminance representation, a luminance spatial frequency representation, and a distribution of amplitudes over spatial frequencies.

We had the reflectance and illumination sRGB images saved to disk already and we obtained luminance by converting the sRGB images on disk back to XYZ.  We might wish to compute luminance differently.

The first four rows show our illumination images.

The last four rows show our reflectance images.

[[http://davidbrainard.github.com/RenderToolboxDevelop/VirtualScenes/images/WardLandFourier/illum-all.png]]


#### Summary of Spatial Frequencies
Here is a figure that brings together all the spatial frequency distributions for visual comparison.  The line colors are the same as above.

There is a lot of overlap among frequency distributions from the illumination (reddish-orange lines) and reflectance (gray lines) images.

There are perhaps three outliers:

The warehouse illumination curve is shifted vertically well above the others.  What does it mean for a frequency distribution to show higher amplitude at all frequencies?  Should this ever happen?  Does it indicate a bug in the code?

At high frequencies, the mondrian reflectance curve is shifted below the others.  In broad terms, this seems sensible because the mondrian scene is made of flat checkers, each with constant reflectance.  So variations in reflectance should occur infrequently, about "once per checker". 

At low frequencies, the mondrian illumination curve is shifted below the others.  It seems sensible that the mondrian illumination curve would be shifted downwards because the mondrian scene is totally flat.  There are no interesting objects to cause interesting spatial variations in illumination.  But why should this downward shift occur only at low frequencies?

[[http://davidbrainard.github.com/RenderToolboxDevelop/VirtualScenes/images/WardLandFourier/illum-summary.png]]
