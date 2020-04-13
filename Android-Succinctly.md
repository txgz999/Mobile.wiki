Android Programming Succinctly book
* https://www.syncfusion.com/ebooks/android
* https://github.com/SyncfusionSuccinctlyE-Books/Android-Programming-Succinctly

Each screen in an Android app is represented by a custom subclass of Activity. The subclass defines the behavior of the activity, and it’s also responsible for loading user interface from an XML layout file.

Intent objects are used to switch between the various activities that compose your app. For example, when the user clicks a button to navigate to another screen, you create an Intent object and pass the destination activity to it. Then, you “execute” the intent to tell Android to switch to the next page.

Android apps use XML to define their user interfaces. Each XML element in a layout file represents either a ViewGroup or a View object. ViewGroups are invisible containers for other View objects, and their main job is to arrange child views (or nested view groups) into a pleasing layout. View objects are visible UI components like text fields, buttons, and tables.

The way the Android system handles device orientation changes can be somewhat counterintuitive, especially for new developers. When the screen rotates, the foreground activity is actually destroyed and re-created from scratch. This is because some layouts need to load different resources for portrait vs. landscape modes, and using the same instance is potentially wasteful.

When you compile a project, Android automatically generates a View instance from each of your XML layout files. Like String resources, these are accessed via the special R class under the static layout variable.

Layout inflation is the term used within the context of Android to indicate when an XML layout resource is parsed and converted into a hierarchy of View objects.
https://wundermanthompsonmobile.com/2013/05/layout-inflation-as-intended/

##### Basic View Attributes
Chapter discusses the setting of size, padding and margin for views. For size, we can set explicit size, or match parent, or wrap content. But we cannot specify the size as percentage of the parent size. To achieve that, we use the `weight` attribute. It works only inside linear layout.

##### Layout
Chapter 4: User Interface Layouts, discusses
* linear layout (one direction)
* relative layout (two dimensions)

These 3 layouts provide the basic one-dimensional and two-dimensional arrange of positions of normally fixed amount of views that can be all defined in the xml file.

Then there are some more advanced views take support dynamic data, they are adapter views:
* list view
* grid view

In Android Studio, these views belong to the category of containers.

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

##### User Interface Widgets

* ImageView
* Button/ImageButton
* TextView: label
* EditText: text box
* CheckBox
* RadioGroup/RadioButton
* Spinner: drop down list

Tint is an interesting feature for ImageView, which can change image display color:
```xml
<ImageView android:tint="#8800ff00" ...
```
I need to learn more to achieve what I expect, e.g. say my image has two colors, white and red, can I use tint to make the red part become blue, while keeping the white part unaffected?

##### Data Storage
The last chapter of Android Succinctly, Chapter 6 Application Data, introduces several ways to store data. 
* Shared Preferences
* Internal Storage
* SQLite

Values are private to this app. They survive when the app is closed/killed. They are gone when we uninstall the app.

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

Shared Preferences are good for storing key value pairs. Internal storage is good for storing large amount of plain data. SQLite is good for storing structured data.
