* Navigate to AppDelegate.m located within the SummitMobileLab2016 folder in Xcode.

![](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/Proj/app-delegate.jpg)

* Register for remote notifications (~line 40)
``` Objective-c

- (BOOL) application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    //[application registerForRemoteNotifications];

    if ([application respondsToSelector:@selector(registerUserNotificationSettings:)]) {
        UIUserNotificationType types = UIUserNotificationTypeAlert | UIUserNotificationTypeBadge | UIUserNotificationTypeSound;
        UIUserNotificationSettings *settings = [UIUserNotificationSettings settingsForTypes:types categories:nil];
        [application registerUserNotificationSettings:settings];
        [application registerForRemoteNotifications];
    }
    
    [application registerForRemoteNotifications];
    
...
...
}

```


* Collect the device’s push token (~line 68)
```Objective-c
- (void) application:(UIApplication *)application didRegisterForRemoteNotificationsWithDeviceToken:(NSData *)deviceToken {
	/* Adobe Analytics
	 *
	 * 1. pass the push token for this device to the Adobe SDK
	 */
	[ADBMobile setPushIdentifier:deviceToken];
}
``` 
* Snippet #7 – Report a click-through of the push message (~line 88, ~line 100)
```Objective-c
// app target < iOS 7
- (void)application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo {
	// only send the hit if the app is not active
	if (application.applicationState != UIApplicationStateActive) {
		/* Adobe Analytics
		 *
		 * 1. when the user opens your app by clicking through your push message, report it to the Adobe SDK
		 */
		[ADBMobile trackPushMessageClickThrough:userInfo];
	}
}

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
	}
	completionHandler(UIBackgroundFetchResultNoData);
}

```
* Snippet #8 – (optional) Update device’s push token to keep estimated audience more accurate
```Objective-c
- (void) application:(UIApplication *)application didFailToRegisterForRemoteNotificationsWithError:(NSError *)error {
	/* Adobe Analytics
	 *
	 * (optional)
	 * 1. set the push token to nil for this device (this helps keep the estimated audience more accurate)
	 */
	[ADBMobile setPushIdentifier:nil];
}
```


## Next steps
On to [Create a push message.](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/Creating-a-push-message)