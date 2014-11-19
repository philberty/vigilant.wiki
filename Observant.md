Observant provides simple and elegant solution for monitoring services and processes in a distributed fashion. Most monitoring solutions are old (example SNMP with Nagios) although these are widely respected projects and used the world throughout. They are notoriously complicated and confusing. There is no elegant dashboard, there is no services there is very little interaction.

Keeping up with the needs of modern rapid development, having a simple way for integrating monitoring directly into your application is what we need. With observant, you simply create your application and on startup import/link the client library and call a single function and pass the pid you want to watch so for example:

```python
import os
import StatsCore

transport = StatsCore.SimpleTransports.UDPTransport()
client = StatsCore.attachOrCreateDaemon('myhost', transport)
client.postWatchPid('myApplication')
client.close()
```

This will automatically on startup start monitoring the process no need to look for pid's your application knows it pid and you want your application to be monitored. The overhead is _NONE_.

Observant has a 3 tier architecture, where you have your client application executing this code once. Next this will create or attach to an existing Daemon on your host and you send it messages to watch processes or stop watching them etc. This daemon does all the stats monitoring so your process is unaffected. This daemon then uses your specified transport (in this example UDP) to send the data to the Observant Server and WebApp.