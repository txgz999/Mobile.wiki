Android Studio is the official IDE for Android app development, see https://developer.android.com/studio/intro. It supports development in Java and Kotlin.

##### First Impression

I like the dropdown on the top left corner. It is like adding a filter to the solution view in Visual Studio (e.g. Show All Files), but is better than that since it has options like Project Source Files, Project Non-Source Files, in addition to Project, which I believe shows all files.

Logcat is the place we see output, the place the result of calls like `Log.w` goes. It is similar to the Output window in Visual Studio, but allows user to filter content.

##### classpath vs implementation

If buildscript itself needs something to run, use 
```
   classpath 'com.google.gms:google-services:4.3.3'
```
If your project needs something to run, use implementation.
```
   implementation 'com.google.firebase:firebase-messaging:20.1.1'
```

##### Referring to View

In Android, controls are called views.
```java
TextView viewById = (TextView) this.findViewById(R.id.textView);
viewById.setText("This is my test");
```

##### Navigation
Create an `intent` object to describe where you want to go, then call `startActivity` (remember activity means page/screen)
```java
    public void next(View view) {
        Intent intent = new Intent(this, Main2Activity.class);
        startActivity(intent);
    }
```

##### Data Storage
The last chapter of Android Succinctly introduces several ways to store data. I have tried Shared Preferences. It is quite easy to use. The value saved survives after I kill the app. The book says it disappears after we uninstall the app.
```java
private static final String SHARED_PREFS_KEY="Count";
```
```java
SharedPreferences preferences = getPreferences(MODE_PRIVATE);
int anInt = preferences.getInt(SHARED_PREFS_KEY, 0);

anInt = anInt +1;
SharedPreferences.Editor editor = preferences.edit();
editor.putInt(SHARED_PREFS_KEY, anInt);
editor.commit();
```

##### How Service Inform Activity of Data Change

There are several ways to achieve that, see
* https://stackoverflow.com/questions/2468874/how-can-i-update-information-in-an-android-activity-from-a-background-service/2469646
* https://www.websmithing.com/2011/02/01/how-to-update-the-ui-in-an-android-activity-using-data-from-a-background-service/
* https://stackoverflow.com/questions/8802157/how-to-use-localbroadcastmanager

It seems that using `LocalBroadcastManager` is the recommended approach.

On the service side, define and send intent
```java
LocalBroadcastManager manager = LocalBroadcastManager.getInstance(this);
Intent intent = new Intent("NEW_STUDENT_REGISTERED")
  .putExtra("LastName", "Smith")
  .putExtra("FirstName", "John");
manager.sendBroadcast(intent);
```

On the activity side, define and register a receiver
```java
public class MainActivity extends AppCompatActivity {
    private MyBroadcastReceiver receiver;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        ...
        receiver = new MyBroadcastReceiver();
        LocalBroadcastManager.getInstance(this).registerReceiver(receiver, new IntentFilter("NEW_STUDENT_REGISTERED"));
    }

    @Override
    protected void onDestroy() {
        LocalBroadcastManager.getInstance(this).unregisterReceiver(receiver);
        super.onDestroy();
    }

    private void addStudent(String firstName, String lastName) {
        ...
    }

    class MyBroadcastReceiver extends BroadcastReceiver {
        @Override
        public void onReceive(Context context, Intent intent) {
            String firstName = intent.getStringExtra("FirstName");
            String lastName = intent.getStringExtra("LastName");
            MainActivity.this.addStudent(firstName, lastName);
        }
    }
}
```

##### Miscellaneous Resources
* https://stackoverflow.com/questions/48249633/errorcannot-fit-requested-classes-in-a-single-dex-file-try-supplying-a-main-dex
* https://stackoverflow.com/questions/39183674/java-lang-nullpointerexception-no-error-message