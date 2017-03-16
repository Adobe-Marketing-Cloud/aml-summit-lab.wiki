## Overview
In this section, we will configure the push message we just created. As mentioned in the previous section, you will be able to use the provided cert and device token to the app running on the device connected to the screen. Please follow the steps below to see how that will work.

## Setup
In order to setup a push message, you have to configure 3 things:

1.) AUDIENCE: 

![](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/push-audience.jpg)
 * The audience is to whom the message will be sent to.  
 * You define the audience by providing either,
   * A pre-existing Analytics segment that was created in the Segment Manager in Reports & Analytics or,
   * You can create your own custom segment using your app’s metrics and variables (dimensions) as shown below.
 * Other Terms:
   * **Date Range:**
      * You can use a relative date range (Last 90 days) or set any static date range in the past. 
       * Only users who were active during this time range that belong to your segment will receive this push message.
    * **Estimated Opt-in Audience:**
      * The larger of the two is the estimated number of users that the push message will be sent to. This is the number of users that have opted-in to push notifications for your app that have iOS as the operating system. 
       * The smaller number (15 in the screenshot) is all the iOS users, whether or not they have push notifications enabled.
       * These numbers are based on Analytics data and have the same delay as other Analytics data (approximately 30-90 minutes).
  
  * **Analytics Segments:** 
    * A list of all available Analytics segments for your company.
  * **Custom Segments:** 
    * A custom segment builder that uses metrics and variables from your current report suite to build out a custom segment for this push message.

2.) EXPERIENCE

The experience defines what the push message will contain. For now, this is simply the area where you name your push message and define the text that will display to your end user.

* With the Experience tab selected, fill in the following details: 
 * Name: Give any name to your push message.
 * Content: Fill in the Message with whatever appropriate message (what happens in Vegas stays in Vegas but push messages are forever….) you want. You can see an example in the screenshot below.

![](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/push-msg-exp.jpg)

* On the right side of the page, there is a preview of the message. This is a representation of how your push message will appear on an actual device.

* The Test button is designed for this and provides you the option of specifying test device push tokens to test out how your push looks on a native screen.

## Run It
For this demo, we will use the TEST functionality.

* Click the "TEST" button.

![](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/push-msg-test.jpg)

* Enter the Device Token: <INSERT-DEVICE-TOKEN-HERE> when prompted:

![](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/push-msg-post-test.jpg)

* Click Send.

3.) SCHEDULE

* You can also schedule a push message to be delivered "now" or at a specified date and time. However, we will not be using this feature in this demo.

![](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/push-msg-schedule.jpg)

## Next Steps
Congratulations! You have completed the section on basic push messaging.

You can continue to work on the next section on [Advanced push messaging](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3881%5D-Customize-Push-Messages)

OR
 
Go back to [Creating a push message](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/Creating-a-push-message)

OR 


