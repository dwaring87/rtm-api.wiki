## User Authentication Example

See the project's [README](https://github.com/dwaring87/rtm-api#user-authentication) for general information on the User Authentication process.

The following example generates an `AuthURL` to be given to the User.  The User will authenticate themselves on the RTM website and grant access to the API application.  Once the User has granted access, an `AuthToken` will be requested which will be used in future API calls.

```javascript
const RTM = require('rtm-api');

// Get API credentials from the RTM website
const API_KEY = "xyz";
const API_SECRET = "abc";

// Create an API Client with your API credentials and desired permissions
let client = new RTM.client(API_KEY, API_SECRET, RTM.client.PERM_DELETE);

// Get an AuthURL to give to the user
RTM.auth.getAuthUrl(client, function(err, url, frob) {

  // Error: could not get AuthURL
  if ( err ) {
    console.error(err.toString());
    process.exit(1);
  }

  // Display the URL and have User open it
  console.log("Please grant access to your RTM account using the following link:");
  console.log(url);

  // Wait for User to grant access
  process.stdin.resume();
  process.stdout.write("Press [enter] when complete:");
  process.stdin.once('data', function(data) {
    process.stdin.pause();

    // Get an AuthToken for the user with the authorized frob
    RTM.auth.getAuthToken(frob, client, function(err, user) {
      
      // Error: Could not get AuthToken
      if ( err ) {
        console.error(err.toString());
        process.exit(1);
      }

      // User details
      console.log(user);

      // Optionally verify the AuthToken
      RTM.auth.verifyAuthToken(user.authToken, client, function(verified) {
        console.log("VERIFIED: " + verified);
        process.exit(0);
      });

    });
  });

});
```