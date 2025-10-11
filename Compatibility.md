# Hardware

## HMD Support

|                | Camera Access | Tested | 2D Room View | 2D Custom | 3D Stereo | Notes                |
| -----------:   | :-----------: | :----: | :----------: | :-------: | :-------: | -------------------- | 
| Valve Index    | ✅            | ✅     | ✅           | ✅         | ✅        | |
| HTC Vive       | ✅            | ❌     | ❔           | ❔         | ❔        | Untested, has SteamVR camera access. Driver only provides correct pose data in 60 Hz mode. |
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

## USB Camera Support
The layer supports using webcams or other USB cameras, either mounted on the HMD, mounted to another tracked device, or mounted to a fixed location in the room.

A physical camera using the USB UVC profile is currently required. Manual calibration of all cameras required.
### Camera Types
|                         | Support       | Tested | 2D Room View | 2D Custom | 3D Stereo | Notes                |
| ----------------------: | :-----------: | :----: | :----------: | :-------: | :-------: | -------------------- | 
| Mono Color Camera       | ✅            | ✅     | ✅           | ✅         | ❌        | |
| Mono Color-Depth Camera | ⚠️            | ❌     | ✅           | ✅         | ❌        | Depth frames are not supported. |
| Stereo Color Camera     | ✅            | ❌     | ✅           | ✅         | ✅        | Requires a camera that composites the stereo frame into a single image, either side-by-side, or above-and-below. |

# Software

## Applications

### Official Support
No known applications currently have official support for passthrough using OpenXR environment blend modes.

### Other
TODO

## Game Engines
TODO

## OpenXR Extensions
TODO
