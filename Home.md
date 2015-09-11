# **5 Step to Open Metro App from Another Metro App and tranfer parameter**

Hi,

I spend a lot of time to find solution Metro App (or window app) open from another Metro App in Win 8.1 and Window 10. I known at this time, MSDN have many update and support for this, But i hope it will be usefull for people who want this.

Step1:
Create 2 project in Window Store App (but I https://github.com/minhduc170385/MetroApp_Navigation/wiki/5-Step-to-Open-Metro-App-from-Another-Metro-App-and-tranfer-parameter/_edit#like to call Metro App).
* Navigation_AppSimple
* Navigation_AppSimple_2
![](http://i58.tinypic.com/242yjck.jpg)

Step 2:
Go to Package.appxmanifest and Edit like picture
* Choose Protocol and assign name is “simpleapp1”
![](http://i58.tinypic.com/2enlpjn.jpg)

Step3:
Deploy app and use "Run" to check app like this:
![](http://i62.tinypic.com/sm3kpc.jpg)

Step 4:
Add this code in the "App.xaml":
` {
            this.InitializeComponent();
            this.Suspending += OnSuspending;
            ArgValue = new ObservableCollection<string>();
        }
      
        public static ObservableCollection<string> ArgValue { get; set; }
        protected override void OnActivated(IActivatedEventArgs args)
        {
            //base.OnActivated(args);
            bool isOpenRed = false;

            if (args.Kind == ActivationKind.Protocol)
            {
                var _Args = args as ProtocolActivatedEventArgs;
                ArgValue.Add(_Args.Uri.ToString());
               

            }
            Frame _frame;
            Window.Current.Content = _frame = (Window.Current.Content as Frame) ?? new Frame();
            if (_frame.Content == null)
            {
                if (!_frame.Navigate(typeof(MainPage)))
                    throw new Exception("Fram cannot be load");
                Window.Current.Activate();
            }
            
            //_frame.Navigate(typeof(MainPage), "DDD");


            //   EnsureCreatedActived();
        }`

Step 5:
Implement this function:

`public static async void openNextApp(string app, string action, string content)
        {
            string temp = String.Format("{0}: {1}  {2}", app, action, content);            
            var _Uri = new Uri(temp);
            await Windows.System.Launcher.LaunchUriAsync(_Uri,
            new Windows.System.LauncherOptions
            {
                DesiredRemainingView = ViewSizePreference.UseNone
            });
        }`

Good luck