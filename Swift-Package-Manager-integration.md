# Swift Package Manager Integration

Swift Package Manager (SPM) support starts with plugin **15.1.0**. Choose the instructions for your plugin version:

| Plugin version | Dependency manager on iOS | Swift delegate import with SPM |
|---|---|---|
| [15.1.0 through 15.x](#stay-on-plugin-15x) | SwiftPM (experimental) or [CocoaPods](#staying-on-cocoapods) | `MobileMessagingReactNative` |
| [16.x](#use-plugin-16x) | SwiftPM only | `MobileMessaging` |

> SwiftPM support uses the experimental `react-native spm` command, introduced in **React Native 0.87**. A 15.x app can switch to SwiftPM without upgrading the plugin major version. To upgrade the plugin itself, see the [15.x → 16.0.0 migration guide](Migration-guides#migration-from-15x-to-1600).

---

## Background

The plugin ships a `Package.swift` manifest under `ios/Package.swift`, which is integrated by running `npx react-native spm`. From version `16.0.0`, the plugin no longer ships a `.podspec`.

- The `react-native spm` command reads the `Package.swift` of every native dependency and injects them, together with the React Native core, into your `.xcodeproj`.
- The plugin's `Package.swift` fetches the Mobile Messaging native SDK from the [mobile-messaging-sdk-ios](https://github.com/infobip/mobile-messaging-sdk-ios) repository.
- Other native dependencies of your app that don't ship a `Package.swift` need one generated with `npx react-native spm scaffold` (see [step 4](#4-generate-missing-packageswift-manifests)). `react-native spm` does not generate them automatically.
---

## Prerequisites for SPM

To use SPM you need:

- **React Native 0.87.0 or higher**
- **NodeJS 22.13.0 or higher**
- **Xcode 16 or higher**
- **iOS deployment target 15.1 or higher**
- **Swift `AppDelegate`**

---

## Migrating from CocoaPods to SPM

### 1. Update the plugin

Both paths require React Native **0.87.0 or newer** for SwiftPM. Choose one plugin version in your project's `package.json`:

#### Stay on plugin 15.x

Use plugin **15.1.0 or later in the 15.x line**. You do not need to upgrade to 16.x to migrate the app to SwiftPM:

```json
"dependencies": {
    "react-native": "^0.87.0",
    "infobip-mobile-messaging-react-native-plugin": "^15.1.0"
}
```

#### Use plugin 16.x

For the SwiftPM-only release:

```json
"dependencies": {
    "react-native": "^0.87.0",
    "infobip-mobile-messaging-react-native-plugin": "^16.0.0"
}
```

Then install:

```bash
npm install
```

### 2. Disable automatic `pod install`

`react-native run-ios` runs `pod install` automatically whenever a `Podfile` is present. Disable it in your `react-native.config.js`:

```js
module.exports = {
  project: {
    ios: { automaticPodsInstallation: false },
  },
};
```

### 3. (Optional) Enable WebRTC UI

The SPM integration does **not** download or link WebRTCUI by default (it replaces the deprecated CocoaPods `$WebRTCUIEnabled` setting in the `Podfile`). To enable it, add the following to your app's `package.json`:

```json
"infobipMobileMessaging": {
  "webRTCUI": true
}
```

### 4. Generate missing `Package.swift` manifests

If any other native dependency of your app doesn't ship a `Package.swift`, the next step fails with `MissingManifestError`. Generate the missing manifests from the project root:

```bash
npx react-native spm scaffold
```

The generated files live in `node_modules`, so `npm install` removes them. To keep them, persist each one with [patch-package](https://github.com/ds300/patch-package) and commit the patch:

```bash
npx patch-package <dependency-name>
```

Alternatively, re-run `npx react-native spm scaffold` after every install.

Generated manifests may need manual fixes. See [A generated `Package.swift` does not work](#a-generated-packageswift-does-not-work).

### 5. Remove CocoaPods and add the SPM packages

If migrating an existing CocoaPods project, run from the project root:

```bash
npx react-native spm add --deintegrate
```

The `--deintegrate` flag runs `pod deintegrate` and removes the React Native integration from your `Podfile` before injecting the Swift packages into your `.xcodeproj`. On an app already using SwiftPM, run `npx react-native spm --yes` instead.

If you get errors from the CocoaPods cache, remove the leftover CocoaPods files and run the command again:

```bash
cd ios
bundle exec pod deintegrate
rm -rf Pods YourApp.xcworkspace
cd ..
```

### 6. Update the AppDelegate

Open `ios/YourApp.xcodeproj` in Xcode. Use a Swift `AppDelegate.swift` and call `MobileMessagingPluginApplicationDelegate.install()` once in the existing `application(_:didFinishLaunchingWithOptions:)` implementation, keeping your React Native startup code.

- **15.1.0 through 15.x with SwiftPM:** add `import MobileMessagingReactNative`. The plugin provides the delegate.
- **16.x:** add `import MobileMessaging`. The native SDK provides the delegate.

For example, on **16.x**:

```swift
import UIKit
import React
import MobileMessaging

@main
class AppDelegate: UIResponder, UIApplicationDelegate {
  func application(
    _ application: UIApplication,
    didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]? = nil
  ) -> Bool {
    MobileMessagingPluginApplicationDelegate.install()
    ...
  }
}
```

The same `import MobileMessaging` gives you the other `MobileMessaging` APIs in your native code (for example `MobileMessaging.messageHandlingDelegate`). Objective-C `AppDelegate.m` is not supported from version `16.0.0`.

### 7. Build and run

Run the application directly from Xcode by running it from the `YourApp.xcodeproj` project, or run:

```bash
npx react-native run-ios
```

Xcode resolves the SPM graph on the first build, fetching `MobileMessaging` and its dependencies from [mobile-messaging-sdk-ios](https://github.com/infobip/mobile-messaging-sdk-ios).

### Keeping the packages up to date

Re-run the following command after adding, removing or updating native dependencies, or after changing the `webRTCUI` flag:

```bash
npx react-native spm --yes
```

---

## What changes with SPM

| | CocoaPods (**DEPRECATED**, plugin < 16.0.0) | SPM |
|---|---|---|
| Dependency resolution | `pod install` | `npx react-native spm` + Xcode resolves packages at build time |
| Lockfile | `Podfile.lock` | `Package.resolved` |
| Project to open | `YourApp.xcworkspace` | `YourApp.xcodeproj` |
| WebRTC UI opt-in | `$WebRTCUIEnabled = true` in the `Podfile` | `"infobipMobileMessaging": { "webRTCUI": true }` in `package.json` |
| AppDelegate import | `MobileMessaging` | `MobileMessagingReactNative` on 15.1.0–15.x; `MobileMessaging` on 16.x |

---

## Notification Service Extension

To integrate the Notification Service Extension for Rich Notifications and better delivery reporting on iOS with Swift Package Manager, follow the guide [here](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Integration-via-Swift-Package-Manager#notification-service-extension).

---

## Staying on CocoaPods

> ### Notice
> CocoaPods integration is **DEPRECATED** and not supported from plugin version `16.0.0` onwards. This section applies only to plugin versions before `16.0.0`, which receive no further updates.

If you are not ready to migrate, stay on a plugin version before `16.0.0`, keep the existing `ios/Podfile` in your project and run:

```bash
cd ios
bundle exec pod install
```

Plugin versions before `16.0.0` keep their `.podspec` and keep working with CocoaPods, but the iOS part of the plugin receives updates only via Swift Package Manager.

### Switching back from SPM to CocoaPods

```bash
npx react-native spm deinit
git checkout ios/Podfile # restore the Podfile, since --deintegrate removed the React Native integration from it
cd ios && bundle exec pod install
```

This only works with a plugin version before `16.0.0`. Then, in `AppDelegate.swift`, make sure you import `MobileMessaging` (in plugin 15.1.0–15.x, the `MobileMessagingReactNative` module is only available with SPM). Open `ios/YourApp.xcworkspace` (not the `.xcodeproj`) again.

To be able to switch between SPM and CocoaPods without editing the `AppDelegate`, use conditional imports instead, as the [Example app](https://github.com/infobip/mobile-messaging-react-native-plugin/blob/15.4.0/Example/ios/Example/AppDelegate.swift) does:

```swift
import MobileMessaging
#if canImport(MobileMessagingReactNative)
import MobileMessagingReactNative
#endif

...
MobileMessagingPluginApplicationDelegate.install()
```

---

## Troubleshooting

### SPM package resolution fails

Ensure you have a stable internet connection the first time Xcode resolves packages, since it needs to fetch packages from GitHub.

### `No such module 'MobileMessaging'` or `No such module 'MobileMessagingReactNative'`

This usually means that the SPM packages were not injected into the project, or the `.xcworkspace` was opened instead of the `.xcodeproj`. Run `npx react-native spm --yes` from the project root and open `ios/YourApp.xcodeproj`.

### Pods are reinstalled when running `react-native run-ios`

Make sure `automaticPodsInstallation: false` is set in your `react-native.config.js` (see [step 2](#2-disable-automatic-pod-install)).

### WebRTC UI is missing after changing the `webRTCUI` flag

The flag is read when the package manifest is resolved, not at app runtime. After toggling it, re-run `npx react-native spm --yes`. If Xcode still uses the old resolution, use **File > Packages > Reset Package Caches** in Xcode.

### The CLI does not discover the iOS app or the plugin

With React Native 0.87.1 and Community CLI 20.2.0, the Swift Package Manager integration still relies on the CLI's CocoaPods-based discovery:

- The iOS app is only detected when `ios/Podfile` exists (it is not used for `pod install`, but it must be present).
- A library is only autolinked when it ships a podspec. The Mobile Messaging plugin therefore keeps its `.podspec`, even though its native code is built with Swift Package Manager from `ios/Package.swift`.

If either file is missing, `npx react-native spm add` silently leaves the app or the plugin out of the generated package. The project may still build, but without Mobile Messaging.

Do not delete `ios/Podfile` or the plugin's podspec. To check discovery with your exact CLI version, run:

    npx react-native config

and verify that `project.ios` is not `null` and that `dependencies["infobip-mobile-messaging-react-native-plugin"].platforms.ios` is not `null`.

### `MissingManifestError` after `npm install`

`Package.swift` files generated by `npx react-native spm scaffold` live in `node_modules` and are removed on reinstall. Re-run `npx react-native spm scaffold`, or persist the files with [patch-package](https://github.com/ds300/patch-package) so they survive installs (see [step 4](#4-generate-missing-packageswift-manifests)).

### A generated `Package.swift` does not work

`npx react-native spm scaffold` generates each `Package.swift` from the dependency's `.podspec`, and doesn't always translate it correctly. Open the generated `node_modules/<dependency>/Package.swift` and fix it by hand, then persist the fix with `npx patch-package <dependency-name>`.

- **`public headers ("include") directory path for '<Dependency>' is invalid`**: the target is missing `sources` and `publicHeadersPath`. List the dependency's iOS source files and point `publicHeadersPath` at their folder, for example:

  ```swift
  path: ".",
  sources: [
      "ios/SomeLibrary.h",
      "ios/SomeLibrary.mm",
  ],
  publicHeadersPath: "ios",
  cSettings: [.headerSearchPath("ios"), .headerSearchPath("."), .unsafeFlags(["-include", "react-native-spm-prefix.h"])],
  ```

  The `-include react-native-spm-prefix.h` flag needs a `react-native-spm-prefix.h` file next to the `Package.swift`. If it's missing, copy it from another scaffolded dependency.

- **The app crashes on launch with `attempt to insert nil object from objects[0]` in `RCTThirdPartyComponentsProvider`**: a native component class isn't compiled into the app. This happens when the dependency's sources are wrapped in `#ifdef RCT_NEW_ARCH_ENABLED` and the generated `Package.swift` doesn't define it. Add the flag to both `cSettings` and `cxxSettings`:

  ```swift
  .unsafeFlags(["-DRCT_NEW_ARCH_ENABLED=1"])
  ```

Before persisting a hand-edited `Package.swift`, remove the `// AUTO-SCAFFOLDED …` comment lines at the top of the file. While that marker is present, `npx react-native spm scaffold` may regenerate the file and overwrite your fixes. Without it, the file is treated as user-managed and left untouched.

When running `npx patch-package`, exclude build output so it doesn't end up in the patch:

```bash
npx patch-package <dependency-name> --exclude '^package\.json$|^android/build/|^\.swiftpm/'
```

The [Example app](https://github.com/infobip/mobile-messaging-react-native-plugin/tree/master/Example/patches) contains such patches, including hand-fixed manifests for `@react-native-clipboard/clipboard` and `@react-native-picker/picker`.
