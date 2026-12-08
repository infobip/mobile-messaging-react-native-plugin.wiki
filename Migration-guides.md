* [Migration from `15.x` to `16.0.0`](#migration-from-15x-to-1600)
* [Migration from `15.0.x` to `15.1.0`](#migration-from-150x-to-1510)
* [Migration from `14.x.x` to `15.0.0`](#migration-from-14xx-to-1500)
* [Migration from `14.7.x` to `14.8.x`](#migration-from-147x-to-148x)
* [Migration from `14.4.x` to `14.7.0`](#migration-from-144x-to-1470)
* [Migration from `14.3.x` to `14.4.0`](#migration-from-143x-to-1440)
* [Migration from `14.1.x` to `14.2.0`](#migration-from-141x-to-1420)
* [Migration from `13.x.x` to `14.0.0`](#migration-from-13xx-to-1400)
* [Migration from `13.x.x` to `13.11.x`](#migration-from-13xx-to-1311x)
* [Migration from `13.2.x` to `13.7.x`](#migration-from-132x-to-137x)
* [Migration from `13.1.x` to `13.2.x`](#migration-from-131x-to-132x)
* [Migration from `12.x.x` to `13.0.x`](#migration-from-12xx-to-130x)
* [Migration from `12.2.x` to `12.3.x`](#migration-from-122x-to-123x)
* [Migration from `11.0.x` to `12.0.0`](#migration-from-110x-to-120x)
* [Migration from `10.0.x` to `11.0.0`](#migration-from-100x-to-110x)
* [Migration from `9.4.x` to `10.0.0`](#migration-from-94x-to-100x)
* [Migration from `9.3.x` to `9.4.x`](#migration-from-93x-to-94x)
* [Migration from `9.2.3` to `9.3.0`](#migration-from-92x-to-93x)
* [Migration from `8.x` to `9.x`](#migration-from-8x-to-9x)
* [Migration from `8.3.x` to `8.4.x`](#migration-from-83x-to-84x)
* [Migration from `7.x` to `8.x`](#migration-from-7x-to-8x)
* [Migration from `6.x` to `7.x`](#migration-from-6x-to-7x)
* [Migration from `6.1.0` to `6.2.0`, in case you are getting rid of `use_frameworks!` in the `Podfile`](#migration-from-610-to-620-in-case-you-are-getting-rid-of-use_frameworks-in-the-podfile)
* [Migration from `5.x` to `6.x`](#migration-from-5x-to-6x)
* [Migration from `4.x` to `5.x`](#migration-from-4x-to-5x)
* [Migration from `3.x` to `4.x`](#migration-from-3x-to-4x)

## Migration from `15.x` to `16.0.0`

Starting from plugin 16.0.0, iOS supports **Swift Package Manager (SPM) only**. This is a breaking change for apps integrated with CocoaPods. The plugin’s `ios/Package.swift` declares the compatible native SDK dependency.

### What changed

- **CocoaPods integration is DEPRECATED** and not supported from this version onwards, because CocoaPods Trunk is read-only from December 2nd, 2026. The plugin no longer ships a `.podspec`. Plugin versions before `16.0.0` keep working with CocoaPods, but receive no updates.
- **Requirements:** React Native 0.87.0 or higher and NodeJS 22.13.0 or higher.
- **`MobileMessagingPluginApplicationDelegate` moved to the native SDK:** it is now provided by the Mobile Messaging iOS SDK's `MobileMessaging` module instead of the plugin's `MobileMessagingReactNative` module. Its API is unchanged.
- **Objective-C `AppDelegate.m` is no longer supported:** SPM integration requires a Swift `AppDelegate.swift`.

### Migration steps

#### 1. Migrate to Swift Package Manager

Follow the [SwiftPM setup for 16.x](Swift-Package-Manager-integration#use-plugin-16x) and choose plugin version `^16.0.0`. If your app still uses CocoaPods, deintegrate it during migration. If it already uses SwiftPM on 15.x, refresh the package integration after updating the plugin.

#### 2. Update the AppDelegate import

In `AppDelegate.swift`, import `MobileMessaging` (and remove `import MobileMessagingReactNative` or the `#if canImport(MobileMessagingReactNative)` conditional import, if you used them):

| Old (15.1.0–15.x with SPM) | New (16.0.0) |
| --- | --- |
| `import MobileMessagingReactNative` | `import MobileMessaging` |

The call itself stays the same: `MobileMessagingPluginApplicationDelegate.install()`.

#### 3. Notification Service Extension

If your Notification Service Extension was integrated with CocoaPods, re-link it with SPM as described in the [iOS SDK migration guide](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Migration-guides#migration-guide-from-15x-to-16x).

### In-App messages

Since this version, you can pause the display of [In-App messages](In-app-messages) and allow it again while the app is running, for example to show them only after the user has logged in. Use `fullFeaturedInAppDisplayEnabled` in the `init` configuration for the initial value, and `setFullFeaturedInAppDisplayEnabled(enabled, onSuccess, onError)` / `getFullFeaturedInAppDisplayEnabled(onResult)` at runtime. While paused, only the most recent In-App message (by send time) is kept, in memory, and it is shown once the display is allowed again. No changes are needed if you don't use it: the display is allowed by default. See [Pausing In-App messages display](In-app-messages#pausing-in-app-messages-display).

Other changes to In-App messages:
- Android: In-App messages are now also shown in the first session after the app was started, before it went to the background and back once.
- Android: an In-App message that arrives while the app is in the background is kept in memory only, so it is no longer shown after the app process was killed.
- Android: a pop-up or fullscreen In-App message closed by tapping outside it no longer blocks In-App messages and Mirror push notifications that are waiting to be shown.
- iOS: an In-App message is marked as seen only when it is actually shown, no longer as soon as its content has loaded.
- iOS: a Mirror push notification with an image no longer blocks In-App messages and Mirror push notifications that are waiting to be shown.

## Migration from `15.0.x` to `15.1.0`

Starting from [version 15.1.0](https://github.com/infobip/mobile-messaging-react-native-plugin/releases/tag/15.1.0), the iOS side of the plugin supports **Swift Package Manager (SPM)** as an alternative to CocoaPods. There are no breaking changes, and React Native 0.87.0 is supported as well.

### Swift Package Manager support (iOS)

> ### Notice
> From version `16.0.0`, CocoaPods integration is **DEPRECATED** and not supported. See [Migration from `15.x` to `16.0.0`](#migration-from-15x-to-1600).

This is an additive change, as existing CocoaPods-based apps keep working with no changes required. The plugin will still get CocoaPods updates until the CocoaPods Trunk is scheduled to become permanently read-only on December 2nd, 2026. After that date, the iOS side of the plugin will only be updated via Swift Package Manager.

- **Stay on CocoaPods (no action required):** update the plugin version and run `pod install` from the `ios` folder as before.
- **Migrate to SPM (recommended):** requires React Native 0.87.0 or higher and NodeJS 22.13.0 or higher. See the [15.x Swift Package Manager setup](Swift-Package-Manager-integration#stay-on-plugin-15x).

## Migration from `14.x.x` to `15.0.0`
Starting from [version 15.0.0](https://github.com/infobip/mobile-messaging-react-native-plugin/releases/tag/15.0.0), support for React Native version 0.86.0 is provided.
Minimum supported version for Android is 24. 


## Migration from `14.7.x` to `14.8.x`

Starting from [version 14.8.0](https://github.com/infobip/mobile-messaging-react-native-plugin/releases/tag/14.8.0), the Notification Service Extension has been separated into a standalone module called `MobileMessagingNotificationExtension`. This lightweight module has **zero dependencies** on the main `MobileMessaging` SDK, resulting in a significantly smaller extension binary and improved extension reliability.

### What changed

- The extension no longer imports the full `MobileMessaging` SDK. Instead, it uses the standalone `MobileMessagingNotificationExtension` module.
- The `mmine` Ruby Gem (version 2.0.0+) now generates extension code that imports `MobileMessagingNotificationExtension` instead of `MobileMessaging`.
- The `--application-code` and `--static-linkage` flags have been removed from `mmine` — they are no longer needed.

### Migration steps

#### 1. Update the Infobip Mobile Messaging React Native Plugin version to the latest one

```bash
$ npm install infobip-mobile-messaging-react-native-plugin@latest --save
```

#### 2. Update/install mmine gem

```bash
$ sudo gem install mmine
```

Verify you have version **2.0.0** or later:
```bash
$ gem list mmine
```

#### 3. Remove the old Notification Service Extension

In Xcode:
1. Select the `MobileMessagingNotificationServiceExtension` target in your project navigator.
2. Delete the target (select the target, press **Delete** or right-click > Delete).
3. Remove all files associated with the extension group: `NotificationService.swift`, `Info.plist`, and the `.entitlements` file.
4. Remove the extension target entry from your Podfile (the block containing `MobileMessagingNotificationExtension` or `inherit! :search_paths`), then run `pod deintegrate` followed by `pod install` to clean up stale build settings.

#### 4. Re-integrate the extension

Follow the [Delivery improvements and rich content notifications](Delivery-improvements-and-rich-content-notifications) guide to set up the new extension using `mmine integrate`.

### Custom NotificationService.swift

If you have customised your `NotificationService.swift` (e.g. modifying notification content, handling badge counts, or supporting multiple push providers), you will need to update your code after re-integration:

| Old (14.7.x) | New (14.8.x) |
| --- | --- |
| `import MobileMessaging` | `import MobileMessagingNotificationExtension` |
| `MM_MTMessage.isCorrectPayload(userInfo)` | `MobileMessagingNotificationServiceExtension.isCorrectPayload(userInfo as? [String: Any] ?? [:])` |

The `MobileMessagingNotificationServiceExtension.didReceive` and `serviceExtensionTimeWillExpire` APIs remain the same.


## Migration from `14.4.x` to `14.7.0`

From this version onwards, we've added support for [ReactNative 0.84.0](https://github.com/facebook/react-native/releases/tag/v0.84.0), also we've added support for Android 16.
This is a major version update, so you may need to update your project to be compatible with the new version of ReactNative.
For the update of your project, you might find useful [React Native Upgrade Helper](https://react-native-community.github.io/upgrade-helper/) as we updated from previous 0.81.6 to 0.84.

## Migration from `14.3.x` to `14.4.0`

See the detailed migration guide: [Migration-from-14.3.x-to-14.4.0](migration-from-14.3.x-to-14.4.0)

## Migration from `14.1.x` to `14.2.0`

### Changes for logging configuration

The `logging` parameter has been moved from iOS-specific configuration to the root level, making it available for both iOS and Android platforms.

If you were previously using the iOS-specific configuration `ios: { logging: true }`, update your code to use the root-level parameter:

**Before:**
```javascript
{
    ios: {
        logging: true,
        notificationTypes: ['alert', 'badge', 'sound'],
    }
}
```

**After:**
```javascript
{
    logging: true,
    ios: {
        notificationTypes: ['alert', 'badge', 'sound'],
    }
}
```

For more information, see [How to enable logging](How-to-enable-logging).

## Migration from `13.x.x` to `14.0.0`
From this version onwards, we've started support of React Native with new architecture. On this page you can learn how to [Switch beetween the React Native architectures](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/Switching-Between-React-Native-Architectures).

## Migration from `13.x.x` to `13.11.x`
From this version onwards, we've started support of React Native 0.79 without new architecture. As result, the minimum deployment target for iOS has changed to 15.1.

## Migration from `13.2.x` to `13.7.x`
From this version onwards, we've updated the way cold-start events are being handled.

## Migration from `13.1.x` to `13.2.x`
From the React Native plugin version 13.2.0 onwards, minimum deployment target for iOS has changed to 13.4.

## Migration from `12.x.x` to `13.0.x`

From this version onwards, we've added support for [ReactNative 0.75.4](https://github.com/facebook/react-native/releases/tag/v0.75.4).
This is a major version update, so you may need to update your project to be compatible with the new version of ReactNative.
For the update of your project, you might find useful [React Native Upgrade Helper](https://react-native-community.github.io/upgrade-helper/) as we updated from previous 0.70 to 0.75, and it is considered bigger version update.

### Changes for Android
Updated build tools from 7.2.2 to 8.5.2. Also, updated gradle from 7.3.3 to 8.9 (gradle wrapper).

## Migration from `12.2.x` to `12.3.x`

As of this version Geofencing feature has been removed.

If you used this feature you might have geo messages table remain in the device's database. To remove it consult [Android SDK documentation](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Migration-guide#deprecated-geofencing-feature).

Scheduled jobs for Geofencing are no longer supported, more info in [Android SDK documentation](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Migration-guide#deprecated-geofencing-feature).

## Migration from `11.0.x` to `12.0.x`

Since this version we've added support for [Inbox](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/Inbox).

## Migration from `10.0.x` to `11.0.x`

### Changes for library events

From version 11.0.0 onwards, library events no longer contain `eventName` in the event body. You need to implement distinguished subscriptions to the required events, as described in [Library events](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/Library-events).

## Migration from `9.4.x` to `10.0.x`

Since this version we've added support for [In-App messages](In-app-messages).

## Migration from `9.3.x` to `9.4.x`

### Changes for Android

To comply with security recommendations the following changes have been made to the backup policy:

Only shared preferences related to the SDK are being backed up to the cloud, along with the database. Device to device transfer is disabled to avoid registration's data processing issues. These rules can be overridden at the application level. For more information check this [Backup-rules page](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Backup-rules).

[`usesCleartextTraffic`](https://developer.android.com/privacy-and-security/security-config#CleartextTrafficPermitted) is now disabled by default: deeplinks, web views and images should utilize https protocol. In case http needs to be enabled, in your application's AndroidManifest file override the value as following:
```xml
<application
    android:usesCleartextTraffic="true"
    tools:replace="android:usesCleartextTraffic"
    tools:targetApi="m" />
```

## Migration from `9.2.x` to `9.3.x`

### Changes for Android: Geofencing usage

Geofencing is disabled by default starting from this version. In order to enable usage of Geofencing you need to set `withGeofencingModule` to true in your [build.gradle](https://github.com/infobip/mobile-messaging-react-native-plugin/blob/master/Example/android/build.gradle#L10).
```groovy
buildscript {
    ext {
        ...
        withGeofencingModule = true
    }
```

## Migration from `8.x` to `9.x`

### Changes for the webRTCUI

Because the major release of Infobip WebRTC SDK 2.0, content and setup exclusive of [Infobip WebRTC SDK 1.x will be deprecated](https://www.infobip.com/docs/voice-and-video/webrtc#set-up-web-and-in-app-calls) on 31/10/2023. The previous WebRTC application you used must be replaced with two new separate models: [WebRTC Application](https://www.infobip.com/docs/cpaas-x/application-and-entity-management) and WebRTC Push Configuration.

To enable calls you need to set up [WebRTC Push `configurationId`](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/webrtc-calls-and-ui#configuration-setup) and pass it to
`configuration` object instead of deprecated `applicationId`.

Replace old configuration:

```javascript
configuration = {
    ...
    webRTCUI: {
        applicationId: 'your webrtc application id'
    },
    ...
};
```

with new:

```javascript
configuration = {
    ...
    webRTCUI: {
        configurationId: 'your webrtc configuration id'
    },
    ...
};
```

## Migration from `8.3.x` to `8.4.x`
If you used customization previously, you will need to replace:
```javascript
mobileMessaging.setupiOSChatSettings({
        title: 'Chat title',
        sendButtonColor: '#FF0000',
        navigationBarItemsColor: '#FF0000',
        navigationBarColor: '#FFFF00',
        navigationBarTitleColor: '#FF0000',
})
```
with:
```javascript
MobileMessaging.setupChatSettings(
	toolbarTitle: 'Chat title',
    sendButtonTintColor: '#FF0000',
    toolbarTintColor: '#FF0000',
    toolbarBackgroundColor: '#FFFF00',
    toolbarTitleColor: '#FF0000',
)
```
this settings will be applied for both platform instead of iOS only.

> ## Notice:
> If you used Android settings in the styles.xml or string.xml, they will be overridden by `Mobile Messaging.setupChatSettings` method.

## Migration from `7.x` to `8.x`
Support for RN 0.70.7 version was introduced and iOS minimum deployment target changed to 12.4.

## Migration from `6.x` to `7.x`
Added option to register to `POST_NOTIFICATIONS` [permission for Android 13](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/Android-13-Notification-Permission-Handling). Added [multi-threading feature](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/In%E2%80%90app-chat#multiple-chat-threads) for in-app chat.

#### Changes in Android SDK versions:
 * compileSdkVersion was changed from 31 to 33
 * targetSdkVersion was changed from 31 to 33

## Migration from `6.1.0` to `6.2.0`, in case you are getting rid of `use_frameworks!` in the `Podfile`
Starting from the [6.2.0]() plugin version it's not mandatory to have `use_frameworks!` in the `Podfile`. If you want to get rid of `use_frameworks!` you need to :
1. Remove `use_frameworks!` from the `Podfile`, then from the `ios` folder call `pod deintegrate & pod update`.
2. Perform `mmine integrate` command from the [guide about Notification Extension Integration](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/Delivery-improvements-and-rich-content-notifications#setting-up-xcode-project)
3. Make cleanup from the xCode `Product->Clean Build Folder` and remove Derived Data `rm -rf ~/Library/Developer/Xcode/DerivedData/*`

> ## Notice:
> [Manual plugin integration for iOS](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/Manual-plugin-integration-for-iOS-(in-case-your-dependencies-do-not-support-%60use_frameworks!%60)) is deprecated, because plugin can be integrated without `use_frameworks!`. If you have used Manual integration before, you need to follow [the recommendations of how to return back to automatic integration](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/Manual-plugin-integration-for-iOS-(in-case-your-dependencies-do-not-support-%60use_frameworks!%60)#how-to-return-back-to-normal-integration-since-starting-from-620-plugin-version-it-can-be-used-without-use_frameworks) and then [Setup xcode project for Notification Extension](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/Delivery-improvements-and-rich-content-notifications#setting-up-xcode-project).


## Migration from `5.x` to `6.x`
Starting from [6.0.0](https://github.com/infobip/mobile-messaging-react-native-plugin/releases/tag/6.0.0) version we updated react-native to [0.68.0](https://github.com/facebook/react-native/releases/tag/v0.68.0). However [New react-native architecture features](https://reactnative.dev/docs/next/new-architecture-intro) aren't supported yet, so for Android platform in `newArchEnabled=false` should be set into `gradle.properties`, and the flag `RCT_NEW_ARCH_ENABLED` shouldn't be set for iOS platform.
To migrate application you can use [react-native upgrade helper](https://react-native-community.github.io/upgrade-helper/) or just re-create application from scratch using particular react-native version (`react-native init newproject --version 0.68.0`).

### Changes for Android platform
We've migrated Android MobileMessaging SDK used within the plugin to [AndroidX](https://developer.android.com/jetpack/androidx/migrate), changed `com.google.firebase:firebase-messaging` to `22.0.0` version which has some breaking changes, changed `com.google.android.gms:play-services-location` version to `18.0.0`.

#### Changes in Android SDK versions:
 * compileSdkVersion was changed from 29 to 31
 * targetSdkVersion was changed from 29 to 31

#### Changes in registering for push notifications in Firebase:

Please check [Registration for push notifications in Firebase documentation](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/Applying-Firebase-configuration-in-MobileMessaging-SDK)

#### Security improvements

Starting from [6.0.0](https://github.com/infobip/mobile-messaging-react-native-plugin/releases/tag/6.0.0) version we removed deprecated ECB cryptor from our Android MobileMessaging SDK, so if you have installations of the application with MobileMessaging plugin version < [3.0.0](https://github.com/infobip/mobile-messaging-react-native-plugin/releases/tag/3.0.0) (it actually means that data encrypted with old algorithm needs to be migrated), add `withCryptorMigration = true` into `android/build.gradle` extra properties:
```groovy
buildscript {
    ext {
        ...
        withCryptorMigration = true
    }
```
Additionally you can check how it's set in [Example app](https://github.com/infobip/mobile-messaging-react-native-plugin/blob/master/Example/android/build.gradle#L10).

#### Geofencing changes

Additionally following permissions will be added automatically to the `AndroidManifest.xml`:
```
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" />
```

In case you aren't using geo, you can add it to the `/android/app/src/main/AndroidManifest.xml` so permissions won't be requested:
```
<manifest ... xmlns:tools="http://schemas.android.com/tools">
    ...
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" tools:node="remove"  />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" tools:node="remove"  />
    <uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" tools:node="remove"  />
    ...
</manifest>
```

Procedure of requesting permissions changed, please check [Geofencing guide for Android](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/Geofencing#android).

## Migration from `4.x` to `5.x`
Starting from [5.0.0](https://github.com/infobip/mobile-messaging-react-native-plugin/releases/tag/5.0.0) version we updated react-native to [0.66.3](https://github.com/facebook/react-native/releases/tag/v0.66.3). To migrate application you can use [react-native upgrade helper](https://react-native-community.github.io/upgrade-helper/) or just re-create application from scratch using particular react-native version (`react-native init newproject --version 0.66.3`).

### Deprecations:
- `register(eventName, handler)` is deprecated, for react-native version >= 0.65 `subscribe(eventName, handler) : EmitterSubscription` should be used.
- `unregister(eventName, handler)` is deprecated, for react-native version >= 0.65 `unsubscribe(subscription)` should be used.

```diff

  componentDidMount() {
-      mobileMessaging.register(event, this.handleMobileMessagingEvent);
+      this.subscription = mobileMessaging.subscribe("notificationTapped", this.handleMobileMessagingEvent);
  }

  componentWillUnmount() {
-      mobileMessaging.unregister(event, this.handleMobileMessagingEvent);
+      mobileMessaging.unsubscribe(this.subscription);
  }
```

## Migration from `3.x` to `4.x`

Starting from [4.0.0](https://github.com/infobip/mobile-messaging-react-native-plugin/releases/tag/4.0.0) version we updated react-native to [0.64.2](https://github.com/facebook/react-native/releases/tag/v0.64.2). To migrate application you can use [react-native upgrade helper](https://react-native-community.github.io/upgrade-helper/) or just re-create application from scratch using particular react-native version (`react-native init newproject --version 0.64.2`).

You may face `cycle in dependencies between targets '<Your main target>' and 'FBReactNativeSpec'` error while building project for iOS, it's [known react-native issue](https://github.com/facebook/react-native/issues/31034), we solved it for our [Example project](https://github.com/infobip/mobile-messaging-react-native-plugin/blob/master/Example/ios/Podfile#L35) by adding following to Podfile:
```
target 'Example' do
  ...
  post_install do |installer|
    react_native_post_install(installer)

    #fix for issue https://github.com/facebook/react-native/issues/31034
    installer.pods_project.targets.each do |target|
        if (target.name&.eql?('FBReactNativeSpec'))
          target.build_phases.each do |build_phase|
            if (build_phase.respond_to?(:name) && build_phase.name.eql?('[CP-User] Generate Specs'))
              target.build_phases.move(build_phase, 0)
            end
          end
        end
      end
    #end of fix

  end
end
```
