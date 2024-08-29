# 🧊 Simulating Your Code At Home

This guide will cover [Autodesk Synthesis](https://synthesis.autodesk.com/). This 3D simulation program promises to allow us to [test our code on a virtual robot (a CAD model, to be precise for the engineers)](https://synthesis.autodesk.com/codelab/CodeSimulationCodelab/index.html). Please see instructions below:

| ✅ When to use Synthesis | ❌ When not to use Synthesis |
|---------------------------|---------------------------|
| Testing code for a drivetrain (although for swerve drive you will need to configure a different robot model with a swerve drivetrain) | Testing sensors as currently only motors (called PWM controllers) and encoders are supported |
| Testing autonomous driving based on encoders/time only | Testing autonomous based on any other sensor |
| Testing the driver-controlled period on the engineers' CAD models ||

## Downloading and Installing Synthesis
Please follow [the instructions on this linked page](https://synthesis.autodesk.com/download.html).

## Preparing a robot
1. Open Synthesis and click **"Launch Simulator"**, **"Singleplayer"**, then **"Practice Mode"**. Select the **"FRC Field 2022_v4"**.

<!--|Open Navigation Bar|Navigation Bar|MultiBot/Robot Switcher|Moving the Robot|`leftDrive` RoboRIO configuration|`rightDrive` RoboRIO configuration|
|-|-|-|-|-|-|
|![image](https://github.com/brightonfrc/2024/assets/69071853/ac4593c0-62db-4fdf-8e87-69768eae0419)|![image](https://github.com/brightonfrc/2024/assets/69071853/5f5abbd7-b91a-4c05-ae5c-fa383179bef6)|![image](https://github.com/brightonfrc/2024/assets/69071853/3aa106ae-aeb0-4b68-9431-8fc5a2205753)|![image](https://github.com/brightonfrc/2024/assets/69071853/3b5f92e8-05c6-49e3-ab55-53995e695701)|![image](https://github.com/brightonfrc/2024/assets/69071853/a4760245-260d-4930-b177-ebf65087e011)|![image](https://github.com/brightonfrc/2024/assets/69071853/b0e26b53-8e6e-4932-a3ae-68ac53405f61)|-->

2. From the navigation bar, open **"MultiBot"**. Click **"Add"**, then **"Regular"**, then select **"Team 2471 (2018)_v7"** and click **"Load"**. This is the robot with the most understandable configuration. In the **"MultiBot" ("Robot Switcher")** tab you can select the robot you are using so its circle is filled with orange, and also remove the robot and add others if you ever need to.

3. Move the robot that will appear in the centre by its central blue circle and arrows (you can do this whenever you want by navigating Navigation Bar > Configure > Move then click Back when you want to return to the navigation bar). Ensure it is on flat ground and not buried.

4. In the navigation bar click **"Configure"** then **"RoboRIO"**. The ROBORio is basically the brain of our robot and is connected to all of the motors and sensors. 
- To add...
  - a **motor**: Click **"Create Device"**, select **"PWM"**, then select the necessary ports of the RoboRIO and output motors, name the device and click **"Next"**. The current setup is port 0 is connected to all of the Left output motors in a device called "leftDrive" (type in the name at the top), and repeating this whole "Create Device" process, port 1 is connected to all of the Right output motors in a device called "rightDrive". Please see the images above.
- Save all of your configuration, click "Back" in the navigation bar, and you are now ready to test code.

When you close and re-open Synthesis, you will have to repeat steps 1 to 3 but the configuration in step 4 will be saved.

## Testing Robot Code
1. In **WPILib VS Code**, ensure the last few lines of your `build.gradle` file are the ones shown below. If not, add them as Synthesis requires them to work.
```gradle

// For Autodesk Synthesis
wpi.sim.envVar("HALSIMWS_HOST", "127.0.0.1")
wpi.sim.addWebsocketsClient().defaultEnabled = true
```
2. With Synthesis open and set up as above, **in WPILib VS Code** use `Ctrl+Shift+P` to open the Command Palette and type "Simulate Robot Code". Ensure all of **"Sim Websockets Client"**, **"Use Real DriverStation"**, and **"Sim GUI"** are ticked, then click **"OK"**.

<details>
<summary>  3. If you are using a joystick in your code (i.e. it is teleoperated, meaning driver-controlled), click here. </summary>

> Ensure the FRC Driver Station is closed, then open the Simulation Window and click and drag the "Keyboard 0" system joystick onto the `Joystick[0]` label in the "Joysticks" section. To see the controls, right-click the "Keyboard 0" label under "System Joysticks" then enter the settings.

<!--Click-and-drag from here | Click-and-drag to here | Example Keyboard Joystick Settings
-|-|-
![image](https://github.com/brightonfrc/2024/assets/69071853/7945d33f-cd21-4798-8352-3052c1082f07)|![image](https://github.com/brightonfrc/2024/assets/69071853/7d9a1b78-382b-42fb-a534-50e621e296fd)|![image](https://github.com/brightonfrc/2024/assets/69071853/2e125541-466f-4400-b30b-9bfd1c2e3140)-->

</details>

4. Open the **"FRC Driver Station"** app, and wait for the Communications and Robot Code lights to turn green. You will now have these programs open as well as Synthesis and VS Code:

FRC Driver Station|FRC PC Dashboard|Robot Simulation
-|-|-
*AKA "the Driver Station"*|*AKA "the default Dashboard"*|*AKA "the Simulation Window"*
The Driver Station is exactly what the driver uses in the real match to control the robot, but it also works with the simulation. | The default Dashboard is one way of seeing game data. You can find out more about dashboards on WPILib, but this one is probably not useful for us as we will likely be using one called Shuffleboard instead. You can close the default Dashboard whenever it opens. | The Simulation Window provides general tools for robot simulation, although a lot of simulation is carried out in Synthesis. We will be using it to set up virtual joysticks.

<!--![image](https://github.com/brightonfrc/2024/assets/69071853/0f4e8a79-c842-4256-ae6a-ab13cdc9a366)|![image](https://github.com/brightonfrc/2024/assets/69071853/b10843aa-a510-4245-aa0d-5dbf3befb624)|![image](https://github.com/brightonfrc/2024/assets/69071853/a2fa2c27-7c11-4b13-8e87-730f03d77fc8)
![image](https://github.com/brightonfrc/2024/assets/69071853/a8550be3-b059-40fe-8cf1-a4ca23fa0d2d)|![image](https://github.com/brightonfrc/2024/assets/69071853/3d14fca6-60e0-47a3-bbbf-e7a7fb04a904)|![image](https://github.com/brightonfrc/2024/assets/69071853/f272326d-9db3-4290-a3d2-a3b27faebb5e)-->

5. Close the default Dashboard.

6. In the Driver Station, choose the correct OpMode (TeleOperated = Driver-Controlled, Autonomous, Practice or Test).

7. When you are ready, click "Enable" in the driver-station app (not Synthesis). In the driver station, you can click "disable" if you want to pause execution. In WPILib VS Code, you can see the console output and also completely end the code with the stop button.

---
More documentation will come soon!
