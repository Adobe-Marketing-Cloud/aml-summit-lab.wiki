# Introduction to Universal Links

## Objective
Learn how to optimize your users' experience between your mobile website and your app by using Universal Links.  

## Pre-requisites
In order to configure and test Universal Links in Adobe Mobile Services, you need to have access to a paid Apple Developer account.  Due to this limitations, we are forced to limit the scope of this lab.  We will show how to create Universal Links in the Adobe Mobile Services UI, and speak at a high-level to the setup required for using Universal Links in your app.  

## Why use Universal Links?
Universal Links can provide many useful benefits (list provided by [documentation](https://developer.apple.com/library/content/documentation/General/Conceptual/AppSearch/UniversalLinks.html) from Apple's website):

1. Unique. Unlike custom URL schemes, universal links can’t be claimed by other apps, because they use standard HTTP or HTTPS links to your website.  

2. Secure. When users install your app, iOS checks a file that you’ve uploaded to your web server to make sure that your website allows your app to open URLs on its behalf. Only you can create and upload this file, so the association of your website with your app is secure.  

3. Flexible. Universal links work even when your app is not installed. When your app isn’t installed, tapping a link to your website opens the content in Safari, as users expect.  

4. Simple. One URL works for both your website and your app.  

5. Private. Other apps can communicate with your app without needing to know whether your app is installed.  

Within the Adobe Mobile ecosystem, Universal Links provide an alternative to using interstitials.  Rather than requiring your users to decide whether they want to open a link in your app or go to your website, you now get to make the decision for them. 

## Implementation steps
### Creating a Universal Link in Adobe Mobile Services
1. Navigate to the Manage App Settings page.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/IntroductionToUniversalLinks/navManageAppSettings.png" width="300" />

2. In the App Store Apps section, verify you have an App Store App linked.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/IntroductionToUniversalLinks/settingsAppLinked.png" width="300" />

3. Scroll down to the Universal Links and App Links Options section.  Make sure _Universal Links (iOS)_ is selected.  Select your linked app from step 2, and enter in a fake App ID.  

        198DA3713B.com.fakeCompany.fakeAppName
  * Note - this App ID is unique per Apple Development Team and App.  It is a combination of your Apple Developer Account Team ID and your app's Bundle ID.  You can learn more your App ID by clicking the _What's my app id?_ link in Mobile Services.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/IntroductionToUniversalLinks/settingsUniversalLinks.png" width="500" />


4. Hit the _Save_ or _Update_ button (this will be different depending on whether or not an _App ID_ for Universal Links already exists).

5. Navigate to Acquisition -> Marketing Link Builder.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/IntroductionToUniversalLinks/navMarketingLinkBuilder.png" width="300" />

6. Click the _Create New_ button.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/IntroductionToUniversalLinks/linksCreateNew.png" width="200" />

7. Enter in values for the Marketing Link Name and Unique Tracking Code fields.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/IntroductionToUniversalLinks/editLinkRequiredFields.png" width="400" />

8. Ensure that under the _Marketing Link Options_ section, _Use Universal Links or App Links_ is selected.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/IntroductionToUniversalLinks/editLinkUseUniversalLinks.png" width="400" />

9. Click the _Next_ button at the bottom of the page.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/IntroductionToUniversalLinks/editLinkNext.png" width="200" />

10. Click the Square on the far right of the screen to _Choose a Destination Type_.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/IntroductionToUniversalLinks/destChooseType.png" width="800" />

11. Select _Web Link_.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/IntroductionToUniversalLinks/destWebLink.png" width="400" />

12. Choose your existing _Web Link_ from the list and hit the _Save_ button.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/IntroductionToUniversalLinks/destChooseWebLink.png" width="400" />

13. Hit the _Save_ button to finish creating your Universal Link.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/IntroductionToUniversalLinks/destSaveLink.png" width="200" />

14. On the Marketing Links page, find the row for the new Universal Link you just created.  Click _Copy_ under the _Link_ column.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/IntroductionToUniversalLinks/linksCopy.png" width="800" />

15. Click the _Copy Link_ button.  The resulting URL will have a prefix that looks similar to this: `https://58a4c3f69375ff58dc59dcfd.c00.adobe.com/`.  This is a special endpoint that we will need to use later when configuring our app to handle Universal Links.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/IntroductionToUniversalLinks/linksUrl.png" width="500" />

16. Open a new tab in your Chrome browser, and paste the link.  Hit enter.  Because your computer does not have this app installed, you will be taken to the Web Link.  

If you had an app in the App Store that matched the AppID we used in step 3 above (`198DA3713B.com.fakeCompany.fakeAppName`), clicking on this link from a mobile device would have a different outcome.  If the device has your app installed, the link will open your app.  If the device does not have your app installed, the link will open the Web Link, similar to the experience you saw in the Chrome browser on your computer.

* Optional - When creating your Universal Link in Adobe Mobile Services, you have the option of adding in a _Custom Path_.  If you want to provide deep link functionality, navigating users who click on this link to a specific page in your app, you can provide a _Custom Path_.  Handling _Custom Paths_ and making app navigation decisions requires configuration in your iOS app.  

### Enabling your iOS app for Universal Links
The following part of this lab exercise requires a paid Apple Developer account which is unavailable on the lab machines.  The following steps are shown for informational purposes only, and need not be completed by lab attendees.

1. In Xcode, select the _SummitMobileLab_ project.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/IntroductionToUniversalLinks/navProj.png" width="400" />

2. Select the _SummitMobileLab_ target.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/IntroductionToUniversalLinks/navTarget.png" width="300" />

3. Select the _Capabilities_ tab.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/IntroductionToUniversalLinks/navCapabilities.png" width="400" />

4. Scroll down to _Associated Domains_ and toggle it on.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/IntroductionToUniversalLinks/navAssociatedDomains.png" width="800" />

5. Add an entry in the _Domains_ list for our Universal link prefix we made in the Mobile Services UI.  
<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3882/wiki-images/L3882/IntroductionToUniversalLinks/appDomains.png" width="800" />

## Related Documentation
Learn more about [Tracking Deep Links](https://marketing.adobe.com/resources/help/en_US/mobile/ios/tracking-deep-links.html) in the Adobe SDK or more about Universal Links in [Apple's documentation on Universal Links](https://developer.apple.com/library/content/documentation/General/Conceptual/AppSearch/UniversalLinks.html).

## Next steps
[App-to-App Acquisition](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-App-to-App-Acquisition)