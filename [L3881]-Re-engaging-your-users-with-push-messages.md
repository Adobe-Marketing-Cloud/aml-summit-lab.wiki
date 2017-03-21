## Overview
In this exercise, you will:
* Configure your app to enable push messaging.
* Create and send a custom push message.

## Setup
* Select your app from the top left dropdown and then click on Manage App Settings in the top left of the menu.

![](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/manage-apps.jpg)

* Scroll all the way down to "Visitor ID Service" section. 
* Enable the Visitor ID Service for your app. This is done simply by:
   * Logging in with your Adobe ID to Mobile Services and, 
   * Selecting your Marketing Cloud Organization (For the lab walkthrough, we have already done this for you on the app.)


![](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/enable-visitor-service.jpg)

* Based on which App Store your app is in, you need to upload the certificates or API keys for each App Store to allow Mobile Services to send push messages to your app on your behalf. 

* For this demo, please upload the cert as follows:
  * Right click and click "Save Link As.." on the link: [CERT](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/raw/wiki-images/other-files/no-password-Certificates.p12)
   * Click "OK" when prompted for password. There is no password required.
   * Save the "no-password-Certificates.p12" file on your desktop.   
   * Go back to the UI and drag the certificate file you just downloaded to the Private Key section.
   * Click Save and after it is done saving, you should see this confirmation: 

![](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/uploadCert-apple.png)

* You can do the same for google API key as well, but we will not be using that in this demo.

## Next steps
>NEXT: [Update-the-app-to-enable-push-messaging](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/Update-the-app-to-enable-push-messaging)

>PREVIOUS:[HomePage](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3881%5D-Home)