### Steps

1.) Open AppDelegate.m

2.) Define color constants
``` Objective-c
#define RED_COLOR  [UIColor colorWithRed: 1 green: 0 blue: 0 alpha: 1.0]
#define BLUE_COLOR  [UIColor colorWithRed: 0 green: 0 blue: 1 alpha: 1.0]
#define GREEN_COLOR  [UIColor colorWithRed: 0 green: 1 blue: 0 alpha: 1.0]
#define YELLOW_COLOR  [UIColor colorWithRed: 1 green: 1 blue: 0 alpha: 1.0]
#define TEXT_COLOR_NAMES @{@"blue":BLUE_COLOR, @"green":GREEN_COLOR, @"red": RED_COLOR, @"yellow": YELLOW_COLOR};
```

3.) Add the following code snippets:

3.a) Define a function that extracts the color from the dictionary, and sets it on the text fields in ProfileViewController.
``` Objective-c
- (void)customizeUsingPushData:(NSDictionary *)data{
    NSString *customColorString = [data objectForKey:@"color"];
    
    if (customColorString != nil && customColorString.length > 0){
        UIViewController *mainViewController = self.window.rootViewController;
        if ([mainViewController isKindOfClass:[ProfileViewController class]]){
            ProfileViewController *profileViewController = (ProfileViewController *)mainViewController;
            
            NSDictionary *allColors = TEXT_COLOR_NAMES;
            UIColor *customColor = allColors[customColorString];
            if (customColor != nil){
                profileViewController.txtName.textColor = customColor;
                profileViewController.txtCreditCard.textColor = customColor;
            }
        }
    }
}
```

2b) Call this function everytime we receive the push notification callback from the OS:

``` Objective-c
- (void)application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo {
	// only send the hit if the app is not active
	if (application.applicationState != UIApplicationStateActive) {
		/* Adobe Analytics
		 *
		 * 1. when the user opens your app by clicking through your push message, report it to the Adobe SDK
		 */
		[ADBMobile trackPushMessageClickThrough:userInfo];
                [self customizeUsingPushData:userInfo];
	}
}
```

``` Objective-c
// app target >= iOS 7
- (void)application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo
	fetchCompletionHandler:(void (^)(UIBackgroundFetchResult))completionHandler {
	// only send the hit if the app is not active
	if (application.applicationState != UIApplicationStateActive) {
		/* Adobe Analytics
		 *
		 * 1. when the user opens your app by clicking through your push message, report it to the Adobe SDK
		 */
		[ADBMobile trackPushMessageClickThrough:userInfo];
        [self customizeUsingPushData:userInfo];
	}
	completionHandler(UIBackgroundFetchResultNoData);
}
```


### Next Steps
[Configure custom payload in Push Message](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3881%5D-Configure-custom-payload-in-push-message)