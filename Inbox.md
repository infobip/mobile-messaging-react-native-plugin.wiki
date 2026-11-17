Inbox allows you to communicate with all active mobile users without dependency on possible poor push deliverability or users not paying attention to their push notifications.

> ### Notice
> Method for fetching the inbox uses authorization. Secure authorization is required for production applications. Read about the details of inbox authorization in the [following article](Inbox-authorization)

## Installing Inbox components

Since React Native plugin version [12.0.0](https://github.com/infobip/mobile-messaging-react-native-plugin/releases/tag/12.0.0) Inbox is supported by default.

Cursor pagination (`cursor` / `nextCursor`) and Inbox message deletion require React Native plugin version [15.4.0](https://github.com/infobip/mobile-messaging-react-native-plugin/releases/tag/15.4.0) or later.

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

### Registration readiness

Fetching and deleting require a push registration, for both JWT and Application code authorization. Starting the SDK alone does not mean registration has completed. Until it does, these calls fail without sending a request. The plugin does not queue the Inbox operation, so retry it after the `registrationUpdated` event.

### Structure of response data

As a return for a call to `fetchInboxMessages` or `fetchInboxMessagesWithoutToken` you will get a JSON object with the following structure:
```json
    {
      "messages": "<# list of messages #>",
      "countTotal":1,
      "countUnread":0,
      "countTotalFiltered":1,
      "countUnreadFiltered":0,
      "nextCursor": "<# opaque cursor of the next page #>"
  }
```

In addition to the list of messages, the API response includes four additional fields:
`countTotal`, `countUnread`, `countTotalFiltered` and `countUnreadFiltered`. The response also contains `nextCursor` when there is a next page to fetch (see [Pagination with cursor](#pagination-with-cursor)).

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
            console.log(inbox.nextCursor);
            inbox.messages.forEach(message => {});
        },
        error =>
            console.log('Error fetching inbox messages: ' + error.description),
    );
```


### Possible error responses

Errors are passed to the error callback. Check `error.code` to recognize them. A blank External User Id or a blank JWT is rejected without sending a request, with error code `"20013"`. A blank JWT never falls back to Application code authorization.

See [Inbox error codes](Server-errors#inbox-apis) for cursor and delete validation errors.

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
    mobileMessaging.fetchInboxMessages(
        "<# token - your JWT in Base64 #>",
        "<# externalUserId - some user Id #>",
        filterOptions, // for more details about this field visit Filtering options section below
        inbox => {
            console.log('Successfully fetched inbox messages'),
            inbox.messages.forEach(message => {});
        },
        error => {
            if (error.code === 'UNAUTHORIZED') {
                //TODO: I'm pretty sure the JWT token payload is correct here,
                // it's just the token got expired,
                // I will call my backend to reissue the fresh token for me and try again.
            }
        },
    );
```

#### "ACCESS_TOKEN_MISSING"

Another error response that you might face is "ACCESS_TOKEN_MISSING". This error means that in your [App Profile page](https://portal.infobip.com/apps/mam/profiles) it has been set up to use "JSON Web Token (JWT)" for Inbox authorization, thus in your mobile app, you need to switch to the JWT token based Inbox API:
use `mobileMessaging.fetchInboxMessages(<# token - your JWT in Base64 #>,<# externalUserId - some user Id #>)",` instead of `mobileMessaging.fetchInboxMessagesWithoutToken(<# externalUserId - some user Id #>)`.

This code is returned when fetching. When deleting, the same misconfiguration is reported as `"UNAUTHORIZED"`.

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

- filtering by a specific topic can be handy if you have a specific UI/UX approach to separate messages by different topics. By default or in case of `null`, filter by topic is not applied. Use either `topic` or `topics`. If `topic` is supplied and is not `null`, it takes precedence and `topics` is ignored, including for cursor validation.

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

- filtering by multiple topics can be handy if you have a specific UI/UX approach to show messages from multiple topics in the same place. This mode applies only when singular `topic` is omitted or `null`. A missing, `null` or empty `topics` array applies no topic filter. Use singular `topic` for server-side filtering and cursor pagination.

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

> **Important:** When singular `topic` is omitted or `null`, any nonempty `topics` array, including a single item, uses client-side filtering: the SDK fetches up to 1,000 messages and filters that batch locally. A positive `limit` applies to the total number of matching messages returned, not per topic. An omitted, `null`, zero or negative limit does not truncate those local matches.
> This mode does not paginate beyond that batch, and its filtered counters describe matches in that batch. A missing, `null` or empty `topics` array uses the unfiltered backend request and honors its page limit and cursor.

- limiting the maximum number of messages returned by Infobip server. With no topic filter or singular `topic`, the default limit is 20 when `limit` is omitted or `null`. Set `limit: 0` to fetch counters without messages. Use a positive limit with cursor pagination to fetch the inbox in chunks, reducing mobile data usage (see [Pagination with cursor](#pagination-with-cursor)). With client-side `topics` filtering, `limit` instead applies after filtering as described above.

### Pagination with cursor

Available starting with React Native plugin version [15.4.0](https://github.com/infobip/mobile-messaging-react-native-plugin/releases/tag/15.4.0).

The fetched inbox contains `nextCursor` when there is a next page. To fetch the next (older) page, pass it as `cursor` in the filter options together with the **same** `topic`, `fromDateTime` and `toDateTime` used for the previous page. `limit` may change between pages. When `nextCursor` is absent, there is no further page to fetch.

Call `loadPage()` to fetch or refresh the first page, and `loadNextPage()` to load more messages. This example uses one user and a fixed set of filters.

```javascript
    const filterOptions = {topic: 'myPromoTopic', limit: 10};
    let messages = [];
    let nextCursor = null;
    let isLoading = false;

    function loadPage(cursor = null) {
        if (isLoading) {
            return;
        }
        isLoading = true;

        mobileMessaging.fetchInboxMessages(
            "<# token - your JWT in Base64 #>",
            "<# externalUserId - some user Id #>",
            {...filterOptions, cursor},
            inbox => {
                const page = cursor ? [...messages, ...inbox.messages] : inbox.messages;
                messages = Array.from(new Map(page.map(message => [message.messageId, message])).values());
                nextCursor = inbox.nextCursor;
                isLoading = false;
                // Update your screen with messages and the inbox counters.
            },
            error => {
                isLoading = false;
                if (error.code === 'INVALID_CURSOR' && cursor) {
                    nextCursor = null;
                    loadPage();
                    return;
                }
                console.error('Error fetching inbox messages:', error.description);
            },
        );
    }

    function loadNextPage() {
        if (nextCursor) {
            loadPage(nextCursor);
        }
    }

    loadPage();
```

In a React screen, update your screen state in the callbacks and ignore responses from earlier user or filter selections.

Things to keep in mind:
- Treat the cursor as an opaque string. Do not parse it or build it yourself. A missing, `null`, empty or whitespace-only cursor requests the first page.
- A cursor belongs to the filters it was returned with. Reusing it with a different `topic`, `fromDateTime` or `toDateTime` fails with `"INVALID_CURSOR"`. Reset pagination (start again without a cursor) whenever the user or filters change, or when `"INVALID_CURSOR"` is received.
- The cursor marks a position in the current inbox, not a frozen snapshot. Between pages messages may expire and the counters may change.
- `countTotal` and `countUnread` describe the whole inbox. With no topic filter or singular `topic`, `countTotalFiltered` and `countUnreadFiltered`, when present, describe the whole filtered result. These counters do not depend on the cursor or `limit`. With client-side `topics` filtering, the filtered counters describe matches in the fetched batch of up to 1,000 messages, before applying a positive local `limit`.
- `nextCursor` is absent on the last page, and also when pagination is not available: with client-side `topics` filtering (any nonempty `topics` array when singular `topic` is omitted or `null`), with backend `limit: 0` (unfiltered or singular `topic`), or with older backend versions without cursor support.
- When singular `topic` is omitted or `null`, passing a nonblank cursor with a nonempty `topics` array fails without sending a request, with error code `"20013"`. A blank cursor is treated as absent, so client-side filtering still applies. An empty `topics` array supports cursor pagination. Use singular `topic` for server-side filtering and pagination.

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

## Deleting Inbox messages

Available starting with React Native plugin version [15.4.0](https://github.com/infobip/mobile-messaging-react-native-plugin/releases/tag/15.4.0).

You can delete one or more Inbox messages of a user. Deletion uses the same authorization as fetching: pass the same JWT you use for `fetchInboxMessages`.

```javascript
    let messageIds = ['messageId_1', 'messageId_2']; //list of message Ids that the end user chose to delete

    mobileMessaging.deleteInboxMessages(
        "<# token - your JWT in Base64 #>",
        "<# externalUserId - some user Id #>",
        messageIds,
        () => console.log('Successfully deleted inbox messages'),
        error =>
            console.log('Error deleting inbox messages: ' + error.description),
    );
```

To delete a single message, pass an array with one identifier: `[message.messageId]`.

For Sandbox App Profiles with "Application code" Inbox authorization, use the same method without the token parameter:

```javascript
    mobileMessaging.deleteInboxMessagesWithoutToken(
        "<# externalUserId - some user Id #>",
        messageIds,
        () => console.log('Successfully deleted inbox messages'),
        error =>
            console.log('Error deleting inbox messages: ' + error.description),
    );
```

### Delete behavior

- **Success**: the success callback is called without arguments. Message Ids that do not exist, were already deleted or do not belong to the user are also reported as success, so it is safe to repeat the same call.
- **Local validation error**: `messageIds` must be an array containing only strings. Invalid types, a blank JWT, a blank External User Id, an empty `messageIds` array or a blank message Id are rejected without sending a request, with error code `"20013"`.
- **Registration not ready**: see [Registration readiness](#registration-readiness).
- **Server errors** carry the error code in `error.code`, for example:
    - `"UNAUTHORIZED"` - missing, invalid or expired JWT, or Application code used for an App Profile that requires JWT.
    - `"FORBIDDEN"` - the JWT does not belong to the given External User Id, or the credentials do not belong to this application.
    - `"TOO_MANY_REQUESTS"` - rate limit exceeded, retry later with backoff.
    - server errors (5xx) - retry the same call with backoff. Repeating the call is safe even if the messages were already deleted.
- Delete at most 100 message Ids per call, including duplicates. The server rejects larger requests with HTTP `400` and error code `"BAD_REQUEST"`. Split larger selections into calls of at most 100 Ids.
- Deletion is eventually consistent. A fetch immediately after a successful delete may briefly return deleted messages and previous counters.
