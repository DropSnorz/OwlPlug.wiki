# Telemetry

OwlPlug collects **diagnostic telemetry data** to monitor application behavior, detect errors, and improve overall stability.  

Telemetry is **optional** and can be disabled at any time in the **Options** tab of the application.

All telemetry data are sent to the [Mixpanel EU](https://mixpanel.com/home/) infrastructure. Data are automatically deleted **5 years after ingestion**.

## Events

Each event includes the following common properties:
* `distinctId` - Randomly generated identifier for the current installation
* `appVersion` - OwlPlug version currently running
* `platformTag` - Operating System ientifier

### Event: `/Startup`
Sent each time the application starts.


### Event: `/Error/PluginScanIncomplete`

Sent when the previous OwlPlug execution crashed during a plugin scan.  

**Additional properties:**
- `nativeDiscoveryLoader` – Name of the discovery loader used (e.g., *OwlPlug Scanner*, *OwlPlug JNI*)  
- `pluginName` – Name of the plugin responsible for the crash  


### Event: `/Error/TaskExecution`

Sent when a background task fails.  

**Additional properties:**
- `taskName` – Name of the failing task  
- `error` – Short error message derived from the stack trace  
- `stacktrace` – Full error stack trace
