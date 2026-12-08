# Using Prebuilt React Native Core

> ### Notice
> CocoaPods integration is **DEPRECATED** and not supported from plugin version `16.0.0` onwards. This page (the `RCT_USE_PREBUILT_RNCORE` option of the plugin's `.podspec`) applies only to plugin versions before `16.0.0` integrated with CocoaPods. From `16.0.0`, see [Swift Package Manager integration](Swift-Package-Manager-integration).

## Overview

By default, this plugin depends only on `React-Core`, which means React Native is built from source during `pod install`. If your project uses prebuilt React Native binaries, you can opt in to the `React-Core-prebuilt` dependency by setting the `RCT_USE_PREBUILT_RNCORE` environment variable.

## How to enable

Set `RCT_USE_PREBUILT_RNCORE` to `'1'` **before** running `pod install`. There are two ways to do this:

### Option 1: In your Podfile (recommended)

Add this line at the top of your `ios/Podfile`:

```ruby
ENV['RCT_USE_PREBUILT_RNCORE'] = '1'
```

### Option 2: Shell environment variable

Export the variable before running `pod install`:

```bash
export RCT_USE_PREBUILT_RNCORE=1
cd ios && pod install
```

## Behavior

| `RCT_USE_PREBUILT_RNCORE` | Dependencies resolved |
|---|---|
| Not set or `!= '1'` | `React-Core` only |
| `'1'` | `React-Core` + `React-Core-prebuilt` |

## When to use

Use this flag when your React Native setup relies on prebuilt binaries instead of building from source. This is typically the case when:

- You are using a custom React Native distribution that ships prebuilt frameworks
- Your CI/CD pipeline uses prebuilt artifacts to speed up builds
- Your project explicitly provides `React-Core-prebuilt` pods

If you are unsure whether you need this, you likely do not. The default (building from source) works for most projects.
