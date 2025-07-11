There are three possible options for user data authorization, which can be selected on the [application profile configuration page](https://portal.infobip.com/apps/mam/profiles).

<div style="text-align: center">
    <img src="images/UserAuthorizationOptions.png" alt="Security settings">
</div>

## Allow all mobile SDK requests

This is the default option. When selected, all API requests the SDK makes will be authorized using the application code.

## Allow only mobile SDK requests with JSON Web Tokens (JWT) authorization

When this option is selected, certain backend API calls made by the SDK will require authorization with a securely signed JWT.
To implement this option, you need to provide a JWT to Mobile Messaging SDK, either during initialization or later using the setter method. 
The external user ID of the person is also required to generate the token.

```javascript
import { mobileMessaging } from 'infobip-mobile-messaging-react-native-plugin';

  //Supply JWT during init phase
  const configuration = {
      applicationCode: 'APP_CODE',
      userDataJwt: 'JWT',
      // other config parameters
  };

  mobileMessaging.init(
      configuration,
      () => {
          console.log('MobileMessaging started');
      },
      (error) => {
          console.log('MobileMessaging error: ' + JSON.stringify(error));
      }
  );

  //Supply JWT using setter method
  mobileMessaging.setUserDataJwt(
      'JWT',
      () => {
          console.log('JWT set successfully');
      },
      (error) => {
          console.log('Error occurred while setting new user data JWT: ' + error.description);
      }
  );
```
The JWT should be generated and fetched from your backend. If there is no external user ID, JWT shall not be set or it can be set as `null`, in which case the person is threated as anonymous and API key authorization will be used. 
>### Notice
>If your application is configured to use JWT for authorization and provided JWT is `null`, then Mobile Messaging personalization method will not >work as in this case it is required to supply external user ID as part of user identity and JWT created with that same external user ID. Other SDK >methods will work as expected, except the external user ID is not allowed to be updated in any other way other than with personalization method.

Before making the API call, the SDK will validate the provided token for structure and expiration. If the token fails validation, no API call will be 
made. It is recommended to check for such validation errors in callback functions which you can provide as parameter to Mobile Messaging SDK functions.

Example with `saveUser` function:

```javascript
import { mobileMessaging } from 'infobip-mobile-messaging-react-native-plugin';

  mobileMessaging.saveUser(
      userData,
      (userData) => {
          console.log('User data saved successfully:', userData);
      },
      (error) => {
          console.log('Error occurred while trying to save user data: ' + error.description);

          switch (error.code) {
              case 'JWT_TOKEN_EXPIRED':
                  //fetch new JWT from backend that is not expired and provide it to Mobile Messaging SDK
                  let newJwt = fetchJwt();
                  mobileMessaging.setUserDataJwt(
                      newJwt,
                      () => {
                          console.log('New JWT set successfully');
                      },
                      (jwtError) => {
                          console.log('Error occurred while setting new JWT: ' + jwtError.description);
                      }
                  );
                  break;
              case 'JWT_TOKEN_STRUCTURE_INVALID':
                  //the token has invalid structure, check error.description for more details
                  console.log('JWT structure is invalid:', error.description);
                  break;
              default:
                  //handle other error cases
                  console.log('Other error occurred:', error.code, error.description);
                  break;
          }
      }
  );
```

The required structure of the JWT and an example of how to generate it can be found in the [JSON Web Token (JWT) structure and generation example](JSON-Web-Token-(JWT)-structure-and-generation-example) article.
The SDK functionalities that require JWT authorization are `fetchUser`, `patchUser`, and `personalize`.

## Disallow all mobile SDK requests

With this option, it is only possible to modify personal information over [Contact Information API](https://www.infobip.com/docs/api/customer-engagement/people).