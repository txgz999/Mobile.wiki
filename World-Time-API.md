Test using http://worldtimeapi.org/ web service

##### Console Application Using .Net Core 3.1
Need to install the Newtonsoft.Json Nuget package:
```C#
        static async Task Main(string[] args)
        {
            Console.WriteLine("Hello World!");
            var list = await GetTimeZones();
            foreach (var item in list) Console.WriteLine(item);
            Console.ReadKey();
        }

        static async Task<List<string>> GetTimeZones()
        {
            using (HttpClient client = new HttpClient())
            {
                var data = await client.GetStringAsync("https://worldtimeapi.org/api/timezone");
                return JsonConvert.DeserializeObject<List<string>>(data);
            }
        }
```

##### Xamarin Forms
Need to install the Newtonsoft.Json Nuget package:

1) MainPage.xaml.cs
```C#
        public MainPage()
        {
            InitializeComponent();
            GetTimeZones();
        }

        async void GetTimeZones()
        {
            using (HttpClient client = new HttpClient())
            {
                var data = await client.GetStringAsync("https://worldtimeapi.org/api/timezone");
                MyListView.ItemsSource = JsonConvert.DeserializeObject<List<string>>(data);
            }
        }
```

2) MainPage.xaml
```xml
    <ListView x:Name="MyListView"></ListView>
```

Instead of setting the `ItemsSource` value in code, we can also set it through data binding.

1) MainPage.xaml.cs
```C#
        public ObservableCollection<string> Timezones;
        
        public MainPage()
        {
            InitializeComponent();
            Timezones = new ObservableCollection<string>();
            BindingContext = Timezones;
            GetTimeZones();
        }

        async void GetTimeZones()
        {
            using (HttpClient client = new HttpClient())
            {
                var data = await client.GetStringAsync("https://worldtimeapi.org/api/timezone");
                var list = JsonConvert.DeserializeObject<List<string>>(data);
                foreach (var item in list)
                {
                    Timezones.Add(item);
                }
            }
        }
```

2) MainPage.xaml
```xml
    <ListView ItemsSource="{Binding}"></ListView>
```

I tried to have the data source as a list of strings, but that did not work and the screen is empty. The key is to use `ObservableCollection`, see the explanation in https://docs.microsoft.com/en-us/xamarin/xamarin-forms/user-interface/listview/data-and-databinding. We need to do that when the source is loaded asynchronously.

When running the app in the Android emulator in office, I have to specify the proxy server address and user account, something like
```C#
ICredentials credentials = new NetworkCredential("myinternetusername", "myinternetpassword");
var handler = new HttpClientHandler
{
    Proxy = new WebProxy("http://myproxy.mycompany.com:8080", false, new string[] { }, credentials)
};
using (HttpClient client = new HttpClient(handler))
{
```
Fore details, see https://medium.com/@anna.domashych/httpclient-and-proxy-76835c784eab as well as https://stackoverflow.com/questions/42899353/proxy-credntials-for-httpclient-in-xamarin-android.
> Out of the box the System.Net.Http.HttpClient does not respect the system’s proxy setup

We can also set the proxy info inside the Android emulator: Settings -> Network & internet -> Mobile network -> Advanced -> Access Point Names. Click the + sign, then add an APN (say the APN name is OfficeNetwork), then from top-right corner of the vertical three dots sign, click Save.  Then make the newly added APN as the default one.

##### NativeScript Angular

1) shared/timezone/timezone.service.ts
```typescript
import { Injectable } from "@angular/core";
import { HttpClient, HttpHeaders, HttpResponse } from "@angular/common/http";
import { Observable, throwError } from "rxjs";
import { catchError, map, tap } from "rxjs/operators";

@Injectable()
export class TimezoneService {
    baseUrl = "https://worldtimeapi.org/api/timezone";

    constructor(private http: HttpClient) { }

    load() {
        return this.http.get(this.baseUrl).pipe(
            map((data: []) => {
                return data;
            }),
            catchError(this.handleErrors)
        );
    }

    handleErrors(error: Response) {
        console.log(JSON.stringify(error));
        return throwError(error);
    }
}
```

2) timezones/timezones.component.ts
```typescript
import { Component, OnInit } from "@angular/core";
import { TimezoneService } from "../shared/timezone/timezone.service";

@Component({
	selector: "Timezones",
	moduleId: module.id,
	templateUrl: "./timezones.component.html",
	styleUrls: ['./timezones.component.css'],
	providers: [TimezoneService]
})
export class TimezonesComponent implements OnInit {

	constructor(private timezoneService: TimezoneService) { }
	timezones: [];

	ngOnInit(): void {
		this.timezoneService.load()
			.subscribe((timezones: []) => {
				this.timezones = timezones;
			});
	}
}
```

3) timezones/timezones.component.html
```html
<ActionBar title="Timezones" class="action-bar">
</ActionBar>

<ScrollView>
    <RadListView [items]="timezones">
        <ng-template let-item="item">
            <Label [text]="item" class="p-15"></Label>
        </ng-template>
    </RadListView>
</ScrollView>
```

Similar to Xamarin Forms, I need to set proxy server in office machine using `tns proxy set`. For details, see https://docs.nativescript.org/tooling/docs-cli/general/proxy-set.
