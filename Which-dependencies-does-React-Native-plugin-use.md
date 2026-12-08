# Which dependencies does React Native plugin use?

The Infobip Mobile Messaging SDK plugin for React Native uses various open-source dependencies across React Native, Android native and iOS native layers. This page lists all dependencies with their respective licenses to provide transparency about what libraries are included when you integrate our plugin.

The plugin is licensed under [Apache License 2.0](https://github.com/infobip/mobile-messaging-react-native-plugin/blob/master/LICENSE).

## React Native Plugin Dependencies

React Native dependencies are specified in [`package.json`](https://github.com/infobip/mobile-messaging-react-native-plugin/blob/master/package.json):

| Dependency                      | License | Link                                                                  |
|---------------------------------|---------|-----------------------------------------------------------------------|
| React                           | MIT     | [License](https://github.com/facebook/react/blob/main/LICENSE)        |
| React Native                    | MIT     | [License](https://github.com/facebook/react-native/blob/main/LICENSE) |
| @react-native/codegen           | MIT     | [License](https://github.com/facebook/react-native/blob/main/LICENSE) |
| metro-react-native-babel-preset | MIT     | [License](https://github.com/facebook/react-native/blob/main/LICENSE) |

## Android Native Dependencies

Android dependencies are specified in [`android/build.gradle`](https://github.com/infobip/mobile-messaging-react-native-plugin/blob/master/android/build.gradle)

| Dependency                                                                                                                                                   | License              | Link                                                                                               |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------|----------------------------------------------------------------------------------------------------|
| [Android Annotation](https://developer.android.com/jetpack/androidx/releases/annotation)                                                                     | Apache 2.0           | [License](https://developer.android.com/license)                                                   |
| [Android Material Components](https://github.com/material-components/material-components-android)                                                            | Apache 2.0           | [License](https://github.com/material-components/material-components-android/blob/master/LICENSE)  |
| [AndroidX ExifInterface](https://developer.android.com/jetpack/androidx/releases/exifinterface)                                                              | Apache 2.0           | [License](https://developer.android.com/license)                                                   |
| [AndroidX ViewBinding](https://developer.android.com/topic/libraries/view-binding)                                                                           | Apache 2.0           | [License](https://developer.android.com/license)                                                   |
| [Google Firebase Messaging](https://github.com/firebase/firebase-android-sdk/tree/main/firebase-messaging)                                                   | Apache 2.0           | [License](https://github.com/firebase/firebase-android-sdk?tab=Apache-2.0-1-ov-file#readme)        |
| [Google Play Services Base](https://developers.google.com/android/guides/setup?device=phone-tablet)                                                          | Proprietary (Google) | [License](https://developers.google.com/terms)                                                     |
| [Infobip Mobile Messaging Android Chat SDK](https://github.com/infobip/mobile-messaging-sdk-android/tree/master/infobip-mobile-messaging-android-chat-sdk)   | Apache 2.0           | [License](https://github.com/infobip/mobile-messaging-sdk-android?tab=Apache-2.0-1-ov-file#readme) |
| [Infobip Mobile Messaging Android Inbox SDK](https://github.com/infobip/mobile-messaging-sdk-android/tree/master/infobip-mobile-messaging-android-inbox-sdk) | Apache 2.0           | [License](https://github.com/infobip/mobile-messaging-sdk-android?tab=Apache-2.0-1-ov-file#readme) |
| [Infobip Mobile Messaging Android Resources](https://github.com/infobip/mobile-messaging-sdk-android/tree/master/infobip-mobile-messaging-android-resources) | Apache 2.0           | [License](https://github.com/infobip/mobile-messaging-sdk-android?tab=Apache-2.0-1-ov-file#readme) |
| [Infobip Mobile Messaging Android SDK](https://github.com/infobip/mobile-messaging-sdk-android)                                                              | Apache 2.0           | [License](https://github.com/infobip/mobile-messaging-sdk-android?tab=Apache-2.0-1-ov-file#readme) |
| [Infobip RTC UI](https://github.com/infobip/mobile-messaging-sdk-android/tree/master/infobip-rtc-ui) *(optional)*                                            | Apache 2.0           | [License](https://github.com/infobip/mobile-messaging-sdk-android?tab=Apache-2.0-1-ov-file#readme) |
| [Kotlin stdlib](https://kotlinlang.org/api/core/kotlin-stdlib/)                                                                                              | Apache 2.0           | [License](https://github.com/JetBrains/kotlin/blob/master/license/LICENSE.txt)                     |
| [React Android](https://github.com/facebook/react-native)                                                                                                    | MIT                  | [License](https://github.com/facebook/react-native/blob/main/LICENSE)                              |

## iOS Native Dependencies

iOS dependencies are specified in [`ios/Package.swift`](https://github.com/infobip/mobile-messaging-react-native-plugin/blob/master/ios/Package.swift) for Swift Package Manager, the only supported integration from plugin version `16.0.0`. Plugin versions before `16.0.0` also shipped a CocoaPods `.podspec` (**DEPRECATED**), which used the `MobileMessaging/Core`, `MobileMessaging/InAppChat`, `MobileMessaging/Inbox` and `MobileMessaging/WebRTCUI` subspecs instead of the products below.

| Library                                                                          | License    | Links                                                                                           |
|----------------------------------------------------------------------------------|------------|-------------------------------------------------------------------------------------------------|
| [React Native](https://github.com/facebook/react-native)                         | MIT        | [License](https://github.com/facebook/react-native/blob/main/LICENSE)                           |
| [MobileMessaging](https://github.com/infobip/mobile-messaging-sdk-ios)           | Apache 2.0 | [License](https://github.com/infobip/mobile-messaging-sdk-ios/blob/master/LICENSE)              |
| [MobileMessagingLogging](https://github.com/infobip/mobile-messaging-sdk-ios)    | Apache 2.0 | [License](https://github.com/infobip/mobile-messaging-sdk-ios/blob/master/LICENSE)              |
| [InAppChat](https://github.com/infobip/mobile-messaging-sdk-ios)                 | Apache 2.0 | [License](https://github.com/infobip/mobile-messaging-sdk-ios/blob/master/LICENSE)              |
| [MobileMessagingInbox](https://github.com/infobip/mobile-messaging-sdk-ios)      | Apache 2.0 | [License](https://github.com/infobip/mobile-messaging-sdk-ios/blob/master/LICENSE)              |
| [WebRTCUI](https://github.com/infobip/mobile-messaging-sdk-ios)                  | Apache 2.0 | [License](https://github.com/infobip/mobile-messaging-sdk-ios/blob/master/LICENSE) *(optional)* |

**Note**: The MobileMessaging iOS SDK includes vendored dependencies in its repository. For details about iOS SDK dependencies including the vendor folder, see [Which dependencies does iOS SDK use?](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Which-dependencies-does-iOS-SDK-use)

