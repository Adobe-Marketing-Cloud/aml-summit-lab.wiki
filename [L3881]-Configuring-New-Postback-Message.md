## Configuring New Postback Message
For the purposes of this demo, we will be using a google spreadsheet to share data with. We have already setup one such spreadsheet for your use that we will have displayed on the screen. If everything goes well, you will see your data show up on the screen as a new entry to the spreadsheet.

Here are the steps you need to configure a postback message on our UI:

* Go to Manage App Settings
* Click on "...More" on the top menu (next to Manage Link Destinations).
* Click on Manage Postbacks as shown below
![](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/postbacks-manage-app.jpg)

* Click on "Create Postback" button.
* Configure as follows:
  * Postback Type: Postback
  * Name: "Demo Postback"
  * URL: "http://docs.google.com/forms/d/e/1FAIpQLSfac0DGZcWzWp-sIHGm4hN2MlkwQc6NFxSxUr47kGj6vOKAJw/formResponse?entry.2145377890={testName}&entry.859563890={testMessage}&submit=Submit"
  * Under Triggers:
     * First dropdown: Select "Action"
     * Second dropdown: Select "equals"
     * Third dropdown: Type "demo-postbacks" 

![](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/postbacks-setup.jpg)

* Click "Save and Activate" on top right and you should get a confirmation that your postback is now active.

![](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/postback-activated.jpg)

## Next steps
On to [Update-the-app-to-trigger-postback](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3881%5D-Update-the-app-to-trigger-postback.)
