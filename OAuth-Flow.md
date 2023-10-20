In this project, Google OAuth is not technically our auth provider. Technically, we use Redwood JS's dbAuth as the auth provider, except we did not implement the functionality for storing our own hashed passwords.

The process implemented is almost identical to the one outlined in Redwood's OAuth tutorial: https://redwoodjs.com/docs/how-to/oauth

But how does it work?

## Database Structure

This is just an example of the basic structure.
```
┌───────────┐       ┌────────────┐
│   User    │       │  Identity  │
├───────────┤       ├────────────┤
│ id        │•──┐   │ id         │
│ name      │   └──<│ userId     │
│ email     │       │ provider   │
│ ...       │       │ uid        │
└───────────┘       │ ...        │
                    └────────────┘
```

## Google's Side

Users are redirected to our Google Cloud app's authorization screen, where the scopes are granted. Once authorized, Google directs users to the callback URL which is handled by `api/src/functions/oauth/oauth.js`, along with a code.

## Callback

The callback function exchanges this code for an access token and refresh token. This access token is valid for 1 hour and is immediately used to grab user information from Google.

If no User is associated with this Google User information, a new User is created, taking some of the fields from Google, such as name and email. Otherwise, the User is returned. Once the User is retrieved, a session token is created and encrypted, and sent back to the User to verify identity in the future.

## Consequences

Due to this, dbAuth is entirely used to make sure that the user is authenticated, not Google. If the Google access token was to expire or be revoked, the user would remain logged in. The only time a user would notice if their access token expired is when planning their day with Google Calendar.

At this point it has not been implemented, but when we do: if there are any issues retrieving a new access token using the refresh token, the user should be logged out by resetting cookies. This way, authorization can be re-granted via Google. Additionally, the expiry date of the access token is stored in the Identity table, so the refresh token can then be used to retrieve, store, and use a new access token. The refresh token theoretically lasts indefinitely once our Google Cloud project is no longer in development. Again, any problems should cause the user to be forcibly signed out.

The purpose of a separate Identity table is to allow for multiple OAuth providers, but we only plan to use Google. This means it is slightly redundant, but it is good for future-proofing and for potentially allowing the user to set a different name and profile picture from their Google information.

**With these design choices, Google OAuth will _appear_ to be our auth provider even though it technically is not.**

## Resources

|Usage|URL|
|---|---|
|Redwood OAuth Example|https://redwoodjs.com/docs/how-to/oauth|
|Google OAuth Example|https://developers.google.com/identity/protocols/oauth2/web-server|
|Google Refresh Token|https://developers.google.com/identity/protocols/oauth2/web-server#offline|
|Google Userinfo Fields|https://any-api.com/googleapis_com/oauth2/docs/userinfo/oauth2_userinfo_get|