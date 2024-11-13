Unreal Engine can be easily configured for OpenXR passthrough support.

### Project Setup

To enable alpha channel output, go to the Project Settings. In the Rendering section under the Postprocessing header, set `Enable alpha channel support in post processing (experimental)` to `Allow Through Tonemapper`.

![alpha_pp](https://github.com/user-attachments/assets/1f743522-e001-4bcb-9900-80b30847f0fc)

### Postprocess Material

To be able to control the passthrough, we need a postprocess material. Create a new material. In the material details, set the `Material Domain` to `Post Process`.

![mat_domain](https://github.com/user-attachments/assets/ff384549-0e70-47a4-9fa0-abdedabf6ba9)

Below, in the Post Process Material section, enable the `Output Alpha` option.

![mat_output](https://github.com/user-attachments/assets/1b8e77f1-fbe7-4a74-8683-4362a61fcf16)

The material can now be used to control passthrough by what is written to the alpha output. There are many options, such as using scene depth or a custom stencil to control where passthrough is drawn, but for this example we'll draw it in empty areas where no scene objects have been drawn. When Unreal draws the scene, it fills in the alpha for each pixel drawn, except the alpha is inverted from what OpenXR requires, with white pixels being empty. In order to get the correct output, we invert the alpha received by the scene.

Note: Unreal forces the Alpha Unpremultiplied flag in its OpenXR composition layers, so the alpha should not be premultiplied here.

![mat_graph](https://github.com/user-attachments/assets/94002aa4-2aa9-458f-82fc-29a2077a0476)

### Postprocess Volume

To enable the material, create a PostProcessVolume in the map. Add the created material to the Postprocess Materials array, and enable the `Infinite Extent (Unbound)` option.

![pp_volume](https://github.com/user-attachments/assets/6d515a07-64b9-483b-8054-830a84ad2fed)

Running the map should now display passthrough in any empty spaces. Make sure to remove or disable any sky sphere and geometry that may be blocking it.

### Toggling Blend Modes

Unreal only supports controlling environment blend modes through the `xr.OpenXREnvironmentBlendMode` console variable, with no way of checking which modes are available (the Varjo plugin below can be used for that).

The variable has the following values:  
0 - Automatic (use the runtime preferred mode)  
1 - Opaque  
2 - Additive  
3 - Alpha Blended  

To toggle passthrough rendering, the variable van be toggled between the 1 and 3 modes using `Execute Console Command` nodes.

![blendmode](https://github.com/user-attachments/assets/070e7176-5a2e-439d-99b9-812effadc967)

### Varjo Features

To use the Varjo extensions for depth blending, as well as checking availability of blend modes, the Varjo OpenXR plugin can be used. It does not require a Varjo HMD.

See the Varjo OpenXR documentation for more information and a better tutorial:  
https://developer.varjo.com/docs/unreal/ue5/mixed-reality-with-unreal5