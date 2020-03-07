##### Local Notification

There are two types of notifications (https://developer.android.com/guide/topics/ui/notifiers/notifications)
* local notification: set from app on the current device
* remote notification (push notification): sent from remote server

Use https://github.com/EddyVerbruggen/nativescript-local-notifications to support local notification
```cmd
tns plugin add nativescript-local-notifications
```

items.component.html
```html
<StackLayout class="page">
    <Button (tap)="schedule()" text="Schedule"></Button>
</StackLayout>
```

items.component.ts
```typescript
import { LocalNotifications } from "nativescript-local-notifications";
```
```typescript
    public constructor() {
        LocalNotifications.addOnMessageReceivedCallback(notificationData => {
            console.log("Notification received: " + JSON.stringify(notificationData));
        });
    }


    schedule(): void {
        LocalNotifications.schedule(
            [{
                id: 5,
                thumbnail: true,
                title: 'Richard wants your input',
                body: '"Hey man, what do you think of the new design?" (swipe down to reply, or tap to open the app)',
                forceShowWhenInForeground: true,
                ongoing: true,
                at: new Date(new Date().getTime() + 10 * 1000),
                actions: [
                    {
                        id: "input-richard",
                        type: "input",
                        title: "Tap here to reply",
                        placeholder: "Type to reply..",
                        submitLabel: "Reply",
                        launch: true,
                        editable: true,
                        // choices: ["Red", "Yellow", "Green"] // TODO Android only, but yet to see it in action
                    }
                ]
            }])
            .then(() => {
                alert({
                    title: "Notification scheduled",
                    message: "ID: 5",
                    okButtonText: "OK, thanks"
                });
            })
            .catch(error => console.log("doScheduleId5WithInput error: " + error));
    }
```

##### FCM in Nativescript
* https://github.com/EddyVerbruggen/nativescript-plugin-firebase
* https://github.com/EddyVerbruggen/nativescript-plugin-firebase/blob/master/docs/MESSAGING.md
* https://play.google.com/store/apps/details?id=org.nativescript.pluginshowcase
* https://www.nativescript.org/blog/how-to-add-firebase-analytics-to-your-nativescript-mobile-app
* https://sweetcode.io/setting-firebase-push-notification-existing-nativescript-angular/
* https://discourse.nativescript.org/t/where-is-the-console-log-output/4372/7

1. register the Android package name in Firebase console (find the package name from the nativescript/id field in package.json)
1. download google-services.json and save to App_Resources/Android folder
1. run `tns plugin add nativescript-plugin-firebase`
1. add to src/app/app.component.ts:
   ```typescript
   import * as firebase from "nativescript-plugin-firebase";
   ```
   ```typescript
   ngOnInit(): void {
       firebase.init({
           onPushTokenReceivedCallback: function (token) {
               console.log("Firebase push token: " + token);
           },
           onMessageReceivedCallback: function (message) {
               console.log("Title: " + message.title);
               console.log("Body: " + message.body);
               // if your server passed a custom property called 'foo', then do this:
               console.log("Value of 'foo': " + message.data.foo);
           }
       }).then(
           instance => {
               console.log("firebase.init done");
           },
           error => {
               console.log(`firebase.init error: ${error}`);
           }
       );
   }
   ```
1. To find the registration token at any time, use code like the following, which can be bind to a button tap event:
   ```javascript
   onTap(args: EventData) {
       let button = args.object as Button;
       firebase.getCurrentPushToken().then((token: string) => {
           // may be null if not known yet
           console.log(`Current push token: ${token}`);
       });
   }
   ```

##### Batch
I write a small batch file ns.bat, to automate the process from creating the project to building and deploying to an emulator. The whole process lasts 5 minutes.
```cmd
if ("%1"=="") exit 1
set pname=%1
call tns create %pname% --template tns-template-hello-world-ng
call cd %pname%
call code .
call tns run android --emulator
```
To use it, start an emulator, then in cmd run something like `ns.bat ns`'.

##### Deploy to device
The recommended way is to use Nativescript Sidekick, but I believe we can also download and install the apk file directly, see https://www.androidpit.com/android-for-beginners-what-is-an-apk-file. The apk file is in platforms\android\app\build\outputs\apk\debug\app-debug.apk.

##### Resolve the `tns` command slowness
Both `tns create` and `tns run` took quite a while to finish (often over half hour) and there was a long wait time before seeing any progress on screen. That happened only in my office machine. Finally found the discussion
* https://github.com/NativeScript/nativescript-cli/issues/3824
* https://github.com/NativeScript/nativescript-cli/issues/3683#issuecomment-410378696
* https://github.com/npm/npm/issues/20979

The solution is to stop npm's internal logic for checking if there's a newer version by setting the environment variable NO_UPDATE_NOTIFIER
```cmd
setx NO_UPDATE_NOTIFIER 1
```
Open a new window after executing the command above, now `tns create` and `tns run` show progress in one minute and finish in 3 minutes.

There is also an option to give more details of progress in cmd:
```cmd
tns create ns1 --ng --log trace
tns run android --emulator --log trace
```

##### `tns debug`
When I run `tns run android --emulator` in cmd, the output of the call to `consolog.log` goes to the cmd, and I have no easily to copy. Then I find
```cmd
tns debug android --emulator`
```
When I run this one, cmd displays an url e.g. chrome-devtools://devtools/bundled/inspector.html?experiments=true&ws=localhost:40000 that I can open in Chrome, then the output goes there as well.

##### Local Build Summary
* Install Android SDK and set the ANDROID_HOME environment variable. Since I already have it installed from Visual Studio 2019, I simply need to set ANDROID_HOME ( do that from cmd because the change in control panel is not saved) 
``` cmd
setx ANDROID_HOME "C:\Program Files (x86)\Android\android-sdk"
```
* Install JDK and set the JAVA_HOME environment variable. The Visual Studio with Xamarin installation includes installation of a JDK since Xamarin needs it. We can find its path from "Java Development Kit Location" in Visual Studio menu Tools->Options->Xamarin->Android Settings, then simply needs to set JAVA_HOME:
``` cmd
setx JAVA_HOME "C:\Program Files\Android\Jdk\microsoft_dist_openjdk_1.8.0.25"
```
Alternatively we can download JDK 12 (jdk-12.0.2_windows-x64_bin.zip) from oracle web site, unzip it to a folder, then set JAVA_HOME to point to it. Notice that don't use jdk 13 since it is currently not compatible to gradle
* add proxy info to the gradle wrapper setting in C:\Users\mynetworkusername\AppData\Roaming\npm\node_modules\nativescript\vendor\gradle-plugin\gradle\wrapper\gradle-wrapper.properties:
```
systemProp.http.proxyHost=myproxyservername
systemProp.http.proxyPort=myproxyserverport
systemProp.http.proxyUser=myproxyserverusername
systemProp.http.proxyPassword=myproxyserverpassword
systemProp.https.proxyHost=myproxyservername
systemProp.https.proxyPort=myproxyserverport
systemProp.https.proxyUser=myproxyserverusername
systemProp.https.proxyPassword=myproxyserverpassword
```
* add proxy info to the gradle setting in C:\Users\mynetworkusername\.gradle\gradle.properties (create one if not existing):
```
org.gradle.daemon=true
org.gradle.parallel=true
systemProp.http.proxyHost=myproxyservername
systemProp.http.proxyPort=myproxyserverport
systemProp.http.proxyUser=myproxyserverusername
systemProp.http.proxyPassword=myproxyserverpassword
systemProp.https.proxyHost=myproxyservername
systemProp.https.proxyPort=myproxyserverport
systemProp.https.proxyUser=myproxyserverusername
systemProp.https.proxyPassword=myproxyserverpassword
```

Now I can create a nativescript project and run it in emulator as follows:
* `tns create myprojectname --ng`
* `cd myprojectname`
* run an Android emulator
* `tns run android --emulator`

The last command uses webpack to watch the source code change. So we can open the project in VS Code, develop there, and the emulator refreshes whenever we save code. 

My understanding is tns converts typescript source code to java source code, then uses jdk to compile java source code to bytecode, which can run on top of jre on Android. Gradle is the build tool.

##### Explore Local Build
First of all, tns can use the Android emulators installed from Visual Studio 2019. `tns device android` lists all the running emulators, and `tns device android --available-devices` lists all the installed emulators. Notice that don’t use `tns device` which would prompt to install iTunes.

I tried to make `tns run android —-emulator` to work. The document https://docs.nativescript.org/start/ns-setup-win shows the requirements for the machine for local build. But that document requires first to install Chocolatey, and I could not make it to work in office. So I tried to explore based on error messages returned from executing `tns run android --emulator`.
* first it complained about missing ANDROID_HOME, so I set it to the folder that contains those sdk’s installed from Visual Studio, which is C:\Program Files (x86)\Android\android-sdk on my machine. I have problem to change environment variables from control panel UI, so I set it in cmd using `setx ANDROID_HOME`
* then it complained missing javac and JAVA_HOME. So I installed Java SDK, my machine already has a jre (Java runtime) but that is not enough. I downloaded the SDK as a zip file, unzip it then set JAVA_HOME
* then it tried to download gradle from internet, https://services.gradle.org/distributions/gradle-5.4.1-all.zip to be exact, and got a connection timeout error.
  * since the error comes from Java, I tried to add proxy setting in Java Control Panel, but there is no place there to enter username and password, and that did not work. Then I tried to run `set https_proxy` in cmd right before running `tns`, still did not work
  * then I downloaded and installed the gradle, which tns tried to install, directly. Also set GRADLE_HOME and add it’s bin folder to PATH. Still tns tried to download it and failed
  * I finally find the place that set proxy for gradle: it is platforms\android\gradle\wrapper\gradle-wrapper.properties of the nativescript project file (don't confuse it with the one installed in the global npm node module folder).
    * then I follow the suggestion in https://docs.gradle.org/current/userguide/build_environment.html#sec:accessing_the_web_via_a_proxy and https://issues.gradle.org/browse/GRADLE-1679?_ga=2.234142302.1914099571.1582733906-333658706.1582733906 to add values for `systemProp.http.proxyHost` et al, still not working  
    * that file also contains the path to the gradle zip file, I followed the suggestion in https://discourse.nativescript.org/t/tns-run-android-does-not-work-without-internet/2596/8, to have `distributionUrl=http\://localhost/gradle-5.4.1-all.zip` and downloaded that zip file and put in C:\inetpub\wwwroot folder. now the gradle download works and subsequent call of `tns run android` in this project would not trigger it again
* then I got an error "General error during semantic analysis: Unsupported class file major version 57
Could not compile setting file settings.gradle". Found the reason in https://github.com/exercism/support/issues/73, which is the jdk I installed, version 13.0.2, is too new to gradle, I changed to jdk 12.0.2
* then I got error "Could not resolve all artifacts for configuration ':classpath'", in detail, it is regarding the classpath set in platform/android/build.grade: could not resolve com.android.tools.build:gradle:3.5.1 and org.jetbrains.kotlin:kotlin-gradle-plugin:1.3.41. The internal error is Could not GET
https://dl.google.com/dl/android/maven2/com/android/tools/build/gradle/3.5.1/gradle-3.5.1.pom and https://dl.google.com/dl/android/maven2//org/jetbrains/kotlin/kotlin-gradle-plugin-1.3.41.pom, probably still a proxy issue
* finally I find the right place to add proxy setting for gradle, tanks to https://docs.kony.com/konylibrary/visualizer/visualizer_user_guide/Content/SUG_Android.htm. It is in C:\Users\mynetworkusername\\.gradle\gradle.properties. I create this file with the following content:  
  ```cmd
  org.gradle.daemon=true
  org.gradle.parallel=true
  systemProp.http.proxyHost=myproxyservername
  systemProp.http.proxyPort=myproxyserverport
  systemProp.http.proxyUser=myproxyserverusername
  systemProp.http.proxyPassword=myproxyserverpassword
  systemProp.https.proxyHost=myproxyservername
  systemProp.https.proxyPort=myproxyserverport
  systemProp.https.proxyUser=myproxyserverusername
  systemProp.https.proxyPassword=myproxyserverpassword
  ```
  Finally my `tns run android --emulator` succeeds and the app runs on the emulator. I believe the proxy setting added to gradle-wrapper.properties are useless
* now `tns doctor` indicates all requirements are met

* [NativeScript Advanced Setup: macOS](https://docs.nativescript.org/start/ns-setup-os-x)
* [The Gradle Wrapper](https://docs.gradle.org/current/userguide/gradle_wrapper.html)

##### NativeScript
```cmd
npm install -g nativescript
tns create MyApp --ng
cd MyApp
tns preview
```
Or 
* `tns create foo` and then from prompt, choose Angular as style and "Hello World" as template; or enter directly `tns create foo --template tns-template-blank-ng`

Or
* `ng new --collection=@nativescript/schematics foo --shared`

We still need to do the following in order to use ng-cli commands such as `ng g component`
* `npm i -D @angular/cli`
* `npm i -D @nativescript/schematics`

For details, see https://docs.nativescript.org/angular/tooling/angular-cli. Otherwise we would have the following error when execute `ng g component`
> An unhandled exception occurred: Cannot find module '@schematics/angular/utility/parse-name'

> On Windows and Linux systems you can only use the tns command to develop Android apps. This is because the NativeScript CLI uses Xcode to build iOS apps, which is only available on macOS.

nativescript provides a 'playground' website that allows developers to try it without installing anything on desktop, and there is a 16-section tutorial to follow there.
That playground is like an IDE where you can add/delete your own files (instead of using 'ng g'), has intelli-sense support in coding, and every time you save, the url is updated with a new version number, so you can go back there anytime using the url. You can click the QR Code button to run your app on your phone then every time you save, the app is updated automatically on the phone.

The biggest benefit of using this technology to us, I believe, is we can easily have a web version and a mobile version of the same app, take a look at https://docs.nativescript.org/angular/code-sharing/intro.

The scanning of the QR Code on the nativescript playground works for me on both my home machine and office machine. But when I use nativescript locally via `tns preview`, the QE code only works on my home machine. I notice the QR code generated in my home from `tns preview` is quite simple, and after scanning opens nativescript preview app via safari, but the QR code generated in office is much more complex and after scanning opens the preview app directly (but the app is not really loaded).

Using online decoding of the QR code at https://blog.qr4.nl/Online-QR-Code-Decoder.aspx, I realized that the QR code generated at home looks like
>    https://play.nativescript.org/s/t9aoku1

but the one from office looks like

>    nsplay://boot?instanceId=__cJPL85k&pKey=pub-c-d7893276-cc78-4d18-8ab0-becba06e43de&sKey=sub-c-3dad1ebe-aaa3-11e8-8027-363023237e0b&template=play-ng&hmr=1

Found some information about tns preview in https://nstudio.io/blog/tns-preview

> The preview app has some glaring limitations, however some of them can be worked around. The first is that you must have working internet as the link between the CLI to the preview app on the device is via cloud servers. Your app is transmitted via the internet to your device; and the device creates another channel that is transmitted back to the CLI the console so you can see any errors that occurred. 

I then tried `tns proxy set`. After doing that, the generated QR code looks simpler and contains similar content as I got from home, but the app still does not run on preview app, I suspect the local tns has problem to push app to the cloud server.

 
Resources
* https://docs.nativescript.org/angular/start/introduction
* https://www.nativescript.org/blog/life-is-easier-with-nativescript-playground
* https://docs.nativescript.org/angular/code-sharing/creating-a-new-project
* https://play.nativescript.org
* https://docs.nativescript.org/ns-framework-modules/http
* David Coffin , [The Missing Introduction to NativeScript](https://ultimatecourses.com/blog/the-missing-introduction-to-nativescript) 