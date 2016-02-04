# Overall Architecture
Description of the architecture of the project. We're currently planning on client-server architecture, built on top of IP networking.
## Client
We should always operate under the following assumptions about clients:
* They do not have a lot of resources (e.g., compute, storage, etc.)
* They have a limited power supply (i.e., they are battery powered)
* They will not always have internet connectivity at all times
* The server will not necessarily be able to establish a connection to clients (e.g., due to NAT, firewalls, etc).

Assuming the above, we can conclude that clients will be expected to either periodically poll against the server, or (ideally) receive a "wake up" message to inform them to check in with the server.  A benefit of this architecture is that we can use something like the [Google Cloud Messaging](https://developers.google.com/cloud-messaging) service to inform the clients to wake up and check in, which would be extremely battery efficient and scale quite well.  For clients that cannot or do not want to rely on Google's infrastructure, we can use the [web push api](https://developer.mozilla.org/en-US/docs/Web/API/Push_API) to send wake up messages.  Once the client has awoken, it should establish a connection to the server (ZMQ) and all client-server interaction will be through a RESTful API.  Note that there is a possible optimization to this protocol: in situations where the server only wishes to send the client a single message and does not need an acknowledgment/response, the server could potentially include the contents of the message in the wake up message.   That way the client would have all the information it needs without ever connecting back to the server.
## Server
Since the server is responsible for connecting two clients and passing information between them, it will need to keep a database of known clients.  For each client, certain information will need to be stored such as what capabilities the client has, and a unique ID for that client.  This information will be determined and stored upon the client's first contact with the server.  Once the unique ID for a client is generated, the client should also keep a copy (perhaps in some sort of cookie) such that if any parameters used to generate the ID (such as the client's mac address) change later on, the client is still recognized by the server.  I think that Android and iOS devices already provide unique device identifies through their respective platform APIs, so for those types of clients we should definitely leverage the built-in ID functionality.  
# Feature Interfaces
Let's start with notifications.
## Feature Name
Description of the feature
### Current Interface
Public API description of the current interface
### Proposed Interface
Proposals and discussion for how the interface might be extended in the future