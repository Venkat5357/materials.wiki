OAuth2:-
-is a token-based security authorization framework.
- simply an authorization framework that lets apps obtain limited access to a user's account for a service.
- Requesting access tokens from an authorization server and then use the access tokens to talk to the backend service.

OPENID CONNECT: -
  - Authentication protocol based on OAuth 2.0 
  - it lets developers authenticate their users across websites,apps without actually manage the password.
  - uses standard JSON web tokens,JWTs 
  
ACTORS OR COMPONENTS IN OAUTH2:-

RESOURCE OWNER:- (USER)
- Each application registered by the resource owner will be given an application name that identifies the application along with an application secret key. 
-The combination of the application name and the secret key are part of the credentials that are passed when authenticating an OAuth2 token.
-Resource owner grants which applications/users can access the resource via the OAuth2 service.
- The resource owner is the user who authorizes an application to access their account. The application's access to the user's account is limited to the "scope" of the authorization granted (e.g. read or write access).


PROTECTED RESOURCE (OR) RESOURCE SERVER :-  (API)
- This is the resource (in our case, a microservice) you want to protect and ensure that only authenticated users who have the proper authorization can access.
- The resource server is the API server used to access the user's information.

OAuth2 AUTHENTICATION ()OR) AUTHORIZATION SERVER : - 

— intermediary between the application and the services being consumed.
- allows the user to authenticate themselves without having to pass their user credentials down to every service the application is going to call on behalf of the user.

APPLICATION OR CLIENT :- 
- Application that's going to call the service.


Some of the OAuth2 Terms : -

ACCESS TOKENS:- 
 - these are credentials used to access a protected resource.
 - typically a string.it's usually a nonsensical string that you into your headers when youre making a webservice request and so this is the thing that sent in the request to the resource server and then the resource server can make sure that's a valid token before giving you back the data you requested.
 - that opaque string usually represents scopes,what youre allowed to access and it has some sort of timestamp and duration and how good it is.

REFRESH TOKENS: - 
 - often comes back.typically you see Oauth 2 servers return these.
 - simply something that lets me renew my access token when it's expried ,so i can send a refresh token to get back the fresh access token.
 
SCOPE: - something a permission
  - a permission something you want to perform acccess control with, and so a scope gets into a token when the authorization server validates you, and it can inject those in there

Client ID /Secret : - 
 - when you register an application with you OAuth2 provider then you would typically get these back.
 - kind of client credentials if you will and ofter see the ClientId and Client Secret refrered to as the client credentials.
 

JSON WEB TOKEN  : - 
 - security token format.
 -- OPENID connect mandates the use of JSON Web token that are exchanged in that protocol.
- JSON Web Tokens consist of three parts separated by dots (.), which are:
	Header
	Payload (or) claims
	Signature

JWT structure : - 
	
Header - typically consists of 2 parts  - type of the token which is JWT and the hashing algorithm being used such as HMCA SHA265 or RSA.

Payload or claims : -
- The data inside the payload is referred to as the “claims” of the token.
 - statements about an entity (typically, the user) and additional metadata.
 - There are three types of claims: reserved, public, and private claims.
 Reserved claims: These are a set of predefined claims which are not mandatory but recommended, to provide a set of useful, interoperable claims. 
 Some of them are: iss (issuer), exp (expiration time), sub (subject), aud (audience), and others.
 Notice that the claim names are only three characters long as JWT is meant to be compact.
 
 Public claims: These can be defined at will by those using JWTs. But to avoid collisions they should be defined in the IANA JSON Web Token Registry or be defined as a URI that contains a collision resistant namespace.

Private claims: These are the custom claims created to share information between parties that agree on using them.
 
Signature

To create the signature part you have to take the encoded header, the encoded payload, a secret, the algorithm specified in the header, and sign that.

For example if you want to use the HMAC SHA256 algorithm, the signature will be created in the following way:

HMACSHA256(
  base64UrlEncode(header) + "." +
  base64UrlEncode(payload),
  secret)
The signature is used to verify that the sender of the JWT is who it says it is and to ensure that the message wasn't changed along the way.  



-- delegating user authentication to the service that hosts the user account,and then authorizing these applications using OAuth2 and these tokens.
-- User authenticates once on an authorization server and then you actually have a user session mapped to a token,and any further API call actually provides that the service can check that token and make sure from the authorization server that it's valid.

 
The OAuth2 specification has four types of grants (or)  flows:
 Password - simpler grant type 
 Client credential
 Authorization code
 Implicit

OAUTH2 flows with User interation: -

- Authorization Code Flow
 - build for server side applications (Ex: web applications).
  - request authorization 
   - typically used to get access tokens or Request tokens.
   - access resource
   - a redirectional-based flow.
 Ex : - https://cloud.digitalocean.com/v1/oauth/authorize?response_type=code&client_id=CLIENT_ID&redirect_uri=CALLBACK_URL&scope=read

- Implicit Flow
 - native/local clients  -- used with mobile apps or web applicaitons (applications that run on the user's device),where the client secret confidentiality is not guaranteed
   - also a redirectional-based flow but the access token is given to the user-agent to forward the application.
   - request authorization&token
   - Access Resource
   - The implicit grant type does not support refresh tokens.
   - this flow does not authenticate the identity of the application, and relies on the redirect URI (that was registered with the service) to serve this purpose.
 Ex : - https://cloud.digitalocean.com/v1/oauth/authorize?response_type=token&client_id=CLIENT_ID&redirect_uri=CALLBACK_URL&scope=read
   
-- without user interation
 
Resource Owner password credential flows
- used with trusted clients
- the user provides their service credentials (username and password) directly to the application, which uses the credentials to obtain an access token from the service.
 - request token with resource owner credentials
 ex : - https://oauth.example.com/token?grant_type=password&username=USERNAME&password=PASSWORD&client_id=CLIENT_ID
 
Client Credential Flow - used with applications api access.
  - provides an application a way to access its own service account
  - Request token with client crendentials
  - Access Resource
Ex: - https://oauth.example.com/token?grant_type=client_credentials&client_id=CLIENT_ID&client_secret=CLIENT_SECRET

How Spring Supports OAUTH2:-

- provided Code annotations.
- Token storage options.
- provides Oauth2 endpoints.
- Numerous extensibility points.

Spring OAuth2 Annotations:-

1 - @EnableOAuth2Sso



