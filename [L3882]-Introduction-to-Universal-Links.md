# Introduction to Universal Links

## Objective
Learn how to optimize your users' experience between your mobile website and your app by using Universal Links.  

## Pre-requisites
In order to configure and test Universal Links, you need to have access to a paid Apple Developer account and an HTTPS web server.  Due to these limitations, we are forced to limit the scope of this lab.  We will show how to create Universal Links in the Adobe Mobile Services UI, and speak at a high-level to the setup required for using Universal Links in your app.  

## Implementation steps
### Why use Universal Links?
Universal Links can provide many useful benefits (list provided by [Apple's website](https://developer.apple.com/library/content/documentation/General/Conceptual/AppSearch/UniversalLinks.html)):

1. Unique. Unlike custom URL schemes, universal links can’t be claimed by other apps, because they use standard HTTP or HTTPS links to your website.  

2. Secure. When users install your app, iOS checks a file that you’ve uploaded to your web server to make sure that your website allows your app to open URLs on its behalf. Only you can create and upload this file, so the association of your website with your app is secure.  

3. Flexible. Universal links work even when your app is not installed. When your app isn’t installed, tapping a link to your website opens the content in Safari, as users expect.  

4. Simple. One URL works for both your website and your app.  

5. Private. Other apps can communicate with your app without needing to know whether your app is installed.  

Within the Adobe Mobile ecosystem, Universal Links provide an alternative to using interstitials.  Rather than requiring your users to decide whether they want to open a link in your app or go to your website, you now get to make the decision for them.

### Creating a Universal Link in Adobe Mobile Services

## Related Documentation


## Next steps
On to [Task 2](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/%5BL3882%5D-Task-2)