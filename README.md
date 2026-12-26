# Xiaomi camera for the Redmi Pad 2 (taiko)

`com.android.camera` 6.2.001130.0 from the stock HyperOS 3 firmware. The device settings are inside the app (its
`Taiko` class), so it needs no `device_features` file and works on every taiko variant.

Changes to the stock app:

- signed with the platform key of the ROM (the app uses hidden APIs)
- "parallel processing" is off for taiko and the native methods of `MiCamAlgoInterfaceJNI` are stubs: that library
  (`libcamera_algoup_jni.xiaomi`) is linked to the HyperOS framework. Photos come finished from the camera HAL, so
  Xiaomi's own post-processing (super night, its HDR, its beauty filters) is not used.
- the camera screens use `screenOrientation=sensor`, the value HyperOS applies on tablets through the
  `miui.screenOrientation` entry. With `portrait` they are letterboxed on Android 17.

It replaces Aperture (`overrides` in `Android.bp`), so it is the only camera app of the ROM.

`app/MiuiCamera.apk` is stored in two parts (100 MB file limit of GitHub); the build joins them.
