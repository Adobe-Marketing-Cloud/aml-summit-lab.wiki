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
   * Click on the link to the apple push certificate we've already created for the lab app: [LINK](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/other-files/Certificates.p12)
   
   * Right click the Download button and click "Save Link As" to download the "Certificates.p12" file.

   ![](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/right-click-cert.jpg)
   
   * If prompted for password, click "OK". There is no password required.
   
   ![](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/cert-password.jpg)
   
   * Save the "Certificates.p12" file on your desktop.   
   
   * Go back to the UI to "Push Services" section under "Manage App Setttings".
   
   ![](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/push-cert-empty-form.jpg)
   
   * Drag the certificate file you just downloaded to the Private Key section.    
   
   ![](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/push-cert-drag-drop.jpg)
   
   * Click the "Save" button right below the form and you should see the following:
   
   ![](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/push-cert-save-post-drag.jpg)
   
   * And then,
   
   ![](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/push-cert-post-save.jpg)
   
   * Finally, click "Save" on the top.
   
   ![](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/push-cert-final-save.jpg)
   
   * If everything goes well, you should see a note at the bottom that says
   `Development (Sandbox) Apple Push Notification service is configured.`

* You can do the same for google API key as well, but we will not be using that in this demo.

## Next steps
>NEXT: [Update-the-app-to-enable-push-messaging](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/Update-the-app-to-enable-push-messaging)

>PREVIOUS:[HomePage](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3881%5D-Home)