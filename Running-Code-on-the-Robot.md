# 🔌 Running Code on the Robot
> 🍏🐧 If you're using MacOS/Linux rather than Windows, unfortunately you can't do this.

1. If you want to run a tested version that can be used in matches, please ensure you are on the `main` branch in GitHub Desktop. Otherwise, ensure you are on the feature-specific branch you are testing.
2. Open the Command Palette using the keyboard shortcut `Ctrl`+`Shift`+`P`, then enter "Build Robot Code". Fix any bugs if it fails, and let it download any dependencies while online.
3. Ensure all of the hardware is wired correctly using the [wiring diagram](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-1/intro-to-frc-robot-wiring.html). Turn the robot on by closing the circuit at the circuit breaker, and wait for it to initialise.

> [🚨 For safety rules and hardware-specific notes please see this page.](https://github.com/BrightonFRC/2025/wiki/Wiring-And-Running-Robot)

|Change Branch on GitHub Desktop|Wiring Diagram|
|-|-|
|![Screenshot](https://docs.github.com/assets/cb-38142/mw-1440/images/help/desktop/select-branch-from-dropdown.webp)|![Wiring Diagram](https://private-user-images.githubusercontent.com/69071853/297499327-b5505fac-7124-4456-b88d-e7ad2a5e50d6.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjQ5NTQ5OTYsIm5iZiI6MTcyNDk1NDY5NiwicGF0aCI6Ii82OTA3MTg1My8yOTc0OTkzMjctYjU1MDVmYWMtNzEyNC00NDU2LWI4OGQtZTdhZDJhNWU1MGQ2LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA4MjklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwODI5VDE4MDQ1NlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWI5NTIyYWQzMmVkODBkZTVkNzViYmIxNjBmOGU0M2QxOWY3MDljNWFmNGMxMmM1ZTY3MzViNjljZDdmZmRmZmImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.Hmr6X35nvBLL7Dgtz9fQKQDeDPEgwBdqikEL7qctIXk)|
|Image courtesy [GitHub Pages docs](https://docs.github.com/en/desktop/making-changes-in-a-branch/managing-branches-in-github-desktop)||

4. Connect the RoboRIO on the robot by USB, or connect to the robot's WiFi network (currently `8173-UntitledSpaceCraft`) on your computer.
5. Open the Command Palette using the keyboard shortcut `Ctrl`+`Shift`+`P`, then enter "Deploy Robot Code".
6. Open the FRC Driver Station App, ensure the Team Number under the gear icon is `8173`, and wait for it to connect to the robot. Plug in the joystick to your computer via USB if needed. [You can find more information about the Driver Station's functionality here.](https://docs.wpilib.org/en/stable/docs/software/driverstation/driver-station.html)

|Icon|Driver Station|Ensure Team Number Correct|
|-|-|-|
|![Icon](https://docs.wpilib.org/en/stable/_images/ds-icon.webp)|![Driver Station](https://docs.wpilib.org/en/stable/_images/ds-operation-tab.webp)|![Ensure Team Number Correct](https://docs.wpilib.org/en/stable/_images/ds-setup.webp)|
||Images courtesy [WPILib docs](https://docs.wpilib.org/en/stable/docs/software/driverstation/driver-station.html)||

7. Select the Op Mode you want to run (TeleOperated / Autonomous / etc.) then click "Enable" to start the robot.
8. ⚠️ If something goes wrong, ***press the spacebar***, or the circuit breaker on the robot, to emergency-stop the robot. You will then have to restart the whole robot using the circuit breaker.
