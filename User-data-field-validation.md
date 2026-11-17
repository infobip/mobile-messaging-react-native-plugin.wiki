# User Data Field Validation

## Overview

User data fields are validated against the Customer Profiles API (formerly People API) limits before data is sent to the server. Validation is done by the native Android and iOS SDKs, so it became available in a different plugin version for each platform:

| Platform | Plugin version | Bundled native SDK version |
|----------|----------------|----------------------------|
| Android | 14.1.1 | Android SDK 14.7.5 |
| iOS | 14.2.0 | iOS SDK 14.2.0 |

If any field exceeds its limit, the request is rejected locally, without a network round-trip, and the error callback is called.

## Field Limits

The following limits are enforced based on the [Customer Profiles API (formerly People API) specification](https://www.infobip.com/docs/api/customer-engagement/people/person-profile/update-a-person):

| Field | Limit | Description |
|-------|-------|-------------|
| `firstName` | 255 characters | Person's first name |
| `lastName` | 255 characters | Person's last name |
| `middleName` | 50 characters | Person's middle name |
| `externalUserId` | 256 characters | Unique ID for a person from your external system |
| `emails` | 100 emails | Maximum number of email addresses per person |
| `emails` (per address) | 255 characters | Maximum length of a single email address |
| `phones` | 100 phone numbers | Maximum number of phone numbers per person |
| `customAttributes` (per value) | 4096 characters | Maximum length per custom attribute value |

## Validation Behavior

- Validation runs before any HTTP request is made. If any field is invalid, the whole operation is rejected and **no partial updates are made**.
- On Android, all violations are listed together in the error `description`. On iOS, the error contains only a short summary, and the list of violated fields is available only in the native SDK logs.
- For `personalize`, user identity is validated before user attributes. If the identity is invalid, only the identity violations are reported and user attributes are not checked.
- The full list of violated fields is logged by the native SDK at error level.
- Validation cannot be disabled, because the server would reject the same data anyway.

The error passed to the error callback is a `MobileMessagingError`. Its `description` always starts with `User data validation failed`, but the details differ per platform:

| Platform | `description` | `code` |
|----------|---------------|--------|
| Android | Full list of violated fields | `"-10"` (string) |
| iOS | `User data validation failed. Please check field limits.` | `17` (a number, although `MobileMessagingError.code` is typed as `string`), `domain` is `com.mobile-messaging` |

To detect validation errors on both platforms, check the beginning of `description` rather than `code`.

## Example: Handling Validation Errors

```javascript
mobileMessaging.fetchUser(
    user => {
        user.firstName = 'a'.repeat(260); // exceeds the 255 limit
        user.middleName = 'b'.repeat(55); // exceeds the 50 limit

        mobileMessaging.saveUser(
            user,
            savedUser => {
                // User saved successfully
            },
            error => {
                if (error.description.startsWith('User data validation failed')) {
                    // On Android, description contains:
                    // "User data validation failed:
                    //   - firstName exceeds maximum length of 255 characters (actual: 260)
                    //   - middleName exceeds maximum length of 50 characters (actual: 55)
                    // Please check the field limits at: https://www.infobip.com/docs/api/customer-engagement/people/update-a-person"
                    console.log('Validation failed: ' + error.description);
                } else {
                    // handle other errors
                }
            }
        );
    },
    error => console.log('Error: ' + error.description)
);
```

The same applies to personalization. `userIdentity` is checked for `externalUserId`, `emails` and `phones`, and `userAttributes` for `firstName`, `lastName`, `middleName` and `customAttributes`:

```javascript
mobileMessaging.personalize(
    { userIdentity: { externalUserId: 'c'.repeat(300) } }, // exceeds the 256 limit
    personalizeContext => {
        // Success callback
    },
    error => {
        if (error.description.startsWith('User data validation failed')) {
            console.log('Validation failed: ' + error.description);
        }
    }
);
```

## Affected Methods

Field validation is applied to:

- `mobileMessaging.saveUser(userData, callback, errorCallback)`
- `mobileMessaging.personalize(context, callback, errorCallback)`, including the `forceDepersonalize`, `keepAsLead` and `setDeviceAsPrimary` options

## Custom Attribute Validation

Custom attributes have a per-value limit of 4096 characters. The validation checks the string representation of the value. For a list of objects, the length of its JSON representation is checked, because that is what is sent to the server:

```javascript
user.customAttributes = {
    description: 'Short description', // valid
    age: 25,                          // valid
    isPremium: true,                  // valid
    longText: 'a'.repeat(5000),       // invalid - exceeds 4096 characters
};
```

## Best Practices

1. **Always provide an error callback** to `saveUser` and `personalize`, so you can react to validation errors.
2. **Validate data in your UI** - consider limiting input lengths so that users can't enter data that exceeds the limits.
3. **Test edge cases** - test with data at the boundary limits (e.g., exactly 255 characters) to make sure your app handles limits correctly.

## Troubleshooting

**Q: On iOS the error doesn't tell me which field is invalid.**
**A:** On iOS, `description` is a short summary. The full list of violated fields is printed to the native SDK logs (Xcode console).

**Q: Are partial updates allowed if some fields are valid?**
**A:** No, validation follows an all-or-nothing approach. If any field is invalid, the entire operation is rejected with no partial updates.

## Additional Resources

- [Customer Profiles API (formerly People API) Documentation](https://www.infobip.com/docs/api/customer-engagement/people/person-profile/update-a-person)
- [Users and installations](Users-and-installations)
