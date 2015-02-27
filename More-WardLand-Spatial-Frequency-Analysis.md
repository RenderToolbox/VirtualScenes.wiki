We added some analyses to the the [WardLandFourier](https://github.com/DavidBrainard/RenderToolboxDevelop/tree/master/VirtualScenesToolbox/Examples/WardLandFourier) example folder.

These incorporate natural images found at the [UPenn Natural Image Database] (http://tofu.psych.upenn.edu/~upennidb/)

They spatial frequency analysis we did earlier: [WardLand Spatial Frequency Analysis](https://github.com/DavidBrainard/RenderToolboxDevelop/wiki/WardLand-Spatial-Frequency-Analysis)

#### Blobbies
We analyzed various rendered and computed images from our Blobbies WardLand scene.  For comparison, we also analyzed two natural images.

The first row shows luminance for a natural image of a road.  The second row shows luminance for a natural image taken through a chain-linked fence.  The natural images are arbitrarily cropped to have the same pixel dimensions as our rendered and computed artificial images.

The third row shows luminance for the "ward" condition of our Blobbies WardLand scene.  The fourth row shows luminance for the "boring" condition of the same scene.

The fifth row shows luminance for the "reflectance" image that we computed for our Blobbies scene.  The sixth row shows luminance for the "illumination" image that we computed for our Blobbies scene.  We had the reflectance and illumination images saved to disk and we obtained luminance by converting the RGB images on disk back to XYZ.  We might wish to compute luminance differently.

The seventh row shows the "reg-green" component of a DKL image that we computed from the "reflectance" image un our Blobbies scene.  The last row shows the "blue-yellow" component of the same image.

[[http://davidbrainard.github.com/RenderToolboxDevelop/VirtualScenes/images/WardLandFourier/natual-images.png]]

#### Comparison of Spatial Frequencies
This figure collects all of the spatial frequency distributions from above, for direct visual comparison.

There are perhaps 3 groups of curves:
 * ward, boring, and DKL image curves retain the highest amplitudes at high spatial frequencies.
 * illumination and reflectance image curves drop quickly to low amplitudes at relatively low spatial frequencies.
 * natural image curves cur across the two other groups.  They have shallower "bellies" than our artificial images.

[[http://davidbrainard.github.com/RenderToolboxDevelop/VirtualScenes/images/WardLandFourier/natual-images-comparisons.png]]
