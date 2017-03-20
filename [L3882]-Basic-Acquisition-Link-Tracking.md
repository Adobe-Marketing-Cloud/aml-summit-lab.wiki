# Basic Acquisition Link Tracking

## Objective
In this exercise, we will learn about the minimum SDK requirements to enable acquisition link tracking.  We will then demonstrate an app install using the click-through of an acquisition link, and show the resulting data.

## Pre-requisites
We will be using the Sample app for this lab exercise.  If you need help, please see the [Download the Sample App section of the Getting started page](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Getting-Started).

For this exercise, it is helpful to have a good understanding of how Marketing Links work. To learn more about Marketing Links, complete the [lab exercise on creating an acquisition link in Adobe Mobile Services](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Creating-an-Acquisition-Link-in-Adobe-Mobile-Services).

## Implementation steps
### Enable Acquisition Tracking in the SDK
To speed things up in the lab, we have already done most of the steps required to enable acquisition in the sample app.  We only need to complete the final step (step 4) in this section, but the rest are being provided to illustrate the minimum requirements to enable Acquisition tracking in the Adobe SDK.  

1. Open SummitMobileLab -> AdobeMobileLibrary -> ADBMobileConfig.json
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/BasicAcquisitionLinkTracking/navigation.png" width="400" />

2. Make sure your config file has a `server` endpoint and `appid` for the app you created in Adobe Mobile Services.  
  <img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/BasicAcquisitionLinkTracking/acquisitionConfig.png" width="600" />

3. In your config file, make sure the value of `referrerTimeout` is greater than 0.  We recommend using 5.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/BasicAcquisitionLinkTracking/referrerConfig.png" width="400" />  

4. In order for our fingerprinter server to accurately attribute our test installs, we need each sample app to use its own `appid`.  To get your `appid`, [go to this page](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Lab-App-Acquisition-AppId-Values) and copy the value for your app.  Then, paste it in for the `appid` value shown in step 2 above.

### Simulate an install based on an Acquisition click-through
1. In order to simulate an "Install", we have to make sure the app is not already on the target device.  Delete the SummitMobileLab application from your iOS Simulator by clicking and holding on the icon, then hitting the "X" in the upper left-hand corner of the icon when it appears.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/Shared/deleteApp.png" width="300" />

2. Launch Safari in your iOS Simulator.

3. Switch over to TextEdit to copy the URL you created in the [Creating an Acquisition Link in Adobe Mobile Services](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Creating-an-Acquisition-Link-in-Adobe-Mobile-Services) exercise.  Paste it into Safari and hit enter.  Your link should look something like this:

        https://c00.adobe.com/v3/799752ef587558a90ba136ab1766b226f0fd535a35124c3def885dc560ab931e/start?a_dl=58b85f818c07717805f435cf

  * Clicking an acquisition link will first take you to an Adobe server.  You will then be auto-redirected to the destination we set up in Adobe Mobile Services.  
  * **Note** - If this acquisition link is configured to take the user to the Apple App Store, Safari will give you a message saying the address is invalid.  This is due to the fact that there is no "App Store" on the iOS Simulator.  You can safely ignore this message.
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/BasicAcquisitionLinkTracking/safariError.png" width="300" />

4. In Xcode, Run the app.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/Shared/runButton.png" width="400" />

5. Verify that your lifecycle hit contains acquisition data in the console log.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/BasicAcquisitionLinkTracking/lifecycleWithAcquisitionData.png" width="800" />

## Related documentation
Read more about Mobile App Acquisition [in the iOS SDK documentation](https://marketing.adobe.com/resources/help/en_US/mobile/ios/acquisition.html).

## Next steps
Now that we've acquired some users, let's learn how to link your users into specific pages or features of your app in the [Creating Deep Links in Adobe Mobile Services](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Creating-Deep-Links-in-Adobe-Mobile-Services) exercise.  

Alternatively, learn how to leverage the acquisition data you've collected to make business decisions in your app in the [Accessing Acquisition Data in your App](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Accessing-Acquisition-Data-in-your-App) exercise.