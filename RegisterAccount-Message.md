The RegisterAccount message is sent by a client to the server to request that an account be created. Upon connection, it must be the first message sent by a client, like the LoginRequest message, otherwise the server disconnects the client connection.

**RegisterAccount <Account Name> <Email Address>**
**Account Name** : _String_
Denotes the desired user name for the requested account.
**Email Address** : _String_
Denotes the user email address required for the requested account.

In the event that the requested account name is already taken, the request will not be fulfilled. Currently there is no notification of failure to the client.