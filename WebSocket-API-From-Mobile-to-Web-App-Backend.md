**`Device Metrics`**
- **Message Type**: deviceMetrics
- **Payload Type**: JSON
- **Purpose**: the Mobile API will send a deviceMetrics message to the Web App Backend with statistics regarding the device health and performance. All data is specified in bytes.
- **Fields**:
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
