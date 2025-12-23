# How to Run Skills-Lab VR Nursing Simulator

This guide provides steps to set up and run the Skills-Lab VR project in Unity.

## Prerequisites
- **Unity Hub** and **Unity Editor** (Project uses 2022.3.50f1, but should work on newer versions with the applied fixes).
- **SteamVR** installed and running (for VR mode).
- **HTC Vive** or compatible VR headset (optional if testing in simulator mode, but required for full experience).

## Steps to Run

1. **Open the Project**
   - Open Unity Hub.
   - Click **Add** and select the `skills-lab` folder: `c:\Users\Manju\PROJECTS\7thsem\CGVR\skills-lab`.
   - Click on the project name to open it in the Unity Editor.

2. **Open the Main Scene**
   - In the **Project** window, navigate to `Assets > SkillsLab`.
   - Double-click on **SkillsLab6Stefan.unity**. This appears to be the most recent main scene.
     - *Alternative scenes*: `SkillsLab4.unity`, `SkillsLab3.unity` if the above doesn't work as expected.

3. **Run in Editor (Keyboard & Mouse)**
   - Click the **Play** button (▶) at the top of the Unity Editor.
   - The project is now configured to use the **VRTK Simulator**, so you don't need a VR headset.

## Troubleshooting
- **Compilation Errors**: If you see errors in the Console, ensure you have applied the fixes provided by the assistant.
- **Controls**: If controls aren't working, ensure the Game window has focus (click inside it).

## Key Controls (Simulator)
- **Movement**: `W`, `A`, `S`, `D` keys to move the camera.
- **Look**: Move the **Mouse** to look around (hold `Right Mouse Button` if needed).
- **Interact**: `Left Mouse Button` to interact/grab.
- **Toggle Cursor**: `Left Alt` to show/hide the mouse cursor.
- **Switch Hand/Head**: `Tab` to switch between controlling the Headset and Controllers.
- **Controller Rotation**: Hold `Left Shift` + Mouse to rotate the controller.
