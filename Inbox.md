Inbox allows you to communicate with all active mobile users without dependency on possible poor push deliverability or users not paying attention to their push notifications.

> ### Notice
> Method for fetching the inbox uses authorization. Secure authorization is required for production applications. Read about the details of inbox authorization in the [following article](Inbox-authorization)

## Installing Inbox components

Since React Native plugin version [12.0.0](https://github.com/infobip/mobile-messaging-react-native-plugin/releases/tag/12.0.0) Inbox is supported by default.

## Fetching Inbox messages

Inbox messages can be fetched _only_ by personalized users (learn more about personalization [here](Users-and-installations#personalization-external-user-id-emails-and-phone-numbers)). It is important to mention that only personalization by External User Id is supported, however, since this Id can be any meaningful string, you can specify a unique users Phone number or Email as an External User Id but keep in mind that this is the case-sensitive data.

Mobile Messaging Inbox SDK provides API for fetching messages.

This API requires a securely signed JWT (JSON Web Token encoded in Base64 format) in order to pass authentication on Infobip's server side ([See how to generate JWT](Inbox-authorization)). In order to enable this API, generate JSON Web Token (JWT) for inbox at App Profile configuration page by navigating to "JWT private keys for mobile app inbox" and press "Generate key".

```javascript
      mobileMessaging.fetchInboxMessages(
        "<# token - your JWT in Base64 #>", 
        "<# externalUserId - some user Id #>", 
        filterOptions, // for more details about this field visit Filtering options section below
        inbox => {
          console.log('Successfully fetched inbox messages'),
            console.log(inbox);
          Alert.alert('Inbox Messages', JSON.stringify(inbox), [
            {text: 'Ok', style: 'destructive'},
          ]);
        },
        error =>
          console.log('Error fetching inbox messages: ' + error.description),
      );
```

For Sandbox App Profiles we also provide API that does not require user to be authenticated (uses application code based authorization):

```javascript
      mobileMessaging.fetchInboxMessagesWithoutToken(
        "<# externalUserId - some user Id #>", 
        filterOptions, // for more details about this field visit Filtering options section below
        inbox => {
          console.log('Successfully fetched inbox messages'),
            console.log(inbox);
          Alert.alert('Inbox Messages', JSON.stringify(inbox), [
            {text: 'Ok', style: 'destructive'},
          ]);
        },
        error =>
          console.log('Error fetching inbox messages: ' + error.description),
      );
```

This API has no additional requirements authorization and simple to use, but can be used only for testing and demo purposes. In order to enable this API for your App Profile choose the "Application code" radio button in "Inbox authorization type" section on your [App Profile's configuration page](https://portal.infobip.com/apps/mam/profiles).

### Structure of response data

As a return for a call to `fetchInboxMessages` or `fetchInboxMessagesWithoutToken` you will get a JSON object with the following structure:
```json
    {
      "messages": "<# list of messages #>",
      "countTotal":1,
      "countUnread":0,
      "countTotalFiltered":1,
      "countUnreadFiltered":0
  }
```

In addition to the list of messages, the API response includes four additional fields:
`countTotal`, `countUnread`, `countTotalFiltered` and `countUnreadFiltered`.

You can access fields in response as:
```javascript
    mobileMessaging.fetchInboxMessages(
        "<# token - your JWT in Base64 #>",
        "<# externalUserId - some user Id #>",
        filterOptions, // for more details about this field visit Filtering options section below
        inbox => {
            console.log('Successfully fetched inbox messages'),
            console.log(inbox.countTotal);
            console.log(inbox.countUnread);
            console.log(inbox.countTotalFiltered);
            console.log(inbox.countUnreadFiltered);
            inbox.messages.forEach(message => {});
        },
        error =>
            console.log('Error fetching inbox messages: ' + error.description),
    );
```


### Possible error responses

You need to be very cautious about the Infobip server response when fetching users messages using JWT token based authorization.

#### "UNAUTHORIZED"

There are many reasons why you might get "UNAUTHORIZED" error response from Infobip backend. For security reasons, we don't disclose any details about the error, so you need to be even more cautious. One of the most common reasons for that error are:
- Expiration of the JWT token. You always have to use "fresh" token and reissue the new one in case of expiration happened or is about to happen.
- Invalid JWT token payload (missing mandatory claims or headers, typos).
- Wrong Application Code that is used to generate the JWT token. It's easy to make mistake when you have multiple App Profiles.
- Invalid secret key used for signing (a typo occurred or the key could have been revoked by you/your colleagues on [App Profile page](https://portal.infobip.com/apps/mam/profiles)).

The complete information about the JWT token requirements and implementation details can be found [here](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/Inbox-authorization).

The following example demonstrates, how you can recognize and handle the "UNAUTHORIZED" error:

```javascript
    try {
        mobileMessaging.fetchInboxMessages(
            "<# token - your JWT in Base64 #>",
            "<# externalUserId - some user Id #>",
            filterOptions, // for more details about this field visit Filtering options section below
            inbox => {
                console.log('Successfully fetched inbox messages'),
                inbox.messages.forEach(message => {});
            },
            error =>
                console.log('Error fetching inbox messages: ' + error.description),
        )
    } catch (e) {
        if (e.code == 'UNAUTHORIZED') {
            //TODO: I'm pretty sure the JWT token payload is correct here,
            // it's just the token got expired,
            // I will call my backend to reissue the fresh token for me and try again.")            
        }
    }
```

#### "ACCESS_TOKEN_MISSING"

Another error response that you might face is "ACCESS_TOKEN_MISSING". This error means that in your [App Profile page](https://portal.infobip.com/apps/mam/profiles) it has been set up to use "JSON Web Token (JWT)" for Inbox authorization, thus in your mobile app, you need to switch to the JWT token based Inbox API:
use `mobileMessaging.fetchInboxMessages(<# token - your JWT in Base64 #>,<# externalUserId - some user Id #>)",` instead of `mobileMessaging.fetchInboxMessagesWithoutToken(<# externalUserId - some user Id #>)`.

The complete information about the JWT token requirements and implementation details can be found [here](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/Inbox-authorization).

### Filtering options

You can specify the following filtering options to fetch Inbox messages. Expected date format is `yyyy-MM-dd'T'HH:mm:ssZZZZZ`:
- filtering by particular time interval to get messages with `sendDateTime` greater than or equal `MobileInboxFilterOptions.fromDateTime` and less than `MobileInboxFilterOptions.toDateTime`. By default or in case of `null`, filter by date/time is not applied. For example the following `fetchInboxMessages` call would return Inbox messages sent for one day:

```javascript
    let filterOptions = {
        fromDateTime: "2024-03-11T12:00:00+01:00",
        toDateTime: "2024-03-20T12:00:00+01:00",
        topic: null,
        topics: null,
        limit: null,
    };

    mobileMessaging.fetchInboxMessages(
        "<# token - your JWT in Base64 #>",
        "<# externalUserId - some user Id #>",
        filterOptions,
        inbox => {
            console.log('Successfully fetched inbox messages'),
            inbox.messages.forEach(message => {});
        },
        error =>
            console.log('Error fetching inbox messages: ' + error.description),
    );
```

- filtering by a specific topic can be handy if you have a specific UI/UX approach to separate messages by different topics. By default or in case of `null`, filter by topic is not applied. **Important:** `topic` and `topics` are mutually exclusive - if `topic` is provided, `topics` must be null, and vice versa.

```javascript
    let filterOptions = {
        fromDateTime: null,
        toDateTime: null,
        topic: "myPromoTopic",
        topics: null,
        limit: null,
    };

    mobileMessaging.fetchInboxMessages(
        "<# token - your JWT in Base64 #>",
        "<# externalUserId - some user Id #>",
        filterOptions,
        inbox => {
            console.log('Successfully fetched inbox messages'),
            inbox.messages.forEach(message => {});
        },
        error =>
            console.log('Error fetching inbox messages: ' + error.description),
    );
```

- filtering by multiple topics can be handy if you have a specific UI/UX approach to show messages from multiple topics in the same place. By default, or in case of `null`, filter by topics is not applied. **Important:** `topic` and `topics` are mutually exclusive - if `topics` is provided, `topic` must be null, and vice versa.

```javascript
    let filterOptions = {
        fromDateTime: null,
        toDateTime: null,
        topic: null,
        topics: ["myPromoTopic", "myOffersTopic"],
        limit: null,
    };

    mobileMessaging.fetchInboxMessages(
        "<# token - your JWT in Base64 #>",
        "<# externalUserId - some user Id #>",
        filterOptions,
        inbox => {
            console.log('Successfully fetched inbox messages'),
            inbox.messages.forEach(message => {});
        },
        error =>
            console.log('Error fetching inbox messages: ' + error.description),
    );
```

> Important: When using single topic filtering without specifying a limit, the default limit is 20 messages.
> When using multiple topics filtering, no default limit is applied unless explicitly specified.
> When a limit is specified with multiple topics, it applies to the total number of messages returned, not per topic.

- limiting the maximum number of messages that will be returned by Infobip server. By default or in case of `null`, server returns 20 messages as maximum. This one together with filtering by `toDateTime` is useful when you need to implement pagination that might help reducing mobile data usage and fetch messages by chunks. For example, the following listing shows how to fetch whole inbox by chunks of 10 messages, one by one, from the most recent to the oldest:

```javascript
    let filterOptions = {
        fromDateTime: null,
        toDateTime: "2024-03-20T12:00:00+01:00",//for example: if we take as this date to be oldest message timestamp
        topic: null,
        topics: null,
        limit: 10,
    };

    mobileMessaging.fetchInboxMessages(
        "<# token - your JWT in Base64 #>",
        "<# externalUserId - some user Id #>",
        filterOptions,
        inbox => {
            console.log('Successfully fetched inbox messages'),
            inbox.messages.forEach(message => {});
        },
        error =>
            console.log('Error fetching inbox messages: ' + error.description),
    );
```

## Marking Inbox messages as seen/read

You can mark Inbox messages as seen/read using the following API:
```javascript
    let messageIds = ['messageId_1', 'messageId_2', 'messageId_3']; //list of message Ids that you consider as seen by the end user

    mobileMessaging.setInboxMessagesSeen(
       "<# externalUserId - some user Id #>",
       messageIds,
       returnedMessageIds => {
         console.log('Successfully set inbox messages as seen'), 
         console.log(returnedMessageIds);
       },
       error =>
               console.log('Error setting messages as seen: ' + error.description));
```
