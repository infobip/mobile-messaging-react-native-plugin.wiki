When sending push notifications with a validity period set, it may sometimes happen that the notification is still
displayed even though it has expired. This is because APNs operates as a best-effort service and does not guarantee
that notifications will not be delivered after the validity period has passed.

As a workaround, you can send silent push notifications as described in [API documentation](https://www.infobip.com/docs/api/channels/mobile-app-messaging/send-push-notifications).
Then, in the `ios/pods/MobileMessaging/Classes/MobileMessagingObjC/Core/Plugins/MobileMessagingPluginApplicationDelegate.m` method 
[didReceiveRemoteNotification](https://developer.apple.com/documentation/uikit/uiapplicationdelegate/application(_:didreceiveremotenotification:fetchcompletionhandler:)),
you will need to check if the notification is expired and, if so, prevent it from being displayed. An example implementation is as follows:

```objc
- (void)application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo fetchCompletionHandler:(void (^)(UIBackgroundFetchResult))completionHandler {
    if ([MM_MTMessage makeWithPayload:userInfo] != nil) {
        NSDictionary *internalData = userInfo[@"internalData"] ?: @{};
        BOOL isSilent = internalData[@"silent"] != nil;
        BOOL isNewInApp = internalData[@"inAppDetails"] != nil;

        BOOL isExpired = NO;
        NSNumber *validUntil = internalData[@"validUntil"];
        if (validUntil != nil) {
            NSTimeInterval currentTime = [[NSDate date] timeIntervalSince1970];
            NSTimeInterval validUntilTime = [validUntil doubleValue] / 1000.0;
            isExpired = currentTime > validUntilTime;
        }

        if (isSilent && !isNewInApp && !isExpired) {
            MM_MTMessage *message = [MM_MTMessage makeWithPayload:userInfo];
            if (message != nil) {
                [MobileMessaging scheduleUserNotificationWith:message completion:^{
                    [MobileMessaging didReceiveRemoteNotification:[self extendUserInfoIfNeeded:userInfo] fetchCompletionHandler:completionHandler];
                }];
            } else {
                [MobileMessaging didReceiveRemoteNotification:[self extendUserInfoIfNeeded:userInfo] fetchCompletionHandler:completionHandler];
            }
        } else if (!isExpired) {
            [MobileMessaging didReceiveRemoteNotification:[self extendUserInfoIfNeeded:userInfo] fetchCompletionHandler:completionHandler];
        } else {
            completionHandler(UIBackgroundFetchResultNoData);
        }
    } else if (_applicationDelegate && [_applicationDelegate respondsToSelector:@selector(application:didReceiveRemoteNotification:fetchCompletionHandler:)]) {
		[_applicationDelegate application:application didReceiveRemoteNotification:userInfo fetchCompletionHandler:completionHandler];
    } else {
        completionHandler(UIBackgroundFetchResultNoData);
    }
}
```
