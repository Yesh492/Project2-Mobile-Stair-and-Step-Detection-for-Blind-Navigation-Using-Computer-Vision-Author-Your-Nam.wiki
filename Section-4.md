## Section 4: GUI Interface

The GUI retains its accessibility-first design but now incorporates visual cues for the new distance and lateral guidance features for testers and low-vision users.

### 4.1 Main Camera View (Real-Time Safety Interface)

| Feature                                 | Description                                                                                                                                                              | Rationale                                                                  |   |   |
|-----------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------|---|---|
| Live Camera Feed                        | Full-screen background.                                                                                                                                                  | Essential for visual context and developer debugging.                      |   |   |
| Detection Status Bar                    | Large, dynamic banner: "SAFE" (Green) / "HAZARD DETECTED" (Red).                                                                                                         | Primary visual status; also announced via TTS.                             |   |   |
| Main Toggle Button                      | Large, centrally located ON/OFF button (with physical volume key shortcut).                                                                                              | Facilitates easy, tactile activation/deactivation.                         |   |   |
| Visual Overlay (Low-Vision/Tester Only) | Red bounding box around stairs.   Green line highlighting the first step edge.   Blue vertical line indicating the calculated center of the stairs.   Text: `Stairs Down | First step at 2.8m                                                         |   |   |
| Guidance Indicator                      | A subtle arrow or dot at the bottom of the screen, pointing left or right when lateral correction is needed.                                                             | Visual reinforcement for lateral guidance.                                 |   |   |
| Battery/System Status                   | Small icon and text (e.g., "High Load," "Low Bat").                                                                                                                      | Crucial for reliability; informs user if performance might be compromised. |   |   |


<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/85578e4d-90b6-46b5-bf14-186312a3c5be" />

### 4.2 Accessibility & Configuration View (Settings)

| Feature                         | Description                                                                                                                   | Rationale                                                                     |   |   |
|---------------------------------|-------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------|---|---|
| Alert Proximity Slider          | Slider labeled 0.5m to 5.0m. Adjusts distance for initial TTS warning.                                                        | User customization for verbal warnings.                                       |   |   |
| Haptic Feedback Customization   | Selector for vibration pattern: "Continuous Buzz" (High Alert), "Repeated Thump" (Medium Alert). Also includes ON/OFF toggle. | Allows choice of most distinct tactile warning.                               |   |   |
| Lateral Guidance Haptics Toggle | ON/OFF switch for "Directional Vibration".                                                                                    | Allows users to enable/disable the left/right vibration cues for centering.   |   |   |
| TTS Speech Customization        | Sliders/Toggles for TTS Speed and Pitch.                                                                                      | Standard accessibility for optimal comprehension.                             |   |   |
| Recalibration Tool              | Button: "Recalibrate Camera Angle".                                                                                           | Essential for accurate distance calculations by determining the phone's tilt. |   |   |
| Hazard Filter Toggle            | ON/OFF switch for "Filter Minor Curbs/Steps".                                                                                 | Reduces alert fatigue from non-critical obstacles.                            |   |   |

<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/be0935d4-95b4-4263-b7a2-9603aaeeda10" />


### 4.3 Onboarding and First-Run Setup

| Feature                    | Description                                                                                      | Rationale                                                                                         |   |   |
|----------------------------|--------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|---|---|
| Welcome & Tutorial Screens | Voice-guided slides explaining optimal phone holding, alert meanings, and the new guidance cues. | Critical for visually impaired users to understand how to effectively use the precision features. |   |   |
| Default Settings Profile   | Prompts user to select a profile: "Fast Walker" or "Cautious Walker".                            | Provides safe, pre-configured starting points for all alert thresholds.                           |   |   |
| Permissions Check          | Step-by-step guidance for granting Camera and Vibration permissions.                             | Ensures all critical system components are active.                                                |   |   |
|                            |                                                                                                  |                                                                                                   |   |   |
|                            |                                                                                                  |                                                                                                   |   |   |
|                            |                                                                                                  |                                                                                                   |   |   |

<img width="360" height="468" alt="image" src="https://github.com/user-attachments/assets/5d2e03be-f549-4f82-93f1-87776366ed3d" />


### 4.4 End-to-End User Flow (Action Sequence Summary)

The application features are structured around this enhanced, seamless guidance sequence:

1.Start: User launches the app and activates detection.

2.Processing: Background TFLite model inference begins. OpenCV then precisely identifies the first step edge and the staircase center line.

3.Advance Warning (TTS): At $D \approx 3$m, TTS announces: "Stairs down detected, first step at 2.8 meters ahead."

4.Lateral Guidance (TTS & Haptics): If off-center, TTS announces "Move slightly left/right." Concurrently, the phone vibrates more strongly on the corresponding side (e.g., left side vibrates if user needs to move right).

5.Critical Stop (TTS & Haptics): As the user approaches $D \le 1$m, the critical haptic feedback (vibration) escalates, overriding other cues, signaling an immediate stop.

6.Navigation: User uses continuous audio and haptic feedback (distance and lateral) to safely approach and navigate the staircase, staying centered.

7.Stop: User deactivates the system.