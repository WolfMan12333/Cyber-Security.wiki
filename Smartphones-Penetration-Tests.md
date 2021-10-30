# **The basics in the safety of portable devices**

Let's start with the fact that I will not be talking about programming in Java and I will not stress that some command is to be entered in the terminal. I hope that you are already familiar with the basics by reading this course.


What do you need?
The SDK package installed so that the ADB is available from the terminal is probably located in the folder where the package was installed.
To have an SDK and ADB program, all you have to do is install the Android Studio program. Link to the site from Android Studio: http://developer.android.com/studio/index.html.
The ADB program (Android Debug Bridge) is a very useful tool that allows the computer to communicate with an Android device or its simulator. It is used to diagnose problems and test the security of applications for mobile devices.
All SDK tools, such as ADB, run from console I are useful for performing penetration testing, attacking and rapid analysis of code and application data. Very often coding is not necessarily necessary, but the code diagnosis is necessary.


Analysis of the rights model in the Android

system

The Android system derives from the Linux system, in which applications are run on specific user accounts belonging to specific groups. In Android, the same authorization model for applications is used as in Linux. Thanks to this model, applications are protected against mutual interference.

What will you need?


1.ADB
2.emulator or device with Android system, on which you will perform operations using the ADB program.

Instructions for implementation:


To analyze the permission model on Android, follow these steps:
1. Enable the USB debug mode on the Android device and connect it to the computer on which the ADB program is running. The ADB program is a very useful tool that allows you to perform many useful commands that implement, among others, the following operations:
* sending data to the device
* downloading data from the device
* access to the device's command line
* installing and removing applications
* navigating the file system
* stealing the most important system files
* stealing application files (eg with settings or SQLite database data)
* view device logs
2. Now use the ADB program to analyze application permissions. To do this, you must first open the command line of the device by entering the command adb shell. Then enter the ps command to display detailed information about the processes running on the device.

What's happening?


Note the first, second and last columns with the headings USER, PID and NAME. Each application has a unique PID and is run on a specific user account.
In the Android system, each application works in its own isolated area (sandbox). An isolated area is a virtual environment in which the application works with limited access rights to other applications, as well as other applications have limited access to it. The model of rights in the Android system (ie the principle of running applications on specific accounts) makes it easier to create isolated areas, thanks to which you can limit the scope of the application (context) of the application and give it full or limited access to other applications. In this way, the application's data against the theft and attacks of malicious software is also protected.

 

Remove screen lock on Android


Users of mobile devices are advised to secure them with a password, PIN code and screen lock (graphic design)
We will deal with avoiding security and getting into the device.
What will you need?

1. ADB
2. device with debugging enabled
3. a defined lock on the device that you will delete immediately
Instructions for execution:

1. Connect the device to your computer with a USB cable. If the USB debugging option is enabled on the device and administrative access is open, then the task is much easier. If administrative access is closed, you will be able to break in anyway. However, for the moment in this recipe, let's take the first case.
2. After connecting the device, enter the following command in the terminal:
adb shell
3. The command line of the connected Android device will appear.
4. Now go to the /data/system directory where the key files are located. Enter the following command:
cd /data/system
5. Finally, you need to delete the specific key used to lock the screen. To do this, you can simply use the following command:
rm * .key
6. If the message Permission denied is displayed stating that the superuser must be authorized to execute the above command, type su and repeat the operation. In this way, key files that contain information used to lock the screen will be deleted.
7. Restart the device. The screen lock should now be turned off.

What's happening?


Key files stored in the / data / system directory contain various system information, including the screen lock pattern. If these files are deleted, the system will not find the information needed to lock the screen after restart, so it will simply open access to the device.
WARNING!!!! This manual is not the only way to remove the screen lock and it is not always effective. There are many different methods to bypass the screen lock on your Android device. The task is all the more complicated, that not all methods work on all system versions. Therefore, sometimes you need to spend more time removing the screen lock.

 

 

Preparation of the environment for

pentestes


Penetrating tests can be broadly divided into four categories:
* attacks on data sent by applications,
* attacks on the device's memory,
* attacks on the source code of the application,
* attacks on the functionality of the device's operating system

What will you need?


    • SDK package, emulator / Android device, ADB program
    • emulator with various Android versions configured
    • one or two phones or tablets (with an open administrative access)
    • proxy software, such as Charles, Burp Suite or Fiddler
    • Wi-Fi network
    • SQLite database browser, text editor, XML code viewer
    • USB cable
    • DEX file converter to JAR, Java code decompiler
    • DroidProxy or Autoproxy software
Instructions for execution:


    • Emulator with configured different versions of the Android system:
      We click Create Virtual Device and create a device with the selected version of Android
    • Links to Charles, Burp Suite and Fiddler tools:
      http://portswigger.net/burp/download.html
      http://www.charlesproxy.com/download
      http://www.telerik.com/download/fiddler
I think that the rest do not have to be explained if you have questions on the page contact me (write smoothly, I will write back as soon as possible).

Obtaining administrative access


Rooting involves obtaining administrative access to the device, giving the ability to perform all operations in the Android system, e.g. mounting / disassembling file systems, running SSH, HTTP, DHCP, DNS or proxy services, interrupting processes, etc. This allows you to perform Android on Android any operations.
What will you need?


    • Android device
    • USB cable
    • the appropriate code that must be run using the ADB program or saved in the device ROM.
Instructions for execution:


    1. Install Java JDK
    2. enable the USB debugging option: Settings → Programming options → USB debugging
Now, to get administrative access, we need to find on the Internet and perform a proven method suitable for a given device. For most devices, this is one of the following:
    • Use of the appropriate application on the computer
      Do the following:
1. Install the application for administrative access on the computer.
2. Connect the device to your computer using a USB cable
3. Follow the instructions provided by the applications
    • Using the application on the device
      Perform the following operations:
1. Download the APK file for administrative access.
2. Enable USB debugging in IED in the security settings, allow installation of the application from an unknown source.
3. Install the APK file using the adb install /path/to/file/apk command
4. Follow the instructions on the screen.
    • Save the code in the ROM memory
      Perform the following operations:
1. Save the modified ROM contents to the SD card (as a .zip file)
2. Restart the device in recovery mode
3. In the recovery menu, select the option to install the file stored on the SD card
4. Indicate the .zip file to be saved in the ROM memory
What's happening?


The process of obtaining administrative access on the Android system usually consists of two steps:
    1. Search for a vulnerability in the device that allows running a special code with administrator privileges.
    2. Using the vulnerability to install the su program

 

WolfMan12333




