##### Local Build
First of all, tns can recognize the Android emulator installed from Visual Studio 2019, as long as it is running `tns device android`, notice that don’t use `tns device` which would prompt to install iTunes.

I tried to make `tns run android —-emulator` to work. The document https://docs.nativescript.org/start/ns-setup-win shows the requirements for the machine for local build.
* first it complained about missing ANDROID_HOME, so I set it to the folder that contains those sdk’s installed from Visual Studio. I have problem to change environmental variables from control panel UI, so I set it in cmd using `setx ANDROID_HOME=`
* then it complained missing javac and JAVA_HOME. So I installed Java SDK, my machine already has a jre (Java runtime) but that is not enough. I downloaded the SDK as a zip file, unzip it then set JAVA_HOME
* then it tried to download gradle from internet and have a connection timeout error.
  * since the error comes from Java, I tried to add proxy setting in Java Control Panel, but there is no place there to enter username and password, and that did not work. Then I tried to run `set https_proxy` in cmd right before running `tns`, still did not work
  * then I downloaded and installed the gradle, which tns tried to install, directly. Also set GRADLE_HOME and add it’s bin folder to PATH. Still tns tried to download it and failed
* now `tns doctor` indicates all requirements are met. I also met the steps described in on internet. I am out of ideas.

* [NativeScript Advanced Setup: macOS](https://docs.nativescript.org/start/ns-setup-os-x)

##### NativeScript
```cmd
npm install -g nativescript
tns create MyApp
cd MyApp
tns preview
```

* `tns create foo` and then from prompt, choose Angular as style and "Hello World" as template; or enter directly `tns create foo --template tns-template-blank-ng`
* `tns preview`

Or
* `ng new --collection=@nativescript/schematics foo --shared`

We still need to do the following package in order to use commands like `ng g component`
* `npm i -D @angular/cli`
* `npm i -D @nativescript/schematics`

For details, see https://docs.nativescript.org/angular/tooling/angular-cli. Otherwise we would have the following error when execute `ng g component`
> An unhandled exception occurred: Cannot find module '@schematics/angular/utility/parse-name'

> On Windows and Linux systems you can only use the tns command to develop Android apps. This is because the NativeScript CLI uses Xcode to build iOS apps, which is only available on macOS.

nativescript provides a 'playground' website that allows developers to try it without installing anything on desktop, and there is a 16-section tutorial to follow there.
That playground is like an IDE where you can add/delete your own files (instead of using 'ng g'), has intelli-sense support in coding, and every time you save, the url is updated with a new version number, so you can go back there anytime using the url. You can click the QR Code button to run your app on your phone then every time you save, the app is updated automatically on the phone.

The biggest benefit of using this technology to us, I believe, is we can easily have a web version and a mobile version of the same app, take a look at https://docs.nativescript.org/angular/code-sharing/intro.

The scanning of the QR Code on the nativescript playground works for me on both my home machine and office machine. But when I use nativescript locally via tns preview, the QE code only works on my home machine. I notice the QR code generated in my home from tns preview is quite simply, and after scanning opens nativescript preview app via safari, but the QR code generated in office is much more complex and after scannign opens the preview app directly (but the app is not really loaded).

Using online decoding of the QR code at https://blog.qr4.nl/Online-QR-Code-Decoder.aspx, I realized that the QR code generated at home looks like
>    https://play.nativescript.org/s/t9aoku1

but the one from office looks like

>    nsplay://boot?instanceId=__cJPL85k&pKey=pub-c-d7893276-cc78-4d18-8ab0-becba06e43de&sKey=sub-c-3dad1ebe-aaa3-11e8-8027-363023237e0b&template=play-ng&hmr=1

Found some information about tns preview in https://nstudio.io/blog/tns-preview

> The preview app has some glaring limitations, however some of them can be worked around. The first is that you must have working internet as the link between the CLI to the preview app on the device is via cloud servers. Your app is transmitted via the internet to your device; and the device creates another channel that is transmitted back to the CLI the console so you can see any errors that occurred. 

I then tried `tns proxy set`. After doing that, the generated QR code looks simpler and contains similar content as I got from home, but the app still does not run on preview app, I suspect  the local tns has problem to push app to the cloud server.

 
Resources
* https://docs.nativescript.org/angular/start/introduction
* https://www.nativescript.org/blog/life-is-easier-with-nativescript-playground
* https://docs.nativescript.org/angular/code-sharing/creating-a-new-project
* https://play.nativescript.org
* https://docs.nativescript.org/ns-framework-modules/http