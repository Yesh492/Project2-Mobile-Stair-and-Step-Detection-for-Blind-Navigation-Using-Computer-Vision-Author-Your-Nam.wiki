# Section 1: GOAL STATEMENT
***

Blind and low-vision individuals face a critically high risk when encountering stairs and steps. This project delivers an advanced safety system by enabling the user's mobile device to act as an immediate, precise non-visual hazard detector.

The goal is to develop and implement a complete end-to-end Mobile Vision System on the Android platform that reliably detects and localizes staircases (up and down). Crucially, it will also accurately estimate the distance to the first step and provide real-time lateral guidance to keep the user centered on the staircase. This system utilizes a custom-trained Deep Learning Network via TensorFlow Lite (TFLite) to provide timely, actionable safety alerts through audio and haptic feedback, significantly enhancing independent mobility and fall prevention.

## Section 1.1 INPUT
The system's input is a real-time video stream from the mobile device's RGB Camera.

Operating Conditions and Constraints

>* Target Scenarios: Detection of straight, standard staircases (indoor and outdoor), including escalators.
>* Speed: Must maintain a minimum inference rate of 15 Frames Per Second (FPS) for continuous, safe guidance.
>* Robustness: Must demonstrate stability against minor camera movement, varying textures, and typical indoor/outdoor lighting conditions (shadows, reflections).
>* Camera Pose: Phone is held at a natural walking position (waist/chest level, angled forward $\approx 10^{\circ}$ to $30^{\circ}$).
>* Input Pre-processing: Frames are scaled, cropped, and normalized to the specific dimensions required by the TFLite model (e.g., $320 \times 320$ pixels).

Input image : Stairs Up from mobile camera perspective

<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/9db874c4-57c1-486e-bedc-b1fbae83709c" />

Input Image: Mobile Camera Perspective of a Staircase

<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/342f0438-dcec-4f56-b122-5da7ea60cd49" />

## Section 1.2: OUTPUT

The application delivers safety-critical information through dual accessible output modes, now including enhanced precision for distance and guidance:
1. Text-to-Speech (Audio Output)
* Engine: Android native TextToSpeech (TTS) service.
* Alerts: Vocalized alerts prioritized by proximity, including enhanced distance reporting:
>* Initial Warning ($\approx 3$m): Announce type and precise distance to the first step: "Stairs down detected, first step at 3.2 meters."
>* Guidance Cues: "Move left," or "Move right," for lateral correction.
>* All-Clear: "Path clear of steps."
* Customization: User can adjust speech rate and volume.

2. Haptic Feedback (Vibration)

* Engine: Device's Vibrator service.
* Function: Triggers a unique, escalating vibration pattern only when the user is within critical proximity ($\le 1$m) of the first step.
* Lateral Guidance Haptics: Distinct vibration patterns (e.g., stronger on the left/right side of the phone) to indicate deviation from the center.

3. Visual Display (for Testing/Low-Vision)

* A bounding box and high-contrast text overlay on the camera feed showing the class (Stairs Up/Down), confidence score, and estimated distance to the first step.
* A visual line or dot indicating the calculated center path.

