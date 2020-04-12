##### Notification Popup

When a new notification arrives, there will be an icon appears on the top status bar. Clicking it would bring the notification message on screen.

How can we display a popup on top of the device screen when the new notification arrives? I achieve that at the channel level, then put the new notification in this channel.


How to we make the popup stay on screen until user click it? I achieve that by using a special pending intent

##### Notification

* https://developer.android.com/guide/topics/ui/notifiers/notifications

Android supports two types of notification:
* local notification: notification comes from local app
* remote notification (a.k.a push notification): notification comes from remote sender

Read the following article to design the notification message box style:
* [Local notifications on Android](https://docs.microsoft.com/en-us/xamarin/android/app-fundamentals/notifications/local-notifications) 
> Whether the notification is displayed in the Heads-up notification format (Android 5.0 and later). Only high and maximum priority notifications are displayed as Heads-up notifications.
