* Navigate to TipDriverViewController.m located within the ViewControllers folder

![](https://github.com/Adobe-Marketing-Cloud/aml-summit-lab/blob/wiki-images/wiki-images/L3881/Proj/trip-vc.jpg)

* Import the ADBMobile.h header file (~line 20)
``` Objective-c
#import "TipDriverViewController.h"
#import "MapViewController.h"
#import "Trip.h"
#import "User.h"
#import "Destination.h"
#import "TransportationMode.h"
#import "ADBMobile.h"
```
* Add tracking of the Tip Driver screen and track the location of the user’s destination (~line 31)
``` Objective-c
- (void) viewWillAppear:(BOOL)animated {
	/* Adobe Analytics
	 *
	 * 1. track the user viewing this page
	 * 2. track the location of the user after they arrive
	 */
	[ADBMobile trackState:@"Tip Driver" data:nil];
	[ADBMobile trackLocation:_user.trip.destination.location data:@{@"summit.year":@"2017"}];
	
	
	// update the labels in our UI
	[self updateTextForLabels];
	
	// change the color of our segment control when a segment is selected
	[self setupTipControl];
}

```
* Add tracking to collect when the user selects a tip amount (~line 51)
``` Objective-c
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