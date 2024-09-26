The passthrough API layer supports application controlled passthrough blending using the environment blend modes available in the OpenXR specification. Both `XR_ENVIRONMENT_BLEND_MODE_ADDITIVE` and `XR_ENVIRONMENT_BLEND_MODE_ALPHA_BLEND` are supported. The passthrough can also be blended by application-submitted depth buffers, but this currently has to be manually toggled in the passthrough layer settings.

# Environment Blending
1. Check the blend mode availability using [`xrEnumerateEnvironmentBlendModes`](https://registry.khronos.org/OpenXR/specs/1.0/html/xrspec.html#xrEnumerateEnvironmentBlendModes). 

While the specification doesn't have any explicit way of specifying that passthrough is available, non-opaque blend modes being supported indicate that the application can be blended with runtime-supplied content.

2. When using the alpha blend mode, render transparency masks into the swapchain images of both eyes. 

Only the lowest `XrCompositionLayerProjection` layer is supported. Make sure there are not any other projection layers below the one used for the scene. The mask blends in the passthrough in translucent (dark) parts of it. 

Make sure to set the correct layer flag for whether the alpha has been premultiplied into the layer color. By default premultiplication is assumed. If it has not been performed, use the `XR_COMPOSITION_LAYER_UNPREMULTIPLIED_ALPHA_BIT`.

3. Set the environment blend mode in the [`XrFrameEndInfo`](https://registry.khronos.org/OpenXR/specs/1.0/html/xrspec.html#XrFrameEndInfo) structure when submitting frames using `xrEndFrame`.


# Depth
For depth blending to work, the application has to have the [`XR_KHR_composition_layer_depth`](https://registry.khronos.org/OpenXR/specs/1.0/html/xrspec.html#XR_KHR_composition_layer_depth) OpenXR extension enabled, the depth rendered to OpenXR provided swapchain images, and the images submitted along with the color frames by adding a `XrCompositionLayerDepthInfoKHR` structure.

To enable depth blending from the application side, use the `XR_VARJO_environment_depth_estimation` extension. The range of depth testing can be controlled using the `XR_VARJO_composition_layer_depth_test` extension, for example to only blend in the users hands.

# Limitations
* The API layer currently has to be installed by the end-user. It does not support the application-provided explicit API layers.
* It is not currently possible to adjust passthrough image properties, or setting the stereo projection mode.
* Chroma key blending can not be set up by the application (except for internally blending based on application content).
* Depth blending can not be enabled by the application.
