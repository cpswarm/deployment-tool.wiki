Workflow for setting up an Agent on a device and registering it to Manager for the first time.

### Simple - Implemented #47
1. Setup the Agent, providing: name, tags, Manager's public key
2. Copy the Agent's public key to Manager
3. Agent connects and authenticates with key pair<sup>1</sup>

### Extended
1. Request an ephemeral token<sup>2</sup> from Manager
2. Setup the Agent, providing: name, tags, Manager's public key, **token**
3. Agent calls Manager's Auth API and authenticates with the token, then provides its public key
4. Manager invalidates the token
5. Agent connects and authenticates with key pair<sup>1</sup>

<sup>1</sup> We use the [Ironhouse pattern](https://github.com/pebbe/zmq4/blob/master/examples_security/ironhouse.go).  
<sup>2</sup> Token is a 6-digit alphanumeric string