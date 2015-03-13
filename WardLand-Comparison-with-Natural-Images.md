We added some analyses to the the [WardLandFourier](https://github.com/DavidBrainard/RenderToolboxDevelop/tree/master/VirtualScenesToolbox/Examples/WardLandFourier) example folder.

These incorporate natural images found at the [UPenn Natural Image Database] (http://tofu.psych.upenn.edu/~upennidb/)

They extend spatial frequency analysis we did earlier: [WardLand Spatial Frequency Analysis](https://github.com/DavidBrainard/RenderToolboxDevelop/wiki/WardLand-Spatial-Frequency-Analysis)

#### Overview of Images
We analyzed renderings from our four WardLand reference recipes.  See [WardLandFrozen](https://github.com/DavidBrainard/RenderToolboxDevelop/tree/master/VirtualScenesToolbox/Examples/WardLandFrozen).  The four recipes are called "blobbies", "plant", "warehouse" and "mondrian".  We used the "ward" variant of each recipe, which uses Ward model materials and does a full path-tracing rendering.

We compared these with four natural images from the UPenn Natural Image Database.  These were arbitrarily chosen and named [road](http://tofu.psych.upenn.edu/~upennidb/gallery2/main.php?g2_itemId=3203), [fence](http://tofu.psych.upenn.edu/~upennidb/gallery2/main.php?g2_itemId=3210), [mound far](http://tofu.psych.upenn.edu/~upennidb/gallery2/main.php?g2_itemId=8770), and [mound near](http://tofu.psych.upenn.edu/~upennidb/gallery2/main.php?g2_itemId=8968).

For all 8 images, we used a single-channel luminance representation.

#### Spatial Frequency Analysis
Here is a figure that traces the whole analysis.

The first four rows show our WardLand renderings.  Each row includes an sRGB representation, a luminance representation, a luminance spatial frequency representation, and a distribution of amplitudes over spatial frequencies.

The last four rows show the natural images.  Again, each row includes an RGB representation, a luminance representation, a luminance spatial frequency representation, and a distribution of amplitudes over spatial frequencies.  Each natural image was arbitrarily cropped to have the same pixel dimensions as our WardLand renderings.

[[http://davidbrainard.github.com/RenderToolboxDevelop/VirtualScenes/images/WardLandFourier/natural-images-all.png]]


#### Summary of Spatial Frequencies
Here is a figure that brings together all the spatial frequency distributions for visual comparison.  The line colors are the same as above.

There is a lot of overlap among frequency distributions from the WardLand renderings (reddish-orange lines) and natural images (gray lines).

In general, the WardLand curves are shifted upwards, relative to the natural image curves.  Is this surprising?  But the distinction between WardLand renderings and natural images doesn't really account for all of the vertical shifting.

Around 160 - 200 cycles, the rendered images show a drop-off in amplitude.  The natural images don't show the same abrupt drop-off.

[[http://davidbrainard.github.com/RenderToolboxDevelop/VirtualScenes/images/WardLandFourier/natural-images-summary.png]]
