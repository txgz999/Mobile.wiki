* https://developer.android.com/guide/topics/ui/notifiers/notifications#Templates
* https://developer.android.com/training/notify-user/build-notification
* https://developer.android.com/training/notify-user/custom-notification

Notification can come from local app on the device, which is called local notification, or come remotely, which is called remote notification or push notification. The most famous push notification is the Firebase Cloud Message (FCM). Not every FCM message is a push notification. Depends on message content, some of them are called notification message that becomes push message if the target app is in the background or is not running.

When notification arrives, it may appear as a popup box on the screen, which is called head-up notification, or it does not appear as popup, only an icon appears on the status bar. In early versions of Android, a message is a a head-up message if it’s priority is set to higher. In newer versions since ver26, every notification needs to belong to a channel, and it is a head-up message if. It’s channel has importance set to high.



