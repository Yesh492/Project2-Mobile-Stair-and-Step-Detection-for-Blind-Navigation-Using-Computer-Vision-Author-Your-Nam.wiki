# Section 1: GOAL STATEMENT
***

The primary goal of this project is to develop a real-time, robust Android application that accurately detects and localizes staircases and individual steps in a user’s path. This system is specifically designed to provide critical, non-visual navigational assistance to blind and low-vision individuals, addressing the high-risk hazard posed by stairs. The core technical challenge is achieving high-speed, accurate detection under varying real-world conditions (shadows, clutter, poor perspective) on a standard mobile device. The solution will integrate a lightweight TensorFlow Lite CNN model (for detection and classification) with a classical computer vision geometry module (for precise step localization) to deliver actionable, directional haptic and audio guidance.

## Section 1.1 INPUT
The system processes multiple layers of input, transforming raw camera data into localized geometric information.<br>
| Input Type                              | Detail                                                                                                                                                                       | Conditions and Constraints                                                                                          |   |   |
|-----------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|---|---|
| a. Primary Input                        | Live video stream from the rear-facing RGB camera, capturing frames continuously.                                                                                            | Must operate in moderate to well-lit conditions. Detection is optimized for stairs within a range of 1 to 3 meters. |   |   |
| b. Intermediate Input: TFLite Frame     | Raw frame is resized (e.g., 224×224 or 320×320) and normalized for input into the TensorFlow Lite detection model.                                                           | System must handle common issues like minor shadows and glare without failure.                                      |   |   |
| c. Intermediate Input: CNN Bounding Box | Output from the Deep Learning Model: A bounding box (x,y,w,h) and classification score (e.g., 95% Stairs-Up). This defines the Region of Interest (ROI) for the next module. | The user is expected to hold the phone relatively stable and forward-facing.                                        |   |   |
| d. Intermediate Input: ROI/Edge Map     | The cropped ROI is processed using a Canny Edge Detector to isolate line segments, which are input into the geometry analysis.                                               | Input images must not be entirely obscured by objects or blur.                                                      |   |   |

Typical input images (Conceptual) <br>

1. Image of a simple indoor staircase (high contrast).

<img width="468" height="303" alt="image" src="https://github.com/user-attachments/assets/a8656d7d-f086-4f79-85e4-5e3015d605bc" />

2.	Image of an outdoor concrete staircase with shadows

<img width="468" height="270" alt="image" src="https://github.com/user-attachments/assets/6bafd1ca-6a0c-4c5a-b99d-c13abffbb387" />

3. Image of stairs with partial occlusion

<img width="468" height="295" alt="image" src="https://github.com/user-attachments/assets/623d58be-d9e0-4147-a44c-284dadd04b77" />


## Section 1.2 OUTPUT
The application provides real-time, multi-modal, non-visual feedback driven by precise localization data.

| Output Type                              | Detail                                                                                                                                        | Purpose                                                                                                                       |   |   |
|------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|---|---|
| a. Audio Output (TTS)                    | Standard TextToSpeech announces detection, classification ("Stairs Up Detected"), and proximity ("2 meters").                                 | Provides clear, hands-free verbal confirmation of the hazard.                                                                 |   |   |
| b. Haptic Output (Directional Vibration) | Uses the Android Vibrator API to provide directional feedback. Vibration is based on the calculated center point and angle of the first step. | Guides the user to shift left or right to align their path with the center of the steps. Proximity modulates pulse frequency. |   |   |
| c. Visual Output (Debugging)             | Optional bounding box, localized step line, and center point overlay on the camera feed.                                                      | Used by testers/developers to verify the algorithm's accuracy and latency in real-time.                                       |   |   |
|                                          |                                                                                                                                               |                                                                                                                               |   |   |

