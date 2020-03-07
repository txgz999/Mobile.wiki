### AndroidManifest.xml

##### Intent Filter
https://stuff.mit.edu/afs/sipb/project/android/docs/guide/topics/manifest/manifest-intro.html
> Components advertise their capabilities — the kinds of intents they can respond to — through intent filters. Since the Android system must learn which intents a component can handle before it launches the component, intent filters are specified in the manifest as <intent-filter> elements. A component may have any number of filters, each one describing a different capability.
>
> An intent that explicitly names a target component will activate that component; the intent filter doesn't play a role. But an intent that doesn't specify a target by name can activate a component only if it can pass through one of the component's intent filters.