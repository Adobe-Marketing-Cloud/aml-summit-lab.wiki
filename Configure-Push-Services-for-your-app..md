* Based on which App Store your app is in, you need to upload the certificates or API keys for each App Store to allow Mobile Services to send push messages to your app on your behalf. 
* This task will help you do that setup in the Mobile Services UI. In this example, we will set up Push Services for both Apple and Google.
* Select your app from the top left dropdown and then click on Manage App Settings in the top left of the menu.

![](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3881/wiki-images/manage-apps.jpg)

* Scroll down to the Push Services section and you should see the following form: 

![](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3881/wiki-images/push-settings.jpg)

* Configuring Apple Cert
 * Ensure the tab titled Apple is selected
 * Select the certificate file (applePushCert.p12) and drag it to the Private Key section.
 * Note: You do not need to fill in either the Private Key Password nor Certificate fields.
 * Click Save and after it is done saving, you should see this confirmation: 

![](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3881/wiki-images/save-push-msg.png)

* Configuring Google API Key
 * Click on the tab titled Google and you should see this form:
 * Enter the following API key: ‘12345’
 * Click Save and after it is done saving, you should see this confirmation:

![](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/L3881/wiki-images/google-save-msg.png)


Note: Another pre-requisite of Push Messaging is to enable the Visitor ID Service for your app. This is done simply by logging in with your Adobe ID to Mobile Services and selecting your Marketing Cloud Organization.  For the lab walkthrough, we have already done this for you on the app.

## Next steps
On to [Update-the-app-to-enable-push-messaging](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/Update-the-app-to-enable-push-messaging.)
