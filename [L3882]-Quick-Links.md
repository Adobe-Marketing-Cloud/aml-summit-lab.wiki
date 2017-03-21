# Quick Links

### Simple Marketing Link

A simple link that we made in the first exercise. This will take you to the app store to download the Bea[rd]cons app:

* https://c00.adobe.com/v3/3aa746c84012851099bd46ab6921038ac510d161e1dbf83342a37c89c0aecc7c/start?a_dl=58d188ea56448d1273ff9083

### Dynamic Marketing Links
This section illustrates how you can make small modifications to your URL to change the behavior of your Marketing Links.  
  
  * Link 1 - This link has information to direct your users to the App Store (for iOS devices) or the Google Play store (for Android devices).  If neither store is appropriate on the device where the link is clicked, your user will be directed to the App Store, which is set as the default store in this link.  
    * https://c00.adobe.com/v3/799752ef587558a90ba136ab1766b226f0fd535a35124c3def885dc560ab931e/start?&a_g_id=com.omniture.Beardcons&a_i_id=835196493&a_dd=i  

  * Link 2 - For this link, we have modified the default store.  Instead of going to the App Store, this link will direct your users to the Google Play store if the appropriate platform store is not detected.  
    * change `a_dd=i` to `a_dd=g`
    * https://c00.adobe.com/v3/799752ef587558a90ba136ab1766b226f0fd535a35124c3def885dc560ab931e/start?&a_g_id=com.omniture.Beardcons&a_i_id=835196493&a_dd=g  

  * Link 3 - Lastly, we will change the apps this link points to.  Instead of taking you to Bea[rd]cons, it will now take you to the Adobe Lightroom app.  
    * change `a_g_id=com.omniture.Beardcons` to `a_g_id=com.adobe.lrmobile`
    * change `a_i_id=835196493` to `a_i_id=878783582`
    * https://c00.adobe.com/v3/799752ef587558a90ba136ab1766b226f0fd535a35124c3def885dc560ab931e/start?&a_g_id=com.adobe.lrmobile&a_i_id=878783582&a_dd=g  

Try clicking on these links from your iOS or Android device.  The first two links take you to Bea[rd]cons, and the last link takes you to the Lightroom app in the app store.  

### Deep Link
Here is a sample deep link that will open the Bea[rd]cons app and select a perfectly acceptable beard:

https://c00.adobe.com/v3/3aa746c84012851099bd46ab6921038ac510d161e1dbf83342a37c89c0aecc7c/start?a_dl=58d1900156448d1273ff90c8

### Custom Interstitial
These links show how you can customize the interstitial that appear when using Marketing Links:

* Link using the default interstitial template:
    * https://c00.adobe.com/v3/3aa746c84012851099bd46ab6921038ac510d161e1dbf83342a37c89c0aecc7c/start?a_dl=58d1868956448d1273ff906c

* Link using a custom html template:
    * https://c00.adobe.com/v3/3aa746c84012851099bd46ab6921038ac510d161e1dbf83342a37c89c0aecc7c/start?a_dl=58d187ee56448d1273ff9077

### Universal Link for Bea[rd]cons 
This is a link that will attempt to open Bea[rd]cons and select a specific beard.  It supports only the iOS version of the app.  When you click this link...

* If you have Bea[rd]cons installed, the app will be launched and select the best beard for you.  

* If you do not have Bea[rd]cons installed, you will be taken to the Bea[rd]cons page in the App Store.  Upon opening the app for the first time, the best beard will be selected for you.

https://530cc03d53dedff85100002f.c00.adobe.com/addItem?ITEM_NAME=Steve&a.deeplink.id=58472a081f7d04dafcf4ae8f&ctxa.launch.campaign.trackingcode=7lyxh92j