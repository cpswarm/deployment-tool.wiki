Workflow for setting up the Deployment Agent (client) on a device and registering it to Deployment Manager (server) for the first time.

The device and server talk over two protocols: ZeroMQ and HTTP. ZeroMQ is for pub/sub communication (sending software updates, getting back status and logs) and HTTP is for management tasks over a RESTful API. The [Deployment GUI](https://github.com/cpswarm/deployment-tool-ui) makes extensive use of the RESTful API.

1. A user authenticates<sup>1</sup> and asks for a token<sup>2</sup> from server over the RESTful API (TLS/CA-signed certificate).
2. The user manually copies the token to device.
3. The user installs the Deployment Agent on device, which starts a background service.
4. The Deployment Agent generates a persistent [CurveZMQ](http://curvezmq.org/page:read-the-docs) key pair.
5. The Deployment Agent submits the token, its CurveZMQ public key, and some metadata to server's RESTful API.
5. If the token is valid and server can accept the request (a), it invalidates the token (b) and responds with its CurveZMQ public key (c).
6. The Deployment Agent contacts the server over ZeroMQ. They establish a secure channel using CurveZMQ<sup>3</sup>.

<sup>1</sup> OpenID Connect authentication.   
<sup>2</sup> Token is an ephemeral key, valid for a short time and single usage.  
<sup>3</sup> We use the [Ironhouse pattern](https://github.com/pebbe/zmq4/blob/master/examples_security/ironhouse.go).  