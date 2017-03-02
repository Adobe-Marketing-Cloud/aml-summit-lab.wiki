# Accessing Acquisition Data in your App

## Objective
You have successfully implemented acquisition tracking, but now you need to get access to acquisition data for decisions made later in the app.  In this lab exercise you will learn how your user was acquired to enable making business decisions based on their acquisition source or campaign.

## Pre-requisites
We will be using the Sample app for this lab exercise.  If you need help, please see the [Download the Sample App section of the Getting started page](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Getting-Started).

For this exercise, you need to have completed the [Basic Acquisition Link Tracking](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Basic-Acquisition-Link-Tracking) lab exercise.

## Implementation steps
1. Register for the AdobeDataCallback in the SDK.

        [ADBMobile registerAdobeDataCallback:^(ADBMobileDataEvent event, NSDictionary * _Nullable adobeData) {

        }];

2. Inside of the callback, check the ADBMobileDataEvent to make sure it is an ADBMobileDataEventAcquisitionLaunch. If it is, set our acquisitionData variable for use later.

        if (event == ADBMobileDataEventAcquisitionLaunch) {
            _acquisitionData = adobeData;   
        }

3. 

## Next steps
On to [Task 2](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Task-2)