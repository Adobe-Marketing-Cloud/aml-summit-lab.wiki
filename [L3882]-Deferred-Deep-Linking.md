# Deferred Deep Linking

## Objective
Your deep links open your app and navigate to a specific page within your app.  But what if a user clicks on your deep link but they don't have your app installed?  With a deferred deep link, you combine the power of an acquisition link and a deep link into one.  If the user already has your app installed, it works similar to a regular deep link.  Otherwise, they will be directed to install your app from the App Store.  If they launch the app after an install, the deep link will still trigger - taking them to the specific page in your app.

## Pre-requisites
For this lab, it is helpful to have a basic understanding of [Acquisition Links](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Creating-an-Acquisition-Link-in-Adobe-Mobile-Services) and [Deep Links](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Creating-Deep-Links-in-Adobe-Mobile-Services).  

## Implementation steps
### Create a deferred deep link in the Adobe Mobile Services UI
1. Navigate to Acquisition > Marketing Link Builder.  

2. Click the _Create New_ button.  

3. Enter a _Marketing Link Name_ and a _Unique Tracking Code_.  If necessary, select a _Fallback URL_.  

4. Hit the _Next_ Button at the bottom of the page.  

5. Click the box on the far right to add a Destination.  

6. On the Choose a Destination Type dialog, select App Store.  

7. Select your iOS app on the Choose An App Store dialog.  

8. Check the box to Enable deferred deep linking.  

9. Hit the Next button.  

10. If you have a Deep Link already created for the Secret Lounge from the [Creating Deep Links in Adobe Mobile Services](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Creating-Deep-Links-in-Adobe-Mobile-Services) exercise, skip to step 14.  If you have no deep links in your list, click New Deep Link.  

11. In the New Deep Link Destination dialog, create a title for your deep link, select the same app you selected in step 7 above, and enter in the custom scheme for our sample app.  
        com.adobe.summitlab://secretOffer

12. Select your Secret Lounge deep link and hit the Save button.  

13. Save your Marketing Link by hitting the Save button at the top of the page.  

14. Click the Copy link under the Link column for your Deferred Deep Link you just made.  

15. Hit the Copy Link button to save the link to your clipboard.

### Handle an install with a deferred deep link in the sample app
1. Navigate to AppDelegate.m.  

2. We need to register for the AdobeDataCallback.  If you've completed the [Accessing Acquisition Data in your App](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Accessing-Acquisition-Data-in-your-App) lab, this should already be in your code.  Add the following block of code to handle Deep Link data:  
        else if (event == ADBMobileDataEventDeepLink) {
            [self application:application openURL:adobeData[ADBConfigKeyCallbackDeepLink] options:launchOptions];
        }
If you haven't completed that lab, you'll have to register for the callback prior to adding your code:  
        /*
                Register for the Adobe Data Callback
         */
        [ADBMobile registerAdobeDataCallback:^(ADBMobileDataEvent event, NSDictionary * _Nullable adobeData) {
            if (event == ADBMobileDataEventAcquisitionLaunch) {
                _acquisitionData = adobeData;
            }
            else if (event == ADBMobileDataEventDeepLink) {
                [self application:application openURL:adobeData[ADBConfigKeyCallbackDeepLink] options:launchOptions];
            }
        }];

3. 

## Run It
Let them see their work in action.  This may include running something in the simulator, clicking on a deeplink to see the redirect work properly, or verifying a change in AMS.

## Next steps
On to [Task 2](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Task-2)