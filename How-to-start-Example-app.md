For Mobile Messaging Plugin we've provided an [Example app](https://github.com/infobip/mobile-messaging-react-native-plugin/tree/master/Example), which can be easily setup and started with your credentials:
1. Provide your application code in `/Example/App.js` and `/Example/ios/NotificationExtension/NotificationService.swift` files
```js
mobileMessaging.init(
      {
        applicationCode: 'Your Application Code',
```
```swift
 MobileMessagingNotificationServiceExtension.startWithApplicationCode( <# Your Application Code #> )
```
2. Add Firebase configuration file (google-services.json) to the app as described in <a href="https://firebase.google.com/docs/android/setup#add-config-file" target="_blank">`Firebase documentation`</a>. For Example it needs to be added into `android/app` folder.

3. run `npm install` from the Example app folder to install dependencies
4. run `cd Example/ios & pod update` to install Cocoapods dependencies
5. to complete setup for iOS you need to open xCode and select your development team for signing the app for `Example` and `MobileMessagingNotificationExtension` targets
<center><img src="images/xCodeExampleSigning.png" alt="xCode Signing"></center>