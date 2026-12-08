* [Intro](#intro)
* [In-App messages](#in-app-messages)
    * [Enabling In-App messages](#enabling-in-app-messages)
    * [Pausing In-App messages display](#pausing-in-app-messages-display)
    * [Android](#android)
    * [iOS](#ios)

# Intro
In-App messages are a type of communication tool with mobile users that includes banners, pop-ups and other formats that appear on screen of mobile applications while users are interacting with it.
[Read more documentation](https://www.infobip.com/docs/mobile-app-messaging/send-in-app-message)

> ### Notice
> Previously known as `Full-featured In-App notifications`.

## In-App messages

Feature is available since [10.0.0](https://github.com/infobip/mobile-messaging-react-native-plugin/releases/tag/10.0.0) version.

### Enabling In-App messages

In-App messages are disabled by default. Without enabling In-App messages `MMNotificationMessageReceived` event is triggered, but In-App not processed and not displayed within WebView.

> ### Notice
> Enabling this feature also enables JavaScript execution on the webView for the feature proper work.

To set up In-App messages for [Mobile Messaging SDK](https://github.com/infobip/mobile-messaging-react-native-plugin#mobile-messaging-sdk-plugin-for-react-native) plugin, put `fullFeaturedInAppsEnabled: true` in configuration:

```javascript
mobileMessaging.init({
        ...
            fullFeaturedInAppsEnabled: true,
        ...
});
```

### Pausing In-App messages display
Available since [16.0.0](https://github.com/infobip/mobile-messaging-react-native-plugin/releases/tag/16.0.0) version.

You can pause the display of In-App messages and allow it again later, for example to show In-App messages only after the user has logged in, or not to interrupt onboarding or checkout. The display is allowed by default.

To set the initial value, put `fullFeaturedInAppDisplayEnabled` in the configuration. It only controls the display, so you still need `fullFeaturedInAppsEnabled: true`:

```javascript
mobileMessaging.init({
        ...
            fullFeaturedInAppsEnabled: true,
            fullFeaturedInAppDisplayEnabled: false, // pause until login
        ...
});
```

To change it while the app is running, for example after login:

```javascript
mobileMessaging.setFullFeaturedInAppDisplayEnabled(
    true,
    () => console.log('In-App messages display allowed'),
    error => console.log('Error: ' + error.description),
);

mobileMessaging.getFullFeaturedInAppDisplayEnabled(enabled => {
    console.log('In-App messages display allowed: ' + enabled);
});
```

The success callback of `setFullFeaturedInAppDisplayEnabled` is called once the value is applied, not when an In-App message appears. Call it after `init`: before that, the error callback is called with the error code `NOT_INITIALIZED`. Before `init`, `getFullFeaturedInAppDisplayEnabled` returns the default value, `true`.

How it works:
- While the display is paused, In-App messages are still received, their delivery is reported and the [`messageReceived`](Library-events) event is triggered. They are just not shown.
- Only the most recent In-App message (by send time) is kept. Older ones are dropped and never shown, even if they arrive later.
- When you allow the display again, the latest message is shown right away if the app is in the foreground and the message hasn't expired. If the app is in the background, it is shown when the app comes to the foreground.
- The kept message is held in memory only. If the app process ends, it is lost. The value set with `setFullFeaturedInAppDisplayEnabled` isn't stored either: every `init` starts from `fullFeaturedInAppDisplayEnabled` in the configuration, so call the setter again after each app start (for example, once the user is logged in).
- Pausing doesn't close a message that is already on the screen.
- A message is marked as [seen](Message-seen-status) only when it is actually shown.
- [Mirror push notifications](Mirror-push-notifications) are not affected.
- [Depersonalization](Users-and-installations#depersonalization) drops the kept message, but doesn't change the setting.

The behavior is the same on Android and iOS. For more details, see [In-App messages on Android](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In-app-messages#pausing-in-app-messages-display) and [on iOS](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/In-app-messages#pausing-in-app-messages-display).

### Deep-link button actions

To open an application screen from an in-app button, configure its deep-link action and handle `actionTapped` in your app. Navigation happens when the user taps the button, not when the message is received.

Follow the [deep-link guide](How-to-use-%22deeplink%22-to-land-user-to-a-particular-app-page%3F) for setup and a cross-platform example.

### Android

For more information about In-App messages on Android platform, please refer to [Android SDK In-App messages documentation](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In-app-messages)

### iOS

For more information about In-App messages on iOS platform, please refer to [iOS SDK In-App messages documentation](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/In-app-messages)
