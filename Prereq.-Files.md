**Prerequisite Files**
For connecting to Oculus:
* adb (https://developer.android.com/studio/releases/platform-tools, https://www.androidrecovery.com/blog/install-use-adb-windows.html). Add the installed folder to PATH by (on Windows). Go to Advanced System Settings-> "Advanced" -> Environment Variables. Select PATH and select Edit. Click "New" and enter the location of the ADB installation location.
* Oculus Go adb drivers (though named Oculus Go, these drivers should work for using adb to interface with any Oculus device). https://developer.oculus.com/downloads/package/oculus-go-adb-drivers/.

For building Unity Project:

* Unity 2018.4.X (should be LTS, long term support). Make sure to check Android Build Support during installation.
* Android SDK (https://www.mathworks.com/help/supportpkg/android/ug/install-android-sdk-platform-packages-and-sdk-tools.html). May need to install Android Studio.

For interfacing with Vibrotactors:

* MOTU drivers and discovery app. (http://motu.com/proaudio/index.html).
* PortAudio with ASIO enabled
* MEL
* TactorFX

Instructions on how to install these can be found within the wiki here: 

* https://github.com/mahilab/TactorFX