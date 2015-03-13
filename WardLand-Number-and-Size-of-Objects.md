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

Overall, the curves close together.

The three "1o" curves (blue) coincide.  These are from the recipes that had 0 objects inserted.  These curves should coincide because there should be no effect from changing object scale when there are not objects to be scaled!

These blue curves are vertically shifted below the others.  This is somewhat encouraging because we expect inserting objects to increase the amplitudes at higher spatial frequencies.  But what about lower frequencies?  Does it make sense for these curves to be shifted at all frequencies?

Next up are the "2o1s" and "2o1s" curves (red and orange thin solid lines).  These are from recipes with inserted objects of the smallest size.  From about 10 - 60 cycles, these curves are separated from the blue curves below and the dashed and dotted curves above.  Inserting small objects has increased amplitudes at medium frequencies, but not as much as inserting larger objects.

The "2o3s" curve (red dotted line) is the topmost out-lier.  This is from the recipe with 6 objects, of the largest size.  Above 10 cycles, this curve generally lies above all the others.  What does it mean for a curve to have higher amplitude at almost all frequencies?  Should this ever happen, or does it indicate a bug in the code?

[[http://davidbrainard.github.com/RenderToolboxDevelop/VirtualScenes/images/WardLandFourier/number-and-size-summary.png]]
