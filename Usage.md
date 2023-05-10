# Launching

The layer will automatically launch in the background when a compatible OpenXR application is launched. When the layer is active, an extra menu button for the settings overlay is added to the SteamVR Dashboard. If there are many buttons from third-party overlays, the menu may be accessible from an overflow button instead.

<img src="https://github.com/Rectus/openxr-steamvr-passthrough/assets/4642151/d0e1206b-921e-47e8-bd09-72d350e3682c" width="800">

If the application supports native OpenXR passthrough, it is now able to control the passthrough. For applications that don't support passthrough, the override modes in the settings can be used instead.

## Troubleshooting

If the button does not appear, it may be caused by several different issues:

* The layer is not installed or enabled. Refer to the installation page.

* The application does not use OpenXR, or has not started an OpenXR instance yet. 

Generally the application needs to be visible in VR for the menu to appear.

* The application has disabled support for OpenXR API layers.

# Setup

![bild](https://github.com/Rectus/openxr-steamvr-passthrough/assets/4642151/7ade0382-2a21-4860-9848-4526a1ed2b2e)

## Projection mode
The layer supports three different projection modes. 

* The 2D Room View mode is the legacy mode used by the SteamVR room view. It projects the view onto a cylinder centered on the HMD, with the bottom of the cylinder set to floor level. It does not properly handle fisheye cameras such as the ones on the Valve Index.

* The 2D Custom mode is an improved version of the 2D Room View mode. It does proper fisheye lens compensation, but otherwise functions the same.

* The 3D Custom mode is a full stereo depth estimation mode using the OpenCV library. It has many different settings that can be tweaked from the Stereo menu.

## Depth Offset Calibration
The HMD may have an inaccurate eye pose calibration (this is known to affect the Valve Index). The Depth Offset Calibration control can be used to adjust for this. To use it, the Projection mode needs to be set to 3D Custom, and the passthrough needs to be active visible.

To calibrate the eye offset, stand up and look down at the floor in front of you. Adjust the slider until the floor appears at the correct height. Activating the SteamVR chaperone may help with determining the height. Match the bottom of the chaperone grid with the floor, and verify that the floor stays aligned to the grid while moving your head.