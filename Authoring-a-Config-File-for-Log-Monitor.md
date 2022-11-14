A sample Log Monitor Config file would be structured as follows: 

```
{
  "LogConfig": {
    "sources": [
      {
        "type": "EventLog",
        "startAtOldestRecord": true,
        "eventFormatMultiLine": false,
        "channels": [
          {
            "name": "system",
            "level": "Error"
          }
        ]
      },
      {
        "type": "File",
        "directory": "c:\\inetpub\\logs",
        "filter": "*.log",
        "includeSubdirectories": true
      },
      {
        "type": "ETW",
        "providers": [
          {
            "providerName": "IIS: WWW Server",
            "ProviderGuid": "3A2A4E84-4C21-4981-AE10-3FDA0D9B0F83",
            "level": "Information"
          },
          {
            "providerName": "Microsoft-Windows-IIS-Logging",
            "ProviderGuid": "7E8AD27F-B271-4EA2-A783-A47BDE29143B",
            "level": "Information",
            "keywords": "0xFF"
          }
        ]
      }
    ]
  }
}

```


In the config file there are the three log types you can configure the Log Monitor tool to pull from:
- **Event Logs**: The event log provides a standard, centralized way for apps and the OS to record important software and hardware events. Each event is in a structured data format, which makes it easy to parse for event log view panes (i.e. Event Viewer) or examine with a programmatic interface. The configuration file supports the following fields:
    - `startAtOldestRecord`. This Boolean field indicates whether the Log Monitor tool should output event logs from the start of the container boot (true) or from the start of the Log Monitor tool itself (false). 
    -  `eventFormatMultiLine`. This Boolean field indicates whether the Log Monitor should format the logs to `STDOUT` as multi-line or single line. If set true, the tool does not format the event messages to a single line (and thus event messages can span multiple lines). If set to false, the tool formats the event log messages to a single line and removes new line characters. Many container tools that build upon docker logs and the STDOUT pipe assume each log entry is on a single line as Linux event messages are typically single line. 
    - `channels`: A channel is a sync that collects events. The `wevutil` tool can be used to enumerate channels via the command `wevutil el.`
        - `Name`: Name of the event channel
        - `Level`: This string field specifies the verboseness of the events collected. Possible values in ascending order of verbosity are Critical, Error, Warning, Information, and Verbose. Verbose encompasses Critical, Error, and Warning, and Information. 

- **Custom Log File**: Many apps log to custom app log files. Some services such as the IIS service also log to files in well-known locations. The Log Monitor tool can be configured to parse through custom log files and bridge these entries to STDOUT. The configuration file supports the following fields:
    - `directory`: This string field indicates the directory that the Log Monitor tool should monitor. Note that there can be more than one directory, though additionally directories should be added as an additional json source object with type=File.
    - `filter`: This string field indicates what files under the directory the Log Monitor should monitor. The string is parsed for regex format. 
    - `includeSubdirectories`: This Boolean field indicates whether the Log Monitor should recurse the subdirectories of the indicated directory (true) or remain in the indicated directory (false).

- **ETW (Event Tracing for Windows)**: ETW is an efficient kernel-level tracing facility that lets you log system or application defined events to a log file or access them real-time. Applications often instrument providers that are enabled to generate events as relevant to the application. The Log Monitor tool can be configured to watch certain relevant providers. The configuration file supports the following fields:
    - `eventFormatMultiLine`: The behavior is the same as described above. This does not have to match the Boolean chosen for the Event Log.
    - `providers`: This field is a list of providers that indicates what providers the Log Monitor tool should monitor. The following fields are supported for each provider:
        - `providerName`
        - `providerGuid`: For Server Core or Windows base images, note that either `providerName` or `ProviderGuid` can be provided. **NOTE:** For Nanoserver `providerGuid` is required as resolving provider name to GUID is a known issue. 
        - `level`: a 1-byte integer that enables filtering based on the severity or verbosity of events
        - `keywords`: This string field is a bitmask that specifies what events to collect. Only events with keywords matching the bitmask are collected This is an optional parameter. Default is 0 and all the events will be collected.

Note that which events, files, and ETW providers an application logs to is defined by the application. There are some standard patterns for some common applications such as IIS. Some sample config files for these popular scenarios are included in the [Github repo](https://github.com/microsoft/windows-container-tools/tree/main/LogMonitor/src/LogMonitor/sample-config-files). If information about which events, files, and ETW providers a particular application logs to is not readily available, `wevutil` or Event Viewer can help.
