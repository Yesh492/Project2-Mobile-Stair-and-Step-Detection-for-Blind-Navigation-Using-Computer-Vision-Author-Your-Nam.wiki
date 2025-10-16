## Section 2: Development Platform and Target AVD and Device

The application will be developed for the Android operating system to maximize accessibility on common mobile hardware.

* Development Platform: Android Studio
* Programming Language: Kotlin
* Target API & Android Version: Target API 34 (Android 14) to leverage modern accessibility and camera APIs; Minimum API 29.
* Computer Vision Libraries:
> * TensorFlow Lite (TFLite): For highly-optimized, on-device inference of the detection and classification model.
> * OpenCV for Android: Used for pre-processing (normalization) and the classical post-processing steps (Canny Edge Detection, Hough Line Transform).
> * Target Device: A Google Pixel 6 (or equivalent device with a dedicated Neural Processing Unit (NPU)) will be used for testing to ensure the model achieves the required real-time performance (targeting $>15$ FPS).