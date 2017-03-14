## Update the app to trigger postback.

```Objective-C
- (BOOL) application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
[ADBMobile setDebugLogging:YES];
[ADBMobile collectLifecycleDataWithAdditionalData:@{@"summit.year":@"2017"}];
[ADBMobile trackAction:@"test-postbacks" data:nil];
	
...
...
    
    return YES;
}
```

## Next steps
On to [Verify-the-postback-url](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3881%5D-Verify-the-postback-url)
