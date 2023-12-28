It is possible to enable geofencing engine inside Mobile Messaging. In this case `geofencingEnabled` shall be set to true in [initialization configuration](https://github.com/infobip/mobile-messaging-react-native-plugin#initialization-configuration). Appropriate permissions should be also requested or configured for your application prior to initialization of library. Initialization will fail if there are no appropriate permissions.

### Android

Geofencing is disabled by default starting from version [9.3.0](https://github.com/infobip/mobile-messaging-react-native-plugin/releases/tag/9.3.0). In order to enable it, you need to set `withGeofencingModule` to true in your `build.gradle` file:
```groovy
buildscript {
    ext {
        ...
        withGeofencingModule = true
    }
```

All required manifest components are merged to application manifest automatically by manifest merger. Please include [geo-related components](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Android-Manifest-components#geo) to`/android/app/src/main/AndroidManifest.xml` manually if manifest merger was disabled.

For Android versions bigger than 6.0 Marshmallow, it's important to [request location permission](https://developer.android.com/training/location/permissions) from user manually:

- For API > 29 (Android > 10), `ACCESS_FINE_LOCATION` and `ACCESS_COARSE_LOCATION` needs to be requested and if granted then also `ACCESS_BACKGROUND_LOCATION`
- For API 29 (Android 10) `ACCESS_FINE_LOCATION` and `ACCESS_COARSE_LOCATION` needs to be requested
- For API < 29 (Android < 10) only `ACCESS_FINE_LOCATION` is required.

Starting from [6.0.0](https://github.com/infobip/mobile-messaging-react-native-plugin/releases/tag/6.0.0) version you can use MobileMessaging plugin to request permissions automatically - [Requesting Geo permissions automatically](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/Requesting-Geo-permissions-for-Android-automatically)

After that Mobile Messaging plugin can be initialized with geofencing enabled.


### iOS

Make sure to include `NSLocationWhenInUseUsageDescription` and `NSLocationAlwaysUsageDescription` keys in your app’s `Info.plist`. These keys let you describe the reason your app accesses the user’s location information. Mobile Messaging library will request location permission by itself. iOS will use the values of these keys in the alert panel displayed to the user when requesting permission to use location services.

> **Important**:
For iOS 11 compatibility you are additionally required to include the `NSLocationAlwaysAndWhenInUseUsageDescription` key in your app's Info.plist file. If this key is not present, authorization requests fail immediately ([Documentation](https://developer.apple.com/documentation/corelocation/choosing_the_authorization_level_for_location_services/request_always_authorization)).
