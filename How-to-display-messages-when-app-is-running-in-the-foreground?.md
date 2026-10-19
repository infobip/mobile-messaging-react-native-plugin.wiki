## Using built-in Mirror push notification feature

Mobile Messaging SDK has built-in support for displaying Mirror push notifications. See [Mirror push notifications](Mirror-push-notifications) for details.

## iOS - Writing a custom handler

To display regular push notifications while the iOS app is in the foreground, implement `MMMessageHandlingDelegate` in the native iOS project and return the desired presentation options from `willPresentInForeground(message:notification:withCompletionHandler:)`:

```swift
import Foundation
import MobileMessaging
import UserNotifications

class MyMessageHandlingDelegate: NSObject, MMMessageHandlingDelegate {
    func willPresentInForeground(
        message: MM_MTMessage?,
        notification: UNNotification,
        withCompletionHandler completionHandler: @escaping (UNNotificationPresentationOptions) -> Void
    ) {
        completionHandler([.banner, .sound, .badge])
    }
}
```

Assign the delegate to `MobileMessaging.messageHandlingDelegate` in the existing `AppDelegate.swift` implementation of `application(_:didFinishLaunchingWithOptions:)`, after installing the plugin's application delegate:

```swift
MobileMessagingPluginApplicationDelegate.install()
MobileMessaging.messageHandlingDelegate = MyMessageHandlingDelegate()
```

The `.banner` option requests a foreground banner, while `.sound` and `.badge` enable the corresponding notification effects. Add `.list` if the notification should also appear in Notification Center. Notification permission and the user's iOS notification settings still apply.

The React Native example already configures this delegate in `Example/ios/Example/AppDelegate.swift`. For more presentation options and examples, see the [iOS SDK foreground notification guide](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/How-to-display-messages-when-app-is-running-in-the-foreground%3F).

## Android - Using withBannerForegroundNotificationsEnabled

By default, a regular push notification received while the Android app is in the foreground is displayed only in the notification drawer. To also display a banner at the top of the screen on arrival, set `android.withBannerForegroundNotificationsEnabled` to `true` in the React Native plugin's initialization configuration:

```typescript
import { mobileMessaging } from 'infobip-mobile-messaging-react-native-plugin';

mobileMessaging.init(
    {
        applicationCode: '<your app code>',
        android: {
            withBannerForegroundNotificationsEnabled: true,
        },
    },
    () => console.log('MobileMessaging started'),
    error => console.log('MobileMessaging error:', error),
);
```

`withBannerForegroundNotificationsEnabled` is an optional boolean with a default value of `false`. When enabled, the plugin calls the Android SDK builder's `withBannerForegroundNotifications()` method. Omitting the option or setting it to `false` preserves the default foreground behavior. This setting applies only to Android and does not change how notifications are displayed while the app is in the background.

The banner is an Android heads-up notification. The app must have notification permission, and the device's notification channel settings must allow banners. Do Not Disturb and other device notification settings can prevent a banner from appearing. See [Android 13 notification permission handling](Android-13-Notification-Permission-Handling).

This option works for regular pushes, including those sent through Flow; the message does not need an `inAppStyle` of `BANNER`. See [Mirror push notifications](Mirror-push-notifications) for message-specific presentation options.

> **Notice:** Using this option together with `MODAL` mirror push notifications displays both the modal and the banner.
