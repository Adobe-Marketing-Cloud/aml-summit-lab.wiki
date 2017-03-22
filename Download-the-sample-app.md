## Setting up your App in Xcode and Adobe Mobile Services
Before we do anything else, we want to link our sample app in Xcode to our sample app in Adobe Mobile Services. To do that, we will log into Adobe Mobile Services, download the app configuration and put it in our sample app's Xcode project.

### Sign into Adobe Mobile Services
Please log in to [Adobe Mobile Services](https://mobilemarketing.adobe.com/) with the credentials provided at your lab station and ensure you have access to your designated app.  Your user will have access to Lab App with the same number as that used in your login.  For example, if you log in with `user+38@email.com`, you will have access to `Lab App 38`

<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/GettingStarted/amsLogin.png" width="400" />

### Download the Sample App Configuration file

1. Select your app (**Lab App #**) from the dropdown in the top left.

     <img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/app-lab-number.png" height="300" />

2. Click on "Manage App Settings" on the top left.

     <img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/manage-app-settings.png" height="300" />

3. Scroll to the bottom of the settings page and click "Config File" to download the configuration file for the sample app. This will download a file named "ADBMobileConfig.json" to your computer, most likely to the Downloads folder.

     <img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/config-file-outlinned.png" height="300" />

### Download the Sample App for Xcode

1. Download the source for the sample app here:
     * https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/archive/L3881.zip

2. Open the zip file, open the SummitMobileLab folder, open the AdobeMobileLibrary folder and copy/paste the ADBMobileConfig.json that you downloaded and overwrite the config file in the project. This will now link your sample app in Xcode to the sample app that you see in Adobe Mobile Services

     <img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/UI/adb-config-file.png" />


3. Now double-click on SummitMobileLab.xcodeproj.  This will launch Xcode and open our sample app
     <img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/Proj/proj-folder.jpg" />
     * Click "Open" if prompted to trust the project.

4. Show Line Numbers: Xcode -> Preferences -> Text Editing -> Line Numbers

### Run the Sample App in the Simulator

1. Change the Simulator type to iPhone 7 
    * <img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/GettingStarted/pickSimulator.png" width="400" />

2. Hit the Run button
    * <img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/Shared/runButton.png" width="400" />

The simulator should automatically start and launch the sample app.  If the size of the simulator is too large or too small, you can change the size by pressing **_⌘1_** (largest) to **_⌘5_** (smallest).

The login screen does not do any actual authentication, and you can simply press the _Begin Trip_ button to get started.  Click around through the app to get familiar with what it does.

<img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/GettingStarted/appLogin.png" width="400" />
