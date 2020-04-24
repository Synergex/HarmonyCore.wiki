![Harmony Core Logo](images/logo.png)

# Authentication and Authorization Overview

Authentication is a process by which specific users are allowed access to a service. To be considered authenticated a user must prove their identity, and may be granted or denied access to all or part of a service based on that identity.

Authorization can be used in conjunction with authentication in order to customize the access that a user may or may not have to a service and it's data, based on more granular permissions, or claims.

For example, while authentication may grant or deny access to a service, authorization might determine that read access is allowed, but delete access is restricted to only certain users.

## Authentication

Harmony Core supports user authentication through standards-based security mechanisms. That security mechanism involves client applications initially presenting some kind of user credentials, frequently a username and password, or perhaps an API-key and secret value (essentially the same thing), to a server. The server then performs validation of that information, and if the credentials are valid returns a [JSON Web Token](https://jwt.io/introduction/), which is often referred to as a "JWT".

Briefly, a JWT is a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is digitally signed. Because JWT's are signed, any party can verify the integrity of the information (usually referred to as "claims") contained within the token, but a signed JWT does not HIDE the value of those claims (there are other ways to do that if necessary). So a JWT should not be used to transmit secret or sensitive information. JWT's also typically have an expiration time, after which they can are no longer valid.

Once a client has retrieved a JWT, it must return it to the server on each subsequent HTTP call, and this is done via an HTTP request header named `Authorization`; the JWT is returned as a `Bearer Token`, and you will see how this mechanism actually works later in this tutorial. For now all you need to know is that once authorization is enabled in a service:

1. The client must contact a service, present credentials and receive a JWT.
2. In order to access protected endpoints, the client must present the JWT to the service during each request.
3. The service will verify the authenticity of the JWT, and ensure that it has not expired.
4. If authorization is also being performed then the server can examine the "claims" contained within the JWT to determine whether the user has access to the endpoint, or to restrict the data returned, etc. More on this in the [Authorization tutorial](Authorization)
5. If the server finds that the client, based on the JWT, does not have access to the resource being requested, then the server will return an HTTP 401 (unauthorized) response.

Harmony Core supports the use of JSON Web Tokens issued by one of two mechanisms:

1. [Tokens issued by custom code]() in your Harmony Core service.
2. [Tokens issued by an OAuth 2.0 server]() (Microsoft AD with ADFS, Azure AD, IdentityServer, etc.)


## Authorization


