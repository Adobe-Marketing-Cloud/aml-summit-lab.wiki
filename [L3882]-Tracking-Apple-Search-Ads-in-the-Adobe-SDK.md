# Tracking Apple Search Ads in the Adobe SDK

## Objective
So you're thinking about buying some Apple Search Ads, but you're reluctant because you don't want your acquisition data fragmented.  Worry not!  With a very simple integration, the Adobe SDK can collect your Apple Search Ad data, and convert it into data that will report the same way as the Adobe Marketing Links you know and love.

## Pre-requisites
We will be using the Sample app for this lab exercise.  If you need help, please see the [Download the Sample App section of the Getting started page](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Getting-Started).

While not required, a basic understanding of [Apple Search Ads](http://searchads.apple.com/) will be helpful in understanding this lab exercise.

## Implementation steps
1. Click on the _SummitMobileLab_ project.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/TrackingAppleSearchAds/navProj.png" width="400" />

2. Select the _SummitMobileLab_ Target.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/TrackingAppleSearchAds/navTarget.png" width="300" />

3. Click the _General_ tab.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/TrackingAppleSearchAds/navGeneral.png" width="400" />

4. Click the + button in the section titled _Linked Frameworks and Libraries_.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/TrackingAppleSearchAds/navFrameworksAndLibs.png" width="600" />

5. Select _iAd.framework_ and hit the _Add_ button.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/TrackingAppleSearchAds/iAdFramework.png" width="400" />

6. Delete the _SummitMobileLab_ app from your iOS Simulator.
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/Shared/deleteApp.png" width="300" />

7. Run the app.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/Shared/runButton.png" width="400" />

8. Verify in the console log in Xcode that your app has received Apple Search Ad attribution data.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/TrackingAppleSearchAds/console.png" width="800" />

**Note** - Apple Search Ad data is available to you programmatically via `ADBMobileDataEventAcquisitionLaunch` and `ADBMobileDataEventAcquisitionInstall` events.  For more information about getting access to your acquisition data at runtime, see the lab exercise on [Accessing Acquisition Data in your App](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Accessing-Acquisition-Data-in-your-App).

## Reporting on Apple Search Ad data
On an app install, the SDK will check for the value `"iad-attribution" = true;` in the API response from iOS.  If this line exists, all of the `iad-*` properties and values will be automatically included on the lifecycle install hit.

In addition, we will map the following `iad` values into our normal acquisition context data fields (which will make them available in our standard reporting):

  * `iad-campaign-id` == maps to == `a.referrer.campaign.trackingcode`
  * `iad-campaign-name` == maps to == `a.referrer.campaign.name`
  * `iad-adgroup-id` == maps to == `a.referrer.campaign.content`
  * `iad-keyword` == maps to == `a.referrer.campaign.term`  

## Related Documentation
For more information on Apple Search Ads, [see their website](http://searchads.apple.com/).  
For more information on Apple Search Ad integration in the Mobile SDK, [please see the documentation](https://marketing.adobe.com/resources/help/en_US/mobile/ios/c_apple-search-ads.html).

## Next steps
On to [Task 2](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Task-2)