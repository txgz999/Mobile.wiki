* [Firebase Cloud Messaging](https://docs.microsoft.com/en-us/xamarin/android/data-cloud/google-messaging/firebase-cloud-messaging)
* [FCM Notifications Walkthrough](https://docs.microsoft.com/en-us/xamarin/android/data-cloud/google-messaging/remote-notifications-with-fcm?tabs=windows)
* [Firebase Console](https://console.firebase.google.com/?pli=1)

Firebase Cloud Messaging (FCM) is a service provided by Google that facilitates messaging between mobile client apps (e.g. a  Xamarin.Android app) and server applications (e.g. ASP.NET API site).

##### Set Up Firebase Cloud Messaging
In Firebase Console
* Create a Firebase project (using Google account)
* Register the Android app: select the Firebase project, and add the Android package name there (notice that multiple Android apps can be added to one Firebase project)
* Download the generated google-services.json

##### Credentials
The following few credentials are used by FCM (the first two is created with the Firebase project, the third is created when registering the mobile app, and the fourth one is created when registering an instance of the mobile app at run time)
* Sender ID: identifies the Firebase project
* API Key (also called the Web API key and the Server Key): used by the server application to connect to FCM
* App ID: identifies the mobile client app
* Registration Token (also called the Instance ID): identifies an instance of the mobile client app on a given device

The google-services.json contains the sender ID (in project_info/project_number), the App ID (in client_info/mobilesdk_app_id) and the API Key (in api_key/current_key).