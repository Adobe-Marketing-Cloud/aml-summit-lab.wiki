## Update the app to trigger postback.

* Go to AppDelegate.m
* Define a dictionary. Please note the keys MUST match and the values are custom defined by you so you can identify your message. 
  * "testName" : <YOUR_NAME>
  * "testMessage": <YOUR_MESSAGE>

You can refer to the example in the code snippet below:

```Objective-C
- (BOOL) application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
...
...
NSDictionary *contextData = @{@"testName":@"Summit Lab Demo", @"testMessage":@"AMS postbacks are sweet!"};
[ADBMobile trackAction:@"demo-postbacks" data:contextData];
	
...
...
    
    return YES;
}
```

## Next steps
On to [Verify-the-postback-url](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3881%5D-Verify-the-postback-url)
