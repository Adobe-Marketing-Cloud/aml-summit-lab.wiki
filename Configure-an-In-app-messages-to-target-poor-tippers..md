* Navigate to the Manage Messages page under the Messaging menu

![](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/msging-manage.jpg)

* Click on the Create Message button on top right.

![](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/create-message.jpg)

* Click on the Create In-App button.

![](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/createMsg.jpg)

* Under the "AUDIENCE" tab, set the following:
 * View: Always 
 * Trigger: 
   * First drop down: Select "Action".
    * Second drop down: Select "equals" under "Text" header.
    * Type "SetTipAmount".
 * Add another trigger that looks like:
   * First drop down: Type "tipAmount".
    * Second drop down: Select "equals" under "Text" header.
    * Type "0".

![](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/inapp-NoTip-aud.jpg)

* Under the "EXPERIENCE" tab (next to AUDIENCE)
 * Name – "Y U No Tip In App Message"?
 * Message Type – Select the first option. It should say "Fullscreen" right below it when you select it.
 * Display
   * Theme: Select "Dark" from dropdown.
    * Layout: "Full"
    * Image URL: "http://www.cfgfactory.com/images/i/52c00fe6b35d0_Y-U-NO-GUY.png"
 * Text
   * Header: "Y U NO TIP"
    * Content: "Y U NO TIP"
 * Buttons
   * Click-Through Button: "Not tipping, proud of it!"
    * Destination: Select "Custom Link" from the dropdown.
    * Custom Link: "http://bfy.tw/4Y83"
    * Cancel Button: "Sorry, let me try again...."

![](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/inapp-welcometobar-exp.jpg)

* Click the Save & Activate button on top right


## Next Steps
On to [Configure an In-App Message to target users who travel to the bar](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/Configure-an-In-App-Message-to-target-users-who-travel-to-the-bar.)