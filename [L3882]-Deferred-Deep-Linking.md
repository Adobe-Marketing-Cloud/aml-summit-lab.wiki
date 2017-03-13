# Deferred Deep Linking

## Objective
Your deep links open your app and navigate to a specific page within your app.  But what if a user clicks on your deep link but they don't have your app installed?  With a deferred deep link, you combine the power of an acquisition link and a deep link into one.  If the user already has your app installed, it works similar to a regular deep link.  Otherwise, they will be directed to install your app from the App Store.  If they launch the app after an install, the deep link will still trigger - taking them to the specific page in your app.

## Pre-requisites
For this lab, you will need to have completed the labs on [Acquisition Links](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Creating-an-Acquisition-Link-in-Adobe-Mobile-Services) and [Deep Links](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Creating-Deep-Links-in-Adobe-Mobile-Services).  

## Implementation steps
### Create a deferred deep link in the Adobe Mobile Services UI
1. Navigate to Acquisition > Marketing Link Builder.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/Shared/navMarketingLinkBuilder.png" width="300" />

2. Click the _Create New_ button.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/Shared/linksCreateNew.png" width="200" />

3. Enter a _Marketing Link Name_ and a _Unique Tracking Code_.  If necessary, select a _Fallback URL_.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/Shared/editLinkRequiredFields.png" width="500" />

4. Hit the _Next_ Button at the bottom of the page.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/Shared/editLinkNext.png" width="200" />

5. Click the box on the far right to add a Destination.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/Shared/destChooseType.png" width="800" />

6. On the _Choose a Destination Type_ dialog, click the _App Store_ button.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/DeferredDeepLinking/destTypeAppStore.png" width="500" />

7. Select your iOS app on the _Choose An App Store_ dialog.  Check the box to _Enable deferred deep linking_.  Hit the _Next_ button.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/DeferredDeepLinking/destChooseApp.png" width="500" />

8. You should have a Deep Link already created for the Secret Lounge from the [Creating Deep Links in Adobe Mobile Services](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Creating-Deep-Links-in-Adobe-Mobile-Services) exercise.  Select your Secret Lounge deep link and hit the _Save_ button.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/DeferredDeepLinking/destSelectDeepLink.png" width="500" />

9. Save your Marketing Link by hitting the _Save_ button at the top of the page.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/Shared/destSaveLink.png" width="300" />

10. Click the _Copy_ link under the _Link_ column for your Deferred Deep Link you just made.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/Shared/linksCopy.png" width="800" />

11. Hit the _Copy Link_ button to save the link to your clipboard.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/DeferredDeepLinking/copyLink.png" width="500" />

### Handle an install with a deferred deep link in the sample app
1. Navigate to _AppDelegate.m_.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/Shared/navAppDelegate.png" width="300" />

2. We have already registered for the _AdobeDataCallback_ in the [Accessing Acquisition Data in your App](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Accessing-Acquisition-Data-in-your-App) lab.  Add the following block of code to handle Deferred Deep Link data:  

        else if (event == ADBMobileDataEventDeepLink) {
            [self application:application openURL:adobeData[ADBConfigKeyCallbackDeepLink] options:launchOptions];
        }
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/DeferredDeepLinking/snippetHandleDeferredDeepLink.png" width="800" />  

3. On the iOS simulator, delete the _SummitMobileLab_ app.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/Shared/deleteApp.png" width="300" />

4. Open Safari in the simulator and paste in the deferred deep link.  You will get a message in Safari indicating that the Simulator cannot open the App Store.  You can ignore this message.  If you click on this link on a device, it will redirect to your app in the App Store.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/DeferredDeepLinking/safariPasteLink.png" width="400" />

5. In Xcode, run the app.  This will install the app on your Simulator.  Because there was a deferred deep link attached to your acquisition link, your first launch will open directly to the "Select a Destination..." page with the Secret Lounge location selected.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/Shared/runButton.png" width="500" />

## Related Documentation
Learn more about [tracking deferred deep links](https://marketing.adobe.com/resources/help/en_US/mobile/ios/tracking-deep-links.html) or [tracking third party deep links](https://marketing.adobe.com/resources/help/en_US/mobile/ios/c_tracking-3rd-party-deep-deferred-links.html).

## Next Steps
Learn how to manually or programmatically create deep links outside of the Mobile Services UI [in the next lab](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Manually-Creating-Marketing-Links).

