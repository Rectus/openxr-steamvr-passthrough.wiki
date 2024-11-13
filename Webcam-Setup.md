Note: This feature is highly experimental. Be careful when using the webcam mode, the limited camera support may cause nausea or balance issues.

The layer now supports using USB webcams in addition to the cameras on the HMD. The camera can either be attached to a tracked object like a HMD or a Vive tracker, or placed in a static position in the room. The further the camera is from the HMD, the worse the projection will appear, so attaching the camera to the HMD is recommended.

It is recommended to configure the camera parameters in the camera calibration utility, or by editing the configuration file `%APPDATA%\OpenXR SteamVR Passthrough\config.ini` after running the layer once.

Two different usage modes exist:
- The `Webcam` mode projects the webcam image onto a cylinder the same way the SteamVR room view feature does. Stereo cameras can also use stereo reconstruction, selected from the main configuration menu.
- The `Augmented` mode requires a HMD with stereoscopic cameras. It uses the HMD cameras to calculate a stereo reconstruction, and projects the webcam image onto the generated depth map.

The `Frame Delay Offset` setting adjusts how far back in time each frame was taken from when it was received by the layer. The camera API does not provide any way of estimating this, and the latency can vary between cameras and individual frames. Adjust this until the world is as stable as possible. If the world is sticky and lags behind, increase this value. If the world jumps ahead when you look around, decrease the value.

It is recommended to use an as high as possible framerate. Currently the OpenCV backend should automatically attempt to select a resolution that can support a high as possible framerate. The exposure should be turned down as much as possible to lower the latency.

# Calibration

To properly use the camera, it needs to be calibrated.

The intrinsic values, `Focal Length` and `Center`, are expressed in amount of pixels. The `Sensor Pixel` values should be set to the resolution used to calibrate the camera, and the camera should be calibrated in the same aspect ratio as the used camera display resolution.

The distortion coefficients represent a non-linear transformation to undistort the raw camera frame to match the linear pinhole camera model. These match the first four distortion coefficients used by the OpenCV camera calibration library. For regular lenses the first two values are radial coefficients and the second two are tangential. For fisheye lenses all four values are radial coefficients.

The extrinsic values, `Translation` and `Rotation`, are expressed in meters and degrees respectively. If a tracked device is used, they represent an offset to the tracked device pose. Otherwise, they represent a pose relative to the roomscale centerpoint as configured in SteamVR.

## Using the calibration utility

