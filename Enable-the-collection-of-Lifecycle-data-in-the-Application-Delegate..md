
## Objective
In this section, we will use the SummitMobileLab application and add code for the SDK to collectLifeCycleData.

## Setup
1. In the "aml-summit-lab" you just downloaded, open SummitMobileLab.xcodeproj
     * <img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/Proj/proj-folder.jpg" width="400" />

2. Navigate to AppDelegate.m located within the SummitMobileLab folder in Xcode.
     * <img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/Proj/app-delegate.jpg" width="400" />

## Implementation Steps
3. Import the ADBMobile.h header file.
   * Go to line #18.
    * Uncomment the line "#import "ADBMobile.h" by deleting "//". It should look as follows:

```Objective-C
#import "ADBMobile.h"
```

4. Enable lifecycle metrics and enable debug logging
   * Go to line #52 and delete "/*".
   * Go to line #64 and delete "*/".
   * It should look as follows:

```Objective-C
- (BOOL) application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    
    /*
        //Register for  alert/ badge/ sound types notitifcations.
     
        if ([application respondsToSelector:@selector(registerUserNotificationSettings:)]) {
            UIUserNotificationType types = UIUserNotificationTypeAlert | UIUserNotificationTypeBadge | UIUserNotificationTypeSound;
            UIUserNotificationSettings *settings = [UIUserNotificationSettings settingsForTypes:types categories:nil];
            [application registerUserNotificationSettings:settings];
            [application registerForRemoteNotifications];
        }
     
        [application registerForRemoteNotifications];
    */
    
    
        // [in app message] Enable the collection of Lifecycle data.
        // 1. turn debug logging on so we can see activity in the Xcode console
        // 2. collect lifecycle data with additional data reporting the year
        
        [ADBMobile setDebugLogging:YES];
        [ADBMobile collectLifecycleDataWithAdditionalData:@{@"summit.year":@"2017"}];
        NSDictionary *contextData = @{@"testName":@"Summit Lab 2017", @"testMessage":@"AMS postbacks are sweet!"};
        [ADBMobile trackAction:@"demo-postbacks" data:contextData];
        
        // initialize our fake data for the app
        [self loadDestinations];
        [self loadTransportationModes];
    
    return YES;
}
```

## Next Steps

>NEXT: [Add custom tracking of States, Actions, and Locations](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3881%5D-Add-custom-tracking-of-States,-Actions,-and-Locations.)

>PREVIOUS: [Homepage](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3881%5D-Home) 