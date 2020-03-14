##### RecyclerView

RecyclerView replaces ListView and GridView. There are multiple elements involved in creating a RecyclerView:
* Dataset
* Adapter
* ViewHolder
* View
* LayoutManager
* RecyclerView

A view holder holds a view, which provides a visual representation of one data item. The adapter is responsible to convert data set to a set of view holders and fill data to the view. The layout manager is responsible to ask the adapter to create view holders and arrange their positions on the screen.

Comparing to the ListView and GridView, RecyclerView is especially good to show large amount of data set. It does not create one view holder for each data item. It only creates a few more than what the screen can display. When user scroll the screen, a data item may move out of the screen, the view holder that shows that data item may be reused to show another data item coming to the screen.

ListView and GridView are a little bit simpler, they uses the following elements only
* Dataset
* View
* Adapter

ListView and GridView are both subset of AdapterView, and they know how to arrange views. Now in RecyclerView this task is assigned to an external separate layout manager. This provides more flexibility of using RecyclerView. Meanwhile Android provides some built-in layout manager, such as LinearLayoutManager, and thus in simple uses, developers don't need to implement their own layout manager.

ListView and GridView can use some built-in adapter, such as ArrayAdapter, but when using RecyclerView, developers have to create their own adapter class. 



##### AndroidManifest.
xml

Intent Filter

https://stuff.mit.edu/afs/sipb/project/android/docs/guide/topics/manifest/manifest-intro.html
> Components advertise their capabilities — the kinds of intents they can respond to — through intent filters. Since the Android system must learn which intents a component can handle before it launches the component, intent filters are specified in the manifest as <intent-filter> elements. A component may have any number of filters, each one describing a different capability.
>
> An intent that explicitly names a target component will activate that component; the intent filter doesn't play a role. But an intent that doesn't specify a target by name can activate a component only if it can pass through one of the component's intent filters.