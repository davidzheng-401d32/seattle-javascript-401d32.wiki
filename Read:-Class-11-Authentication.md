**Authentication** is the process of verifying that an individual, entity or website is who it claims to be. Authentication is the context of web applications is commonly performed by submitting a username or ID and one or more items of private information that only a given user should know. 

# Basic access authentication
**Basic access authentication** is a method for an HTTP user agent(i.e. a web browser) to provide a user name and password when making a request. In basic HTTP authentication, a request contains a header field in the form of `Authorization: Basic <credentials>`, where credentials is the base64 encoding of id and password joined by a single colon `:`. 
  - Basic authentication (BA) mechanism is encoded with Base64 in transit, but not encrypted or hashed in any way. BA is typically used in conjunction with HTTPS to provide confidentiality. 
  - In computer science, Base64 is a group of binary-to-text encoding schemes that represent binary data in an ASCII string format by translating it into a radix-64 representation. 

# JSON Web Token
- JSON Web Token (JWT) is an open standard that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is digitally signed. 
- In its compact form, JSON Web Tokens consist of 3 parts separated by dots `.`, which are
  * header
  * payload
  * signature
- Header: the header typically consists of two parts: the type of the token, which is JWT, and the signing algorithm being used, such as HMAC SHA256 or RSA.
- Payload: the second part of the token is the payload, which contains the claims. Claims are statements about an entity (typically, the user) and additional data. 
- Signature: to create the signature part you have to take the encoded header, the encoded payload, a secret, the algorithm specified in the header, and sign that. 

## How do JSON Web Tokens work?
- In authentication, when the user successfully logs in using their credentials, a JSON Web Token will be returned. 
- Whenever the user wants to access a protected route or resource, the user agent should send the JWT, typically in the **Authorization** header using the **Bearer** schema. 

