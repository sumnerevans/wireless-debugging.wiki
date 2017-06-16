### Android - Using the Library in your app
1. Add: `compile 'live.flume.wireless.debugger:wirelessdebugger:1.0.0'` to your build.gradle

2. Create a new string resource file and add the following fields, replacing server and key with the appropriate values:

       <string name="wireless_debug_server">server</string>
       <string name="wireless_debug_api_key">key</string>

    Note: Creating a file to store your information is not required but is recommended in order to keep your information private. Do not add the file to your source control.

3. Start WirelessDebugger when your app starts by adding this line to your launcher activity’s `onCreate` method:

       WirelessDebugger.start(R.string.wireless_debug_server, R.string.wireless_debug_api_key, getApplicationContext());

Now, when your app starts Wireless Debugger will automatically start logging.