Enable Developer Mode on the Oculus. To do this, a cellphone with the Oculus app must be connected to the Quest.
1. Open the Oculus app on your mobile phone.
2. In the Settings menu, select the Oculus Quest headset that you’re using for development.
3. Select More Settings.
4. Toggle Developer Mode on.

***
Connect the Oculus to a computer
1. Connect the Oculus to the computer via the USB-C Cable.
2. Open a command prompt (in the location of the saved APK if installing manually).
Enter:`adb devices`
If installed correctly, the output will look like the following:

daemon not running; starting now at tcp:5037

daemon started successfully

List of devices attached

DEVICE_ID           STATUS

If a device is shown, and the status is connected, everything is installed correctly.

***
Establish Wireless Connection
1. Find the IP address of the Oculus by entering `adb shell ip route`.
The address appearing _after_ "source" is the ip address of the Oculus.
2. Enter `adb tcpip 5555`. This changes the port used to 5555.
3. Enter `adb connect IP_ADDRESS:5555`. The connection should be almost immediate. If it is not, it is likely that the Oculus is turned off, the devices are on different WiFi networks, or the IP is incorrect. If the Oculus seemingly has disconnected at its own accord, see the Troubleshooting section for a solution.

***
Downloading with Unity
1. Open the Unity project (after having connected the Oculus tirelessly or wired).
2. Click on File->Build and Run. If the Oculus is connected, Unity should automatically detect it.

***
Downloading manually
1. If the Build Settings -> Build method was used to produce an APK file, open a command prompt in the location of the APK.
2. Enter `adb install APK_NAME.apk` after having connected the Oculus and the computer.