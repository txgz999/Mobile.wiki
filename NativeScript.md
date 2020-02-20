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

It seems that we still need to do the following in order to use commands like `ng g component`
* `npm i -D @angular/cli`
* `npm i -D @nativescript/schematics`

Otherwise we would have the following error when execute `ng g component`
> An unhandled exception occurred: Cannot find module '@schematics/angular/utility/parse-name'

> On Windows and Linux systems you can only use the tns command to develop Android apps. This is because the NativeScript CLI uses Xcode to build iOS apps, which is only available on macOS.
 
Resources
* https://docs.nativescript.org/angular/start/introduction
* https://www.nativescript.org/blog/life-is-easier-with-nativescript-playground
* https://docs.nativescript.org/angular/code-sharing/creating-a-new-project
* https://play.nativescript.org
* https://docs.nativescript.org/ns-framework-modules/http


##### Push Notification

* Apurv Pandey, [Push notifications using Firebase Cloud Messaging](https://www.tothenew.com/blog/push-notifications-using-firebase-cloud-messaging/)
* Renzo Castro Jurado, [NativeScript: Push Notifications with Firebase Cloud Messaging](https://medium.com/@renzocastro/nativescript-push-notifications-with-firebase-cloud-messaging-2a4a8643a8cb)
* [Android Notifications Overview](https://developer.android.com/guide/topics/ui/notifiers/notifications)
* [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging)
* Nikolai Polkhovskiy, [What is a Device token?](https://help.pushwoosh.com/hc/en-us/articles/360000364923-What-is-a-Device-token-)
* _tasos, [Send FCM Notifications in C#](https://codingstill.com/2019/08/send-fcm-notifications-in-csharp/)
* Selvaganesh, [Firebase Cloud Messaging important REST API’s](https://medium.com/@selvaganesh93/firebase-cloud-messaging-important-rest-apis-be79260022b5)
* [Send push to Android by C# using FCM](https://stackoverflow.com/questions/37412963/send-push-to-android-by-c-sharp-using-fcm-firebase-cloud-messaging)
* [Firebase Cloud Messaging](https://docs.microsoft.com/en-us/xamarin/android/data-cloud/google-messaging/firebase-cloud-messaging)
* [Remote Notifications with Firebase Cloud Messaging](https://docs.microsoft.com/en-us/xamarin/android/data-cloud/google-messaging/remote-notifications-with-fcm?tabs=windows) (This walkthrough provides a step-by-step explanation of how to use Firebase Cloud Messaging to implement push notifications in a Xamarin.Android application)
* [How to setup FCM in Xamarin forms](https://stackoverflow.com/questions/44163941/how-to-setup-fcm-in-xamarin-forms)
* [What is Azure Notification Hubs?](https://docs.microsoft.com/en-us/azure/notification-hubs/notification-hubs-push-notification-overview)

Platform Notification System (PNS) and push handle

![](https://docs.microsoft.com/en-us/azure/notification-hubs/media/notification-hubs-overview/registration-diagram.png)

> Push token (device token) - is a unique key for the app-device combination which is issued by the Apple or Google push notification gateways. It allows gateways and push notification providers to route messages and ensure the notification is delivered only to the unique app-device combination for which it is intended.

* [How Firebase Push Notification is send to device](https://stackoverflow.com/questions/55768210/how-firebase-push-notification-is-send-to-device)

> FCM is able to wake a device because the message is actually received by software components that come with Play services, which operates with elevated privileges. Play services can choose to wake the device and deliver the message to the target app.
> 
> The FCM software in Play services keeps a persistent socket connection open to its backend under normal circumstances. If it gets connection is dropped, it has logic to reestablish the connection without taxing the battery too much.

> newer versions of Android allows a JobScheduler to check repeatedly for push messages from the Firebase server and if there is one, the device notifies the corresponding application and the application then generates the push notification.