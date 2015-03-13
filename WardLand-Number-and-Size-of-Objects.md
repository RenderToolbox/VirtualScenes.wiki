We added some analyses to the the [WardLandFourier](https://github.com/DavidBrainard/RenderToolboxDevelop/tree/master/VirtualScenesToolbox/Examples/WardLandFourier) example folder.

They extend spatial frequency analysis we did earlier: [WardLand Spatial Frequency Analysis](https://github.com/DavidBrainard/RenderToolboxDevelop/wiki/WardLand-Spatial-Frequency-Analysis)

These analyses vary the number and size of objects that we insert into a base scene.  The intuition is that more, smaller objects should introduce more, closer edges into the rendered images, and increase the amplitudes of high-spatial-frequency components.

#### Overview of Images
We analyzed variations on a WardLand recipe, based on the "Indoor Plant" base scene.  See [WardLandFrozen](https://github.com/DavidBrainard/RenderToolboxDevelop/tree/master/VirtualScenesToolbox/Examples/WardLandFrozen) for some similar recipes.

We generated a family of recipes all based on the same Indoor Plant base scene.  Each recipe used a different combination of parameters: how many objects to insert into the scene, and how big to make each object.  With three values for each parameter, we obtained nine recipes in total.

For compactness, we used an obscure naming scheme for the recipes.  All the names start with the name of the base scene: "Indoor Plant".  Each recipe appends an "o" number which depends on the number of objects inserted into the scene.  Each recipe also appends an "s" number which depends on the size of the objets.  In general, higher numbers mean more objects or larger objects.

Here are all nine recipe names:

|  | Small Objects | Medium Objects | Big Objects |
| ------------- | ------------- | ----- |  ----- |
| **0 Objects** | IndoorPlant-1o-1s | IndoorPlant-1o-2s | IndoorPlant-1o-3s |
| **6 Objects** | IndoorPlant-2o-1s | IndoorPlant-2o-2s | IndoorPlant-2o-3s |
| **12 Objects** | IndoorPlant-3o-1s | IndoorPlant-3o-2s | IndoorPlant-3o-3s |

We used the "ward" variant of each recipe, which uses Ward model materials and does a full path-tracing rendering.

#### Spatial Frequency Analysis
Here is a figure that traces the whole analysis.

Each row includes an sRGB representation of the recipe rendering, a luminance representation of the same rendering, a luminance spatial frequency representation, and a distribution of amplitudes over spatial frequencies.

The first three rows show renderings with 0 objects inserted.  These all look the same because object scaling has no effect on 0 objects!

The middle three rows show renderings with 6 objects inserted.  Now the effects of object scaling are apparent.

The last three rows show renderings with 12 objects inserted.  The effects of object scaling are even more apparent.

[[http://davidbrainard.github.com/RenderToolboxDevelop/VirtualScenes/images/WardLandFourier/number-and-size-all.png]]


#### Summary of Spatial Frequencies
Here is a figure that brings together all the spatial frequency distributions for visual comparison.  The line colors and styles are the same as above.

There is a lot of overlap among frequency distributions from the BY (reddish-orange lines) and RG (gray lines) channels.

The mondrian scene looks like an outlier in both BY and RG channels.  At high frequencies, the mondrian curves are shifted below the others.  In broad terms, this seems sensible because the mondrian scene is made of flat checkers, each with constant reflectance.  So variations in the BY and RG "color channels" should occur infrequently, about "once per checker". 

[[http://davidbrainard.github.com/RenderToolboxDevelop/VirtualScenes/images/WardLandFourier/number-and-size-summary.png]]
