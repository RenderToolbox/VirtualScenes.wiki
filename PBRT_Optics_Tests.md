I ran some tests using Andy's point test scenes and PBRT_Optics.  I see the spectral of diffraction that we talked about.  I see an effect of chromatic aberration, but I'm not sure what to make of it yet.

#### Diffraction
I ran the pointTest and realisticPointTest scenes, each with 4096 samples per pixel (aka. 128 samples per pixel per wavelength).  I sliced the multi-spectral output at 400, 500, 600, and 700nm.  For each slice I scaled by its max value and replicated the slice across the whole spectrum to make a "gray" image.  Then I combined all 4 gray images into an sRGB montage.  Because of the scaling and replication, the montage should show us the point spread at each wavelength, and it should ignore things like absolute magnitude and color matching functions.

Here is the 4x4 montage for the test scene with the idealCamera.  The sections of the montage are

| what | gives |
| --- | --- |
| 400nm | 600nm |
| 500nm | 700nm |

[[https://davidbrainard.github.com/RenderToolboxDevelop/pointTest/diffraction-4096/images/pointTest/pointTest (PBRT_Optics).png]]


[[https://davidbrainard.github.com/RenderToolboxDevelop/pointTest/diffraction-4096/images/collapsed-4096.png]]
