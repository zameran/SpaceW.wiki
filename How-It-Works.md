# How it works

Placeholder

## Definitions.
The main definitions here is:
* **Part** - Space object part. For example: Planet's atmosphere, ocean or asteroid ring (belt).
* **Task** - Specified task for special feature or effects. For example: Eclipses, Sun glares.

## Shaders.
All main shaders are placed in to the **/Assets/Project/SpaceEngine/Shaders** folder.

Let's look at some naming patterns:
* **Space[...].shader** - Shaders for space objects rendering.
* **Space[...].cginc** - Include files, contains all methods and functions for various tasks. Each task - one file.
* **Planet[...].shader** - Shaders, used for planetoid shaped (spherical) space objects rendering or it's parts. Each part - one file.
* **[...]BRDF.cginc** - Include files, contains all methods and functions for 'Bidirectional reflectance distribution function'. Each part - one file.
* **TC[...].cginc** - Include files, contains all methods and functions for noise-based planet landscape generation. Each file - one body type, excluding 'Common'.

Let's look at folders inside:
* **Compute/Utility** - Contains Compute Shaders for Render Texture data I/O.
* **Core** - Contains Core shaders for Layers and Producers features.
* **Forest** - Contains Forest shaders for forest rendering and preprocessing.
* **Graphics** - Contains Graphics shaders for rendering. Used to replace the default one.
* **Lines** - Contains Debug shaders for lines realtime rendering via low level GL class.
* **Misc** - Contains unnecessary or deprecated shaders. Nothing interesting, can be easily ignored.
* **Ocean** - Contains Ocean shaders for ocean rendering and Fourier/Spectrum processing/calculation.
* **Test** - Contains WIP versions of shaders. Nothing interesting, can be easily ignored.

Let's look at individual files:
1. _Core_ (See 'Core' sections for more info):
     * **Core.cginc** - Include file for all shaders in most cases. Contains global variables, macros, methods and functions, which functionality should be applied globally. For example: Pre-Pass HDR, generic Producer/Layer vertex/pixel subprograms, Logarithmic Depth Buffer macros.
2. _Atmosphere_ (See 'Atmosphere' section for more info):
     * **CopyInscatter[1/N].compute** - Inscatter table I/O unit. Used in atmosphere preprocessing or realtime baking.
     * **CopyIrradiance.compute** - Irradiance table I/O unit. Used in atmosphere preprocessing or realtime baking.
     * **Inscatter[1/N/S].compute** - Inscatter table calculation unit. Used in atmosphere preprocessing or realtime baking.
     * **Irradiance[1/N].compute** - Irradiance table calculation unit. Used in atmosphere preprocessing or realtime baking.
     * **Transmittance.compute** - Transmittance table calculation unit. Used in atmosphere preprocessing or realtime baking.
     * **SpaceAtmospherePreprocess.cginc** - Include file for all compute units of atmosphere preprocessing or realtime baking. Contains all methods and functions to preprocess atmosphere tables.
3. _Noise Engine_ (See 'Noise Engine' section for more info):
     * **TCCommon.cginc** - Include file, library, contains all methods and functions for generic noise generation.
     * **TC[Gasgiant/Planet/Selena/Sun/Terra].cginc** - Include file, library, contains all methods and functions for noise-based landscape generation. One file
4. _Utils_
     * **Math.cginc** - Include file, contains generic math methods, functions and constants.
     * **Time.cginc** - Include file, contains time-dependent variables. For example: Time.realtimeSinceStartup.