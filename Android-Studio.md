Android Studio is the official IDE for Android app development, see https://developer.android.com/studio/intro. It supports development in Java and Kotlin. As of year 2019, 90% of Android Studio users use Kotlin.

##### 6/11/2020: Android Studio 4.0
Android Studio 4.0 was released on May 28, 2020. I updraded to it inside Android Studio, Help -> Check Updates. After Android Studio restarted, got prompt to update Android Gradle plugin to 4.0.0 from 3.6.3 and Gradle to 6.1.1.

Then I checked the updates again to install SDK patches including Firebase Services update. This time Android Studio needs to run as Administrator. See https://stackoverflow.com/questions/62119156/plugin-incompatible-with-the-new-build-found-firebase-services.

##### Android Devices
* [Google Pixel](https://en.m.wikipedia.org/wiki/Google_Pixel)
* [Google Nexus](https://en.m.wikipedia.org/wiki/Google_Nexus)

##### Module
An Android Studio project when created contains one sub-project also called module named `app`, and we can add additional modules in this project. A module can be either app module or a library module. An android app is created from one app module only. One reason we may want to have multiple modules in the same project is we can have some library modules in the project, that are used by multiple app modules. For details, see https://stackoverflow.com/questions/32419621/can-we-have-multiple-apps-in-one-android-studio-project. In this sense, Android Studio Project is like Visual Studio Solution, and Android Studio Module is like Visual Studio Project.

##### Where are libraries stored?

https://stackoverflow.com/questions/39163015/android-studio-where-the-library-classes-are-stored

##### Default Color

When we create a vanilla app in Android Studio, the app already has some colors, e.g. the title bar has a purple color. Here is it defined and how can we change it?

When creating an Android project in Android Studio, the AndroidManifest.xml contains the following code
```xml
<application android:theme="@style/AppTheme" ...>
```
which points to the res/values/styles.xml file:
```xml
<!-- Base application theme. -->
    <style name="AppTheme" parent="Theme.AppCompat.Light.DarkActionBar">
        <!-- Customize your theme here. -->
        <item name="colorPrimary">@color/colorPrimary</item>
        <item name="colorPrimaryDark">@color/colorPrimaryDark</item>
        <item name="colorAccent">@color/colorAccent</item>
    </style>
```
which points to the colors defined in the res/values/colors.xml file:
```xml
    <color name="colorPrimary">#6200EE</color>
    <color name="colorPrimaryDark">#3700B3</color>
    <color name="colorAccent">#03DAC5</color>
```
The default colors that appear in the app come from here. colorPrimary is used as the background color of the title bar, the colorPrimaryDark is used as the background color of the status bar, and colorAccent is used as the underline color when an EditText view gets focus.

![](https://i.stack.imgur.com/auSbY.png)

For details, see https://stackoverflow.com/questions/22192291/how-to-change-the-status-bar-color-in-android

##### ADB Binary Obsolete Issue

When running Android Studio project on emulator, got the following error:
> "The ADB binary at C:\Users\myusername\AppData\Local\Android\Sdk\platform-tools\adb.exe is obsolete and has serious performance problems with the Android Emulator. Please update to a newer version to get significantly faster app / file transfer".

Found the solution in https://stackoverflow.com/questions/51240223/adb-exe-is-obsolete-and-has-serious-performance-problems. Went to Tools -> SDK Manager, select Android SDK -> SDK Tools, I saw the first item in the list "Android SDK Build-Tools" has a bar icon,instead of a check icon, in front of it. I checked the "Show Package Details" box, then I saw newer versions of build tools in the list, select the newest one to install.

##### Useful Android Studio Shortcuts
* Format file: Ctrl+Alt+L
* Remove unused imports: Ctrl+Alt+O
* Rename class: Shift+F6
* Evaluate Expression Window: accessible from an icon on the Toolbar in the Debugger window, or Alt+F8, similar to the Immediate Window in Visual Studio

##### Code Structure
Android Studio project templates suggest certain ways to organize code. The Login Activity templates shows the following structure:
* data: LoginRepository, Result
* data/model: LoginInUser
* ui/login: LoginActivity, LoggedInUserView, LoginViewModel, LoginResult

##### Screen Density
We can provide different images with the same file name for different density
* https://developer.android.com/training/multiscreen/screendensities
To check the screen density of the emulator, I installed "Droid Info" from Google Store,
which tells my emulator's software density is 420dpi, thus it belongs to the category of xhdpi: Resources for extra-high-density (xhdpi) screens (~320dpi).

The following documents explains the status icon staandard
* https://stuff.mit.edu/afs/sipb/project/android/docs/guide/practices/ui_guidelines/icon_design_status_bar.html

For xhdpi (320 dpi) (Extra-high density screen), the proper status icon side is 48*48 px

> You can also include a few pixels of padding in status bar icons to maintain a consistent visual weight with adjacent icons. For example, a 48 x 48 pixel xhdpi status bar icon can contain a 44 x 44 pixel shape with 2 pixels on each side for padding.

##### Android version vs api version(level)

https://stackoverflow.com/questions/9057396/what-does-api-level-mean
> API level is basically the Android version. Instead of using the Android version name (eg 2.0, 2.3, 3.0, etc) an integer number is used. This number is increased with each version. Android 1.6 is API Level 4, Android 2.0 is API Level 5, Android 2.0.1 is API Level 6, and so on.

##### 03/17/2020 How to create icon
Icons and images stored in the drawable folder by be used in xml layout file easily (e.g. ImasgeView has a src property). But how to create icons and images? Android supports images in xml and png format, but no in svg format. One easy approach is to down a svg file from internet, then convert it to xml file (https://stackoverflow.com/questions/33382390/)
> a simple way would be to first download your desired image in SVG format, then go to drawable>New>Vector Asset and select Local file(SVG, PSD), locate your SVG File and click Next>Finish

Once I have the xml file, I can easily modify the xml content to change color to be the one I like.

##### 03/16/2020

Another nice feature: when I copy a bunch of code to a new java class file, I got prompted for bringing all the import clauses that are needed for this bunch of code.

##### 03/15/2020

In the morning when I reopen my laptop and start Android Studio, I noticed that the Logcat is empty when I run the app, and inside the Logcat, the emulator selection dropdown listed the emulator I use as offline while the emulator is running. Found the discussion in https://stackoverflow.com/questions/3152681/android-emulator-5554-offline. The solution what works for me is in Android Studio, go to Tools->AVD Manager, find the emulator I use from the list, make sure to turn if off, then select "Wipe Data" from the dropdown.

##### 03/13/2020

I installed Android Studio on my work laptop. It took several times of opening and closing the software before completely finish installing emulator and building project. When I opens Android Studio, it asked for proxy info for grade, but it does not save password. So I need to add it to the global gradle.properties file. I don’t need to find it through file path, it is listed under Android/Gradle Scripts in a project, so I can add password there. Previously I didn’t do that in work desktop because I already add proxy info to gradle.properties file when setting up NativeScript.

##### First Impression

I like the Project View dropdown on the top left corner. It is like adding a filter to the solution view in Visual Studio (e.g. Show All Files), but is better than that since it has options like Project Source Files, Project Non-Source Files, in addition to Project, which I believe shows all files.

Logcat is the place we see output, the place the result of calls like `Log.w` goes. It is similar to the Output window in Visual Studio, but allows user to filter content.

##### classpath vs implementation

If buildscript itself needs something to run, use 
```
   classpath 'com.google.gms:google-services:4.3.3'
```
If your project needs something to run, use implementation.
```
   implementation 'com.google.firebase:firebase-messaging:20.1.1'
```

##### Miscellaneous Resources
* https://stackoverflow.com/questions/48249633/errorcannot-fit-requested-classes-in-a-single-dex-file-try-supplying-a-main-dex
* https://stackoverflow.com/questions/39183674/java-lang-nullpointerexception-no-error-message