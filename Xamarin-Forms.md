* https://docs.microsoft.com/en-us/xamarin/xamarin-forms/xaml/xaml-basics/data-binding-basics

##### 2/23/2020
I installed Visual Studio for MAC on my iMac machine over the weekend, and start to create Xamarin Forms projects. I need to install XCode, which includes iOS SDKs, from Apple Store. After rebooting the machine, now a list of iPhone’s appear in the Simulators drop down, where the default one is iPhone 11 iOS 13.3. Then I can hit hit Run to run the app in the iPhone simulator. Quite cool. The IDE look good, but the build is a little slow, it takes over a minute to build my simple Xamarin Forms app.

It seems that we cannot deploy the app to an iPhone device, unless spending $99 on a developer license.

It seems that we cannot run iOS simulator on Windows, which means if we develop Xamarin for iOS, we need to have a paired mac machine, so run the app remotely on the iOS simulator on that Mac machine.

What is the difference between simulate and emulate?
> The iOS simulators mimic iOS and run the required application inside it, by sitting on top of the computer's Operating System. Simulators unlike emulators, do not mimic hardware. Thus one cannot investigate certain functionalities like battery usage, cellular interrupts, etc. while using simulators for testing.