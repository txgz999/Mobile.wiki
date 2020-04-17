##### Local Notification

Install the nativescript-local-notifications plugin from https://github.com/EddyVerbruggen/nativescript-local-notifications to support local notification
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
* channel：in Native Android app, this is required to set for newer devices. But it is optional here, because this plugin creates a channel named Channel with high importance. If this option is not set, the notifications belong to that default channel
* silhouette icon
* icon
* color
* bigTextStyle
* sound
* at: if this value is not set, then the notification appears immediately once received. But we can use this option is make the notification popup to appear at time specified in this option
* actions
* ongoing: normally user can swipe the notification in the notification list left or right to remove that notification unless this option is set to true, which is called ongoing. One going notification can be removed by the app.

A notification may appear in several places
* as a popup, called head-up message. That box shows the title and body. The body shows up in one line even if bigTextStyle is set to true. While that popup is displayed on screen, the static bar displays the silhouette icon and the app name. If user clicks it before it disappears, it disappears and the main activity of the app would appear. This notification does not go to the notification list
* if user does not click it and it disappears by itself, then the status bar would display the silhouette icon of the notification
* when user clicks that silhouette icon, the icon turn to the color specified for the notification. the notification list would appear. This notification appears as one item in the list, which may contain the following contents from top to bottom. Once the item is clicked, it disappears from the notification list, and user is taken to the main activity of the app
  1. The top part contains icon with color if specified, then app name, then subtitle of provided, then time passed since receiving this notification (e.g. now, 2m)
  1. The second part displays the title
  1. The third part contains body, which can take multiple lines if the bigTextStyle option is set to true (default is false)
  1. The fourth part contains image, it only appear when bigTextStyle is not set to true
  1. The fifth part contains a list of actions

![](https://developer.android.com/images/ui/notifications/notification-basic_2x.png)
