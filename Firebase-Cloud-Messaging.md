Firebase Cloud Messaging (FCM) is a service provided by Google that facilitates messaging between mobile client apps (e.g. a Xamarin.Android app) and server applications (e.g. ASP.NET API site).

##### Set Up Firebase Cloud Messaging
Following the following Microsoft document to set up FCM:
* Microsoft, [Firebase Cloud Messaging](https://docs.microsoft.com/en-us/xamarin/android/data-cloud/google-messaging/firebase-cloud-messaging)

In [Firebase Console](https://console.firebase.google.com/?pli=1)
* Create a Firebase project (using Google account)
* Register the Android app: select the Firebase project, and add the Android package name there (notice that multiple Android apps can be added to one Firebase project)
* Download the generated google-services.json, we need to include it in the mobile client app project

##### Credentials
A few credentials are used by FCM:
* Sender ID: identifies the Firebase project, created with the project
* API Key (also called the Web API key and the Server Key): used by the server application to connect to FCM, created with the Firebase project
* App ID: identifies the mobile client app, created when registering the app
* Registration Token (also called the Instance ID): identifies an instance of the mobile client app on a given device, created at run time

The google-services.json contains the sender ID (in project_info/project_number), the App ID (in client_info/mobilesdk_app_id) and the API Key (in api_key/current_key).

##### Enable Client App to Support FCM
Following the following Microsoft document to enable Xamarin.Android app to support FCM
* Microsoft, [FCM Notifications Walkthrough](https://docs.microsoft.com/en-us/xamarin/android/data-cloud/google-messaging/remote-notifications-with-fcm?tabs=windows)