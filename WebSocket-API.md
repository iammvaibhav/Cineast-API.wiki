Cineast listens for messages on the WebSocket endpoint given below.

```
ws://localhost:4567/api/v1/websocket
```
## Key Points:
* In all the queries using WebSocket API, user sends a valid message, and in response user gets a series of result messages.
* All the messages are in JSON format.
* All messages have a messageType attribute which specifies the type of message.
