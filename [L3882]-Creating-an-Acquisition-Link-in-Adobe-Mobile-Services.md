# Creating an Acquisition Link in Adobe Mobile Services

## Objective
In this exercise, we will use the Adobe Mobile Services UI to set up your app for acquisition link tracking. We will then show the process for creating a simple Marketing Link.

[Sample Website](https://adobe.ly/2nbHAQE)


## Setup

1. To get started, we'll need to log in to Adobe Mobile Services. You should have been provided with login information. Follow those instructions. Once you've logged in, select the app you've been provided from the dropdown in the top-right corner.

    ![Select your App](https://marketing.adobe.com/resources/help/en_US/mobile/graphics/all-apps.png)

2. Now that you have your app selected, we need to configure the app for acquisition. Click **Manage App Settings** in the left pane and scroll down to the **SDK Acquisition Options** and enable it.

    ![Enabling Acquisition](https://marketing.adobe.com/resources/help/en_US/mobile/graphics/acquisition_options.png)

3. Now, before we save, let's add a couple of apps to link to. Scroll to the **Add App Store Button**. It should be just below the first section in the settings:

    ![AddAppStore](https://marketing.adobe.com/resources/help/en_US/mobile/graphics/new_app.png)

    Let's start by adding an iOS App Store App. From the **Search by Name** field. Search for an app. We chose to add Bea[rd]cons, but any app will do. Click the **Add** button to add the app.

4. Now let's add an Google Play App. Again, use the **Search by Name** field to search for an app and click the **Add** button.

5. Finally, hit the **Save** button at the top of the screen and you are ready to build a Marketing Link.

## Implementation steps

### Configure a Marketing Link

1. From the Acquisition menu in the left navigation bar, select **Marketing Link Builder**

2. Now click the **Create New** button. You should now see the following interface:

    ![Link Builder](https://marketing.adobe.com/resources/help/en_US/mobile/graphics/new%20marketing%20link.png)

3. Fill out the **Marketing Link Name** and generate a **Tracking Code**.

4. Let's create some context data by pressing the **Add Tracking Context Data**. This is extra information that can be added to your Analytics data using processing rules. You can select from a list of commonly used keys, or create your own.

5. Next, let's create our **Fallback URL**. This is the URL that users are directed to when a destination cannot be matched. Click the **New Web Link** button. Now enter a **Title** and a **Web Link** and hit **Save**.

6. That's everything we need for now. We'll go into more advanced options later. Click **Next** to continue on to the Destination page:

    ![DestTree](https://marketing.adobe.com/resources/help/en_US/mobile/graphics/new%20marketing%20link%20destination.png)

### Setup the Link Destination

1. We now want to tell our link where to redirect users to for different platforms. Click the ![Diamond](https://marketing.adobe.com/resources/help/en_US/mobile/graphics/icon_decision.png) to add a decision point.

2. From the dialog, let's click **Add Path**:

    ![Decision Point](https://marketing.adobe.com/resources/help/en_US/mobile/graphics/decision_location.png)

3. Let's do our iOS link first. So click the **Operating System** button and choose iOS from the list and **Save**

    ![OS](https://marketing.adobe.com/resources/help/en_US/mobile/graphics/decision_type.png)

4. To add an Android destination, click the first ![Diamond](https://marketing.adobe.com/resources/help/en_US/mobile/graphics/icon_decision.png) and follow steps 2 & 3, selecting Android from the **Operating System** list this time.

5. Now we should have two paths that the link could take. Let's link them to our app store apps we created earlier. Click on the ![Square](https://marketing.adobe.com/resources/help/en_US/mobile/graphics/icon_square.png) on the iOS tree.

6. From the **Destination Type** modal, choose **App Store**.

    ![DestinationType](https://marketing.adobe.com/resources/help/en_US/mobile/graphics/destination_type.png)

7. Now choose the iOS app from the list and hit **Save**.

8. Complete steps 5-7 for android.

9. Hit **Save** 


## Run It
You can now see your link in action. Click the **Copy** button next to your new link.   We will also want to test this link later, so let's open up a TextEdit window and paste our URL there to have easy access to it.  You can now paste the link and put it in a new tab in your browser.   Since you are not on an iOS or Android device, the link will take you to the **Fallback Url** you specified earlier.

If you have a QR reader or Chrome browser installed on your phone, you can scan the QR code. You should be taken to the App Store on your device. If you've configured everything correctly, Android phones will direct to the GooglePlay store and and iOS phones will link to the Apple App Store.

[Website with link](https://adobe.ly/2nG268C)  

## Modify your link
The composition of a Marketing Link follows a very specific formula.  We have set up a few different Marketing Links with slight variations available on the [Quick Links](http://bit.ly/2mt3M5X) page.  Check them out to see how you can dynamically change the behavior of your Marketing Link.  

## Next steps
Learn how to configure your app to do acquisition tracking in the [Basic Acquisition Link Tracking](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Basic-Acquisition-Link-Tracking) lab exercise.  
  
For more information about building Marketing Links manually, checkout out [this lab exercise](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Manually-Creating-Marketing-Links).