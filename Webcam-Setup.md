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

The `Distortion` coefficients represent a non-linear transformation to undistort the raw camera frame to match the linear pinhole camera model. These match the first four distortion coefficients used by the [OpenCV camera calibration library](https://docs.opencv.org/4.10.0/d9/d0c/group__calib3d.html). For regular lenses the first two values are radial coefficients and the second two are tangential. For fisheye lenses all four values are radial coefficients.

The extrinsic values, `Translation` and `Rotation`, are expressed in meters and degrees respectively. If a tracked device is used, they represent an offset to the tracked device pose. Otherwise, they represent a pose relative to the roomscale centerpoint as configured in SteamVR.

## Using the calibration utility

Requirements:
- Connected USB camera
- Millimeter scale ruler or calipers
- Chessboard calibration target (optional)

Before calibrating, make sure the API layer is not running.

### 1: Settings import
If you already have a calibration configured in the API layer, you can import it from the button at the top.
In addition to webcams, the utility also supports importing and exporting a custom calibration for SteamVR headset cameras. This only affects the API layer, and will not alter the built-in calibration in the headset.

### 2: Capture setup
Begin by picking a camera from the list. The camera should activate and display on the right. Confirm that the framerate and resolution are set to the values you want to use the camera with. If not, specify a custom frame format and click Apply.

### 3: Camera parameters
Select the frame layout appropriate for the camera. The application currently only supports stereo cameras with equal sized frames composited horizontally or vertically.

For stereo cameras, verify that the left and right frames are displaying correctly, by setting the camera view to Single Eye and toggling the left and right camera tabs in the Calibration section.

If the camera has a fisheye lens (like the Valve Index cameras do), tick the appropriate box.

### 4: Extrinsic setup
The camera can either be untracked and placed in a static position in the room, or be attached to a tracked SteamVR device, such as a VR Headset, controller or Vive tracker.

If the camera is untracked, no automatic calibration is available. You will have to manually type in the location and rotation relative to the SteamVR playspace center into the Extrinsics boxes under the Calibration.

If the camera is tracked, select the `Calibrate using tracked device` option, launch SteamVR, and click the `Connect to SteamVR` button to start tracking. Select the tracked device index (0 is the HMD). The indices for other devices can be found from the list in the API layer camera page.

To get accurate position data, the Frame latency offset has to be set accurately. To do this, calibrate the camera once, then switch the camera view to undistorted mode, and point the camera at the playspace center. An axis set should be drawn at the origin point. Rotate the camera rapidly with the axis near the center of the view, and see if it lags ahead or behind of the view. Adjust the offset value until the axis is stable. Note down the value for any future calibrations.

### 5: Calibration target
The utility only supports chess/checkerboard targets. You can either use a physical target or one displayed on the monitor. Physical targets for printing can be generated here: https://calib.io/pages/camera-calibration-pattern-generator (select Checkerboard as the target type). Make sure to attach the target to a rigid flat surface.

If a physical target is used, type in the number of inner corners in each direction (this is one less than the number of squares).

to use an on-screen target, tick the Show calibration target on screen box, and select the number of corners to use. More corners can improve the calibration for higher resolution cameras, but also increases the amount of errors if there isn't enough resolution. Maximize the utility window to make the target as big as possible. Make sure the monitor does not move during the calibration.

Measure the sides of a square in the target as accurately as possible, and input the result into the `Square side` box. For on-screen targets, resizing the application window will require re-measuring the size.

### 6: Individual camera calibration
This calibration determines the intrinsics and extrinsics of individual cameras. You need to capture a set of camera frames from different angles and distances all showing the calibration target. It is also important to capture the calibration target in different parts of the frame for each shot, so that you get coverage of the entire lens.

The capture of each frame can either be done manually by clicking the Capture button or pressing spacebar, or automatically with a countdown.

First begin by selecting the number of frames to capture. Additional frames can improve the calibration, but can also add more error.

If desired, select automatic capture and set the capture interval.

Click the Start capture button to begin capturing. Point the camera st the calibration target, and depending on the method, press spacebar or the Capture button, or wait for the capture. Move the camera to a new location and repeat until all the frames have been captured.

When all frames are captured, the utility will attempt to locate the calibration target in each frame. If successful, the valid captured frames will be displayed. Cycle through each image with the arrow buttons and verify that the lines and rings drawn line up with the corners of the pattern in horizontal order. If any are mis-aligned, click the `Reject Image` button to delete the frame.

Next click the `Calibrate` button. This will, if successful, fill in the intrinsics and optionally extrinsics, as well as output a Root Mean Square error of the calibration (lower is better).

The camera view will shift into an undistorted view. Verify that straight lines in the room appear straight, and if extrinsics were calibrated, that the play area origin axis is drawn it the correct location when the camera is moved.

If you have a stereo camera, switch to the other camera tab and repeat the calibration.

### 7: Stereo calibration
This calibration can refine the extrinsics by calculating the correspondence between the left and right frame. The calibration will apply the relative position and rotation between the left and right cameras to an average of the previous absolute poses. Make sure the individual camera calibration has been preformed first, and that the extrinsics have been filled in if tracked calibration has not been preformed. The calibration does not need the SteamVR tracked device pose.

Perform the calibration the same way as described above for the single camera calibration. Make sure that the calibration target is visible to both cameras.

After the calibration is done, verify that the left to right transform values look plausible. For a normal side-by-side camera, most of the translation should be in the X-axis, and the value should be negative. Sometimes the calibration can reverse which camera is which, if the X-axis translation is positive, try redoing the calibration.

Click the `Apply Calibration` button to apply the values to the extrinsics. The distance the cameras were moved will be indicated. If the distance is larger than a few centimeters, the camera transforms may have been flipped, which requires redoing the individual calibration.

### 8: Export

To apply the calibration to the API layer, click the `Write to API Layer as Webcam Calibration` button at the bottom. 
