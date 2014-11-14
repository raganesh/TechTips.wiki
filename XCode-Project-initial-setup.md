Starting iOS 8+, the app startup screen resource is an XIB. It was an image for earlier iOS versions.

So when new project in Xcode 6+ and then the Deployment Target is set as iOS 7.1, it causes issues such as black bars appearing in iPhone 5 running iOS 7.1

Based on the advice from [this StackOverflow response](http://stackoverflow.com/questions/18913105/black-bars-showing-when-running-app-on-ios-7-4-inch-retina-display/18913189#18913189), do the following:

1. Under project settings, "General" tab, ensure an "Launch Images Source" asset is specified. Irrespective of whether an actual launch image is referenced in that asset or not, the issue will be addressed.

1. In the View Controllers, set the autoResizing mask of Views in the viewDidLoad method:

        override func viewDidLoad() {
        
            super.viewDidLoad()
            title = "Settings"
            tableView.autoresizingMask = .FlexibleHeight | .FlexibleWidth
        
        }

Locating simulator data (Xcode 6):

1. Working directory for simulator is ~/Library/Developer/CoreSimulator/Devices. Sort content by "Date Modified" to get last simulator used.
1. Within the simulator, Application data can be found at data/Containers/Data/Application/ and Application binaries at data/Containers/Bundle/Application/