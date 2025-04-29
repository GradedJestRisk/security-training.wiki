# OAuth2

## Glossary

terms:
- subject (sub) :
- audience (aud) :
- claim :
- resource : 
- session identifier (sid) :  unique identifier of session of end user on a particular device/user agent

Flows:
-  Resource Owner Password Credentials (ROPC): 


## access and id token

> The subject (sub) claim is unique for the user and the service for which the token is intended (identified by the audience (aud) claim).
Usually, the ID Token and Access Token audiences will be different: the ID Token audience is the client app where the user is signing in, and the Access Token audience is the resource server the client app will attempt to access (on behalf of the signed-in user).

https://stackoverflow.com/questions/52876679/the-sub-claim-value-is-different-between-access-and-id-tokens

## session

https://stackoverflow.com/questions/45370324/what-is-sid-claim-in-logout-token-in-openid-connect-back-channel-logout

> Suppose that I logged-in from android phone in game app and game app uses openID and authenticates with either Facebook or Google. Game app launches the user agent and connects to OpenID provider. Here authentication happens and app gets the ID token (which contains the SID). Game app requests the User claims from OpenID provider and then creates a session on the device but sends the user information to create the session on game app server(RP here) as well.

Now suppose I logged into another app on same phone or different phone and did exactly the same thing. I am now logged into two different apps which has their own sessions but I will be having two session at OP. How will OP distinguish which session to kill. If no SID is there, it will kill all sessions and SID is there, only that session can be killed.

https://stackoverflow.com/questions/45370324/what-is-sid-claim-in-logout-token-in-openid-connect-back-channel-logout