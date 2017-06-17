## 1. Include the library in your application
1. Copy the `mobile/ios/WirelessDebug` folder into your project.
2. In Xcode, right-click on your project and select "Add Files to "<PROJECT_NAME>"..."
3. Select all of the files in the `WirelessDebug` folder that you copied in step 1.

## 2. Set up the Log Streamer
1. In your `AppDelegate.swift` file, add the following line in the `application` method:

       LogStreamer.start(hostname: self.hostname, apiKey: "test")

2. If you already have a `NSSetUncaughtExceptionHandler` statement, add the following line to the closure:

       LogStreamer.handleUncaughtException(exception)

3. If you do do not yet have an `NSSetUncaughtExceptionHandler` statement, add the following to the the `application` method:

       NSSetUncaughtExceptionHandler { exception in
           LogStreamer.handleUncaughtException(exception)
       }