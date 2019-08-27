Workflow for setting up an Agent on a device and registering it to Manager for the first time.

The device and server talk over two protocols: ZeroMQ and HTTP. ZeroMQ is for pub/sub communication (sending software updates, getting back status and logs) and HTTP is for management tasks over a RESTful API. The [Deployment GUI](https://github.com/cpswarm/deployment-tool-ui) uses the RESTful API.

1. A user authenticates<sup>1</sup> and asks for a token<sup>2</sup> from server over the RESTful API (TLS/CA-signed certificate).
2. The user manually copies the token and server's CurveZMQ public key to device. The public key can also be fetched from the RESTful API.
3. The user installs the Agent on device, which starts a background service.
4. The Agent generates key pair and contacts the server's RESTful API, submitting the token (to authenticate) and it's public key for CurveZMQ.
5. Server invalidates the token so it can no longer be used.
6. The Agent contacts the server over ZeroMQ. They establish a secure channel using CurveZMQ<sup>3</sup>.

<sup>1</sup> OpenID Connect authentication.   
<sup>2</sup> Token is an ephemeral key, valid for a short time and single usage.  
<sup>3</sup> We use the [Ironhouse pattern](https://github.com/pebbe/zmq4/blob/master/examples_security/ironhouse.go).  