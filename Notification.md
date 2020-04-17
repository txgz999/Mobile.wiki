* https://developer.android.com/guide/topics/ui/notifiers/notifications#Templates
* https://developer.android.com/training/notify-user/build-notification
* https://developer.android.com/training/notify-user/custom-notification

Notification can come from a local app on the device, which is called a local notification, or come remotely, which is called a remote notification or a push notification. The most famous type of push notifications is the Firebase Cloud Message (FCM). Not every FCM message is a push notification. Depends on message content, some of them becomes push notification if the target app is in the background or is not running.

When a notification arrives, it may appear as a popup box on the screen, which is called head-up notification, or it does not appear as popup and only an icon appears on the status bar. In early versions of Android, a notification is a a head-up notification if it’s priority is set to high. In newer versions since version 26, every notification needs to belong to a channel, and it is a head-up notification if it’s channel has importance set to high.



