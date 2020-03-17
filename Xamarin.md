##### Installation
On my work laptop, I installed Android Studio and then Visual Studio 2019 with Mobile development. After I install Android SDK and create Android emulation device, and no problem in build but when I try to run my Xamarin Android app, got the following error
> Device error: PANIC: Broken AVD system path. Check your ANDROID_SDK_ROOT value [C:\Program Files (x86)\Android\android-sdk]!

It seems that Android Studio and Visual Studio need to use the save Android SDK path and JDK path. Modified the Android SDK path in Tools->Options->Xamarin->Android Settings (the JDK path is the same already), then the app runs correctly.