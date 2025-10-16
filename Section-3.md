## Section 3: ALGORITHMS

The system employs a high-performance two-stage vision pipeline: fast detection via Deep Learning followed by precise localization via Classical Computer Vision.

## Section 3.1: OVERVIEW
1. Image Acquisition and Pre-processing: Capture and normalize the camera frame.
2. Stair Detection and Classification (Deep Learning): Identify the bounding box and general direction (Up/Down).

3. Step Localization and Geometry Extraction (Classical CV): Pinpoint the exact center and angle of the first step.

4. Feedback Generation: Translate localization data into actionable audio and haptic outputs.

## Section 3.2: Stair Detection and Classification (Deep Learning)

* Approach: We will utilize a lightweight YOLOv8n-based model (or a similar MobileNet SSD variant). This model is selected for its high speed and small footprint, which is crucial for real-time mobile deployment.

* Implementation: The trained model will be converted into a TensorFlow Lite (.tflite) format for on-device inference. The model will be trained on a diverse dataset to output two results:
> 1. A Bounding Box around the staircase.
> 2. A Classification of the stair type ("Stairs-Up" or "Stairs-Down").

* References: Vision-based staircase recognition for the visually impaired using deep learning.

## Section 3.3: Step Localization and Geometry Extraction (Classical CV)

* Input: The cropped image area defined by the bounding box from Section 3.2.
* Techniques:
> 1. Canny Edge Detection: Applied to the ROI to sharply isolate potential step edges.
> 2. Hough Line Transform: Used to detect prominent straight lines (the stair treads and risers) from the edge map.
> 3. Geometric Analysis: The algorithm identifies the lowest (closest) horizontal line segment corresponding to the first visible step. It then calculates the pixel center coordinates ($X_c, Y_c$) and the horizontal angle ($\theta$) of this line.

* Result: Precise geometric data ($X_c, Y_c, \theta$) that is essential for generating directional Haptic feedback.
*References: Vision-based detection of staircases.

## Section 3.4: Reporting Results and Directional Feedback Generation

* Proximity Estimation: The vertical position of the first step's $Y_c$ coordinate is inversely proportional to the real-world distance. This is used to modulate the frequency or strength of the vibration (faster/stronger = closer).

* Directional Guidance: The horizontal $X_c$ coordinate is compared against the image center. If $X_c$ is far left of center, the application triggers a vibration on the left side of the phone via the Android Vibrator API, guiding the user to adjust their path to the right.
