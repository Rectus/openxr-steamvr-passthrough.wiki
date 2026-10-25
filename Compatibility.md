# Hardware

## HMD Support

|                | Camera Hardware | Camera Access | Tested | 2D Room View | 2D Custom | 3D Stereo | Notes                |
| -----------:   | :-----------: | :-----------: | :----: | :----------: | :-------: | :-------: | -------------------- | 
| Valve Index    | Color Stereo 960x960 | ✅ | ✅ | ✅ <sup>[2](#footnote2)</sup> | ✅ | ✅ | Camera poses may be poorly calibrated from the factory.<sup>[1](#footnote1)</sup> |
| Steam Frame (Built-in) | B&W Stereo 1280x1024 | ❔ | ❌ | ❌ | ❌ | ❌ | Camera access unknown. Not forwarded when streaming. |
| Steam Frame (Arcturus Vision) | Color Stereo 6560x4928 | ❔ | ❌  | ❌ | ❌ | ❌ | Camera access unknown. Not forwarded when streaming. |
| HTC Vive       | Color Single 612x460 | ✅<sup>[3](#footnote3)</sup>  | ✅ | ✅ | ✅ | ❌ | Driver only provides correct pose data in 60 Hz mode.<sup>[3](#footnote3)</sup> |
| HTC Vive Pro   | Color Stereo 612x460 | ✅            | ❌     | ❔           | ❔         | ❔        | Untested, has SteamVR camera access. |
| HTC Vive Pro 2 | Color Stereo 612x460 | ✅            | ⚠️     | ⚠️           | ❔         | ❔        | Projection correctness not verified. SteamVR does not provide lens distortion parameters to correctly use custom modes. |
| Standalone HTC Vive headsets |               | ❌   | ❌     | ❌           | ❌         | ❌        | No non-enterprise camera access. |
| Windows Mixed Reality headsets (WMR runtime)  | B&W Stereo | ❌ | ❌  | ❌ | ❌  | ❌        | No official camera access. |
| Windows Mixed Reality headsets ([Oasis driver](https://github.com/mbucchia/Oasis-Driver-for-Windows-Mixed-Reality/wiki)) | B&W Stereo | ✅ | ⚠️  | ✅ | ❔  | ❔        | Room view supported by Oasis 1.0.3. Correct projection not verified, may vary between headset models.  |
| PlayStation VR2 (Sony driver)  | B&W Stereo 1016x1016 | ❌         | ❌        | ❌           | ❌        | ❌      | No official camera access. |
| PlayStation VR2 ([PSVR2 Toolkit addon](https://github.com/BnuuySolutions/PSVR2Toolkit))   | B&W Stereo 1016x1016 | ✅         | ✅        | ✅ <sup>[2](#footnote2)</sup>           | ❌        | ❌      | Requires PSVR2 Toolkit version 1.0.0 experimental. Incorrect custom projection. |
| Oculus Rift S     | B&W Stereo | ❔         | ❌        | ❌           | ❌        | ❌      | No official camera access. |
| Meta Quest series |               | ❔         | ❌        | ❌           | ❌        | ❌      | Native partial camera access. Unknown if any streaming software forwards it. |
| Pico headsets     |               | ❔         | ❌        | ❔           | ❔        | ❔      | Untested, possible native camera access. |
| Pimax headsets (Pimax runtime) |               | ❔         | ❌        | ❔           | ❔        | ❔      | Untested, SteamVR camera access unknown. |
| Pimax headsets ([sboys3 CustomHeadsetOpenVR driver](https://github.com/sboys3/CustomHeadsetOpenVR))   |               | ✅         | ❌        | ❔           | ❔        | ❔      | Untested, Room View requires driver version 1.3.0 beta.2. Supported headset models unknown. |
| Somnium VR1       |               | ❔         | ❌        | ❔           | ❔        | ❔      | Untested, camera access unknown. |
| Varjo headsets  |               | ❔           | ❌     | ❔           | ❔         | ❔        | Untested, unknown if SteamVR camera access is implemented. |


<a id="footnote1"></a>[1]: The Valve Index cameras may be inaccurately calibrated from the factory. The cameras can be recalibrated manually, either by adjusting the values in the menu, or using the included calibration utility.

<a id="footnote2"></a>[2]: The Valve Index and PSVR2 is limited to a low resolution in the 2D Room View mode. SteamVR preprocesses the camera frames used in this mode, and requires a higher resolution for the output frames than what is set for them in the drivers.

In order to calibrate the cameras from the menu, navigate to the camera tab. Press the "Copy SteamVR Camera Parameters to Custom Calibration" button. Then, adjust the yaw axis (second column) of the Camera Rotation for both cameras inward by decrementing the value by 0.5 degrees. For example, change the camera 0 rotation from 4.560 to 4.160, and the camera 1 rotation from -4.124 to -3.624. Press the "Apply Camera Parameters" button, and look at the floor. The passthrough view should match up with the SteamVR chaperone. If the floor is further way than the chaperone lower edge, adjust the rotation further inward. 

<a id="footnote3"></a>[3]: The SteamVR settings UI will misconfigure the original HTC Vive camera if the frame rate is not set the right way. To correctly set it, click the right end of the slider instead of dragging it. The USB drivers may need to be reset if the camera is incorrectly configured.

## USB Camera Support
The layer supports using webcams or other USB cameras, either mounted on the HMD, mounted to another tracked device, or mounted to a fixed location in the room.

A physical camera using the USB UVC profile is currently required. Manual calibration of all cameras required.
### Camera Types
|                         | Support | Tested | 2D Room View | 2D Custom | 3D Stereo | Notes                |
| ----------------------: | :-----: | :----: | :----------: | :-------: | :-------: | -------------------- | 
| Single Color Camera       | ✅      | ✅     | ✅           | ✅         | ❌        | |
| Single Color-Depth Camera | ⚠️      | ❌     | ✅           | ✅         | ❌        | Depth frames are not supported. |
| Stereo Color Camera     | ✅      | ❌     | ✅           | ✅         | ✅        | Requires a camera that composites the stereo frame into a single image, either side-by-side, or above-and-below. |

# Software

## Applications

### Official Passthrough/Mixed Reality Support

|                      | Version | Blend Modes | Facebook Passthrough | Alpha Blending | Depth Blending | Notes  |
| -------------------: | :-----: | :----: | :----: | :-----------: | :------------: | ------ | 
| Blender              | 4.5.3   | ❌     | ✅      | ✅            | ❌             | Using the built-in VR Scene Inspection add-on. App has frame timing issues when not meeting the frame rate. At very low frame rates it presents frames with incorrect poses, which affect the passthrough image as well. |
| X-Plane 12           | 12.4.3 (beta)   | ✅     | ❌      | ✅            | ✅ (Unofficial)             | Requires 12.4.3 Early Preview version. Feature accessible from in-game motion controller menu. Unofficial depth blending can be set with the layer overrides. |

### Vendor Locked
Applications with passthrough support that use the the Meta Unity plugins or other vendor locked solutions. These may require specific settings to use.

|                      | Version | Usable | Blend Modes | Facebook Passthrough | Alpha Blending | Depth Blending | Notes  |
| -------------------: | :-----: | :------:| :---------: | :---------: | :------------: | :------------: | ------ | 
| DeoVR                | 15.3    | ✅ (Alpha blend) | ❌          | ⚠️ (Fails)     | ✅             | ❌              | Requires SteamVR Meta Plugin Compatibility set to On. Correct display of both alpha packed and chroma keyed videos. Incorrect depth submission. | 
| Whirligig            | 5.72    | ✅ (Alpha blend) | ⚠️          | ⚠️ (Fails)   | ✅             | ❌              | App enables preferred blend mode. Submits correct alpha using the built-in chroma key masking feature. |

### Other
Applications without passthrough support. Some of these may still be usable with specific settings.

|                      | Version | Usable | Blend Modes | Facebook Passthrough | Alpha Blending | Depth Blending | Notes  |
| -------------------: | :-----: | :------:| :---------: | :---------: | :------------: | :------------: | ------ | 
| Beat Saber           | 1.34.2  | ⚠️ (Chroma) | ⚠️          | ❌            | ❌             | ❌              | App enables preferred blend mode, but submits incorrect alpha. | 
| DCS World            |         | ⚠️ (Chroma) | ⚠️          | ❌            | ❌             | ❌              | App enables preferred blend mode, but submits incorrect alpha. | 
| Microsoft Flight Simulator 2020 |        | ✅ (Depth and/or Chroma) | ❌          | ❌            | ❌             | ✅              | Depth blending only works when Render Scaling is set to 100%. Otherwise the depth and color buffer sizes are mismatched, which is not supported by the layer. | 
| Open Brush           |         | ⚠️ (Chroma, partial alpha blend) | ⚠️          | ❌            | ⚠️             | ⚠️              | App enables preferred blend mode, and submits partially correct alpha. Partial depth submission with incorrect depth range. | 
| Sushi Ben            |         | ✅ (Depth) | ⚠️          | ❌            | ❌             | ✅              | App enables preferred blend mode, but submits with alpha disabled flag. | 
| Vermillion           |         | ⚠️ (Alpha blend) | ✅          | ❌            | ✅             | ❌              | App enables preferred blend mode. Submits correct alpha for displaying passthrough behind virtual environment. | 


## Game Engines

|                 | Blend Modes | Facebook Passthrough | Android Camera State | Varjo Extensions | Depth Submission | Inverted Alpha | Notes  |
| --------------: | :---------: | :------: | :-----: | :--------------: | :--------------: | :------------: | ------ | 
| Godot 4         | ✅ | ❔ | ❔ | ❌ | ✅ | ❌ |  | 
| Unity 6.2 | ✅ | ❌ | ❔ | ❔ | ✅ | ❌ | Varjo extensions available from Varjo, support with the SteamVR runtime not tested. | 
| Unity 6.2 - Unity OpenXR Meta Features | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | XR_FB_passthrough works. Depth flag not supported. | 
| Unity 6.2 - [mikeskydev/unity-openxr-extensions](https://github.com/mikeskydev/unity-openxr-extensions)  | ❌ | ✅ | ❌ | ❌ | ✅ | ❌ | XR_FB_passthrough with depth flag supported. | 
| Unity - Meta vendor plugins | ⚠️ | ❌ | ❌ | ❌ | ❔ | ❌ | Detects passthrough support, but fails to initialize. | 
| Unreal Engine 5 | ✅ | ❔ | ❔ | ✅ | ✅ | ✅  | Varjo extensions available from Varjo. Full support for blend modes and inverted alpha added in version 5.7. | 

## OpenXR Extensions

### Graphics APIs
|                       | Support | Notes                |
| --------------------: | :------:| -------------------- | 
| XR_KHR_D3D11_enable   | ✅      | |
| XR_KHR_D3D12_enable   | ✅      | |
| XR_KHR_opengl_enable  | ✅      | Limited performance. |
| XR_KHR_vulkan_enable  | ✅      | Works, but may in theory fail due to timeline semaphore extension availability not being guaranteed. |
| XR_KHR_vulkan_enable2 | ✅      | Limited performance. |

### Rendering
|                                         | Support | Notes                |
| --------------------------------------: | :------:| -------------------- | 
| XR_VARJO_environment_depth_estimation   | ✅      | |
| XR_VARJO_composition_layer_depth_test   | ⚠️      | Only applied to first projection layer. |
| XR_EXT_composition_layer_inverted_alpha | ⚠️      | Only applied to first projection layer. |
| XR_ANDROID_passthrough_camera_state     | ✅      | |
| XR_FB_composition_layer_depth_test      | ❌      | |
| XR_FB_passthrough                       | ⚠️      | Only supports underlays, reconstructed mode, depth testing, and color adjustments. |
| XR_FB_passthrough_keyboard_hands        | ❌      | |
| XR_HTC_passthrough                      | ❌      | |
| XR_META_environment_depth               | ❌      | |
| XR_META_passthrough_color_lut           | ❌      | |
| XR_META_passthrough_layer_resumed_event | ❌      | |
| XR_META_passthrough_preferences         | ❌      | |
