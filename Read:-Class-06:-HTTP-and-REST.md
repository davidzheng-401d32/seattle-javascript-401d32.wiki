**HTTP** stands for Hypertext Transfer Protocol. It's a stateless, application-layer protocol for communicating between distributed systems, and is the foundation of the modern web. 

# HTTP Basics 
- HTTP allows for communication between a variety of hosts and clients, and supports a mixture of network configurations. 
- Communication between a host and a client occurs, via a **request/response pair**.
- At the center of web communications is the request message, which are sent via **URLs**. (Uniform Resource Locators)
- URLs reveal the identity of the particular host with which we want to communicate, but the action that should be performed on the host is specified via HTTP verbs.
1. GET - _fetch_ an existing resource.
2. POST - _create_ a new resource.
3. PUT - _update_ an existing resource.
4. DELETE - _delete_ an existing resource. 

## Status Codes
- The server responds with status codes and message payloads. The HTTP specs defines certain number ranges for specific types of responses.
- 1xx: Informational Messages (provisional)
- 2xx: Successful (tells the client that the request is successfully processed)
- 3xx: Redirection (requires the client to take additional action)
- 4xx: Client Error (server thinks it's the client's fault; either by requesting an invalid resource or making a bad request)
- 5xx: Server Error (server failure while processing the request)
