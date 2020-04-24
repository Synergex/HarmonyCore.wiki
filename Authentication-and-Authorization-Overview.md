![Harmony Core Logo](images/logo.png)

# Authentication

Authentication is a process by which a specific user is granted or denied access to a service based on their identity.

Harmony Core supports authentication through standards-based security mechanisms that require clients to initially presenting some kind of user credentials (frequently a username and password, or perhaps an API-key and secret value, really the same thing!), and if valid, receiving back a secure token. That token can then be presented back to the service during subsequent requests to prove that the user has previously been authenticated. 

The actual tokens that are used in this scenario are called [JSON Web Token](https://jwt.io/introduction/), and are often referred to as "JWT's".

Briefly, a JWT is a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is digitally signed. Because JWT's are signed, any party can verify the integrity of the information (usually referred to as "claims") contained within the token, but a signed JWT does not HIDE the value of those claims (there are other ways to do that if necessary). So a JWT should not be used to transmit secret or sensitive information. JWT's also typically have an expiration time, after which they can are no longer valid.

Once a client has obtained a JWT, it must return it to the server on each subsequent HTTP call. This is done by including a custom HTTP request header named `Authorization`. The JWT is returned as a `Bearer Token` within the Authorization header. You will learn more about this mechanism later in these tutorials. For now all you need to know is that once authorization is enabled in a service:

1. The client must contact an unprotected authorization endpoint, present credentials and receive a JWT.
2. To access protected endpoints within the service the client must present that JWT to the service during each request.
3. When receiving a JWT the service will verify the authenticity of the JWT, and ensure that it has not expired.
4. If the server does not receive a valid JWT for a request to a protected endpoint it will return an HTTP 401 (unauthorized) response.

Harmony Core supports implementing authentication via one of two mechanisms:

1. [Authentication via custom code in your service](Authentication-via-Custom-Code)
2. [Authentication via integration with an OAuth 2.0 server](Authentication-via-OAuth2) (Microsoft AD with ADFS, Azure AD, IdentityServer, etc.)

## Authorization

Authorization can be used in conjunction with authentication in order to customize the access that a user may or may not have to a service and it's data, based on more granular permissions, or claims.

More information coming soon!

