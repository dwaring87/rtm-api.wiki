## General API Request Example

The following examples show how to make any general request to the RTM API server.  See the [Helper Functions Examples](./Helper-Functions) for examples using the List and Task Helper functions.

For these examples, you must already have an instance of `RTMUser` created (see the [User Authentication Example](./User-Authentication) on how to obtain an `RTMUser` via the API authentication process).

The `RTMUser` instance has a `get()` function which can be used to make user-authenticated requests to the RTM API Server.  This means the User's Auth Token will be automatically added as an `auth_token` parameter to the request and the request will automatically be signed.  Any other user-related parameters (such as a timeline) will have to be added manually.

### Request Arguments

The arguments to the `RTMUser#get()` function include:

  - **method**: _required_ This is the RTM API method name.  See the [RTM API Methods](https://www.rememberthemilk.com/services/api/methods.rtm) website for details on the API methods available.

  - **params**: _optional_ This is an object containing any parameters that should be sent to the RTM API method.  The Client's API Key and the User's Auth Token are automatically added as parameters.  Any other required or optional parameters should be added to this object as key/value pairs.  For example, if the parameters abc=foo and xyz=bar should be sent then `params` will take the form of:
```
{
  abc: "foo",
  xyz: "bar"
}
```

  - **callback**: _required_ The callback function accepts two parameters: the first is an `RTMError` instance if the RTM API request returns with a status of `fail`.  The second is an `RTMSuccess` instance if the RTM API request returns with a status of `ok`.  The `RTMSuccess` instance will have all of the properties of the original API response.


### Get User Settings

This example makes an API Request to the `rtm.settings.getList` method.  It requires authentication and takes no parameters.

```javascript
const RTM = require('rtm-api');

// Get API credentials from the RTM website
const API_KEY = "xyz";
const API_SECRET = "abc";

// Create an API Client with your API credentials and desired permissions
let client = new RTM(API_KEY, API_SECRET, RTM.PERM_DELETE);

// Get an RTMUser via the API Auth Process
let user = ...

// Make the API Request
user.get('rtm.settings.getList', function(err, resp) {

  // Handle API Error
  if ( err ) {
    console.error(err.toString());
    process.exit(1);
  }

  // Handle the Response
  console.log("Timezone: " + resp.settings.timezone);
  console.log("Language: " + resp.settings.language);
  process.exit(0);

});
```

### Get User Tasks

This example makes an API request to the `rtm.tasks.getList` method.  It filters the tasks by list and priority by setting the parameters to a specific `list_id` and a priority of `1`.


```javascript
const RTM = require('rtm-api');

// Get API credentials from the RTM website
const API_KEY = "xyz";
const API_SECRET = "abc";

// Create an API Client with your API credentials and desired permissions
let client = new RTM(API_KEY, API_SECRET, RTM.PERM_DELETE);

// Get an RTMUser via the API Auth Process
let user = ...

// Set the parameters
let params = {
  list_id: "43060865",
  filter: "priority: 1"
};

// Make the API Request
user.get('rtm.tasks.getList', params, function(err, resp) {

  // Handle API Error
  if ( err ) {
    console.error(err.toString());
    process.exit(1);
  }

  // Handle the Response
  console.log(resp.tasks.list);
  process.exit(0);

});
```
