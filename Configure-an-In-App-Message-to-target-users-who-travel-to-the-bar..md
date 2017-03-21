## Overview
In this section, we'll create an in app message to target users based on their location. Specifically, we'll send the in app message to the users who are going to the bar. Please note, the underlying assumption is that your app already has the permission to use location services and you are just passing them on to AMS for track calls.

## Setup
* [Create a new in app message](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3881%5D-Create-an-in-app-message)

## Implementation Steps
* Under the AUDIENCE tab:
 * Set Trigger for summit year:
   * First Dropdown: Type "summit.year"
    * Second Dropdown: "equals" under TEXT
    * Third Dropdown: Type "2017"
 * Set Trigger for Location
   * First Dropdown: Type "a.loc.poi"
    * Second Dropdown: "equals" under TEXT
    * Third Dropdown: "Bar"

![](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/inapp-welcometobar-aud.jpg)

* Under the EXPERIENCE tab: 
 * Name – "Welcome to the Bar In-App Message"
 * Message Type – Select the second option. It should say "Alert" right below it. 
 * Text
   * Header: "Welcome to the Bar!"
    * Content: "Don’t you have a lab or session you should be attending?"
 * Buttons
   * Click-Through Button: Type "Yes"
    * Cancel Button: "Maybe"
 * Click the Save & Activate button

![](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/inapp-welcometobar-exp.jpg)

## Next Steps
>NEXT: [See our new messages in action.](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/See-our-new-messages-in-action.)

>PREVIOUS: [Sending In App Messages based on User Actions.](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/Sending-In-App-Messages-based-on-User-Actions)
