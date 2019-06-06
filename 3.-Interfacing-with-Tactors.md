The program included ("proximityTest.exe") takes input from the Quest and translates it into vibrotactor motion. It uses channels 1 and 3 for horizontal movement and 2 and 4 for vertical movement. If a different behavior is desired, use the example programs contained in TactorFX to build a new program.

To use the included programs:
1. Plug the Motu soundboard in and turn it on.
2. After its startup process has finished, open Motu discovery and check if it is detected.
3. Open Audio Control.
4. The configuration used for this program uses default routing, and computer sources 1-4 in mixing (having values in Aux 1,2,3, and 4).
5. Run "beginTest.bat" or enter `adb logcat -s Unity | proximityTest.exe` in the folder containing proximityTest.exe.