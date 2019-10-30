# JSON Web Token
- JSON Web Token (JWT) is an open standard that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is digitally signed. JWTs can be signed using a secret (with the HMAC algorithm) or a public/private key pair using RSA or ECDSA.  
- Signed tokens can verify the integrity of the claims contained within it, while encrypted tokens hide those claims from other parties. When tokens are signed using public/private key pairs, the signature also certifies that only the party holding the private key is the one that signed it. 
- JWTs are useful for authorization, and information exchange. 

### JSON Web Token structure:
- in its compact form, JWTs consist of three parts separated by dots (.), which are 
  * header
    - consists two parts: the type of the token, which is JWT, and the signing algorithm being used
  * payload
    - contains the claims, which are statements about an entity and additional data
  * signature
    - the signature is used to verify the message wasn't changed along the way, and, in the case of tokens signed with a private key, it can also verify that the sender of the JWT is who it says it is. 
- the output is 3 Base64-URL strings separated by dots that can be easily passed in HTML and HTTP environments. 