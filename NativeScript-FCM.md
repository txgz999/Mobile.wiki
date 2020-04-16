##### App Name
App Name appears in the status bar when notification arrives. It also appears in the notification when displayed in the notification list. By default in NatievScript project we don't need to set it explicitly. It is derived from the project folder name (e.g. ns-local-notification-test1 becomes nslocalnotificationtest1). We can set it explicitly be providing app_name value in /App_Resources/Android/values/strings.xml, see https://stackoverflow.com/questions/48172584/renaming-app-name-when-using-nativescript-advanced-seed
```xml
<string name="app_name">My Test App</string>
```
If we change the project folder name later after running the project, the app name would not change automatically. We can do the following to make it change:
```cmd
tns platform remove android
tns platform add android
tns run android --emulator
```
see https://github.com/NativeScript/nativescript-cli/issues/1836.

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
<StackLayout>
    <Button (tap)="schedule()" text="Schedule"></Button>
</StackLayout>
```

items.component.ts
```typescript
import { LocalNotifications } from "nativescript-local-notifications";
```
```typescript
    schedule(): void {
        LocalNotifications.schedule(
            [{
                title: 'Greeting',
                body: 'Hello World'
            }])
            .catch(error => console.log("Send local notification error: " + error));
    }
```

There are many options we can set in `LocalNotifications.schedule` call
* id
* title
* body
* subtitle
* channel
* silhouette icon
* icon
* color
* bigTextStyle
* sound
* at: if this value is not set, then the notification appears immediately once received. But we can use this option is make the notification popup to appear at time specified in this option
* actions

A notification may appear in several places
* as a popup, called head-up message. That box shows the title and body. The body shows up in one line even if bigTextStyle is set to true. While that popup is displayed on screen, the static bar displays the silhouette icon and the app name. If user clicks it before it disappears, it disappears and the main activity of the app would appear. This notification does not go to the notification list
* if user does not click it and it disappears by itself, then the status bar would display the silhouette icon of the notification
* when user clicks that silhouette icon, the icon turn to the color specified for the notification. the notification list would appear. This notification appears as one item in the list, which may contain the following contents from top to bottom. Once the item is clicked, it disappears from the notification list, and user is taken to the main activity of the app
  1. The top part contains icon with color if specified, then app name, then subtitle of provided, then time passed since receiving this notification (e.g. now, 2m)
  1. The second part displays the title
  1. The third part contains body, which can take multiple lines if the bigTextStyle option is set to true (default is false)
  1. The fourth part contains image, it only appear when bigTextStyle is not set to true
  1. The fifth part contains a list of actions

![](https://developer.android.com/images/ui/notifications/notification-basic_2x.png?dcb_=0.5941153965225254)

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