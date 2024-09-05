**Find more info about Live chat product on [Infobip docs](https://www.infobip.com/docs/live-chat).**

- [Intro](#intro)
- [Example application](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/How-to-start-Example-app)
- [Display In-app chat view](#display-in-app-chat-view)
- [Customer's Chat History](#customers-chat-history)
- [Customize In-app chat view](#customize-in-app-chat-view)
- [Handle notification taps](#handle-notification-taps)
- [Customize notifications title and body](#customize-notifications)
- [In-app chat events](#in-app-chat-events)
- [In-app chat view usage as React component](#in-app-chat-view-usage-as-react-component)
- [Sending attachments](#sending-attachments)
- [Attachments preview](#attachments-preview)
- [Supported attachment types](#supported-attachment-types)
- [Unread chat push messages counter](#unread-chat-push-messages-counter)
- [Changing localization](#changing-localization)
- [Sending Contextual Data](#sending-contextual-data)
- [Multiple chat threads](#multiple-chat-threads)
- [Chat and push notifications](#chat-and-push-notifications)
- [Authenticated chat](#authenticated-chat)
- [Troubleshooting](#troubleshooting)

# Intro

In-app chat is the mobile component for connecting and interacting with [Infobip's LiveChat](https://www.infobip.com/docs/live-chat) product. In-app chat is built on top of [Mobile Messaging SDK](https://github.com/infobip/mobile-messaging-react-native-plugin#mobile-messaging-sdk-plugin-for-react-native) and that's why Mobile Messaging should be included into your application and properly configured. In-app chat requires from you a careful setup, both in your mobile app and in Infobip's portal. The following steps must be prepared in order to ensure the chat communication:

1. Include and setup [Mobile Messaging SDK](https://github.com/infobip/mobile-messaging-react-native-plugin#mobile-messaging-sdk-plugin-for-react-native) plugin in your application. If you haven't already, please follow its [Quick start guide](https://github.com/infobip/mobile-messaging-react-native-plugin#quick-start-guide) carefully. Only by being able to receive a [`pushRegistrationId`](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/How-do-I-get-Infobip's-unique-(push-registration)-ID) in your device, you'll be able to successfully connect to In-app chat in the next steps.


2. Create a [LiveChat Widget](https://www.infobip.com/docs/live-chat/getting-started#web-widget) and [link](https://www.infobip.com/docs/live-chat/getting-started#installation-mobile-in-app-chat) [Mobile Messaging application profile](https://www.infobip.com/docs/mobile-app-messaging/getting-started#create-and-enable-a-mobile-application-profile) you created in step 1 to the widget configuration.


3. Setup In-app chat for [Mobile Messaging SDK](https://github.com/infobip/mobile-messaging-react-native-plugin#mobile-messaging-sdk-plugin-for-react-native) plugin, put `inAppChatEnabled: true` in configuration:
```javascript
mobileMessaging.init({
        ...
        inAppChatEnabled: true,
        ...
});
```

# Display In-app chat view
By default In-app chat screen will be displayed with toolbar and back button at the left corner for closing the screen.
```javascript
MobileMessaging.showChat()
```
<table class="image">
<tr>
<td width=50%><img src="images/InAppChat-Android.png?raw=true" alt="android_chat_screen"/></td>
<td width=50%><img src="images/InAppChat-iOS.PNG?raw=true" alt="ios_chat_screen"/></td>
</tr>
<caption align="bottom"><b>Examples of android and iOS in-app-chat</b></caption>
</table>
You can configure presenting options for iOS, so that In-app chat screen will be displayed with toolbar and x button for iOS.

```javascript
MobileMessaging.showChat({
    ios: {
         shouldBePresentedModally: true
    }
});
```

# Customer's Chat History

When your app is installed, it is assigned a set of ids for receiving push notifications and connecting to LiveChat. And also a "person" entity is created on Infobip side, automatically, and mostly empty, for that installation. There is separate page explaining [users and installations terminology](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/Users-and-installations).

While having an anonymous customer/person fits some use cases, most likely you have an authenticated customer you can/want to identify (for example by his/her email, phone number, or some other unique id). Fortunately, you can use the [Personalize feature](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/Users-and-installations#personalization-phone-numbers-emails-and-external-user-id) of Mobile messaging SDK to not only to link your customer to your app installation, but also for recovering the chat history of that customer.

Once your app has received the push registration, [personalize your customer](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/Users-and-installations#personalization-phone-numbers-emails-and-external-user-id) and, next time the chat is shown, previously sent messages will be presented, recovering the open conversation.

There is also option to [depersonalize](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/Users-and-installations#depersonalization), that reverts the customer to its original, anonymous state, emptying the chat history. This is a common/suggested practice in log-out flows.

# Customize In-app chat view
You can define your own custom appearance for chat view. You can do so by passing your style attributes to `MobileMessaging.setupChatSettings()`. If it's not defined, these settings will be setup from web widget configuration from Infobip Portal.
We offer an example on chat customization in the [example application](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/How-to-start-Example-app).
## Common

- Top bar:
  - `toolbarTitle` (String) -- title for the top bar
  - `toolbarTitleColor` (String) -- in hex format, color of top bar title text
  - `toolbarTintColor` (String) -- in hex format, tint color of top bar
  - `toolbarBackgroundColor` (String) -- in hex format, background of top bar
- Chat:
  - `widgetTheme` (String) -- name of the Livechat widget theme, you can read more about [Livechat widget themes](#livechat-widget-theme)
  - `chatBackgroundColor` (String) -- in hex format, chat background color
  - `noConnectionAlertTextColor` (String) -- in hex format, text color at no internet connection alert
  - `noConnectionAlertBackgroundColor` (String) -- in hex format, background color in no internet connection alert
- Input:
  - `inputTextColor` (String) -- in hex format, color of text in input field
  - `chatInputSeparatorVisible` (Bool) -- controls visibility of separator line between chat and chat input
  - `attachmentButtonIconUri` (String) -- URI to file (can be obtained by [Image.resolveAssetSource](https://reactnative.dev/docs/image#resolveassetsource), icon which represent add attachment button in chat input
  - `sendButtonIconUri` (String) -- URI to file (can be obtained by [Image.resolveAssetSource](https://reactnative.dev/docs/image#resolveassetsource), icon which represent send button in chat input
  - `sendButtonTintColor` (String) -- in hex format, tint color of chat input send button
  - `chatInputPlaceholderColor` (String) -- in hex format, color of chat input placeholder
  - `chatInputCursorColor` (String) -- in hex format, color of chat input cursor
  - `chatInputBackgroundColor` (String) -- in hex format, background color of chat input

## iOS

- `attachmentPreviewBarsColor` (String) -- in hex format, changes color of background and navigation bar when previewing an attachment
- `attachmentPreviewItemsColor` (Double) -- in hex format, changes tint color of loading indicator and error alert when previewing an attachment
- `textContainerTopMargin` (Double) -- top margin of text container
- `textContainerLeftPadding` (Double) -- left padding of text container
- `textContainerCornerRadius` (Double) -- corner radius of text container
- `textViewTopMargin` (Double) -- text view top margin
- `placeholderHeight` (Double) -- height of placeholder
- `placeholderSideMargin` (Double) -- placeholder left and right margins
- `buttonHeight` (Double) -- height of chat input buttons
- `buttonTouchableOverlap` (Double) -- change touchable area of a send button
- `buttonRightMargin` (Double) -- right margin of a send button
- `utilityButtonWidth` (Double) -- width of an attachment button
- `utilityButtonBottomMargin` (Double) -- bottom margin of an attachment button
- `initialHeight` (Double) -- initial height of a chat input
- `mainFont` (String) -- font name without extension, changes text font in:  placeholder, chat input, and no connection alert  views
- `charCountFont` (String) -- font name without extension, changes text font in character counter view

## Android
- Status bar:
  - `statusBarColorLight` (Bool) -- whether icons in status bar should be light, dark otherwise
  - `statusBarBackgroundColor` (String) -- in hex format, color of the status bar
- Top bar:
  - `navigationIconUri` (String) -- URI to a file (can be obtained by [Image.resolveAssetSource](https://reactnative.dev/docs/image#resolveassetsource), top bar navigation icon
  - `navigationIconTint` (String) -- in hex format, color of a navigation icon
  - `subtitleText;` (String) -- text of the top bar subtitle
  - `subtitleTextColor` (String) -- in hex format, color of subtitle in the top bar
  - `subtitleTextAppearanceRes` (String) -- ID of text appearance from android styles used for the top bar subtitle, e.g.,: TextAppearance_AppCompat_Subtitle
  - `subtitleCentered` (Bool) -- whether the top bar subtitle should be centered horizontally
  - `titleTextAppearanceRes` (String) -- ID of text appearance from android styles used for the top bar title
  - `titleCentered` (Bool) -- whether the top bar title should be centered horizontally
  - `menuItemsIconTint` (String) -- in hex format, color of top bar menu items icon
  - `menuItemSaveAttachmentIcon` (String) -- URI to file (can be obtained by [Image.resolveAssetSource](https://reactnative.dev/docs/image#resolveassetsource), top bar save menu item icon in attachment preview screen
- Chat:
  - `progressBarColor` (String) -- in hex format, color of a loading indicator
  - `networkConnectionErrorText` (String) -- text of a no connection alert
  - `networkConnectionErrorTextAppearanceRes` (String) -- ID of text appearance from android styles used for a no connection alert
- Input:
  - `inputSeparatorLineColor` (String) -- in hex format, color of a separator between the chat and the chat input
  - `inputHintText` (String) -- text of a chat input placeholder
  - `inputTextAppearance` (String) -- ID of text appearance from android styles used for a chat input text
  - `inputAttachmentIconTint` (String) -- in hex format, color of the add attachment icon in the input view
  - `inputAttachmentBackgroundColor` (String) -- in hex format, background color of the attachment icon in the input view
  - `inputAttachmentBackgroundDrawable` (String) -- URI to file (can be obtained by [Image.resolveAssetSource](https://reactnative.dev/docs/image#resolveassetsource), icon which is used as background for attachment button in chat input
  - `inputSendIconTint` (String) -- in hex format, color of the send icon in the input view
  - `inputSendBackgroundColor` (String) -- in hex format, background color of the send icon in the input view
  - `inputSendBackgroundDrawable` (String) -- URI to file (can be obtained by [Image.resolveAssetSource](https://reactnative.dev/docs/image#resolveassetsource), icon which is used as background for send button in chat input

Note: Same style can be achieved in a xml format of android styles. Define your own [theme](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat#theme).

## Livechat widget theme

Livechat widget themes are defined on the [Live chat widget setup page](https://portal.infobip.com/apps/livechat/widgets) on Infobip Portal. You can define multiple custom themes and customize various widget attributes, read [Livechat documentation](https://www.infobip.com/docs/live-chat/widget-customization) to get information about all possible widget customization options.

To set Livechat theme in In-app chat you must:
1. Define the name and values of your theme(s) in a JSON format, under widget section _Theme_ -> _Advanced Customization_, in Infobip Portal.
2. Once you know the names of your themes, you can use them in configuration passed into `MobileMessaging.setupChatSettings()` function.

# Handle notification taps
Mobile Messaging Plugin has `notificationTapped` event, which will be sent when user opens the app by tapping on the notification alert. Note that chat messages may be recognised by `chat` attribute:

```javascript
mobileMessaging.register('notificationTapped', (eventData) => {
      if (eventData[1].chat) {
        console.log('Chat message tapped', eventData);
      }
});
```

# Customize notifications

Set title and message body in in-app chat notifications and override default values.
Default value for title is `Chat message`.
Default value for body is original message content from push notification.
To use default values again you have to set `setChatPushTitle(null)` and `setChatPushBody(null)`.
Supported only by Android platform.

```javascript
mobileMessaging.setChatPushBody('Custom Chat Body');
mobileMessaging.setChatPushTitle('Custom Chat Title');
```

## In-app chat events


In-app chat library supports all [core SDK library events](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/Library-events) plus following chat specific events:

| Event | Parameters | Description |
| --- | --- | --- |
| `inAppChat.availabilityUpdated` | boolean for isConfigurationSynced | Occurs when the connection has been established successfully and chat can be presented (Note: currently iOS only) |
| `inAppChat.unreadMessageCounterUpdated` | Unread messages count | Triggered when number of unread messages is changed. |
| `inAppChat.viewStateChanged` | In-app chat view name: `LOADING`, `THREAD_LIST`, `LOADING_THREAD`, `THREAD`, `CLOSED_THREAD`, `SINGLE_MODE_THREAD`, `UNKNOWN` | Triggered when when view in InAppChat is changed. |
| `inAppChat.configurationSynced` |  | Triggered when chat configuration is synchronized. (Note: Android only) |
| `inAppChat.livechatRegistrationIdUpdated` | Livechat registration id | Triggered when livechat registration id is updated. (Note: Android only) |
| `chatAvailabilityUpdated` | Boolean telling if chat is available | Triggered when chat availability is updated.|

Library events can be subscribed on using the following code snippet:

```javascript
import { mobileMessaging } from 'infobip-mobile-messaging-react-native-plugin';

mobileMessaging.subscribe(
    '<event name>',
    eventData => {
        console.log('Event received', eventData);
    }
);
```

# In-app chat view usage as React component
You can use `ChatView` from Mobile Messaging plugin like any other React component in your app. Using this approach, you have more flexibility for how In-app chat presented and displayed.
In this approach top bar isn't managed by Mobile Messaging plugin, so you need to setup it by yourself. 
`sendButtonColor` property can be customized (not supported for Android).
```javascript
import {
  ChatView,
  mobileMessaging,
} from 'infobip-mobile-messaging-react-native-plugin';

function chatScreen() {
  return <ChatView style={{flex: 1}} sendButtonColor={'#FF0000'}/>;
}
```

# Sending attachments
Starting from [2.1.0 plugin version] we've added sending attachments support, more info in [iOS SDK docs](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/In%E2%80%90app-chat#sending-attachments), [Android SDK docs](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat#sending-attachments)

# Attachments preview

For saving attachments to photo library you will need to add additional permissions

* [More info about iOS permissions](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/In%E2%80%90app-chat#sending-attachments)
* [More info about Android permissions](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat#attachments-preview)

# Supported attachment types
* [Supported attachment types for iOS](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/In%E2%80%90app-chat#supported-attachment-types)
* [Supported attachment types for Android](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat#supported-attachment-types)

# Unread chat push messages counter

Starting from version 4.1.0, new API is available to get and reset current unread chat push messages counter. The counter increments each time the application receives chat push message (this usually happens when chat screen is inactive or the application is in background/terminated state).
In order to get current counter value use following API:
```js
mobileMessaging.getMessageCounter((result) => {
    console.log('Counter: ' + result);
});
```

MobileMessaging SDK automatically resets the counter to 0 whenever user opens the chat screen. However, use the following API in case you need to manually reset the counter:
```js
mobileMessaging.resetMessageCounter();
```

You can register to event `inAppChat.unreadMessageCounterUpdated`, in order to get updates of the counter in runtime.

# Changing localization
The predefined messages prompted within the In-app chat (such as status updates, button titles, input field prompt) by default are localized using system locale setting, but can be easily changed providing your locale string with the following formats: "es_ES", "es-ES", "es".
```js
mobileMessaging.setLanguage("es");
```

# Sending Contextual Data
It is possible to send contextual data / metadata to Infobip’s Conversations via the Mobile Messaging SDK. Data can be sent several times but only last sent data are stored in conversation. Every sent data will overwrite the previously sent contextual data.

There are two possible scenarios:

1. Contextual data is sent **before chat is present and loaded**. Mobile Messaging SDK stores the data and automatically sends it once the chat is loaded.
2. Contextual data is sent when **chat is present and loaded**. In a single thread, the data will be sent to an open conversation. In [multi-thread](#multiple-chat-threads), LiveChat widget tracks a list of open conversations, and based on the strategy, it will either send it to a currently `ACTIVE` conversation or `ALL` conversations.

### Multi-thread strategy
In-app chat supports having [multiple conversations](#multiple-chat-threads) between an agent and a customer. Considering this, Mobile Messaging SDK needs to know to which conversations send contextual data:
- `ACTIVE` - sends metadata to a currently active conversation
- `ALL` - sends metadata to all conversations between an agent and a customer (This field has no impact in case of a single-thread LiveChat widget.)

Mobile Messaging SDK function to send contextual data has four parameters:
1. The mandatory data, sent as string, in a format of JavaScript objects and values (for guidance, it must be accepted by JSON.stringify())
2. A multithread strategy, possible values are:
   - `true` = metadata sent to `ALL` non-closed conversations for a widget
   - `false` = metadata sent to `ACTIVE` only conversation for a widget
3. Callback in case of successful send
4. Callback in case of failure

Usage:
```js
mobilemessaging.sendContextualData(
  "{ exampleKey: 'InAppChat Metadata Value Example' }", 
  false,
  () => console.log('Success'),
  (error) => console.log(error)
); 
```

# Multiple chat threads

Default LiveChat widget (name of the channel In-app chat uses in backend) works with single chat threads: one customer can only have one single open conversation. But the option to have multiple chat threads can be enabled in its backend setup.

<center><img src="images/InAppChatMultithread.png" alt="Multithread setting" width="400"></center>

When the [setting](https://www.infobip.com/docs/live-chat/getting-started#multithreading-web-widget) above is enabled, the In-app chat UI will automatically offer in mobile:

- A list (initially empty) of all the unsolved conversation threads the user has opened.
- A button to "Start new chat" thread.
- A navigation to each specific conversation thread. To open a particular chat view, user can tap on a conversation in the list.

<center>
<table class="image">
<tr>
<td width=50%><img src="images/InAppChatThreadsListAndroid.png" alt="Threads list" height="400"></td>
<td width=50%><img src="images/InAppChatThreadsListIos.png" alt="Threads list" height="400"></td>
</tr>
<caption align="bottom"><b>Examples of android and iOS multiple chat threads</b></caption>
</table>
</center>

The functionality for multiple chat threads works out of the box: there is no need for extra implementation in the mobile integrator's side. But there is something you may need to consider regarding navigation bar and the back button:

When multiple threads are in use, the SDK needs to take control over the back button to allow a return to the threads list. In other words: In-app chat will handle internal back navigation logic.
On the other hand, if you [show In-app chat as React component](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/In%E2%80%90app-chat#in-app-chat-view-usage-as-react-component) 
without navigation bar, you have to handle back navigation from thread into threads list. You can observe current chat view by [subscribing](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/In%E2%80%90app-chat#chat-events) to the `inAppChat.viewStateChanged` event and implement back navigation by yourself.

```js
let isNestedDestination = view === "THREAD" || view === "LOADING_THREAD" || view === "CLOSED_THREAD";
if(isNestedDestination){
  mobileMessaging.showThreadList();
}
```

The demo "Example" app included in the SDK shows you how this is done in the screen under name "MultiThread".

# Authenticated chat

It is possible to authenticate a user before accessing the In-app chat, given you have enabled this feature in the LiveChat widget.
<center><img src="images/InAppChatJwt.png" alt="Livechat widget JWT authentication setup" width="400"></center>

The authentication is accomplished by combining the Mobile Messaging SDK [personalisation](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/Users-and-installations#personalization-phone-numbers-emails-and-external-user-id) method with a JWT (JSON Web Token). The token needs to be generated by your end (see instructions [here](https://www.infobip.com/docs/live-chat/user-types#personalization-token-generator-code-examples-enable-authenticated-customers)).

The authentication will use a unique identifier for your user, that can be an email address, a phone number, or an external identifier. It is crucial for this identifier to be valid, and to match the identity defined in the `userIdentity` you passed in Mobile Messaging SDK [personalisation](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/Users-and-installations#personalization-phone-numbers-emails-and-external-user-id) call - there will be an authentication error otherwise.

Mobile messaging provides `setJwtProvider()` method to give In-app chat the ability to authenticate users. In Android, the method's callback argument can be triggered multiple times during In-app chat lifetime, due to various events like screen orientation change, internet re-connection and others. If you can ensure JWT expiration time is more than In-app chat lifetime, you can return cached token, otherwise <b>it is important to provide fresh new token for each invocation.</b>
```js
/*
1 - The customer authenticate in your system, and you recognise his/her unique identifier
2 - You call personalise (mobileMessaging.personalize()) with this unique identifier (and optionally, with other attributes such as first name, second name, etc)
3 - Now you can display the chat as an authenticated user by doing the following:
*/

mobileMessaging.setJwtProvider(() => {
   //every invocation create and return fresh token
   return 'your JWT';
});
mobileMessaging.showChat();
```

# Chat and push notifications

In-app chat decides automatically when to send push notifications for incoming messages events based on the following rules:
* If In-app chat is not loaded/disconnected => push notifications will be sent.
* If your app is in the background or a device is locked regardless of its connection status => push notifications will be sent.
* If the app is in the foreground and In-app chat is loaded/connected => push notification will NOT be sent.

In Android In-app chat connection is established and stopped based on component [lifecycle](https://developer.android.com/topic/libraries/architecture/lifecycle#lc). Chat connection is active only when [`Lifecycle.State`](https://developer.android.com/reference/androidx/lifecycle/Lifecycle.State) is at least [`Lifecycle.State.STARTED`](https://developer.android.com/reference/androidx/lifecycle/Lifecycle.State#STARTED). Chat connection is stopped when [`Lifecycle.State`](https://developer.android.com/reference/androidx/lifecycle/Lifecycle.State) is below [`Lifecycle.State.STARTED`](https://developer.android.com/reference/androidx/lifecycle/Lifecycle.State#STARTED).

In iOS chat could be loaded/connected but your app may have it hidden (e.g. behind another view) we provide you with the flexibility to control its connection. You can still receive push notifications in the foreground with these methods: `stopConnection` and `restartConnection`. Usage example:

```js
mobileMessaging.showChat();
// Hide the chat, e.g., by displaying a new modal on top of it
mobileMessaging.stopConnection();
// Push notifications for new message events will start coming to the device
// When you detect that a chat is visible again to a user, you can reload the chat and stop push notifications by invoking: 
mobileMessaging.restartConnection();
```

# Troubleshooting

If you face any issue using the chat, specially on the first time integration, we encourage to try your application code/certificates in our Example application, as this may give you a hint of potential mistakes. An example of the most common issues our integrators face:

1. I get in the logs an error about no push registration id.

Please re-check the [quick start guide](https://github.com/infobip/mobile-messaging-react-native-plugin#quick-start-guide) and the steps mentioned above. For iOS, specially [the part](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/I-don't-receive-push-notifications) about the difference between Sandbox and Production environments, and how they need different p12 files uploaded to Infobip's web portal for Apple push notification's to work.

2. When a chat push notification is tapped, the app is invoked, and remains wherever it previously was - but I want it to display the chat related to the push notification I tapped.

InAppChat cannot present itself: if needs the parent application (your app) to present it. So, when a push notification is tapped, your app needs to recognise that event, and present the chat if you wish so. You can detect when a push notification is tapped, its nature and content, by listening to our [library-events](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/Library-events). For this case, the event you are looking for is called 'notificationTapped'.

3. The chat content appears blank, and the text input fields is disabled.

There are many reasons for the chat not working: from incorrect codes/ids in your setup, to badly defined livechat widget in Infobip's web portal. Usually, the console logs (if you enabled debug logs in our SDK) will give you a hint of the issue, and re-checking this guide, or comparing with our Example, should be enough to successfully integrate InAppChat. But if the issue continues, don't exitate to contact our support or ask for help here in our repository's [Issues section](https://github.com/infobip/mobile-messaging-react-native-plugin/issues).

4. I have all the setup correct, but the chat is still blank and disabled.

Please confirm, within the security and authentication (last) section of your widget setup (in Infobip's web portal), if "Mobile app customer authentication - Authenticate users on mobile using JSON Web Token" is enabled. If you enabled it by mistake, disable it. If you want to authenticate mobile users, make sure you are sending a correct JSON Web Token (otherwise, similar to the point #1, the chat will remain disabled).