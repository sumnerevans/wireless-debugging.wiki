**`End Session`**
- **Message Type**: endSession
- **Payload Type**: JSON
- **Purpose**: when the app closes and the Mobile API has finished sending all the logs to the Web App Backend, an endSession message will be sent which will tell the Web App Backend that the session is over.
- **Fields**: 
    - `messageType (string)`: the type of message being sent, in this case being `endSession`.
- **Example**:
```
     {
         "messageType": "endSession"
     }
```
