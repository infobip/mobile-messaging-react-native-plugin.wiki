**Find more info about Live chat product on [Infobip docs](https://www.infobip.com/docs/live-chat).**

- [Intro](#intro)
- [Example application](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/How-to-start-Example-app)
- [Display In-app chat screen](#display-in-app-chat-screen)
  - [Check chat availability before displaying](#check-chat-availability-before-displaying)
- [Display In-app chat view](#display-in-app-chat-view)
- [Customer's Chat History](#customers-chat-history)
- [Push notifications](#push-notifications)
  - [Handle notification taps](#handle-notification-taps)
  - [Customize notifications](#customize-notifications)
  - [Unread notifications counter](#unread-notifications-counter)
- [In-app chat events](#in-app-chat-events)
- [Sending attachments](#sending-attachments)
- [Attachments preview](#attachments-preview)
- [Supported attachment types](#supported-attachment-types)
- [Changing localization](#changing-localization)
- [Sending Contextual Data](#sending-contextual-data)
- [Multiple chat threads](#multiple-chat-threads)
- [Authenticated chat](#authenticated-chat)
- [Handle chat errors](#handle-chat-errors)
- [Voice and video calls](#voice-and-video-calls)
- [In-app chat UI](#in-app-chat-ui)
  - [New design](#new-design)
  - [Legacy design](#legacy-design)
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

# Display In-app chat screen
In-app chat provides a built-in chat screen which you can quickly embed into your own application. It contains a **navigation toolbar**, a **messages list** and the **message text and attachment input**. For a more flexible approach to show chat, such as hiding the toolbar, check the next section [Display In-app chat view](#display-in-app-chat-view). If instead you prefer to use our provided components, initialize In-app chat screen with just one line of code:

```javascript
MobileMessaging.showChat()
```

<table class="image">
<tr>
<td width=50%><img src="images/InAppChatNewDesign.png" alt="android_chat_screen"/></td>
<td width=50%><img src="images/InAppChat-iOS.PNG" alt="ios_chat_screen"/></td>
</tr>
<caption align="bottom"><b>Examples of Android and iOS In-app chat</b></caption>
</table>

It will immediately open the chat screen on top of the current screen. It is a quick and simple to integrate full screen end-to-end chat solution.

You can configure presenting options for iOS, so that In-app chat screen will be displayed with toolbar and x button for iOS.

```javascript
MobileMessaging.showChat({
    ios: {
         shouldBePresentedModally: true
    }
});
```

## Check chat availability before displaying

Before displaying the chat, you may want to verify that the chat is ready to be shown (otherwise blank page is shown). In-app chat is considered ready when the widget configuration has been synced and Infobip's unique push registration ID has been issued. Use the `isChatAvailable()` method to check availability:

```javascript
MobileMessaging.isChatAvailable((isAvailable) => {
  if (isAvailable) {
    MobileMessaging.showChat();
  } else {
    // Handle unavailable chat - show message to user or retry later
    console.log('Chat is not available yet');
  }
});
```

You can also monitor chat availability changes in real-time by subscribing to the `inAppChat.chatAvailabilityUpdated` event. See [In-app chat events](#in-app-chat-events) for more details.

# Display In-app chat view
You can use `ChatView` from Mobile Messaging plugin like any other React component in your app. Using this approach, you have more flexibility for how In-app chat presented and displayed. In this approach top bar isn't managed by Mobile Messaging plugin, so you need to setup it by yourself. 

Use the chat component reference `chatViewRef` to use chat [public functions](#chatview-react-component-public-functions).

```javascript
import {
  ChatView,
  mobileMessaging,
} from 'infobip-mobile-messaging-react-native-plugin';

function chatScreen() {
  const chatViewRef = useRef(null);

  chatViewRef.current?.setChatExceptionHandler((exception) => {
    console.log("ChatView exception occurred:", exception);
  });

  return <ChatView ref={chatViewRef} style={{flex: 1}}/>;
}
```

## `ChatView` React component public functions

```javascript
/**
 * Navigates to THREAD_LIST view in multithread widget.
 * @name showThreadsList
 */
showThreadsList: ()

/**
 * Changes the new design's color mode at runtime.
 * On Android, updates the attached ChatView and sets the mode for future chat screens.
 * On iOS, updates the active chat and sets the mode for future chat screens.
 */
setUIMode(mode: 'auto' | 'light' | 'dark')

/**
 * Sets the chat exception handler in case you want to intercept and
 * display the errors coming from the chat on your own (instead of relying on the prebuild error banners).
 *
 * @param exceptionHandler A function that receives an ChatException when it happens. Passing `null` will remove the previously set handler.
 * @param onError Optional error handler for catching exceptions thrown when listening for exceptions.
 */
setExceptionHandler(exceptionHandler, onError)
```

# Customer's Chat History

When your app is installed, it is assigned a set of ids for receiving push notifications and connecting to LiveChat. And also a "person" entity is created on Infobip side, automatically, and mostly empty, for that installation. There is separate page explaining [users and installations terminology](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/Users-and-installations).

While having an anonymous customer/person fits some use cases, most likely you have an authenticated customer you can/want to identify (for example by his/her email, phone number, or some other unique id). Fortunately, you can use the [Personalize feature](Users-and-installations#personalization-external-user-id-emails-and-phone-numbers) of Mobile messaging SDK to not only to link your customer to your app installation, but also for recovering the chat history of that customer.

Once your app has received the push registration, [personalize your customer](Users-and-installations#personalization-external-user-id-emails-and-phone-numbers) and, next time the chat is shown, previously sent messages will be presented, recovering the open conversation.

There is also option to [depersonalize](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/Users-and-installations#depersonalization), that reverts the customer to its original, anonymous state, emptying the chat history. This is a common/suggested practice in log-out flows.

# Push notifications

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

## Handle notification taps

`Configuration.inAppChatPushNavigationEnabled` controls whether tapping a chat push notification navigates to In-app chat automatically. It is `false` by default. With the flag omitted or set to `false`, the tap opens the app without automatically showing the In-app chat screen, so your app can decide where to navigate.

Set the flag to `true` in the `Configuration` passed to `mobileMessaging.init()` to enable automatic navigation:

```javascript
mobileMessaging.init({
  applicationCode: '<Your app code>',
  inAppChatEnabled: true,
  inAppChatPushNavigationEnabled: true,
}, () => {});
```

When enabled, a chat push notification tap opens the In-app chat screen. If the notification identifies a thread and the chat is configured for multiple threads, the screen opens in that thread.

### Notification tap event

The plugin emits `notificationTapped` when the user taps a notification, whether automatic chat navigation is enabled or disabled. The callback receives an array containing the tapped message; check its `chat` field to recognize a chat notification.

When automatic navigation is disabled, you can use this event to decide whether to show In-app chat or another screen. When automatic navigation is enabled, avoid opening another chat screen from the callback for the same notification.

```javascript
mobileMessaging.subscribe('notificationTapped', eventData => {
  const message = eventData[0];
  if (message?.chat === true) {
    // Handle the chat notification tap if your app manages navigation.
  }
});
```

## Customize notifications

Set title and message body in in-app chat notifications and override default values.
Default value for title is `Chat message`.
Default value for body is original message content from push notification.
To use default values again you have to set `setChatPushTitle(null)` and `setChatPushBody(null)`.
Supported only by Android platform.

```javascript
mobileMessaging.setChatPushBody('Custom Chat Body');
mobileMessaging.setChatPushTitle('Custom Chat Title');
```

## Unread notifications counter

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

# In-app chat events


In-app chat library supports all [core SDK library events](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/Library-events) plus following chat specific events:

| Event                                     | Parameters | Description |
|-------------------------------------------| --- | --- |
| `inAppChat.unreadMessageCounterUpdated`   | Unread messages count | Triggered when number of unread messages is changed. |
| `inAppChat.viewStateChanged`              | In-app chat view name: `LOADING`, `THREAD_LIST`, `LOADING_THREAD`, `THREAD`, `CLOSED_THREAD`, `SINGLE_MODE_THREAD`, `UNKNOWN` | Triggered when when view in InAppChat is changed. |
| `inAppChat.configurationSynced`           |  | Triggered when chat configuration is synchronized. (Note: Android only) |
| `inAppChat.livechatRegistrationIdUpdated` | Livechat registration id | Triggered when livechat registration id is updated. (Note: Android only) |
| `inAppChat.availabilityUpdated`           | Boolean telling if chat is available | Triggered when chat availability is updated.|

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

# Sending attachments
Starting from [2.1.0 plugin version] we've added sending attachments support, more info in [iOS SDK docs](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/In%E2%80%90app-chat#sending-attachments), [Android SDK docs](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat#sending)

# Attachments preview

For saving attachments to photo library you will need to add additional permissions

* [More info about iOS permissions](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/In%E2%80%90app-chat#sending-attachments)
* [More info about Android permissions](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat#preview)

# Supported attachment types
* [Supported attachment types for iOS](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/In%E2%80%90app-chat#supported-attachment-types)
* [Supported attachment types for Android](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat#supported-types)

# Changing localization
The predefined messages prompted within the In-app chat (such as status updates, button titles, input field prompt) by default are localized using system locale setting, but can be easily changed providing your locale string with the following formats: "es_ES", "es-ES", "es".
```js
mobileMessaging.setLanguage("es");
```

# Sending Contextual Data
It is possible to send contextual data / metadata to Infobip’s Inbox (formerly Conversations) via the Mobile Messaging SDK. Data can be sent several times but only last sent data are stored in conversation. Every sent data will overwrite the previously sent contextual data.

There are two possible scenarios:

1. Contextual data is sent **before chat is present and loaded**. Mobile Messaging SDK stores the data and automatically sends it once the chat is loaded.
2. Contextual data is sent when **chat is present and loaded**. In a single thread, the data will be sent to an open conversation. In [multi-thread](#multiple-chat-threads), LiveChat widget tracks a list of open conversations, and based on the strategy, it will either send it to a currently `ACTIVE` conversation or `ALL` conversations.

### Multi-thread strategy
In-app chat supports having  [multiple conversations](#multiple-chat-threads)  between an agent and a customer. Considering this, Mobile Messaging SDK needs to know to which conversations send contextual data:
- `ACTIVE`  - sends metadata to a currently active conversation
- `ALL`  - sends metadata to all conversations between an agent and a customer (This field has no impact in case of a single-thread LiveChat widget.)
- `ALL_PLUS_NEW` -  sends metadata to all non-closed conversations for the widget and to any newly created conversations within the current session. If you send an event of a different type in the same session after using  `ALL_PLUS_NEW`, it will override the previous metadata settings, and newly created chats will no longer receive metadata from the earlier usage of  `ALL_PLUS_NEW`.


Mobile Messaging SDK function to send contextual data has four parameters:
1. The mandatory data, sent as string, in a format of JavaScript objects and values (for guidance, it must be accepted by JSON.stringify())
2. A multithread strategy, possible values are:
   - `ALL` = metadata sent to `ALL` non-closed conversations for a widget
   - `ACTIVE` = metadata sent to `ACTIVE` only conversation for a widget. Callback in case of successful send
   - `ALL_PLUS_NEW` = metadata sent to all non-closed and new conversations
3. Callback in case of successful send
4. Callback in case of failure

Usage:
```js

mobilemessaging.sendContextualData(
  "{ exampleKey: 'InAppChat Metadata Value Example' }",
  "ALL_PLUS_NEW",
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

<center><img src="images/InAppChatNewDesignThreadsList.png" alt="Threads list" height="400"></center>

The native screen opened with `mobileMessaging.showChat()` manages its own Back button. When your app [embeds a `ChatView`](#display-in-app-chat-view), your navigator owns the header and its Back action.

### Handle Back in an embedded ChatView

On iOS, pass the optional `onBackHandlingChange` prop to `ChatView`. It reports `true` when an open, loading, or closed thread can return to the thread list and `false` when Back can leave chat. While it reports `true`, intercept Back and call `chatViewRef.current?.showThreadsList()`. Let route resets and actions that remove several screens proceed as usual.

On Android, the embedded chat handles the system Back button or gesture. The iOS callback is inactive on Android. If your app supplies its own Android header Back button, you can use [`inAppChat.viewStateChanged`](#in-app-chat-events) to track the chat state and call `showThreadsList()` from that button while a thread is open.

The Example app demonstrates the iOS integration in **ChatView full screen**. With React Navigation's native stack, use `usePreventRemove` to handle a header Back tap or a completed swipe-back action:

```tsx
import {useNavigation, usePreventRemove} from '@react-navigation/native';
import {useRef, useState} from 'react';
import {ChatView} from 'infobip-mobile-messaging-react-native-plugin';
import type {ChatViewHandle} from 'infobip-mobile-messaging-react-native-plugin';

function ChatScreen() {
  const navigation = useNavigation();
  const chatViewRef = useRef<ChatViewHandle>(null);
  const [chatCanGoBack, setChatCanGoBack] = useState(false);

  usePreventRemove(chatCanGoBack, ({data: {action}}) => {
    const {type, payload} = action;
    const isSinglePop =
      type === 'POP' &&
      payload != null &&
      'count' in payload &&
      payload.count === 1;
    const chatView = chatViewRef.current;

    if (chatView && navigation.isFocused() && (type === 'GO_BACK' || isSinglePop)) {
      chatView.showThreadsList();
      return;
    }
    navigation.dispatch(action);
  });

  return (
    <ChatView
      ref={chatViewRef}
      style={{flex: 1}}
      onBackHandlingChange={setChatCanGoBack}
    />
  );
}
```

# Authenticated chat

It is possible to authenticate a user before accessing the In-app chat, given you have enabled this feature in the LiveChat widget.
<center><img src="images/InAppChatJwt.png" alt="Livechat widget JWT authentication setup" width="400"></center>

The authentication is accomplished by combining the Mobile Messaging SDK [personalization](Users-and-installations#personalization-external-user-id-emails-and-phone-numbers) method with a JWT (JSON Web Token). The token needs to be generated by your end. For more details, see [instructions](https://www.infobip.com/docs/live-chat/user-types#personalization-token-generator-code-examples-enable-authenticated-customers)).

The authentication will use a unique identifier for your user, that can be an email address, a phone number, or an external identifier. It is crucial for this identifier to be valid, and to match the identity defined in the `userIdentity` you passed in Mobile Messaging SDK [personalization](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/Users-and-installations#personalization-phone-numbers-emails-and-external-user-id) call - there will be an authentication error otherwise.

> ### Note:
> We highly recommend to visit [JWT payload structure table](https://www.infobip.com/docs/live-chat/users-and-authentication#generate-the-personalization-token-web-authentication) and follow the description for each field.

Mobile messaging provides `setChatJwtProvider()` method to give In-app chat the ability to authenticate users. Method's first argument - `jwtProvider` is a callback function that returns a JSON Web Token (JWT) used for chat authentication. It supports both **synchronous** and **asynchronous** approaches:

### Synchronous usage:
```js
/*
1 - The customer authenticate in your system, and you recognise his/her unique identifier
2 - You call personalize (mobileMessaging.personalize()) with this unique identifier (and optionally, with other attributes such as first name, second name, etc)
3 - Now you can display the chat as an authenticated user by doing the following:
*/

mobileMessaging.setChatJwtProvider(() => {
  return "your_token"; // Return a valid JWT string directly
});
mobileMessaging.showChat();
```

### Asynchronous usage:
```js
mobileMessaging.setChatJwtProvider(async () => {
  const jwt = await getChatToken(...);
  return jwt; // Return a Promise<string> that resolves to a valid JWT
});
mobileMessaging.showChat();
```

Note: `jwtProvider` callback argument may be invoked multiple times during the widget's lifecycle due to events such as screen orientation changes or network reconnections. <b>It is essential to supply a fresh new, valid JWT on each invocation.</b>

# Handle chat errors

You can handle chat-related errors by setting exception handler before [showing the chat screen](#display-in-app-chat-view).

**Typical use cases:**
- **User Notifications:** Show friendly error messages if chat fails to load or send.
- **Error Logging:** Report errors to remote logging services for monitoring.
- **Fallback Actions:** Redirect users to alternative support channels if chat is unavailable.

## Error types

The In-app chat SDK displays three types of errors to users:

1. **Full Screen Error** - Displayed as a full-screen view when the chat fails to load completely. Users can tap a "Refresh" button to retry loading the chat.
    - **Behavior:** This error is fully handled by the In-app chat SDK and will always be displayed when a critical loading failure occurs.

2. **Network Connection Error** - Displayed as a warning banner when the device loses internet connectivity.
    - **Behavior:** This error is shown by the default error handler.
    - **Customization:** You can either use a custom exception handler to handle network errors yourself (the banner will not be shown)

3. **Chat Error Banner** - Displayed as a banner for chat operation errors such as message send failures, API errors, or other non-critical issues.
    - **Behavior:** This error is shown by the default error handler.
    - **Customization:** You can  use a custom exception handler to handle chat errors yourself (the banner will not be shown)

<p align="center">
  <img src="images/InAppChatNewDesignFullScreenError.png" alt="Full Screen Error" width="200"/>
  <img src="images/InAppChatNewDesignNetworkError.png" alt="Network Connection Error" width="200"/>
  <img src="images/InAppChatNewDesignSnackbarError.png" alt="Chat Error Banner" width="200"/>
</p>

## Setting a custom exception handler

```javascript
mobileMessaging.setChatExceptionHandler(
  (exception: ChatException) => console.log('Chat exception received: ' + JSON.stringify(exception)),
  (error: Error) => console.log('Chat exception handler error: ' + error)
);
mobileMessaging.showChat();
```

# Voice and video calls

A chat user can receive voice and video calls, triggered by [Infobip Inbox](https://www.infobip.com/docs/inbox) agents, if your account and mobile app are properly configured for WebRTC. In order to apply the needed setup, please follow the guide and instructions of our [WebRTCUI component](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/webrtc-calls-and-ui). 

# In-app chat UI

In-app chat supports two UI designs. The active design is selected in the LiveChat widget configuration on the [Infobip Portal](https://portal.infobip.com/apps/livechat/widgets):

1. [**New design**](#new-design) - the modern design aligned with the LiveChat widget. Its colors are controlled by the widget configuration and the selected UI mode.
2. [**Legacy design**](#legacy-design) - the original design with custom native styles and named widget themes. The legacy design and its customization APIs are **deprecated** and remain available only to support migration.

> ### Warning:
> The legacy design is deprecated. Use the [new design](#new-design) for new integrations and migrate existing customizations when possible. The `setUIMode()` API controls the new design's color mode; it does not enable or disable the new design.

| New design - dark                                                            | New design - light                                                        | Legacy design                                                     |
|------------------------------------------------------------------------------|---------------------------------------------------------------------------|-------------------------------------------------------------------|
| <img src="images/InAppChatNewDesignDark.png" alt="New design dark UI mode"/> | <img src="images/InAppChatNewDesign.png" alt="New design light UI mode"/> | <img src="images/InAppChatLegacyDesign.png" alt="Legacy design"/> |

## New design

The new design is available starting with React Native plugin version **16.1.0**. This version requirement also applies to Expo apps.

The new design provides a modern appearance shared by the native In-app chat components and the LiveChat widget.

To keep using the legacy design, leave your app code and widget settings as they are.

To switch to the new design, update the plugin to a supported version and enable **Use new widget design** under **Appearance** on the [Live Chat widget setup page](https://portal.infobip.com/apps/livechat/widgets). Configure the primary colors for its light and dark appearances in the same place.

### Set the UI mode

Use `mobileMessaging.setUIMode()` on Android and iOS to select a color mode for the new design:

- `'light'` - always use the light appearance.
- `'dark'` - always use the dark appearance.
- `'auto'` - follow the device's system appearance.

On **Android**, call this method after SDK initialization and **before** opening chat. It sets the mode for chat screens opened later, but does not update an already displayed chat. On **iOS**, it also updates the current chat.

```javascript
import {mobileMessaging} from 'infobip-mobile-messaging-react-native-plugin';

// Call after SDK initialization.
mobileMessaging.setUIMode('dark');
mobileMessaging.showChat();
```

To return to the system appearance, set `'auto'` before opening chat again on Android:

```javascript
mobileMessaging.setUIMode('auto');
```

Use `ChatViewHandle.setUIMode()` to change the mode from an attached `ChatView`. On Android, it updates the attached view and sets the mode for later chat screens. On iOS, it has the same effect as `mobileMessaging.setUIMode()`.

## Legacy design

> ### Deprecated:
> The legacy design and its customization APIs, including `setChatCustomization()` and `setWidgetTheme()`, are deprecated. Use the [new design](#new-design) together with `setUIMode()` instead.

The customization APIs and named widget themes below are retained temporarily for existing integrations. They do not enable the new design. `mobileMessaging.setWidgetTheme()` selects a named legacy widget theme; it does not select the design.

The React component's `sendButtonColor` option customizes the legacy UI and is not supported on Android:

```jsx
<ChatView sendButtonColor={'#FF0000'} />
```

### Customize In-app chat
You can define your own custom appearance for chat view by passing json containing predefined fields to `mobileMessaging.setChatCustomization();`. Call this method before loading the chat, once our SDK has been initialised, for the changes to be applied.
We offer an example on chat customization in the [example application](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/How-to-start-Example-app).

#### Json object fields
- Status bar
    - `chatStatusBarBackgroundColor` (String) -- in hex format, status bar background color, Android only
    - `chatStatusBarIconsColorMode` (String) -- one of `dark` or `light`, status bar icon color mode, Android only
- Toolbar
    - `chatToolbar` (Object) -- [Toolbar JSON fields](#toolbar-json-fields) for the chat screen
    - `attachmentPreviewToolbar` (Object) -- [Toolbar JSON fields](#toolbar-json-fields) for the attachment preview screen
    - `attachmentPreviewToolbarSaveMenuItemIcon` (String) -- icon resource (path to file) for the Save menu item in the attachment preview toolbar, Android only
    - `attachmentPreviewToolbarMenuItemsIconTint` (String) -- in hex format, tint color of attachment preview toolbar menu item icons
- Network Connection Error (displayed as a banner when the internet connection is lost)
    - `networkErrorText` (String) -- network connection error text
    - `networkErrorTextColor` (String) -- in hex format, network connection error text color
    - `networkErrorTextAppearance` (String) -- text appearance for network connection error text, Android only
    - `networkErrorLabelBackgroundColor` (String) -- in hex format, network connection error background color
    - `networkErrorIcon` (String) -- icon resource (path to file) for the network connection error, Android only
    - `networkErrorIconTint` (String) -- in hex format, tint color of the network connection error icon, Android only
- Chat Error Banner (displayed for chat operation errors)
    - `chatBannerErrorTextColor` (String) -- in hex format, chat error banner text color
    - `chatBannerErrorTextAppearance` (String) -- text appearance for chat error banner text
    - `chatBannerErrorBackgroundColor` (String) -- in hex format, chat error banner background color
    - `chatBannerErrorIcon` (String) -- icon resource (path to file) for the chat error banner, Android only
    - `chatBannerErrorIconTint` (String) -- in hex format, tint color of the chat error banner icon, Android only
- Full Screen Error (displayed when chat fails to load)
    - `chatFullScreenErrorTitleText` (String) -- title text
    - `chatFullScreenErrorTitleTextColor` (String) -- in hex format, title text color
    - `chatFullScreenErrorTitleTextAppearance` (String) -- text appearance for title text
    - `chatFullScreenErrorDescriptionText` (String) -- description text
    - `chatFullScreenErrorDescriptionTextColor` (String) -- in hex format, description text color
    - `chatFullScreenErrorDescriptionTextAppearance` (String) -- text appearance for description text
    - `chatFullScreenErrorBackgroundColor` (String) -- in hex format, background color
    - `chatFullScreenErrorIcon` (String) -- icon resource (path to file)
    - `chatFullScreenErrorIconTint` (String) -- in hex format, icon tint color
    - `chatFullScreenErrorRefreshButtonText` (String) -- refresh button text
    - `chatFullScreenErrorRefreshButtonTextColor` (String) -- in hex format, refresh button text color
    - `chatFullScreenErrorRefreshButtonVisible` (Boolean) -- whether the refresh button is visible
- Chat
    - `chatBackgroundColor` (String) -- in hex format, chat background color
    - `chatProgressBarColor` (String) -- in hex format, chat loading progress bar color
- Input
    - `chatInputTextAppearance` (String) -- text appearance for chat input text
    - `chatInputTextColor` (String) -- in hex format, chat input text color
    - `chatInputBackgroundColor` (String) -- in hex format, chat input background color
    - `chatInputHintText` (String) -- chat input hint text (placeholder)
    - `chatInputHintTextColor` (String) -- in hex format, chat input hint text color
    - `chatInputAttachmentIcon` (String) -- icon resource (path to file) for the chat input attachment button
    - `chatInputAttachmentIconTint` (String) -- in hex format, tint color of the chat input attachment button icon
    - `chatInputAttachmentDisabledIconTint` (String) -- in hex format, tint color of the disabled chat input attachment button icon
    - `chatInputAttachmentBackgroundDrawable` (String) -- drawable resource (path to file) for the chat input attachment button background
    - `chatInputAttachmentBackgroundColor` (String) -- in hex format, background color of the chat input attachment button
    - `chatInputSendIcon` (String) -- icon resource (path to file) for the chat input send button
    - `chatInputSendIconTint` (String) -- in hex format, tint color of the chat input send button icon
    - `chatInputSendDisabledIconTint` (String) -- in hex format, tint color of the disabled chat input send button icon
    - `chatInputSendBackgroundDrawable` (String) -- drawable resource (path to file) for the chat input send button background
    - `chatInputSendBackgroundColor` (String) -- in hex format, background color of the chat input send button
    - `chatInputSeparatorLineColor` (String) -- in hex format, separator line color above the chat input
    - `chatInputSeparatorLineVisible` (Boolean) -- whether the separator line above the chat input is visible
    - `chatInputCursorColor` (String) -- in hex format, chat input cursor color
    - `chatInputCharCounterTextAppearance` (String) -- text appearance for the chat input character counter
    - `chatInputCharCounterDefaultColor` (String) -- in hex format, chat input character counter color when the character count is within the limit
    - `chatInputCharCounterAlertColor` (String) -- in hex format, chat input character counter color when the character count exceeds the limit

#### Toolbar Json fields
- `backgroundColor` (String) -- in hex format, toolbar background color
- `navigationIcon` (String) -- icon resource (path to file) for the navigation button
- `navigationIconTint` (String) -- in hex format, navigation icon tint color
- `titleTextAppearance` (String) -- text appearance for the toolbar title
- `titleTextColor` (String) -- in hex format, toolbar title text color
- `titleText` (String) -- toolbar title text
- `titleCentered` (Boolean) -- whether the toolbar title is centered
- `subtitleTextAppearance` (String) -- text appearance for the toolbar subtitle, Android only
- `subtitleTextColor` (String) -- in hex format, toolbar subtitle text color, Android only
- `subtitleText` (String) -- toolbar subtitle text, Android only
- `subtitleCentered` (Boolean) -- whether the toolbar subtitle is centered, Android only

Note: Same style can be achieved in a xml format of android styles. Define your own [theme](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat#theme).

#### Livechat widget theme

Livechat widget themes are defined on the [Live chat widget setup page](https://portal.infobip.com/apps/livechat/widgets) on Infobip Portal. You can define multiple custom themes and customize various widget attributes, read [Livechat documentation](https://www.infobip.com/docs/live-chat/widget-customization) to get information about all possible widget customization options.

To set Livechat theme in In-app chat you must:
1. Define the name and values of your theme(s) in a JSON format, under widget section _Theme_ -> _Advanced Customization_, in Infobip Portal.
2. Once you know the names of your themes, you can use them with the deprecated `MobileMessaging.setWidgetTheme()` function while migrating.

# Troubleshooting

If you face any issue using the chat, specially on the first time integration, we encourage to try your application code/certificates in our Example application, as this may give you a hint of potential mistakes. An example of the most common issues our integrators face:

1. I get in the logs an error about no push registration id.

Please re-check the [quick start guide](https://github.com/infobip/mobile-messaging-react-native-plugin#quick-start-guide) and the steps mentioned above. For iOS, specially [the part](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/I-don't-receive-push-notifications) about the difference between Sandbox and Production environments, and how they need different p12 files uploaded to Infobip's web portal for Apple push notification's to work.

2. How does a chat push notification open a particular chat thread?

See [Handle notification taps](#handle-notification-taps) for automatic navigation and the `notificationTapped` event.

3. The chat content appears blank, and the text input fields is disabled.

There are many reasons for the chat not working: from incorrect codes/ids in your setup, to badly defined livechat widget in Infobip's web portal. Usually, the console logs (if you enabled debug logs in our SDK) will give you a hint of the issue, and re-checking this guide, or comparing with our Example, should be enough to successfully integrate InAppChat. But if the issue continues, don't exitate to contact our support or ask for help here in our repository's [Issues section](https://github.com/infobip/mobile-messaging-react-native-plugin/issues).

4. I have all the setup correct, but the chat is still blank and disabled.

Please confirm, within the security and authentication (last) section of your widget setup (in Infobip's web portal), if "Mobile app customer authentication - Authenticate users on mobile using JSON Web Token" is enabled. If you enabled it by mistake, disable it. If you want to authenticate mobile users, make sure you are sending a correct JSON Web Token (otherwise, similar to the point #1, the chat will remain disabled).
