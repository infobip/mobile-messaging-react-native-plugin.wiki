This page describes how to open a particular application screen using a deep link. It uses the [Example app](https://github.com/infobip/mobile-messaging-react-native-plugin/tree/master/Example); configure your application code first using [How to start Example app](How-to-start-Example-app).

## Send a deep link

Choose a URL scheme and the screens you want to open. The Example uses `com.infobip.mobilemessaging` and two test screens:

```text
com.infobip.mobilemessaging://deeplink/TestDeeplinkingScreen
com.infobip.mobilemessaging://deeplink/TestDeeplinkingScreen/TestDeeplinkingScreen2
```

Screen names are case-sensitive. The second link opens both screens in sequence, leaving the second screen visible.

In [Broadcast](https://portal.infobip.com/broadcast/) or Journeys, select the action for opening an application page/deep link and enter the URL. For API configuration, see [notification and in-app primary button actions](How-to-define-specific-action-on-notification-or-in-app-primary-button-tap(open-url,-deeplink)%3F).

For in-app buttons, also enable `fullFeaturedInAppsEnabled: true` as described in [In-app messages](In-app-messages). Navigation happens when the user taps the notification or button, not when the message is received.

## Handle deep links in your application

### Add the destination screens

Register your screens with React Navigation. The Example registers `TestDeeplinkingScreen` and `TestDeeplinkingScreen2` in [App.tsx](https://github.com/infobip/mobile-messaging-react-native-plugin/blob/master/Example/App.tsx).

Its [HomeScreen.tsx](https://github.com/infobip/mobile-messaging-react-native-plugin/blob/master/Example/screens/HomeScreen.tsx) reads the URL path and navigates to the matching screens:

```typescript
import {URL} from 'react-native-url-polyfill';

function handleDeeplinkEvent(deeplinkUrl: string) {
    const pathSegments = new URL(deeplinkUrl).pathname.split('/').filter(Boolean);
    for (const screenName of pathSegments) {
        navigation.navigate(screenName);
    }
}
```

Adapt this routing to your app, accepting only the schemes and screens you intend to expose. Ensure your navigation container is ready before navigating.

### Handle notification and button taps

Subscribe to both `notificationTapped` and `actionTapped`. Use the Example's [DeeplinkUtils.ts](https://github.com/infobip/mobile-messaging-react-native-plugin/blob/master/Example/utils/DeeplinkUtils.ts) helper to read the deep link on either platform:

```typescript
// In Example/screens/HomeScreen.tsx:
import {getDeeplinkFromTapEvent} from '../utils/DeeplinkUtils';

const handleTap = (eventData: unknown) => {
    const deeplink = getDeeplinkFromTapEvent(eventData);
    if (deeplink) {
        handleDeeplinkEvent(deeplink);
    }
};

const notificationSubscription = mobileMessaging.subscribe('notificationTapped', handleTap);
const actionSubscription = mobileMessaging.subscribe('actionTapped', handleTap);

// During component cleanup:
mobileMessaging.unsubscribe(notificationSubscription);
mobileMessaging.unsubscribe(actionSubscription);
```

When integrating into your own app, copy the helper from the Example and adjust the import path; it is not an exported plugin API.

### Handle application opening by a URL

Use [React Native Linking](https://reactnative.dev/docs/linking) to handle links while the app is running and when it is launched:

```typescript
import {Linking} from 'react-native';

const urlSubscription = Linking.addEventListener('url', ({url}) => {
    handleDeeplinkEvent(url);
});

Linking.getInitialURL()
    .then(url => {
        if (url) {
            handleDeeplinkEvent(url);
        }
    })
    .catch(error => console.warn('Could not read initial URL', error));

// During component cleanup:
urlSubscription.remove();
```

### iOS setup

Register your custom URL scheme as described in the [React Navigation iOS guide](https://reactnavigation.org/docs/deep-linking#ios).

The Example registers `com.infobip.mobilemessaging` under `CFBundleURLTypes` in [Info.plist](https://github.com/infobip/mobile-messaging-react-native-plugin/blob/master/Example/ios/Example/Info.plist). It uses Swift scenes, so [SceneDelegate.swift](https://github.com/infobip/mobile-messaging-react-native-plugin/blob/master/Example/ios/Example/SceneDelegate.swift) also:

- Passes the initial URL from `connectionOptions.urlContexts` into the React Native factory's `launchOptions` when the app starts.
- Forwards subsequent URLs from `scene(_:openURLContexts:)` to `RCTLinkingManager`.

Include both steps when using scenes in your own app. Registering the scheme alone is not enough. Apps without scenes should use the AppDelegate callbacks in the React Navigation guide instead.

### Android setup

Register your custom URL scheme as described in the [React Navigation Android guide](https://reactnavigation.org/docs/deep-linking#android).

The Example's [AndroidManifest.xml](https://github.com/infobip/mobile-messaging-react-native-plugin/blob/master/Example/android/app/src/main/AndroidManifest.xml) already registers `com.infobip.mobilemessaging` with a `VIEW` / `BROWSABLE` intent filter and uses `singleTask` launch mode for `MainActivity`.
