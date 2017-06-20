**`Start Session`**
- **Message Type**: startSession
- **Payload Type**: JSON
- **Purpose**: when the app starts, a WebSockets connection to the Web App Backend will be established and a startSession message will immediately be sent to the Web App Backend. This message will tell the Web App Backend which device and app has connected.
- **Fields**:
    - `messageType (string)`: the type of message being sent, which in this case will be `startSession`. 
    - `apiKey (string)`: the user’s API Key that is shown to the user on the Web Interface.
    - `osType (string)`: the type of OS from which the logs are being sent. Valid values are: "Android" and "iOS".
    - `deviceName (string)`: the device name from which the logs are being sent.
    - `appName (string)`: the name of the application from which logs are being sent.
- **Example**:
```
     {
         "messageType": "startSession",
         "apiKey": { ... },
         "osType": "Android",
         "deviceName": "Google Pixel",
         "appName": "Google Hangouts"
     }
```

**`Device Metrics`**
- **Message Type**: deviceMetrics
- **Payload Type**: JSON
- **Purpose**: the Mobile API will send a deviceMetrics message to the Web App Backend with statistics regarding the device health and performance. All data is specified in bytes.
- **Fields**:
    - `messageType (string)`: the type of message being sent, which in this case will be `deviceMetrics`.
    - `osType (string)`: the type of OS from which the logs are being sent. Valid values are: "Android" and "iOS".
    - `cpuUsage (double)`: the actual raw log data
    - `memUsage (int)`: current kilobytes used (active)
    - `memTotal (int)`: total amount of memory available
    - `netSentPerSec (double)`: bytes sent per second over the network
    - `netReceivePerSec (double)`: bytes received per second over the network
    - `timeStamp (int)`: the difference, measured in milliseconds, between the time of recording metrics, and midnight, January 1, 1970 UTC. 
 
**`End Session`**
- **Message Type**: endSession
- **Payload Type**: JSON
- **Purpose**: when the app closes and the Mobile API has finished sending all the logs to the Web App Backend, an endSession message will be sent which will tell the Web App Backend that the session is over.
- **Fields**: 
    - `messageType (string)`: the type of message being sent, which in this case will be `endSession`.
- **Example**:
```
     {
         "messageType": "endSession"
     }
```
