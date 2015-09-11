## Prerequisites

You must have a valid Adblade publisher account and have a container id that can be used to fetch banner ads. Additionally, you must go through the [[Getting Started|Getting-Started]] guide before integrating any banners. 

## Swift Integration

You can see an example Swift integration in our [example app](https://github.com/adiant/ios-sdk-swift-example). 

1. Near the beginning of your view controller class, add: 

    `import AdbladeSDK`

2. Create the view in the view controller class; this is often done in the _viewDidLoad_ method. 

    `let abView: AdbladeBannerView = AdbladeViewFactory.createView(...) as! AdbladeBannerView`

    `abView.loadAd()`

3. Add the ad view to the current view. 

    `self.view.addSubView(abView)`

## Objective-C Integration

You can see an example Objective-C integration in our [example app](https://github.com/adiant/ios-sdk-objc-example). 

1. Near the beginning of your view controller class, add: 

    `@import AdbladeSDK;`

2. Create the view in the view controller class; this is often done in the _viewDidLoad_ method. 

    `AdbladeBannerView *abView = (AdbladeBannerView *)[AdbladeViewFactory createView:(...)];`

    `[abView loadAd];`

3. Add the ad view to the current view. 

    `[[self view] addSubview: abView];`