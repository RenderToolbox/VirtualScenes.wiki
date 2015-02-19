Sometimes we re-build PBRT in order to change how it samples the spectrum -- how many bands and what range of wavelengths.

Here are some quick notes to help us remember what changes we made and why.  Putting these here on the wiki should be more convenient that making lots of notes in the source code or having to dig around in version control.

#### Original PBRT version 2
The [original declarations in PBRT version 2](https://github.com/mmp/pbrt-v2/blob/master/src/core/spectrum.h) specify 30 spectrum bands in the range 400nm - 700nm.

If we interpret `sampledLambdaStart` and `sampledLambdaEnd` as band edges, then each band is a bit wider than 10nm.

`core/spectrum.h`
```
// Spectrum Utility Declarations
static const int sampledLambdaStart = 400;
static const int sampledLambdaEnd = 700;
static const int nSpectralSamples = 30;
```

#### RenderToolbox3 Typical
For RenderToolbox3, we typically specify 31 bands over a slightly wider range.

Each band is still a bit wider than 10nm.

**Note:** this is what we [recommend](https://github.com/DavidBrainard/RenderToolbox3/wiki/Spectrum-Bands), but it seems possibly wrong.  On the Matlab side, we interpret each band as exactly 10nm wide.

`core/spectrum.h`
```
// Spectrum Utility Declarations
static const int sampledLambdaStart = 395;
static const int sampledLambdaEnd = 705;
static const int nSpectralSamples = 31;
```

#### RenderToolbox3 with Advanced Cameras
Sometimes we want to use [advanced cameras](https://github.com/ydnality/pbrt-v2-spectral/tree/spectral/src/cameras) developed by Andy Lin.

For these it's convenient to use 32 spectrum bands because that allows us to evenly divide ray samples that come in powers of 2.

This makes each band 10nm wide.

`core/spectrum.h`
```
// Spectrum Utility Declarations
static const int sampledLambdaStart = 395;
static const int sampledLambdaEnd = 705;
static const int nSpectralSamples = 32;
```
