# Getting Started

## Basic Integration

1. Download [the SDK zip](https://github.com/adiant/ios-sdk/archive/master.zip) file from GitHub. 
2. Unzip the file. 
3. [Link the _AdbladeSDK.framework_ to your project](https://developer.apple.com/library/ios/recipes/xcode_help-project_editor/Articles/AddingaLibrarytoaTarget.html). 
4. Create an ad view to use in your app. 

## CocoaPod Integration

The Adblade iOS is available via [CocoaPods](https://cocoapods.org/). To use, add the lines below into your Podfile: 

    source 'https://github.com/adiant/CocoaPods'
    pod 'AdbladeSDK'

If this is your first time setting up the project, run _pod install_, otherwise run _pod update_. Your workspace should then be ready to use the Adblade iOS SDK. 

## Objective-C changes

In addition to the above steps, Objective-C apps will need to update the _Embedded Content Contains Swift_ value in the "Build Settings" to _YES_. 