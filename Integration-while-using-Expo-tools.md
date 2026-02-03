## Resolving the error: `ExpoDevLauncherReactDelegateHandler.swift:43: Fatal error: The`UIApplication.shared.delegate` is not a RCTAppDelegate instance"`

If you encounter this or a similar error while running your application on iOS with Expo tools, you can resolve it by making the following change:

Instead of using `[MobileMessagingPluginApplicationDelegate install];` in the `AppDelegate.mm` directly call the corresponding MobileMessaging SDK methods to handle the device token and push notifications when they are received.

To implement it follow the steps:

1. **Create an Objective-C wrapper** for MobileMessaging SDK methods to be able to call them from the Objective-C++ code which is `AppDelegate.mm`:

```objective-c
//
//  MobileMessagingCustomWrapper.h
//
 
#import <Foundation/Foundation.h>
#import <UIKit/UIKit.h>
 
NS_ASSUME_NONNULL_BEGIN
 
@interface MobileMessagingCustomWrapper : NSObject
+ (void)didRegisterForRemoteNotificationsWithDeviceToken:(NSData *)deviceToken;
+ (void)didReceiveRemoteNotification:(NSDictionary *)userInfo fetchCompletionHandler:(void (^)(UIBackgroundFetchResult))completionHandler;
+ (BOOL)isMessagePayloadCorrect:(NSDictionary *)payload;
@end
 
NS_ASSUME_NONNULL_END
```

```objective-c
//
//  MobileMessagingCustomWrapper.m
//
 
#import "MobileMessagingCustomWrapper.h"
@import MobileMessaging;
 
@implementation MobileMessagingCustomWrapper
 
+ (void)didRegisterForRemoteNotificationsWithDeviceToken:(NSData *)deviceToken {
  [MobileMessaging didRegisterForRemoteNotificationsWithDeviceToken:deviceToken];
}
 
+ (void)didReceiveRemoteNotification:(NSDictionary *)userInfo fetchCompletionHandler:(void (^)(UIBackgroundFetchResult))completionHandler {
  [MobileMessaging didReceiveRemoteNotification:userInfo fetchCompletionHandler:completionHandler];
}
 
+ (BOOL)isMessagePayloadCorrect:(NSDictionary *)payload {
  return [MM_MTMessage isCorrectPayload:payload];
}
 
@end
```

2. **Replace** `[MobileMessagingPluginApplicationDelegate install]` in the `AppDelegate.mm`:

```objective-c++
#import "AppDelegate.h"
...
 
// Not needed any more
//#import <MobileMessaging/MobileMessagingPluginApplicationDelegate.h>
 
 
// Added the import of the wrapper's header
#import "MobileMessagingCustomWrapper.h"
 
@implementation AppDelegate
 
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
   
  // Not needed if token and received message provided to the MobileMessaging SDK via calling MobileMessagingCustomWrapper methods
  // [MobileMessagingPluginApplicationDelegate install];
 
  ...
  return YES;
}
 
- (void)application:(UIApplication *)application didRegisterForRemoteNotificationsWithDeviceToken:(NSData *)deviceToken {
  [MobileMessagingCustomWrapper didRegisterForRemoteNotificationsWithDeviceToken:deviceToken];
}
 
- (void)application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo fetchCompletionHandler:(void (^)(UIBackgroundFetchResult))completionHandler {
  if ([MobileMessagingCustomWrapper isMessagePayloadCorrect:userInfo]) {
    [MobileMessagingCustomWrapper didReceiveRemoteNotification:userInfo fetchCompletionHandler:completionHandler];
  } else {
    completionHandler(UIBackgroundFetchResultNoData);
  }
}
 
@end
```

## Integrating Notification Service Extension while using Expo tools
1. First follow this guide: [Delivery improvements and rich content notifications](Delivery-improvements-and-rich-content-notifications).
2. Perform a clean build, run the application and test rich notifications.
3. If you encounter any issues during build process, please check Xcode and make sure that your build phases for
Notification Extension target look like this:
   <img src="./images/ExpoNSEBuildPhases.png" alt="NSE Build Phases"/>
It is possible that Expo added some extra build phases that are not needed for Notification Extension target, so you can remove them.
Please also check that Infobip Mobile Messaging SDK is properly added in Frameworks and Libraries section
under General tab of Notification Extension target settings:
   <img src="./images/NSELibrary.png" alt="NSE Frameworks and Libraries"/>


