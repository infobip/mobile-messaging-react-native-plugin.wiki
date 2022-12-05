**Deprecated**
: Starting from [6.2.0 plugin version](https://github.com/infobip/mobile-messaging-react-native-plugin/releases/tag/6.1.0) you can integrate plugin without `use_frameworks!`, check the [migration guide](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/Migration-guides#migration-from-610-to-620-in-case-you-are-getting-rid-of-use_frameworks-in-the-podfile).

Some Cocoapod dependencies may not support building as dynamic framework, it may arise following error with `use_frameworks!` added to the Podfile, when you are doing `pod install`:
```
[!] The 'Example' target has transitive dependencies that include statically linked binaries: ...
```
You can use Manual integration for iOS in this case.

## Additional requirements for iOS:
- [Carthage](https://github.com/Carthage/Carthage) (brew install carthage), version upper 0.37.0

> ### Notice 
> If previously MobileMessaging plugin was integrated automatically, following steps better to do before doing manual integration:
> * cleanup pods - `cd ios & pod deintegrate & pod update`
> * cleanup Xcode derived data - `Product->Clean Build Folder` in Xcode and from Terminal `rm -rf ~/Library/Developer/Xcode/DerivedData/*`
> * npm start --reset-cache

## Manual integration steps

1. Disable autolinking for plugin - add `react-native.config.js` file or edit your current.
   ```
   module.exports = {
     dependencies: {
       'infobip-mobile-messaging-react-native-plugin': {
         platforms: {
           ios: null,
         },
       },
     },
   };
2. `npm install infobip-mobile-messaging-react-native-plugin`

3. Build MobileMessaging.framework 
    * `cd node_modules/infobip-mobile-messaging-react-native-plugin` 
    * `npm run mm_build`

4. Open your Main app targets' `General settings` tab in Xcode, scroll to the `Frameworks, Libraries, and Embedded Content` section, drag and drop `MobileMessaging.xcframework` from the `node_modules/infobip-mobile-messaging-react-native-plugin/ios/Carthage/Build` folder. In the "Embed" section, select "Embed and sign" from the pulldown menu. 

<center><img src="images/Add_MM_xcframework_embed.png" alt="Add_MM_xcframework"></center>

5. In the targets `Build Settings` tab add path `"$(SRCROOT)/../node_modules/infobip-mobile-messaging-react-native-plugin/ios/Carthage/Build"` to the `Framework Search Paths`. This needs to be done for Main app target and for `MobileMessagingNotificationExtension` target as well.

<center><img src="images/Set_FrameworkSearchPaths.png" alt="Set_FrameworkSearchPaths"></center>

6. Drag and drop `node_modules/infobip-mobile-messaging-react-native-plugin/ios/MobileMessagingPlugin` folder to your project in xCode, choose `Copy items if needed` and `Create groups` options. Add files to your main application target.

<center><img src="images/dragndrop_Plugin_files.png" alt="dragndrop_Plugin_files"></center>

7. Add bridging header, if it's not exist - create `<MainTarget>-Bridging-Header.h` file and setup it as `Objective-C Bridging Header` in `Build Settings` for you Main app target. 
 Add it to bridging header:
   ```
    #import <React/RCTBridgeModule.h>
    #import <React/RCTEventEmitter.h>
    #import <React/RCTViewManager.h>
   ```
> ### Notice 
> If you have any problems with creating Bridging Header, just create and add temporary .swift file to your project, xCode will automatically provide dialog with option "Create Bridging Header". After that you can delete this .swift file.

8. c,d steps from [Quick Start Guide](https://github.com/infobip/mobile-messaging-react-native-plugin#quick-start-guide)->Configure Platforms->iOS

## Integrating [Notification Service Extension](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Notification-Service-Extension-for-Rich-Notifications-and-better-delivery-reporting-on-iOS-10)

1. Install and run our special Ruby Gem called "mmine" as described in the 1st step of [Notification Service Extension setting up Xcode project instruction](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Notification-Service-Extension-for-Rich-Notifications-and-better-delivery-reporting-on-iOS-10#setting-up-xcode-project)

2. Specify path to `MobileMessaging.xcframework` in `Framework Search Path` for `MobileMessagingNotificationExtension` target as described in the 5th step of [Manual integration steps](#manual-integration-steps).

## How to return back to normal integration, since starting from 6.2.0 plugin version it can be used without `use_frameworks!`.

1. Enable back autolinking for plugin - remove `react-native.config.js` file or remove following from it.

   ```
   module.exports = {
     dependencies: {
       'infobip-mobile-messaging-react-native-plugin': {
         platforms: {
           ios: null,
         },
       },
     },
   };
2. Reinstall plugin `npm uninstall infobip-mobile-messaging-react-native-plugin && npm install infobip-mobile-messaging-react-native-plugin`
3. Open your Main app targets' `General settings` tab in Xcode, scroll to the `Frameworks, Libraries, and Embedded Content` section, remove `MobileMessaging.xcframework`, repeat the same for the NotificationExtension target if applicable.
4. In the targets `Build Settings` tab remove path `"$(SRCROOT)/../node_modules/infobip-mobile-messaging-react-native-plugin/ios/Carthage/Build"` from the `Framework Search Paths`. This needs to be done for Main app target and for `MobileMessagingNotificationExtension` target as well.
5. Remove group `MobileMessagingPlugin` with files inside it from your project in xCode
6. From the ios folder perform `pod deintegrate && pod install`
7. You can remove BridgingHeader file if you don't have other swift files in your project's main target.
8. In the `AppDelegate.m` file change `@import MobileMessaging` to the `#import <MobileMessaging/MobileMessagingPluginApplicationDelegate.h>`
