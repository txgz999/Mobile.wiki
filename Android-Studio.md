Android Studio is the official IDE for Android app development, see https://developer.android.com/studio/intro. It supports development in Java and Kotlin.

##### Useful Android Studio Shortcuts
* Format file: Ctrl+Alt+L
* Remove unused imports: Ctrl+Alt+O
* Rename class: Shift+F6

##### Code Structure
Android Studio project templates suggest certain ways to organize code. The Login Activity templates shows the following structure:
* data: LoginRepository, Result
* data/model: LoginInUser
* ui/login: LoginActivity, LoggedInUserView, LoginViewModel, LoginResult

##### Screen Density
We can provide different images with the same file name for different density
* https://developer.android.com/training/multiscreen/screendensities
To check the screen density of the emulator, I installed "Droid Info" from Google Store,
which tells my emulator's software density is 420dpi, thus it belongs to the category of xhdpi: Resources for extra-high-density (xhdpi) screens (~320dpi).

The following documents explains the status icon staandard
* https://stuff.mit.edu/afs/sipb/project/android/docs/guide/practices/ui_guidelines/icon_design_status_bar.html

For xhdpi (320 dpi) (Extra-high density screen), the proper status icon side is 48*48 px

> You can also include a few pixels of padding in status bar icons to maintain a consistent visual weight with adjacent icons. For example, a 48 x 48 pixel xhdpi status bar icon can contain a 44 x 44 pixel shape with 2 pixels on each side for padding.

##### Android version vs api version(level)

https://stackoverflow.com/questions/9057396/what-does-api-level-mean
> API level is basically the Android version. Instead of using the Android version name (eg 2.0, 2.3, 3.0, etc) an integer number is used. This number is increased with each version. Android 1.6 is API Level 4, Android 2.0 is API Level 5, Android 2.0.1 is API Level 6, and so on.


##### 03/17/2020 How to create icon
Icons and images stored in the drawable folder by be used in xml layout file easily (e.g. ImasgeView has a src property). But how to create icons and images? Android supports images in xml and png format, but no in svg format. One easy approach is to down a svg file from internet, then convert it to xml file (https://stackoverflow.com/questions/33382390/)
> a simple way would be to first download your desired image in SVG format, then go to drawable>New>Vector Asset and select Local file(SVG, PSD), locate your SVG File and click Next>Finish

Once I have the xml file, I can easily modify the xml content to change color to be the one I like.

##### 03/16/2020

Another nice feature: when I copy a bunch of code to a new java class file, I got prompted for bringing all the import clauses that are needed for this bunch of code.

##### 03/15/2020

In the morning when I reopen my laptop and start Android Studio, I noticed that the Logcat is empty when I run the app, and inside the Logcat, the emulator selection dropdown listed the emulator I use as offline while the emulator is running. Found the discussion in https://stackoverflow.com/questions/3152681/android-emulator-5554-offline. The solution what works for me is in Android Studio, go to Tools->AVD Manager, find the emulator I use from the list, make sure to turn if off, then select "Wipe Data" from the dropdown.

##### 03/13/2020

I installed Android Studio on my work laptop. It took several times of opening and closing the software before completely finish installing emulator and building project. When I opens Android Studio, it asked for proxy info for grade, but it does not save password. So I need to add it to the global gradle.properties file. I don’t need to find it through file path, it is listed under Android/Gradle Scripts in a project, so I can add password there. Previously I didn’t do that in work desktop because I already add proxy info to gradle.properties file when setting up NativeScript.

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

##### Layout
The Chapter 4 of Android Programming Succinctly (https://www.syncfusion.com/ebooks/android), User Interface Layouts, discusses
* linear layout
* relative layout
* grid layout
These 3 provide the basic one-dimensional and two-dimensional arrange of positions of normally fixed ammount of views that can be all defined in the xml file.

Then there are some more advanced views take support dynamic data:
* listview
* gridview

> Data -> Adapter -> AdapterView

The middle man is the adapter, it converts data to views, then the adapterView knows how to arrange these views. Both gridView and listView are adapterViews.

```java
public class Person {
    public String firstName;
    public String lastName;
    public int age;
    public int isNew;

    public Person (String firstName, String lastName, int age) {
        this.firstName = firstName;
        this.lastName = lastName;
        this.age = age;
        this.isNew = 1;
    }

    @Override
    public String toString() {
        return this.firstName + " " + this.lastName;
    }
}
```
```java
// inside the onCreate method of the MainActivity class

data = new ArrayList<Person>();
data.add(new Person("John", "Smith", 24));
data.add(new Person("Cindy", "Johnson", 36));

adapter = new ArrayAdapter<Person>(this, android.R.layout.simple_list_item_1, data);
ListView lv = (ListView) this.findViewById(R.id.listview);
lv.setAdapter(adapter);
lv.setOnItemClickListener(new AdapterView.OnItemClickListener() {
    public void onItemClick(AdapterView<?> parent, View v, int position, long id) {
        data.remove(position);
        adapter.notifyDataSetChanged();
    }
});
```
Notice that once data is changed, we can call `notifyDataSetChanged` method of the adapter to refresh the screen.

I have a need to have a list of items, and when tapping an item in the list, show the detail of that item. Found a discussion in https://stackoverflow.com/questions/12522348/how-can-i-make-a-cell-in-a-listview-in-android-expand-and-contract-vertically-wh. But it seems that it is easier to implement it using ExpandableListView instead of ListView
* https://developer.android.com/reference/android/widget/ExpandableListView
* https://www.journaldev.com/9942/android-expandablelistview-example-tutorial

```java
expandableListView.setOnGroupExpandListener(new ExpandableListView.OnGroupExpandListener() {
    @Override
    public void onGroupExpand(int groupPosition) {
        Person p = expandableListTitle.get(groupPosition);
        p.isNew = 0;
        expandableListView.invalidateViews();
    }
});
```
Notice after changing data, we can call `invalidateViews` to refresh the screen.
 
Similar idea can be found for Xamarin Forms in https://www.c-sharpcorner.com/article/xamarin-forms-expandable-listview-with-a-sub-listview-mvvm-pattern/.

it seems that listview and grid view are considered legacy now, the recyclerview
* https://developer.android.com/guide/topics/ui/layout/recyclerview 
* https://guides.codepath.com/android/using-the-recyclerview
replaces both of them, see https://stackoverflow.com/questions/50079026/why-are-some-views-inside-the-legacy-tab-in-android-studio-3-1-and-what-replaces. To expand item when clicking, see
* https://medium.com/@nikola.jakshic/how-to-expand-collapse-items-in-recyclerview-49a648a403a6
* https://stackoverflow.com/questions/27203817/recyclerview-expand-collapse-items

##### Data Storage
The last chapter of Android Succinctly, Chapter 6 Application Data, introduces several ways to store data. 
* Shared Preferences
* Internal Storage
* SQLite
The values are private to this app. They survive when the app is closed/killed. The book says they are gone when we uninstall the app.

Shared Preferences are quite easy to use.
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

I also tried SQLite. Although containing more code, this approach is still straightforward and is quite similar to what we do in SQL Server and Oracle.

Shared Preferences are good to store key value pairs. Internal storage is good for store large amount of text. SQLite is good to store structured data.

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