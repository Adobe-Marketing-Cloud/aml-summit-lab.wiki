## Overview
In this section, we'll create and configure an in app message to target all the users of our App who choose $0 as the tip amount.

## Setup

1. Click on "Messaging" menu item and then click "Manage Messages"
    * ![](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/msging-manage.jpg)

2. Click on the "Create Message" button on top right.
    * <img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/create-message.jpg" width="400" />

3. Click on the "Create In-App" button.
    * <img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/createMsg.jpg" width="400" />

## Implementation Steps
We are now going to customize an In-App message to target users' based on their actions. An In-App Message has three parts:
    * Audience: Who will see the message
    * Experience: What they will see
    * Schedule: When the message will be available to be viewed

### Audience

5. Customize the Audience for the message based on the settings below. We are going to add two Triggers, one based on when an action is sent in for "SetTipAmount" and another when a custom data key of "tipAmount" is sent with a value of "0".

```
View: Always
Trigger: 
     Action equals "SetTipAmount"
     "tipAmount" equals "$0"
```

<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/inapp-NoTip-aud.jpg" width="600" />

### Experience

5. Customize the Experience for the message based on the settings below by clicking on the "Experience" tab.

```
Name: "Y U No Tip In App Message"
Message Type: Fullscreen (first option, should say "Fullscreen" below it when selected)
Display
    Image URL: "http://www.cfgfactory.com/images/i/52c00fe6b35d0_Y-U-NO-GUY.png"
Text
    Header: "Y U NO TIP"
    Content: "Y U NO TIP"
Buttons
    Click-Through Button: "Not tipping, proud of it!"
    Destination: Select "Custom Link" from the dropdown.
    Custom Link: "http://bfy.tw/4Y83"
    Cancel Button: "Sorry, let me try again...."
```

<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/inapp-ams-experience.jpg" width="600" />

### Schedule

6. If you click on the Schedule tab, you can see that the message will always display. We are going to leave these as is for the lab.

7. Click the "Save & Activate" button on top right. This will dynamically send the message to all apps.


## Next Steps
Go back to [Configure Places for your app.](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/Configure-Places-for-your-app.)

OR 

On to [Configure an In-App Message to target users who travel to the bar](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/Configure-an-In-App-Message-to-target-users-who-travel-to-the-bar.)