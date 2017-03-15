### Steps

1.) Open AppDelegate.m

2.) Add the following code snippets:

2.a) Define a function that extracts the color from the dictionary, and sets it on the text fields in ProfileViewController.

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