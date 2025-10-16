## Section 4: GUI Interface

The interface prioritizes non-visual accessibility but includes optional visual aids for testing and low-vision users.

## 4.1 Main Camera View (Minimalist Operational Screen)

This is the primary interface. Detection runs continuously in the background, minimizing visual distraction for the user.

* Content: Full-screen live camera feed. A minimal, unobtrusive floating button (e.g., a gear icon) is the only visual interaction point.
* Feedback: An optional status indicator (e.g., a Green circle) confirms the system is running and a stair has been detected.

<img width="468" height="315" alt="image" src="https://github.com/user-attachments/assets/ec59a222-1a31-4ddb-a0a1-b8c354bf293a" />

## 4.2 Settings Screen (Slide-out Drawer)
This provides user-customizable options, accessible from the main view via the gear icon.

* Controls
> * Toggle Audio Feedback: On/Off switch for Text-to-Speech announcements.

> * Toggle Haptic Feedback: On/Off switch for vibrational alerts.

> * Sensitivity Slider: Allows the user to adjust the detection threshold to manage false positives versus missed detections.

> * Toggle Debug View: On/Off switch for the visualization overlay (Section 4.3).

* Interaction: Simple switches and a slider allow immediate, non-complex changes to the feedback configuration.

<img width="468" height="322" alt="image" src="https://github.com/user-attachments/assets/376a742f-2c86-450f-b5af-7c148bbdbd7b" />

## 4.3 Debug View (Visualization Overlay)

This is an optional overlay crucial for project demonstration and testing.

* Content: The live camera feed with transparent graphical overlays showing the algorithmic outputs in real-time.
> * Bounding Box (Green): Outlines the region detected by the YOLO model ($\S3.2$).
> * Localized Step Line & Center Point (Red/Yellow): Shows the precise line and center point identified by the Geometry Extraction module ($\S3.3$), which drives the haptic feedback.
> * Text: Optional labels showing detection confidence and classification ("Stairs Up").

<img width="468" height="321" alt="image" src="https://github.com/user-attachments/assets/3054529a-588c-496e-8f0e-d4fc4037f39e" />

