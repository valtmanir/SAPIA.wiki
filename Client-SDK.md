### Foundations
The .NET SDK extends the [WebClient](https://msdn.microsoft.com/en-us/library/system.net.webclient(v=vs.110).aspx) Class with additional functionality that allows the client to authenticate its requests against the server. 

### Documentation via Unit Tests
The solution contains both functional and negative security tests that can demonstrate how to use the SDK. The unit tests cover only the SDK functionality, while the server is tested against the expected responses. 
Before executing the the unit test, make sure that the server is up and running on IIS and the base address is updated. The default setting of the base address is http://127.0.0.1/SAPIA.

### Public Methods and Variables
##### `SecureWebClient(string SecretKey, string SharedKey, Uri URI, Stream payload)`

The contractor of the **SecureWebClient Class** consists of the following fields:
* **SecretKey (string)**: The secret key to authenticate the message with.
* **SharedKey (string)**: The key that will be sent with the authenticated message in order to identify the private key that should be pulled from the persistence layer on the server side.
* **URI (Uri)**: The URI of the server.
* **Payload (Stream)[Optional]**: In case the request is sent with a payload, the stream should be added in order to calculate the message authentication code during the class construction. Note: If the payload or the URI is altered after the construction, the message validation may fail.

##### `static int MaxPayloadBytes`
The maximum payload bytes to be calculated in the message authentication function. This value **must** be the same as the `PayloadBytesToAuthenticate` configuration entry on the server side, otherwise longer messages than the maximum payload will fail to authenticate.

### Other Functions
Since the **SecureWebClient Class** extends the WebClient class, any method and public variable can be used in order to generate a request. The only difference from the development perspective is the different constructor and the MaxPayloadBytes that should be defined.

### Secure Key Storage - Out of Scope
The SAPIA project **does not include any key management** practice or implementation. The responsibility to securely store the SecretKey and the SharedKey is on the engineer that leverages the SDKs capabilities. As a general statement, the keys can be managed according to the best practices such as (DataProtectionAPI Class)[https://msdn.microsoft.com/en-us/library/system.security.cryptography.protecteddata.aspx] or any other secure Crypto Service Provider.


 