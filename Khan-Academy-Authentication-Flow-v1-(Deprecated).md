**Note: This page describes an old authentication flow for connecting to the Khan Academy API, which uses endpoints starting with `/api/auth/`. As of March 2015, there are no plans to drop support for this v1 flow, but new apps are encouraged to use the v2 flow (with endpoints starting with `/api/auth2/`) described at the [Khan Academy API Authentication](https://github.com/Khan/khan-api/wiki/Khan-Academy-API-Authentication) page.**

Like the v2 flow, the v1 flow allows you to establish an OAuth 1 connection to the API. You'll probably want to use an [OAuth client library](http://oauth.net/code/) for your programming language.

Before you begin, you'll need to [get a consumer token and secret](http://www.khanacademy.org/api-apps/register) for your app. Once you have your consumer token and secret...

### 1. Getting a request token

The first thing you'll need to do is grab a request token. You do this by opening the user's browser window at or redirecting to our request token url with appropiate OAuth parameters.

`/api/auth/request_token`    

**Results**

Navigates user through request token retrieval and authorization. The user is presented with a Khan Academy login page (if necessary), then is shown an approval page that they must accept:

[[http://i.imgur.com/rr6tkbC.png | width=400px]]

The "Accept" button redirects to callback url specified by `oauth_callback` (or `/api/auth/default_callback` if a custom callback url is not provided) with additional OAuth parameters identifying the request token in the query string.

**Parameters**

`oauth_consumer_key` (required) - Your app's consumer key  
`oauth_nonce` (required) - Random 64-bit, unsigned number encoded as an ASCII string in decimal format. The nonce/timestamp pair should always be unique.  
`oauth_version` (required) - OAuth version used by your app. Must be "1.0" for now.  
`oauth_signature` (required) - String generated using the referenced signature method.  
`oauth_signature_method` (required) - Signature algorithm (currently only support "HMAC-SHA1")  
`oauth_timestamp` (required) - Integer representing the time the request is sent. The timestamp should be expressed in number of seconds after January 1, 1970 00:00:00 GMT.  
`oauth_callback` (optional) - URL to redirect to after request token is received and authorized by the user's chosen identity provider. For security reasons, production apps should always specify this parameter.

**Results Example**
Once the request token is received and authorized, your user's browser will be redirected to oauth_callback url with `oauth_token`, `oauth_secret`, and, if a non-default callback url was provided, `oauth_verifier` parameters. Your app should detect this redirect and grab these parameters from the query string for use in the next step.  

For example, your user will be redirected to: `http://www.khanacademy.org/api/auth/default_callback?oauth_token=6acEfEnhsyFdS6Er&oauth_secret=T3cz27eck39Afw3`

### 2. Getting an access token

Next, you'll need to exchange your request token for an access token. You don't need the user's browser for this step. You just make a request to our access token url with the proper OAuth parameters, and if successful the response will contain your access token.

`/api/auth/access_token`    

**Results**  
Takes request token and exchanges it for an access token which can be used to make authenticated requests. 

**Parameters**  
`oauth_consumer_key` (required) - Your app's consumer key  
`oauth_token` (required) - Previously authorized request token  
`oauth_nonce` (required) - Random 64-bit, unsigned number encoded as an ASCII string in decimal format. The nonce/timestamp pair should always be unique.  
`oauth_version` (required) - OAuth version used by your app. Must be "1.0" for now.  
`oauth_signature` (required) - String generated using the referenced signature method.  
`oauth_signature_method` (required) - Signature algorithm (currently only support "HMAC-SHA1")  
`oauth_timestamp` (required) - Integer representing the time the request is sent. The timestamp should be expressed in number of seconds after January 1, 1970 00:00:00 GMT.  
`oauth_callback` (optional, required if oauth_callback was supplied in the request_token step) - URL to redirect to after request token is received and authorized by the user's chosen identity provider. This url must match the callback url provided in the request_token step, if it was provided.  
`oauth_verifier` (optional, required if oauth_callback was supplied in the request_token step) - Verifier code provided in the response to the request_token step, if an oauth_callback was originally provided.

**Results Example**  
`oauth_token=4nQCEEnhsyh65Zd6&oauth_token_secret=WzBC3t7eck3v2a7Q`

### 3. Making authenticated API calls

Now that you have your access token, you can make requests to any of the methods that require authentication. You do so by using your OAuth client to make the request, including the following required OAuth parameters and an appropriate signature.

**Parameters**  
`oauth_consumer_key` (required) - Your app's consumer key  
`oauth_token` (required) - Your shiny new access token  
`oauth_nonce` (required) - Random 64-bit, unsigned number encoded as an ASCII string in decimal format. The nonce/timestamp pair should always be unique.  
`oauth_version` (required) - OAuth version used by your app. Must be "1.0" for now.  
`oauth_signature` (required) - String generated using the referenced signature method.  
`oauth_signature_method` (required) - Signature algorithm (currently only support "HMAC-SHA1")  
`oauth_timestamp` (required) - Integer representing the time the request is sent. The timestamp should be expressed in number of seconds after January 1, 1970 00:00:00 GMT.  
