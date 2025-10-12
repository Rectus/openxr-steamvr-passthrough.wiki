# Hardware

## HMD Support

|                | Camera Access | Tested | 2D Room View | 2D Custom | 3D Stereo | Notes                |
| -----------:   | :-----------: | :----: | :----------: | :-------: | :-------: | -------------------- | 
| Valve Index    | ✅            | ✅     | ✅           | ✅<sup>[1](#footnote1)</sup>   | ✅<sup>[1](#footnote1)</sup>   | |
| HTC Vive       | ✅<sup>[2](#footnote2)</sup>  | ❌     | ❔           | ❔        | ❔        | Untested, has SteamVR camera access. Driver only provides correct pose data in 60 Hz mode. |
| HTC Vive Pro   | ✅            | ❌     | ❔           | ❔         | ❔        | Untested, has SteamVR camera access. |
| HTC Vive Pro 2 | ✅            | ⚠️     | ⚠️           | ❌         | ❌        | 2D projection correctness not verified. SteamVR does not provide lens distortion parameters to enable custom modes. |
| Standalone HTC headsets | ❌   | ❌     | ❌           | ❌         | ❌        | No non-enterprise camera access. |
| Varjo headsets  | ❔           | ❌     | ❔           | ❔         | ❔        | Untested, unknown if SteamVR camera access is implemented. |
| Windows Mixed Reality headsets (WMR runtime)  | ❌ | ❌  | ❌ | ❌  | ❌        | No official camera access. |
| Windows Mixed Reality headsets (Oasis driver) | ❔ | ❌  | ❔ | ❔  | ❔        | Untested, unknown if SteamVR camera access is implemented. |
| Oculus Rift S     | ❌         | ❌        | ❌           | ❌        | ❌      | No official camera access. |
| Meta Quest series | ❔         | ❌        | ❌           | ❌        | ❌      | Native partial camera access. Unknown if any streaming software forwards it. |
| PlayStation VR2   | ❌         | ❌        | ❌           | ❌        | ❌      | No SteamVR camera access. Camera access on PC may be possible. |
| Pimax headsets    | ❔         | ❌        | ❔           | ❔        | ❔      | Untested, camera access unknown. |
| Somnium VR1       | ❔         | ❌        | ❔           | ❔        | ❔      | Untested, camera access unknown. |

<a id="footnote1"></a>[1]: The Valve Index camera poses may be poorly calibrated from the factory. The options menu allows adjusting the distance between cameras for better depth-perception when using the custom projection modes.

<a id="footnote2"></a>[2]: The SteamVR settings UI will misconfigure the original HTC Vive camera if the frame rate is not set the right way. To correctly set it, click the right end of the slider instead of dragging it. The USB drivers may need to be reset if the camera is incorrectly configured.

## USB Camera Support
The layer supports using webcams or other USB cameras, either mounted on the HMD, mounted to another tracked device, or mounted to a fixed location in the room.

A physical camera using the USB UVC profile is currently required. Manual calibration of all cameras required.
### Camera Types
|                         | Support | Tested | 2D Room View | 2D Custom | 3D Stereo | Notes                |
| ----------------------: | :-----: | :----: | :----------: | :-------: | :-------: | -------------------- | 
| Mono Color Camera       | ✅      | ✅     | ✅           | ✅         | ❌        | |
| Mono Color-Depth Camera | ⚠️      | ❌     | ✅           | ✅         | ❌        | Depth frames are not supported. |
| Stereo Color Camera     | ✅      | ❌     | ✅           | ✅         | ✅        | Requires a camera that composites the stereo frame into a single image, either side-by-side, or above-and-below. |

# Software

## Applications

### Official Support
No known applications currently have official support for passthrough using OpenXR environment blend modes.

### Other

|                      | Version | Auto-enables Passthrough | Blend Modes | Alpha Blending | Depth Blending | Notes  |
| -------------------: | :-----: | :---------------:| :---------: | :------------: | :------------: | ------ | 
| Beat Saber           | 1.34.2  | ⚠️               | ⚠️          | ❌             | ❌              | App enables preferred blend mode, but submits incorrect alpha. | 
| Blender              | 4.5.3   | ❌               | ❌          | ⚠️             | ❌              | Only supports XR_FB_passthrough. Submits with both alpha and unpremultipled flags disabled, layer interprets this wrong. |
| DCS World            |         | ⚠️               | ⚠️          | ❌             | ❌              | App enables preferred blend mode, but submits incorrect alpha. | 
| DeoVR                | 15.1    | ❌               | ❌          | ✅             | ❌              | Requires SteamVR Meta Plugin Compatibility set to On. Correct display of both alpha packed and chroma keyed videos. Incorrect depth submission. | 
| Microsoft Flight Simulator 2020 |         | ❌    | ❌          | ❌             | ✅              | Depth blending only works when Render Scaling is set to 100%. Otherwise the depth and color buffer sizes are mismatched, which is not supported by the layer. | 
| Open Brush           |         | ⚠️               | ⚠️          | ⚠️             | ⚠️              | App enables preferred blend mode, and submits partially correct alpha. Partial depth submission with incorrect depth range. | 
| Sushi Ben            |         | ❌               | ⚠️          | ❌             | ✅              | App enables preferred blend mode, but submits with alpha disabled flag. | 
| Vermillion           |         | ✅               | ✅          | ✅             | ❌              | App enables preferred blend mode. Submits correct alpha for displaying passthrough behind virtual environment. | 
| Whirligig            | 5.58    | ⚠️               | ✅          | ⚠️             | ❌              | App enables preferred blend mode. Submits partially correct alpha. The built-in chroma key masking fails to output correct alpha. |

## Game Engines

|                 | Blend Modes | Varjo Extensions | Depth Submission | Inverted Alpha | Notes  |
| --------------: | :---------: | :--------------: | :--------------: | :------------: | ------ | 
| Godot 4         | ✅          | ❌               | ✅                | ❌             |  | 
| Unity 6         | ✅          | ❔               | ✅                | ❌             | Varjo extensions available from Varjo, support with the SteamVR runtime not tested. | 
| Unreal Engine 5 | ✅          | ✅               | ✅                | ✅             | Varjo extensions available from Varjo. Full support for blend modes and inverted alpha added in version 5.7. | 

## OpenXR Extensions

|                                         | Support | Notes                |
| --------------------------------------: | :------:| -------------------- | 
| XR_VARJO_environment_depth_estimation   | ✅      | |
| XR_VARJO_composition_layer_depth_test   | ⚠️      | Only applied to first projection layer. |
| XR_EXT_composition_layer_inverted_alpha | ⚠️      | Only applied to first projection layer. |
| XR_ANDROID_passthrough_camera_state     | ❌      | |
| XR_FB_composition_layer_depth_test      | ❌      | |
| XR_FB_passthrough                       | ❌      | |
| XR_FB_passthrough_keyboard_hands        | ❌      | |
| XR_HTC_passthrough                      | ❌      | |
| XR_META_environment_depth               | ❌      | |
| XR_META_passthrough_color_lut           | ❌      | |
| XR_META_passthrough_layer_resumed_event | ❌      | |
| XR_META_passthrough_preferences         | ❌      | |
