##### Enable FCM

* Google, [Set up a Firebase Cloud Messaging client app on Android](https://firebase.google.com/docs/cloud-messaging/android/client)
* Google, [Add Firebase to your Android project](https://firebase.google.com/docs/android/setup)

In Firebase Console, “Add Firebase to your Android app” contains 4 steps
1. Register app: find the Android package name, also called application id, from app/build.gradle
1. Download config file: copy to the app folder
1. Add Firebase SDK: modification done in gradle/build.gradle and app/build.gradle, then click Sync Now link
1. Run your app to verify installation: build and run the app in Android emulator, then click the Verify button. Got the message “Congratulations, you’ve successfully added Firebase to your app!”

This is the first time I finished all 4 steps, normally I stopped at step 3.  Since step is applicable only to Android Studio project. Xamarin project needs to install some Nuget packages, and Nativescript needs to install some plugins.


##### Miscellaneous Resources
* https://stackoverflow.com/questions/48249633/errorcannot-fit-requested-classes-in-a-single-dex-file-try-supplying-a-main-dex
* https://stackoverflow.com/questions/39183674/java-lang-nullpointerexception-no-error-message