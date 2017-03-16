
## Objective
In this section, we will use the SummitMobileLab application and add code for the SDK to collectLifeCycleData.

## Setup
1. In the "aml-summit-lab" you just downloaded, open SummitMobileLab.xcodeproj
     * <img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/Proj/proj-folder.jpg" width="400" />

2. Navigate to AppDelegate.m located within the SummitMobileLab folder in Xcode.
     * <img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/Proj/app-delegate.jpg" width="400" />

## Implementation Steps
3. Import the ADBMobile.h header file (~line 17)
```Objective-C
#import "AppDelegate.h"
#import "TransportationMode.h"
#import "Destination.h"
#import "ADBMobile.h"
```

4. Enable lifecycle metrics and enable debug logging (~line 34)

```Objective-C
- (BOOL) application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
	/* Adobe Analytics
	 *
	 * 1. turn debug logging on so we can see activity in the Xcode console
	 * 2. collect lifecycle data with additional data reporting the year
	 */
	[ADBMobile setDebugLogging:YES];
	[ADBMobile collectLifecycleDataWithAdditionalData:@{@"summit.year":@"2017"}];
	
	// initialize our fake data for the app
    [self loadDestinations];
    [self loadTransportationModes];
    
    return YES;
}
```

## Next Steps
Go back to [Homepage](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3881%5D-Home)

OR

Continue to [Add custom tracking of States, Actions, and Locations](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3881%5D-Add-custom-tracking-of-States,-Actions,-and-Locations.)