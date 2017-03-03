# Handling Deep Links in the SDK

## Objective
In this lab exercise, you will learn how to track a deep link in the SDK.  When users of the app click-through the deep link to open the app, they will be presented with an exclusive destination to travel to.

## Pre-requisites
It will be helpful to have a good basic understanding of how to create a deep link in the Adobe Mobile Services UI.  You can learn more about how to do this by completing the [Creating Deep Links in Adobe Mobile Services](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Creating-Deep-Links-in-Adobe-Mobile-Services) lab exercise.

## Implementation steps
### Review pre-configured setup for handling custom URLs in your app
1. Click on _SummitMobileLab_ project in the Project Navigator.

2. Select the TARGET named _SummitMobileLab_.

3. Select the _Info_ tab on the top.

4. Expand the section near the bottom called _URL Types_.
  * With this configuration, we have informed the Operating System that we want our app to respond to the custom URL scheme `com.adobe.summitlab`.  Whenever the OS needs to open a link with our URL scheme, it will ask the user if they want to open our app to handle the link.

### Pass the Deep Link to the SDK and enable the secret lounge
1. Navigate to _AppDelegate.m_

2. In the `application:openURL:options:` method, copy in the following code:

        if ([[url scheme] isEqualToString:@"com.adobe.summitlab"]) {
            /* Adobe Analytics
             *
             * 1. track the deep link used as an entry point to the app
             */
             [ADBMobile trackAdobeDeepLink:url];
				
             _hasSpecialOffer = YES;
             return YES;
         }  
         return NO;  

3. Navigate to _MapViewController.m_

4. Implement our method to check for a secret offer:

        - (void) checkForSecretOffer:(NSNotification *)notification {
            // only show secret lounge if they opened from a deeplink
            [_btnSecretLounge setHidden:![AppDelegate hasSpecialOffer]];
        }

5. Run the app

6. Go back to the home screen and open Safari on the Simulator

7. Enter in the following URL and navigate to it:

        com.adobe.summitlab://secretOffer

8. Allow iOS to open the page in SummitMobileLab app by hitting the _Open_ button

9. Enjoy your complimentary trips to and from the _**Secret Lounge**_!

## Next steps
Want to deep link for customers who haven't even installed your app yet?  Check out the lab exercise on [Deferred Deep Linking](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Deferred-Deep-Linking).