## Prerequisites

You must have a valid Adblade publisher account and have a container id that can be used to fetch interstitial ads. Additionally, you must go through the [[Getting Started|Getting-Started]] guide before integrating any interstitial. 

## Swift Integration

You can see an example Swift integration in our [example app](https://github.com/adiant/ios-sdk-swift-example). 

1. Add a new view controller to your app for the interstitial view. 
2. Near the beginning of the view controller class, add: 

    `import AdbladeSDK`

3. Add a _loadView_ method to the view controller and have it create the Adblade view. 

        override func loadView() {
            super.loadView()
        
            let abView: AdbladeInterstitialView = AdbladeViewFactory.createView(...) as! AdbladeInterstitialView
            abView.loadAd()
            self.view = abView
        }

## Objective-C Integration

You can see an example Objective-C integration in our [example app](https://github.com/adiant/ios-sdk-objc-example). 

1. Add a new view controller to your app for the interstitial view. 
2. Near the beginning of your view controller class, add: 

    `@import AdbladeSDK;`

3. Create the view in the view controller class; this is often done in the _viewDidLoad_ method. 

        - (void)loadView {
            AdbladeInterstitialView *abView = (AdbladeInterstitialView *)[AdbladeViewFactory createView:(...)];
            [abView loadAd];
            self.view = abView;
        }