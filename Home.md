Register twitter account and create application.
https://apps.twitter.com


**Read more**
[Implementing sign in with twitter](https://developer.twitter.com/en/docs/twitter-for-websites/log-in-with-twitter/guides/implementing-sign-in-with-twitter)

**NOTE**: Using with spring boot

`compile group: 'org.springframework.social', name: 'spring-social-twitter', version: '1.1.2.RELEASE'> `

### Step 1: Obtaining a request token

[POST oauth/request_token](https://dev.twitter.com/oauth/reference/post/oauth/request_token)

![](https://g.twimg.com/dev/sites/default/files/images_documentation/sign-in-flow3_1.png)

Using function: `twitterConnect()` to get authorize_url.

Example URL to redirect to:
> https://api.twitter.com/oauth/authenticate?oauth_token=NPcudxy0yU5T3tBzho7iCotZ3cnetKwcTIRlX0iwRl0

### Step 2: Redirecting the user
**Read more**
[Implementing sign in with twitter](https://developer.twitter.com/en/docs/twitter-for-websites/log-in-with-twitter/guides/implementing-sign-in-with-twitter)


### Step 3: Converting the request token to an access token
To render the request token into a usable access token, your application must make a request to the [POST oauth/access_token](https://dev.twitter.com/oauth/reference/post/oauth/access_token)`> endpoint, containing the `oauth_verifier` value obtained in step 2. The request token is also passed in the `oauth_token` portion of the header, but this will have been added by the signing process.

![](https://g.twimg.com/dev/sites/default/files/images_documentation/sign-in-oauth-3_0.png)


Using paremeters `oauth_token` & `oauth_verifier` result from **step 2**.

Call function: `twitterToken(String pOauthToken, String pOauthVerifier)` to convert request token to an access token.