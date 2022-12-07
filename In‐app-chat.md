**Find more info about Live chat product on [Infobip docs](https://www.infobip.com/docs/live-chat).**

- [Intro](#intro)
- [Display In-app chat view](#display-in-app-chat-view)
- [Customize In-app chat view](#customize-in-app-chat-view)
- [Handle notification taps](#handle-notification-taps)
- [In-app chat view usage as React component](#in-app-chat-view-usage-as-react-component)
- [Sending attachments](#sending-attachments)
- [Attachments preview](#attachments-preview)
- [Supported attachment types](#supported-attachment-types)
- [Unread chat push messages counter](#unread-chat-push-messages-counter)
- [Changing localization](#changing-localization)
- [Sending Contextual Data](#sending-contextual-data)
- [Multiple chat threads](#multiple-chat-threads)

# Intro
To setup In-app chat for Mobile Messaging plugin, put `inAppChatEnabled: true` in configuration:
```javascript
mobileMessaging.init({
        ...
        inAppChatEnabled: true,
        ...
});
```
Fully setup in-app chat you can find in Example app [How-to-start-Example-app](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/How-to-start-Example-app)

# Display In-app chat view
By default in-app chat screen will be displayed with toolbar and back button at the left corner for closing the screen.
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
You can configure presenting options for iOS, so that in-app chat screen will be displayed with toolbar and x button for iOS.

```javascript
MobileMessaging.showChat({
    ios: {
         shouldBePresentedModally: true
    }
});
```

# Customize In-app chat view

You can define your own custom appearance for chat view. If it's not defined, these settings will be setup from web widget configuration from Infobip Portal.

## iOS

* `title` (String) - title for the top bar
* `sendButtonColor` (String) - in hex format, tint color for Send button
* `navigationBarItemsColor` (String) - in hex format, tint color of top bar
* `navigationBarColor` (String) - in hex format, color of top bar
* `navigationBarTitleColor` (String) - in hex format, color of title of top bar

```javascript
mobileMessaging.setupiOSChatSettings({
        title: 'Chat title',
        sendButtonColor: '#FF0000',
        navigationBarItemsColor: '#FF0000',
        navigationBarColor: '#FFFF00',
        navigationBarTitleColor: '#FF0000',
})
```
## Android
You will need to add `IB_AppTheme.Chat` in `settings.xml`.
```xml
    <style name="IB_AppTheme.Chat">
        <item name="colorPrimary">#FF0000</item> <!-- color of toolbar background and send chat button tint -->
        <item name="colorPrimaryDark">#FF0000</item> <!-- color of status / notification bar -->
        <item name="colorControlNormal">@android:color/white</item> <!-- color of navigation icon in toolbar -->
        <item name="titleTextColor">@android:color/white</item> <!-- color of toolbar title text -->
    </style>
```

To customize title add `ib_chat_view_title` to `strings.xml`
```xml
<resources>
    ...
    <string name="ib_chat_view_title">My Chat Title</string>
</resources>
```

# Handle notification taps
Mobile Messaging Plugin has `notificationTapped` event, which will be sent when user opens the app by tapping on the notification alert. Note that chat messages may be recognised by `chat` attribute:

```javascript
mobileMessaging.register('notificationTapped', (eventData) => {
      if (eventData[1].chat) {
        console.log('Chat message tapped', eventData);
      }
});
```
# In-app chat view usage as React component
You can use `ChatView` from Mobile Messaging plugin like any other React component in your app. Using this approach, you have more flexibility for how in-app chat presented and displayed.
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
It is possible to send contextual data / metadata to Infobip’s Conversations via mobile messaging SDK's chat. Data can be sent anytime, several times, with only one restriction: the chat must be 
already loaded and presented, and the communication should have started (meaning, there are messages visible and not the initial “Start the chat” button). Sent data will be automatically linked to 
the conversationId and accountId internally.

There are four parameters:
1. The mandatory data, sent as string, in the format of Javascript objects and values (for guidance, it must be accepted by JSON.stringify())
2. Optionally, an "all multithread strategy" that can be left empty, and will use `false` (ACTIVE) as default. Possible values are: metadata sent to "ACTIVE" conversation for the widget (with `false`), or to "ALL" non closed conversations for the widget (with `true`).
3. Optional callback in case of successful send
4. Optional callback in case of failure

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

Default [LiveChat widget](https://portal.infobip.com/apps/livechat/widgets) works with single chat thread, one customer can only have one single open conversation. But the [LiveChat widget settings page](https://www.infobip.com/docs/live-chat/getting-started#multithreading-web-widget) offers option to enable multiple chat threads.

<center><img src="images/InAppChatMultithread.png" alt="Multithread setting" width="400"></center>

When the setting above is enabled, the InAppChat UI will automatically offer in mobile:

- A list (initially empty) of all the unsolved conversation threads the user has opened.
- A button to "Start new chat" thread.
- A navigation to each specific conversation thread, to open particular chat view tap on conversation thread in the list.

<center><img src="images/InAppChatThreadsList.png" alt="Threads list" height="400"></center>

The functionality for multiple chat threads works out of the box: there is no need for extra implementation in the mobile integrator's side.
