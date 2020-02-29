* a*****Spring2021

Firebase Cloud Messaging (FCM) is a service provided by Google that facilitates messaging between mobile client apps (e.g. a Xamarin.Android app) and server applications (e.g. ASP.NET API site).

##### Set Up Firebase Cloud Messaging
Follow the following Microsoft document to set up FCM:
* [Firebase Cloud Messaging](https://docs.microsoft.com/en-us/xamarin/android/data-cloud/google-messaging/firebase-cloud-messaging)

In [Firebase Console](https://console.firebase.google.com/?pli=1), login using a Google account
* Create a Firebase project
* Register the Android app: select the Firebase project, and add the Android package name there (multiple apps can be added to one Firebase project)
* Download the generated config file: google-services.json, we need to include it in the Android app project

##### Credentials
A few credentials are used by FCM:
* Sender ID: identifies the Firebase project, created with the project
* API Key (also called the Web API key and the Server Key): used by the server application to connect to FCM, created with the Firebase project
* App ID: identifies the mobile client app, created when registering the app
* Registration Token (also called the Instance ID): identifies an instance of the mobile client app on a given device, created at run time

The google-services.json contains the sender ID (in project_info/project_number), the App ID (in client_info/mobilesdk_app_id) and the API Key (in api_key/current_key).

##### Enable Client App to Receive Message
Follow the following Microsoft document to enable Xamarin.Android app to support FCM:
* [FCM Notifications Walkthrough](https://docs.microsoft.com/en-us/xamarin/android/data-cloud/google-messaging/remote-notifications-with-fcm?tabs=windows)

Create the mobile client app project in VS2019 using the Mobile App (Xamarin Forms) project template. Select the Blank template and the Android Platform.

In the Android-specific project
* Install the Xamarin.GooglePlayServices.Base Nuget package
* Install the Xamarin.Firebase.Messaging Nuget package
* Add the google-services.json file (downloaded from FCM) to project and set its Build Action to GoogleServicesJson (If not found in list, close the solution and then reopen it)
* In the Android Manifest tab of the Propeties window (or click to open Properties/AndroidManifest.xml in Mac), set the package name to the name registered in FCM and select INTERNET in the Required permissions list
* Modify the Properties/AndroidManifest.xml to add the following under the application section:
    ```xml
    <receiver
        android:name="com.google.firebase.iid.FirebaseInstanceIdInternalReceiver"
        android:exported="false" />
    <receiver
        android:name="com.google.firebase.iid.FirebaseInstanceIdReceiver"
        android:exported="true"
        android:permission="com.google.android.c2dm.permission.SEND">
      <intent-filter>
        <action android:name="com.google.android.c2dm.intent.RECEIVE" />
        <action android:name="com.google.android.c2dm.intent.REGISTRATION" />
        <category android:name="${applicationId}" />
      </intent-filter>
    </receiver>
    ```
* Add a MyFirebaseIIDService.cs file with the following content:
    ```C#
    using Android.App;
    using Firebase.Iid;
    using Android.Util;

    namespace xfApp1.Droid
    {
        [Service]
        [IntentFilter(new[] { "com.google.firebase.INSTANCE_ID_EVENT" })]
        public class MyFirebaseIIDService : FirebaseInstanceIdService
        {
            const string TAG = "MyFirebaseIIDService";
            public override void OnTokenRefresh()
            {
                var refreshedToken = FirebaseInstanceId.Instance.Token;
                Log.Debug(TAG, "Refreshed token: " + refreshedToken);
                SendRegistrationToServer(refreshedToken);
            }
            void SendRegistrationToServer(string token)
            {
                // Add custom implementation, as needed.
            }
        }
    }
    ```
* Modify MainActivity.cs to add the following content:
    ```C#
    ...

    using Android.Gms.Common;

    using Firebase.Messaging;
    using Firebase.Iid;
    using Android.Util;

    namespace xfApp1.Droid
    {
        [Activity(Label = "xfApp1", Icon = "@mipmap/icon", Theme = "@style/MainTheme", MainLauncher = true, ConfigurationChanges = ConfigChanges.ScreenSize | ConfigChanges.Orientation)]
        public class MainActivity : global::Xamarin.Forms.Platform.Android.FormsAppCompatActivity
        {
            static readonly string TAG = "MainActivity";

            internal static readonly string CHANNEL_ID = "my_notification_channel";
            internal static readonly int NOTIFICATION_ID = 100;

            protected override void OnCreate(Bundle savedInstanceState)
            {
                ...

                if (Intent.Extras != null)
                {
                    foreach (var key in Intent.Extras.KeySet())
                    {
                        var value = Intent.Extras.GetString(key);
                        Log.Debug(TAG, "Key: {0} Value: {1}", key, value);
                    }
                }

                IsPlayServicesAvailable();

                CreateNotificationChannel();

                var refreshedToken = FirebaseInstanceId.Instance.Token;
                Log.Debug(TAG, "Refreshed token: " + refreshedToken);
            }

            ...

            public bool IsPlayServicesAvailable()
            {
                int resultCode = GoogleApiAvailability.Instance.IsGooglePlayServicesAvailable(this);
                if (resultCode != ConnectionResult.Success)
                {
                    if (GoogleApiAvailability.Instance.IsUserResolvableError(resultCode))
                        Log.Debug(TAG, GoogleApiAvailability.Instance.GetErrorString(resultCode));
                    else
                    {
                        Log.Debug(TAG, "This device is not supported");
                        Finish();
                    }
                    return false;
                }
                else
                {
                    Log.Debug(TAG, "Google Play Services is available");
                    return true;
                }
            }

            void CreateNotificationChannel()
            {
                if (Build.VERSION.SdkInt < BuildVersionCodes.O)
                {
                    // Notification channels are new in API 26 (and not a part of the
                    // support library). There is no need to create a notification
                    // channel on older versions of Android.
                    return;
                }

                var channel = new NotificationChannel(CHANNEL_ID,
                                                  "FCM Notifications",
                                                  NotificationImportance.Default)
                {
                    Description = "Firebase Cloud Messages appear in this channel"
                };
                var notificationManager = (NotificationManager)GetSystemService(Android.Content.Context.NotificationService);
                notificationManager.CreateNotificationChannel(channel);
            }
        }
    }
    ```

##### Enable Server App to Send Message
Follow the following Google documents to enable web server to support FCM through Firebase Admin SDK:
* [Your server environment and FCM](https://firebase.google.com/docs/cloud-messaging/server)
* [Add the Firebase Admin SDK to Your Server](https://firebase.google.com/docs/admin/setup#add-sdk)
* [Build app server send requests](https://firebase.google.com/docs/cloud-messaging/send-message)
* Sam Williams, [Xamarin Forms Push Notifications: a worked example with FCM on Android](http://www.codingwithsam.com/2019/03/11/xamarin-forms-push-notifications-a-worked-example-with-fcm-on-android/)

The Admin .NET SDK requires .NET Framework 4.5+ or .Net Core 1.5+
* `Install-Package FirebaseAdmin -Version 1.9.2`
* for my console application, I have added the following code
    ```C#
    static async Task Main(string[] args)
    {
        await SendNotification();
    }

    static async System.Threading.Tasks.Task SendNotification()
    {
        var path = Path.GetDirectoryName(Assembly.GetExecutingAssembly().Location);
        var configFile = Path.Combine(path, "txgz999-xf-firebase-adminsdk-p12ew-1cdce7f4bc.json");
            
        FirebaseApp.Create(new AppOptions()
        {
            Credential = GoogleCredential.FromFile(configFile),
        });

        var registrationToken = "XXXXXXXXXXXXX";

        var message = new Message()
        {
            Data = new Dictionary<string, string>()
            {
                { "score", "850" },
                { "time", "2:45" },
            },
            Token = registrationToken,
        };

        string response = await FirebaseMessaging.DefaultInstance.SendAsync(message);
        Console.WriteLine("Successfully sent message: " + response);
        Console.ReadKey();
    }
    ```
It looks like the code works since I do get a message ID, but the message does not appear on my Android emulator.

##### Proxy Setting
My Android emulator in office did not receive notification message for days until I heard the solution from a coworker. We need to add proxy setting for the emulator, see https://developer.android.com/studio/run/emulator-networking.html#proxy and https://stackoverflow.com/questions/1570627/how-to-set-up-android-emulator-proxy-settings.
![](https://i.stack.imgur.com/MyZ1e.jpg)
There is no need to make any setting change inside the emulator phone.
