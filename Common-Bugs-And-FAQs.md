# 🤔 Common Bugs and FAQs

Please contribute any general problems you encounter here and/or any solutions to the questions below by clicking "Edit" in the top-right corner, then let us know on MS Teams. Any longer tutorials/explanations should go in their own pages.
<!--
❗Editing Template: To add a question, please copy the format below, up to but not including the "--​>" to the bottom of this page, and replace the [blah]s with your question. The [⚠️TODO] parts do not need to be filled in until an answer is found.❗

## [Problem Title]

[Problem Situation and Description]
```
[Code Snippet goes between ```s if needed]
```

<details><summary><b>Solution[⚠️TODO: Remove this [...] once answered]</b> (click)</summary><br/>

The reason was [⚠️TODO] Here's how to fix it:
1. [⚠️TODO]
2. [⚠️TODO]

</details>

-->
---
## Installing a vendor library

If you need to import a class from a library that is not already in the frc library that we work with, follow these steps

<details><summary><b>Solution</b> (click)</summary><br/>

The reason was that you need a vendor library to use certain imports. Here's how to fix it:
1. Download the vendor library. This can be found online. For example, the link for the CTRE Phoenix vendor library is 
https://store.ctr-electronics.com/software/

2. Go to WPILib
3. Right click build.gradle (just under .gitignore)
4. Select "manage vendor libraries"
5. Select "Install new libraries (offline)". It is advised that you choose the offline option as it allows you to code without access to the wifi. 
6. Select the box for the library that you want to install
7. Let WPILib make a build. This build might fail, but it doesn't really matter (I don't think). Then check that you can import the necessary classes.

</details>


## Uninstalling a vendor library

If for whatever reason you realise you don't need a vendor library, here is how to uninstall it

<details><summary><b>Solution</b> (click)</summary><br/>

Here's how to fix it:
1. Go to WPILib
2. Right click build.gradle (just under .gitignore
3. Select "manage vendor libraries"
4. Select "manage current libraries"
5. Select the boxes for the library that you want to uninstall

</details>

## Build fails as could not find main Gradle class

When trying to build robot code in WPILib VS Code, the output gives this error:
```
Error: Could not find or load main class org.gradle.wrapper.GradleWrapperMain
Caused by: java.lang.ClassNotFoundException: org.gradle.wrapper.GradleWrapperMain
```

<details><summary><b>Solution</b> (click)</summary><br/>

The reason was that a folder named in non-English letters contained the code folder. Here's how to fix it:

1. Press `Ctrl`+`Shift`+`'` in WPILib VS Code. A terminal should open.
![Screenshot](https://github.com/user-attachments/assets/71f2b856-484f-4aa8-a014-bc3bd016d19f)

2. The file path will contain non-English characters, and that is the cause of the bug. Navigate in File Explorer to the parent folder of the path, selecting the folder the path refers to. This is your cloned version of the GitHub repository (the code).
![Screenshot](https://github.com/user-attachments/assets/a1b28f7e-dbfb-4989-a130-24642a53494a)

3. Close GitHub Desktop if it is open and close WPILib VS Code. Now, either rename the non-English folder (汉字 here) or move (don't copy) the code folder (2023-offseason) to another folder so the path shown at the top of File Explorer consists of only letters, numbers, spaces, `-`s, `_`s, etc.
![Screenshot](https://github.com/user-attachments/assets/6fbd33c6-00bc-4fe2-8ed0-484e4989f551)

4. Open GitHub Desktop and switch to the Robotics repository (2023-offseason here). Click "Locate" on the error message that shows up and select the new location of the code folder.
5. Open WPILib VS Code, press Ctrl+K then Ctrl+O to open a folder, then select the new location of the code folder again.
![Screenshot](https://github.com/user-attachments/assets/8b6b316f-08a4-4c0a-9dbd-45558c2803a3)

</details>


## Installing the CTRE motor controller

When trying to write code that uses the WPI_TalonFX class, an error is raised saying "WPI_TalonFX cannot be resolved to type"


<details><summary><b>Solution</b> (click)</summary><br/>

The reason was you have not installed the CTRE Phoenix library. Here's how to fix it:
1. Go to https://store.ctr-electronics.com/software/
2. Download the Phoenix FrameWork Installer
3. When your system tells you that it has an "unknown publisher", select "More info" and choose to trust it anyway. (Not sure about Mac, but probably some similiar process)
4. Follow the instructions on the installer. When in doubt about whether you need to download one of the options prompted, just download it. There is always an option to uninstall it later. 
5. Follow the instructions in "Installing a vendor library" to install the vendor library into WPILib VSCode. 
</details>

## DB/String 0, etc. appears in Shuffleboard/SmartDashboard

Shuffleboard has entries DB/String..., DB/Button..., DB/Slider... that aren't set in my code.

<details><summary><b>Solution</b> (click)</summary><br/>

The reason was that [the Driver Station creates these entries behind the scenes, as explained here](https://mililanirobotics.gitbooks.io/frc-electrical-bible/content/Driver_Station/printing_to_driver_station.html), in their "FRC PC Dashboard" which we aren't using (we are using Shuffleboard instead). You can:
- Remove the entries from Shuffleboard by selecting them (drag to form a rectangle around them), right-clicking them and clicking "Remove".

</details>

## Git self-signed/untrusted SSL certificate

Git, from GitHub Desktop or the command line, does not trust GitHub.com's SSL certificate because of a self-signed certificate in the certificate chain.

<details><summary><b>Solution</b> (click)</summary><br/>

The reason was the school Internet's decrypt trust certificate. Assuming you have installed this certificate to your computer and are using Windows, you should do the following:

1. Close any IDEs (e.g. WPILib VS Code) and GitHub Desktop windows you have open.
2. Open the *Add or Remove Programs* settings from the start menu.
3. Uninstall Git.
4. Go to <https://git-scm.com> and install Git for Windows.
5. Follow the installation as normal, **except when you see "Install SSL" choose Windows SSL rather than Git-packaged SSL:**
   ![Screenshot](https://github.com/user-attachments/assets/159d1be8-cc27-443d-9efb-086966f80b00)
6. Reopen your IDE / GitHub desktop and try to clone a GitHub repo **via HTTPS** (format `https://github.com/user/repo/`).
7. Please note that cloning a repo via SSH (format `git@github.com:user/repo`) is not supported by the school firewall and never has been.

</details>
