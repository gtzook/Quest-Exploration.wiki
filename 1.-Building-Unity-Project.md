**Using the included Projects**

1. After cloning the repository, open the projects in Unity Hub (this may take time, as Unity will rebuild some elements). The names of the project folders are "VRTest" and "ControllerTest." The latter communicates with the vibrotactors, the former was merely a test to verify the ability to upload to the Oculus properly.
2. With the project open, in Unity, verify the following:

------

- File->Build Settings. Verify the selected platform is set to Android. If not, select Android and click "Switch Platform."
- Edit->Project Settings->Player. Select the Android icon (right side). Navigate to XR Settings. Ensure "Virtual Reality Supported" is enabled, and that Oculus is listed under the "Virtual Reality SDKs."
- Remaining in the Android settings, navigate to Other Settings. Under Identification, ensure "Minimum API Level" is set to level 19 or higher, and the "Target API Level" is set to highest installed.
- Edit->Preferences->External Tools. Ensure an SDK and NDK are selected. If they are not, click on "Use embedded" for both the SDK and NDK. If an error is returned, use the file browser to navigate to the folder where the SDK and NDK were installed with Android Studio.

------

3. The project should now be ready to build. To produce an APK which can be loaded into the Oculus manually, go to File->Build Settings and select Build. To install and load onto the Oculus, go to File->Build and Run, after following the instructions in "Downloading to Oculus Quest."

**Creating a New Project**

1. Verify all the same settings listed in the previous section.
2. On the Unity Asset Store, search and install the "Oculus Integration."
3. Install all packages.

