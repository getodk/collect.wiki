# Introduction

This page describes how to get a copy of the application log off your device so that it can help debug problems with ODK Collect.

# Details

1. Install the latest [Android Platform Tools](https://developer.android.com/studio/releases/platform-tools.html) on your computer. 
  * If you need more help, see LifeHacker's [The Easiest Way to Install Android's ADB and Fastboot Tools on Any OS](https://lifehacker.com/1586992378).

1. Enable USB Debugging on your device. 
  * On Android 2.x
  	* Go to Settings / Applications / Development and check the "USB debugging" checkbox.
  * On Android 3.x and later
  	* Go to Settings / About Device and tap the "Build Number" field seven times to enable Developer Mode. 
  	* When you go back to the About screen, you will now see the Developer options section.
  	* Click Developer options, and then check the "USB debugging" checkbox.
  * If you need more help, see Kingo Root's [How to Enable USB Debugging Mode on Android](https://www.kingoapp.com/root-tutorials/how-to-enable-usb-debugging-mode-on-android.htm).

1. Connect your device to your computer with a USB cable and run adb logcat.

  1. Open a cmd window (a terminal window on macOS and Linux), and issue the command:`adb logcat`
  	* If 'adb' is not found, you may need to specify the full path to the adb program. 
  	* On Windows, this will be something like: `"C:\Android\platform-tools\adb.exe" logcat`

  1. `adb logcat` should produce a very long display of the log entries, and leaves the program running so that it can display additional log entries as they occur. 

  1. Make a note of roughly how long it took after you hit enter before this application is logging events as they occur. Hit Control-c to exit the program.

1. Reproduce the problem and file an issue.

  1. Run ODK Collect on your device and try to reproduce the problem. Once the problem (usually a crash or Force Close) happens, run the adb command as before, but redirecting output to a file: `adb logcat > logfile.txt`

  1. After you've given it enough time to write out the file (i.e., start logging just the events as they occur), hit Control-c to exit.
 
  1. Attach logfile.txt to a [new issue](https://github.com/opendatakit/collect/issues/new) describing the steps you used to produce this problem. If possible, attach the form definition file (XLS or XML) you were using when the issue occurred.

  1. If you get a crash dialog, please also hit the Report button on the crash dialog.