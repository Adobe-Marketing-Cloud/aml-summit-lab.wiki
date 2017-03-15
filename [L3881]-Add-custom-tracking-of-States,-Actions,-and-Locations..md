1. Navigate to TipDriverViewController.m located within the ViewControllers folder.
    * We are going to add some Analytics tracking calls to send information about user activities.
    * <img src="https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/Proj/trip-vc.jpg" height="400" />

2. Import the ADBMobile.h header file (~line 20)
```Objective-C
#import "TipDriverViewController.h"
#import "MapViewController.h"
#import "Trip.h"
#import "User.h"
#import "Destination.h"
#import "TransportationMode.h"
#import "ADBMobile.h"
```

3. Add tracking of the Tip Driver screen (~line 31)
```Objective-C
- (void) viewWillAppear:(BOOL)animated {
	/* Adobe Analytics
	 *
	 * 1. track the user viewing this page
	 * 2. track the location of the user after they arrive
	 */
	[ADBMobile trackState:@"Tip Driver" data:nil];
	
	// update the labels in our UI
	[self updateTextForLabels];
	
	// change the color of our segment control when a segment is selected
	[self setupTipControl];
}

```

4. Add tracking to report the tip amount by a user (~line 51)
```Objective-C
- (IBAction) setTipAmount:(id)sender {
	UISegmentedControl *segment = (UISegmentedControl *)sender;
	NSString *tipAmount = [segment titleForSegmentAtIndex:segment.selectedSegmentIndex];
	
	/* Adobe Analytics
	 *
	 * 1. track the tip amount selected by the user
	 */
	[ADBMobile trackAction:@"SetTipAmount" data:@{@"tipAmount":tipAmount}];
}

```
## Next Steps
On to [Log in to the Mobile Services UI.](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/wiki/Log-in-to-the-Mobile-Services-UI.)