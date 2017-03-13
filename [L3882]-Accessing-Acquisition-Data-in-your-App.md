# Accessing Acquisition Data in your App

## Objective
You have successfully implemented acquisition tracking, but now you need to get access to acquisition data for decisions made later in the app.  In this lab exercise you will learn how to get access to your users' acquisition data at runtime.  This will enable you to make business decisions within your app based on their acquisition source, campaign, or other custom data.

## Pre-requisites
We will be using the Sample app for this lab exercise.  If you need help, please see the [Download the Sample App section of the Getting started page](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Getting-Started).

For this exercise, you need to have completed the [Basic Acquisition Link Tracking](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Basic-Acquisition-Link-Tracking) lab exercise.

## Implementation steps
### Save the data to a variable in your app
1. Navigate to _AppDelegate.m_  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/Shared/navAppDelegate.png" width="300" />

2. In the `application:didFinishLaunchingWithOptions:` method, add code to register for AdobeDataCallback events in the SDK.

        [ADBMobile registerAdobeDataCallback:^(ADBMobileDataEvent event, NSDictionary * _Nullable adobeData) {

        }];
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/AccessingAcquisitionDataInApp/snippetRegister.png" width="800" />

3. Inside of the callback, check the `ADBMobileDataEvent` to make sure it is an `ADBMobileDataEventAcquisitionLaunch`. If it is, set our `acquisitionData` variable for use later.

        if (event == ADBMobileDataEventAcquisitionLaunch) {
            _acquisitionData = adobeData;   
        }
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/AccessingAcquisitionDataInApp/snippetGetAcqData.png" width="800" />

### Use acquisition data to target a specific audience
1. Navigate to _TipDriverViewController.m_  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/AccessingAcquisitionDataInApp/navTipDriver.png" width="300" />

2. Let's show a coupon for a free drink to users acquired from our acquisition campaign.  In the `viewWillAppear:` method, modify the `trackState:data:` call to include the destination and acquisition source in contextData.

        NSDictionary *contextData = @{
            @"trip.destination":_user.trip.destination.name,
            @"acquisitionCampaign":[[AppDelegate acquisitionData] objectForKey:@"a.referrer.campaign.name"]
        };
        [ADBMobile trackState:@"Tip Driver" data:contextData];  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/AccessingAcquisitionDataInApp/acqContextData.png" width="800" />

3. Run the app.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/Shared/runButton.png" width="300" />

4. Click through the app and travel to the bar.  Enjoy your free drink!
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/AccessingAcquisitionDataInApp/freeDrink.png" width="300" />

## Next steps
[Tracking Apple Search Ads in the Adobe SDK](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Tracking-Apple-Search-Ads-in-the-Adobe-SDK)