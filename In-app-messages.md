* [Intro](#intro)
* [In-App messages](#in-app-messages)
    * [Enabling In-App messages](#enabling-in-app-messages)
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

### Deep-link button actions

To open an application screen from an in-app button, configure its deep-link action and handle `actionTapped` in your app. Navigation happens when the user taps the button, not when the message is received.

Follow the [deep-link guide](How-to-use-%22deeplink%22-to-land-user-to-a-particular-app-page%3F) for setup and a cross-platform example.

### Android

For more information about In-App messages on Android platform, please refer to [Android SDK In-App messages documentation](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In-app-messages)

### iOS

For more information about In-App messages on iOS platform, please refer to [iOS SDK In-App messages documentation](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/In-app-messages)
