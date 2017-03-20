# Provide Placeholders and Tokens for Tracking or Destinations

## Objective
For most Acquisition use cases, using static context data is all you need. There are times that you want to provide dynamic context data. This data can be used for tracking purposes or to change the experience for the end-user.

For example, let's say you paid for Google Ads for the a group of search terms. You would like to know what search term is working the best and change the experience for the user depending on what they searched for.

In this exercise, we will show how you can use a technique called token replacement to send in dynamic context data.

## Pre-requisites
For this exercise, it is helpful to have a good understanding of how Marketing Links work. To learn more about Marketing Links, complete the [lab exercise on creating an acquisition link in Adobe Mobile Services](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Creating-an-Acquisition-Link-in-Adobe-Mobile-Services).

## Implementation steps

### Part 1: Setup a Link Destination

One of the easiest way to illustrate how this works is to use a simple _Web Link_. The same process can be used to send context data into your app as well though.

1. First, let's create our _WebLink_. From Adobe Mobile Services, select your app and goto **Manage App Settings**. 

2. Now goto **Manage Link Destinations** from the top toolbar and click **Create New**.

3. Add a title and select **Web Link** as the _Link Type_.

4. Next, for our _Web Link_, we are going to choose a url and append _?search={search}_. I chose _Adobe.com_, so my _Web Link_ is as follows:

    ```
    http://adobe.com?search={search}
    ```

  Here is what our completed form looks like:

    ![LinkDest](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/TokenReplace/LinkDest.png?raw=true)

5. Save!

### Part 2: Simple Token Replacement

Now we are going to show how you can replace the _search_ value directly in the UI. 

1. From the left panel, click the **Marketing Link Builder** link from the **Acquisition** menu.

2. Create a new _Marketing Link_.

3. Fill out the form as normal. From the _Fallback URL_ menu, select the _Web Link_ you created in Part 1. **Marketing Link Options** should be _Use Interstitials_.

4. Now, click the _Add Tracking Context Data_ button:

    ![ContextData](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/TokenReplace/AddTrackingContext.jpg?raw=true)

5. In the popup, enter _search_ for the **Key** and what ever you'd like in the **Value** field:

    ![LinkDest](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3882/TokenReplace/ContextModal.png?raw=true)

6. **Save** and then click **Next** at the bottom of the form.

7. From the _Destination Tree_ click the ![Square](https://marketing.adobe.com/resources/help/en_US/mobile/graphics/icon_square.png) to choose a _Destination Type_.

8. Choose **Web Link** and then choose the _Destination Link_ that you made in Part 1 and **Save**.

9. Save your _Marketing Link_. When it is done saving, click the **Copy** link button next to your new link and copy the link. 

10. Paste the link in a new tab in your browser and hit enter. The url in the browser should correctly show the value you put in for _search_. The example we entered ended up with the following url:

    ```
    http://www.adobe.com/?search=secret
    ```

### Part 3: Dynamic Token Replacement

The url in Part 3 is useful in some use cases. Like let's say we want to know the type of browser the user originated from. We could create our single _Destination Link_ and then create a new _Marketing Link_ for _IE_ and _Firefox_ and _Chrome_. 

But putting in all the possible search values would be impossible. For that, we'd want to replace the token programatically.

1. Start by creating a new Marketing Link. We should follow the exact same steps as in Step 2, but this time, we don't want to add the _Context Data_. So skip steps 4 & 5.

2. Once your link is created, click the **Copy** button next to the link and copy the url. 

3. Paste the link in a new tab in your browser, but this time, before we hit enter, we are going to append the following on the url:

    ```
    &ctxsearch=hoverboard
    ```

4. Now hit enter and note that the url in the browser should have correctly replaced the search token. Mine showed up like this:

   ```
    http://www.adobe.com/search=hoverboard
    ```

## Conclusion

The same process we showed here can be used to pass data into your App Links, Deep Links, or Universal Links as well. This can allow you to add additional data to your Analytics or allow you to build custom experiences based on context. 
