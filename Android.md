## 1. Include the library in your app
1. Add: `compile 'live.flume.wireless.debugger:wirelessdebugger:1.0.6'` to your `build.gradle` dependencies.

## 2. Setting up the Wireless Debugger

1. Create a new string resource file and add the following fields, replacing server and key with the appropriate values:

       <string name="wireless_debug_server">server</string>
       <string name="wireless_debug_api_key">key</string>

    **Note:** Creating a file to store your information is not required but is recommended in order to keep your information private. Do not add the file to your source control.

2. Start WirelessDebugger when your app starts by adding this line to your launcher activity’s `onCreate` method:

       WirelessDebugger.start(R.string.wireless_debug_server, R.string.wireless_debug_api_key, getApplicationContext());

Now, when your app starts Wireless Debugger will automatically start logging.

See the [Sample App](https://github.com/sumnerevans/wireless-debugging/tree/master/mobile/android/WirelessDebugger/SampleApp) for an example.

Including the Library
![Sample Gradle](https://github.com/sumnerevans/wireless-debugging/blob/android-lib/docs/screenshots/example-gradle.png)

Staring WirelessDebugger
![Sample Main Activity](https://github.com/sumnerevans/wireless-debugging/blob/android-lib/docs/screenshots/example-main-activity.png)

### Other Options
Wireless Debugger can also be given a time interval as an argument.  The time interval tells Wireless Debugger how frequently to send messages to the server.  The default value is 200ms.  Increasing the interval will cause Wireless Debugger to send messages less frequently, decreasing it does the opposite.  Most of the time changing the interval is not needed but with large logs or slow network connection, you may find changing the interval is beneficial.

Example: Sending logs every 1 second

    WirelessDebugger.start(R.string.wireless_debug_server, R.string.wireless_debug_api_key, getApplicationContext(), 1000);

`WirelessDebugger.start(...)` can also be given strings instead of resource IDs for the server and key.  Resource IDs are recommended.

### Library Structure
The Wireless Debugger library runs as a service in a separate process on Android.  It is started when the `.start(...)` function is called and stopped when the application stops and the task is removed.

Wireless Debugger contains four primary classes, each listed below.

#### WirelessDebugger.java
- Handles starting and stopping the service.
- Creates and manages a thread for LogReader to run on.

#### LogReader.java
- Implements runnable so that it may run on a separate thread.
- Reads log data from Logcat output.
- Contains a WebSocketMessenger object to which it gives logs.
- Contains a SystemMonitor object which is read from periodically.  The data is sent directly to the WebSocketMessenger.

#### WebSocketMessenger.java
- Extends WebSocketClient to control the websocket connection.
- Sends opening and closing messages to the server.
- Queues logs to be sent.
- Converts logs and device metrics to JSON objects then sends them to the server.

#### SystemMonitor.java
- Reads from /proc to obtain metrics about the system.
- Various getters allow the caller to retrieve system information.
