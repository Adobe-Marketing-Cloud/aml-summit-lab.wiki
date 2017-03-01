* In the "aml-summit-lab" you just downloaded, open SummitMobileLab.xcodeproj

![] (https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3881/wiki-images/proj-folder.jpg)

* Navigate to AppDelegate.m located within the SummitMobileLab2016 folder in Xcode.

![] (https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3881/wiki-images/app-delegate.jpg)

* Snippet #1 – Import the ADBMobile.h header file (~line 17)
```Objective-C
#import "AppDelegate.h"
#import "TransportationMode.h"
#import "Destination.h"
#import "ADBMobile.h"
```

* Snippet #2 – Enable lifecycle metrics and enable debug logging (~line 34)

```Objective-C
- (BOOL) application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
	/* Adobe Analytics
	 *
	 * 1. turn debug logging on so we can see activity in the Xcode console
	 * 2. collect lifecycle data with additional data reporting the year
	 */
	[ADBMobile setDebugLogging:YES];
	[ADBMobile collectLifecycleDataWithAdditionalData:@{@"summit.year":@"2016"}];
	
	// initialize our fake data for the app
    [self loadDestinations];
    [self loadTransportationModes];
    
    return YES;
}
```



## Next Steps
On to [Add custom tracking of States, Actions, and Locations](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3881%5D-Add-custom-tracking-of-States,-Actions,-and-Locations.)