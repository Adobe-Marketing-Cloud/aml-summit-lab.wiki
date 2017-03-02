# Basic Acquisition Link Tracking

## Objective
In this exercise, we will learn about the minimum SDK requirements to enable acquisition link tracking.  We will then demonstrate an app install using the click-through of an acquisition link, and show the resulting data.

## Pre-requisites
We will be using the Sample app for this lab exercise.  If you need help, please see the [Download the Sample App section of the Getting started page](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Getting-Started).

For this exercise, it is helpful to have a good understanding of how Marketing Links work. To learn more about Marketing Links, complete the [lab exercise on creating an acquisition link in Adobe Mobile Services](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Creating-an-Acquisition-Link-in-Adobe-Mobile-Services).

## Implementation steps
1. Register for the AdobeDataCallback in the SDK

        [ADBMobile registerAdobeDataCallback:^(ADBMobileDataEvent event, NSDictionary * _Nullable adobeData) {
		
	}];

2. Check the ADBMobileDataEvent to make sure it is an ADBMobileDataEventAcquisitionLaunch.  If it is, set our acquisitionData variable for use later.

        if (event == ADBMobileDataEventAcquisitionLaunch) {
		_acquisitionData = adobeData;	
        }

3. 

## Related documentation
Read more about Mobile App Acquisition [in the iOS SDK documentation](https://marketing.adobe.com/resources/help/en_US/mobile/ios/acquisition.html).

## Next steps
[Accessing Acquisition Data in your App](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Accessing-Acquisition-Data-in-your-App)