* https://docs.microsoft.com/en-us/xamarin/xamarin-forms/xaml/xaml-basics/data-binding-basics

To make an app to contain multiple pages and support navigation among these pages:

##### Navigation
* in App.xaml.cs, change
```C#
MainPage = new MainPage();
```
to 
```C#
MainPage = new NavigationPage(new MainPage());
```
* set title for each page
* call `Navigation.PushAsync` to navigate

* How to make a label clickable and take user to a different page, like a hyperlink?
* The answer is to use a TapGesture
```xml
<ListView ItemsSource="{Binding}">
    <ListView.ItemTemplate>
        <DataTemplate>
            <ViewCell>
                <Label Text="{Binding}">
                    <Label.GestureRecognizers>
                        <TapGestureRecognizer Tapped="OnTapped" />
                    </Label.GestureRecognizers>
                </Label>
            </ViewCell>                    
        </DataTemplate>                
    </ListView.ItemTemplate>            
</ListView>
```
```C#
public async void OnTapped(object sender, EventArgs args)
{
    var lbl = sender as Label;
    await Navigation.PushAsync(new DetailPage(lbl.Text));
}
```

##### Asynchronous loading in data binding
To data binding to support async loading of data, we need to let the view model class to implement `INotifyPropertyChanged`, and use `ObservableCollection` for collection.
 ```C#
public class TimeZoneDetail: INotifyPropertyChanged
{
    private string _datetime;

    [JsonProperty(PropertyName= "datetime")]
    public string Datetime { 
        get
        {
            return _datetime;
        }
        set
        {
            _datetime = value;
            if (PropertyChanged != null)
            {
                PropertyChanged(this, new PropertyChangedEventArgs("Datetime"));
            }
        }
    }

    public event PropertyChangedEventHandler PropertyChanged;
}
```

##### 2/23/2020
I installed Visual Studio for MAC on my iMac machine over the weekend, and start to create Xamarin Forms projects. I need to install XCode, which includes iOS SDKs, from Apple Store. After rebooting the machine, now a list of iPhone’s appear in the Simulators drop down, where the default one is iPhone 11 iOS 13.3. Then I can hit hit Run to run the app in the iPhone simulator. Quite cool. The IDE look good, but the build is a little slow, it takes over a minute to build my simple Xamarin Forms app.

It seems that we cannot deploy the app to an iPhone device, unless spending $99 on a developer license.

It seems that we cannot run iOS simulator on Windows, which means if we develop Xamarin for iOS, we need to have a paired mac machine, so we can run the app remotely on the iOS simulator on that Mac machine.

What is the difference between simulate and emulate?
> The iOS simulators mimic iOS and run the required application inside it, by sitting on top of the computer's Operating System. Simulators unlike emulators, do not mimic hardware. Thus one cannot investigate certain functionalities like battery usage, cellular interrupts, etc. while using simulators for testing.