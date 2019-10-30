# OAuth 2 
## Roles
- **The Third-Party Application: "Client"**: the client is the application that is attempting to get access to the user's account. It needs to get permission from the user before it can do so.

- **The API: "Resource Server"**: the resource server is the API server used to access the user's information.

- **The Authorization Server**: the server the presents the interface where the user approves or denies the request. In smaller implementations, this may be the same server as the API server, but larger scale deployments will often build this as a separate component. 

- **The User: "Resource Owner"**: The resource owner is the person who is giving access to some portion of their account. 

## Web Server Apps
- Web server apps are the most common type of application you encounter when dealing with OAuth servers. Web apps are written in a server-side language and run on a server where the source code of the application is not available to the public. This means the application is able to use its client secret when communicating with the authorization server, which can help avoid many attack vectors. 

### Quick Overview 
  1) Client anchor tag, request for GRANT CODE 
  2) Auth server ---> resource server, "here's your code at this redirect"
  3) We (resource server) received code, now making a request for the token ---> Auth
      - this includes client secret 
  4) if that passes, we get back the **token** (Auth server sends back, or `res.token` 
  5) Request on user behalf -----> give us user info