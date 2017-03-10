# Deferred Deep Linking

## Objective
Your deep links open your app and navigate to a specific page within your app.  But what if a user clicks on your deep link but they don't have your app installed?  With a deferred deep link, you combine the power of an acquisition link and a deep link into one.  If the user already has your app installed, it works similar to a regular deep link.  Otherwise, they will be directed to install your app from the App Store.  If they launch the app after an install, the deep link will still trigger - taking them to the specific page in your app.

## Pre-requisites
For this lab, you will need to have completed the labs on [Acquisition Links](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Creating-an-Acquisition-Link-in-Adobe-Mobile-Services) and [Deep Links](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Creating-Deep-Links-in-Adobe-Mobile-Services).  

## Implementation steps
### Create a deferred deep link in the Adobe Mobile Services UI
1. Navigate to Acquisition > Marketing Link Builder.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/Shared/navMarketingLinkBuilder.png" width="400" />

2. Click the _Create New_ button.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/Shared/linksCreateNew.png" width="400" />

3. Enter a _Marketing Link Name_ and a _Unique Tracking Code_.  If necessary, select a _Fallback URL_.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/Shared/editLinkRequiredFields.png" width="400" />

4. Hit the _Next_ Button at the bottom of the page.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/Shared/editLinkNext.png" width="400" />

5. Click the box on the far right to add a Destination.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/Shared/destChooseType.png" width="400" />

6. On the Choose a Destination Type dialog, select App Store.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/DeferredDeepLinking/destTypeAppStore.png" width="400" />

7. Select your iOS app on the Choose An App Store dialog.  Check the box to enable deferred deep linking.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/DeferredDeepLinking/destChooseApp.png" width="400" />

8. Hit the Next button.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/Shared/editLinkNext.png" width="400" />

9. You should have a Deep Link already created for the Secret Lounge from the [Creating Deep Links in Adobe Mobile Services](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Creating-Deep-Links-in-Adobe-Mobile-Services) exercise.  Select your Secret Lounge deep link and hit the Save button.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/DeferredDeepLinking/destSelectDeepLink.png" width="400" />

10. Save your Marketing Link by hitting the Save button at the top of the page.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/Shared/destSaveLink.png" width="400" />

11. Click the Copy link under the Link column for your Deferred Deep Link you just made.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/Shared/linksCopy.png" width="400" />

12. Hit the Copy Link button to save the link to your clipboard.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/DeferredDeepLinking/copyLink.png" width="400" />

### Handle an install with a deferred deep link in the sample app
1. Navigate to AppDelegate.m.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/Shared/navAppDelegate.png" width="400" />

2. We have already registered for the AdobeDataCallback in the [Accessing Acquisition Data in your App](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Accessing-Acquisition-Data-in-your-App) lab.  Add the following block of code to handle Deep Link data:  

        else if (event == ADBMobileDataEventDeepLink) {
            [self application:application openURL:adobeData[ADBConfigKeyCallbackDeepLink] options:launchOptions];
        }
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/DeferredDeepLinking/snippetHandleDeferredDeepLink.png" width="400" />  

3. On the iOS simulator, delete the SummitMobileLab app.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/Shared/deleteApp.png" width="400" />

4. Open Safari in the simulator and paste in the deferred deep link.  You will get a message in Safari indicating that the Simulator cannot open the App Store.  You can ignore this message.  If you click on this link on a device, it will redirect to your app in the App Store.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/DeferredDeepLinking/safariPasteLink.png" width="400" />

5. In Xcode, run the app.  This will install the app on your Simulator.  Because there was a deferred deep link attached to your acquisition link, your first launch will open directly to the "Select a Destination..." page with the Secret Lounge location selected.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/Shared/runButton.png" width="400" />

## Next steps
On to [Task 2](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Task-2)