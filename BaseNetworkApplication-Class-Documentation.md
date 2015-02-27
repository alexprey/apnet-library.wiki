# BaseNetworkApplication Class Reference

## Base methods

### PrepareMessage

`NetOutgoingMessage PrepareMessage(BaseMessage message)`
Create outgoing network message from application message.

**Parameters:**

* `message` - The application message.

### SendMessage

`void SendMessage(BaseMessage message, NetConnection recipient, NetDeliveryMethod deliveryMethod = NetDeliveryMethod.ReliableOrdered)`
Send application message to recipient.

**Parameters:**

* `message` - The message.
* `recipient` - The recipient.
* `deliveryMethod` - The delivery method.

`void SendMessage(BaseMessage message, List<NetConnection> recipientsList, NetDeliveryMethod deliveryMethod = NetDeliveryMethod.ReliableOrdered)`
Sends the message to list of the recipients.

**Parameters:**

* `message` - The message.
* `recipientsList` - The recipients list.
* `deliveryMethod` - The delivery method.

`void SendMessage(BaseMessage message, NetDeliveryMethod deliveryMethod = NetDeliveryMethod.ReliableOrdered)`
Sends the message to all avaliable recipients.

**Parameters:**

* `message` - The message.
* `deliveryMethod` - The delivery method.

### ReadMessage

`BaseMessage ReadMessage(NetIncomingMessage incomingMessage)`
Read application message from network incoming message.

**Parameters:**

* `incomingMessage` - The network incoming message.

### Start

`void Start()`
Initialize network application and open connection. Start new thread with network application logic.

### Stop

`void Stop()`
Stops this network application instance.
Close network connection and stop network thread.

### RegisterMessageController

`void RegisterMessageController(BaseMessageController messageController)`
Registers the message controller.

**Parameters:**

* `messageController` - The message controller.

### UnregisterMessageController

`void UnregisterMessageController(BaseMessageController messageController)`
Unregisters the message controller.

**Parameters:**

* `messageController` - The message controller.

## Events

### OnConnectionStatusChanged

`void OnConnectionStatusChanged(NetConnection connection, NetConnectionStatus status, string description)`
Called when [connection status changed].

**Parameters:**

* `connection` - The network connection.
* `status` - The new network connection status.
* `description` - The status description.

### OnConnected

`void OnConnected(NetConnection connection)`
Called when [client is connected].

**Parameters:**

* `connection` - The connection.

### OnDisconnected

`void OnDisconnected(NetConnection connection)`
Called when [clien is disconnected].

**Parameters:**

* `connection` - The connection.

### OnDataMessage

`void OnDataMessage(BaseMessage msg)`
Called when [recived a new network message].

**Parameters:**

* `msg` - The incoming application message.

### OnUnhandledMessage

`void OnUnhandledMessage(NetIncomingMessage msg)`
Called when [received message without system handler].

**Parameters:**

* `msg` - The system network incoming message.

### OnCoreMessage

`void OnCoreMessage(CoreMessageType messageType, string message)`
Called when [received core message].

**Parameters:**

* `messageType` - Type of the message.
* `message` - The message.

### OnException

`void OnException(Exception exception)`
Called when [received exception].

**Parameters:**

* `exception` - The unhandled exception.