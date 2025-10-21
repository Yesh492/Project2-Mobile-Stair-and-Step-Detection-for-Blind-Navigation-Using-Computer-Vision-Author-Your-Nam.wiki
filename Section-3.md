## Section 3: ALGORITHMS

The system requires custom training, asynchronous processing, and advanced geometric analysis for real-time, precise guidance.

## Section 3.1: OVERVIEW

Camera Input  
      │  
      ▼  
Frame Capture  
      │  
      ▼  
Pre-processing  
      │  
      ▼  
TFLite Inference  
      │  
      ▼  
Post-processing / Geometric Analysis  
      │  
      ▼  
Feedback Generation

## Section 3.2: Custom Deep Learning Model (Recognition Layer)

Requirement Compliance: The network will be fine-tuned/retrained

* Architecture: A lightweight MobileNetV2-SSD or a highly optimized YOLOv8-Nano architecture, tailored for accurate object detection and potentially instance segmentation if available, for more precise step boundary detection.

* Training & Customization:

>* Classes: Trained to output two bounding box classes: Stairs_Up and Stairs_Down.
>* Enhanced Feature Learning: The training data and loss functions will emphasize learning the edges and lines that define individual steps, especially the first step, for more accurate geometric analysis
>* Fine-Tuning: The model will be fine-tuned using a dedicated dataset of stair images.

* Deployment

>* Model converted to the TensorFlow Lite (.tflite) format with INT8 Post-Training Quantization.
>* Inference is executed on a dedicated background thread using the TFLite Android API (satisfying Asynchronous calling).

## Section 3.3: Post-Processing and Enhanced Geometric Analysis

This module is significantly enhanced to provide precise distance and lateral guidance.

1. Detection of First Step:

* Method: After the Deep Learning model detects the overall staircase, OpenCV's edge detection (Canny) and Hough Line Transform will be applied within the detected bounding box. This will identify prominent horizontal lines representing individual step edges.

* First Step Identification: The lowest, most prominent horizontal line that meets a specific slope criterion (to distinguish from floor lines) will be identified as the first step edge.

* Benefit: This provides a highly robust and specific target for distance calculation and guidance.

2. Distance to First Step:

* Method: Precise Monocular Depth Estimation. Once the pixel coordinates of the first step edge are identified (specifically its vertical position in the image and its pixel height/width), the distance ($D$) is calculated using the pinhole camera model.$$D = \frac{(F \cdot H_{real\_step})}{H_{pixel\_step}}$$

>* $F$: Camera Focal Length (from CameraCharacteristics).
>* $H_{real\_step}$: Estimated real-world height of a single step (average, calibrated value).
>* $H_{pixel\_step}$: Pixel height of the first step's bounding segment in the image.

* Refinement: The calculated distance is further refined by triangulating with the known camera tilt angle (from IMU or calibrated) and the vertical position of the step edge in the image.

3. Lateral Guidance (Centering on Stairs):

* Method: Center Line Estimation and Deviation Measurement.
>* Within the detected staircase bounding box, OpenCV will be used to identify the vertical vanishing point or to fit a robust central vertical line that represents the middle of the staircase
>* The horizontal offset of this central line from the image's own center axis (representing the phone's pointing direction) will be calculated in pixels.
>* Directional Guidance: A positive offset indicates the stairs are to the right, a negative offset to the left.

* Implementation: The offset will directly drive the "Move Left/Right" audio cues and corresponding left/right-side haptic feedback.

## Section 3.4 Accessible Output Generation

The feedback module integrates these precise measurements:
* Audio (TTS): Generates dynamic messages like "Stairs up, first step 2.8 meters ahead," and "Move slightly left."
* Haptic: Triggers specific vibration patterns (e.g., strong pulse on the left side of the phone for "Move right") based on the deviation from the center.

