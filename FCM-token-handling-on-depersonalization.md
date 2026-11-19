# FCM token handling on depersonalization

> **Available since version [15.4.0](https://github.com/infobip/mobile-messaging-react-native-plugin/releases/tag/15.4.0)**

By default on Android, after a successful `depersonalize()` call, the SDK deletes (invalidates) the current Firebase Cloud Messaging (FCM) token and requests a new one.

Set `android.appManagedFcmTokenLifecycle` to `true` to disable this automatic token deletion. The SDK also skips requesting a new token during repersonalization when the push registration is invalidated on the server and there is no user data to restore. Your application becomes responsible for token rotation when needed. Depersonalization still detaches the installation from the user and performs the SDK's internal cleanup.

```javascript
import { mobileMessaging } from 'infobip-mobile-messaging-react-native-plugin';

mobileMessaging.init(
    {
        applicationCode: 'your-application-code',
        android: {
            appManagedFcmTokenLifecycle: true,
        },
    },
    () => {
        console.log('Mobile Messaging initialized');
    },
    (error) => {
        console.error('Mobile Messaging initialization failed', error);
    }
);
```

This setting is Android-only and defaults to `false`. Passing `false` or omitting it uses the SDK-managed behavior. The value is applied on every `init()` call.

For token lifecycle behavior and application responsibilities, see the native Android SDK guide: [FCM token handling on depersonalization](https://github.com/infobip/mobile-messaging-sdk-android/wiki/FCM-token-handling-on-depersonalization).
