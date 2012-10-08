&nbsp;
<center>
[![Image|align=left|float](Manual20x/prev.png)](Lsyncd 2.0.* ‖ Invoking)
[![Image|align=right|float](Manual20x/next.png)](Lsyncd 2.0.* ‖ Layer 4 Config ‖ Default Behaviour)
</center>

Lsyncd configuration files are valid [Lua syntax](http://www.lua.org/). It is designed to be simple yet potent. While rich configuration and simplicity are not opposites by themselves, some trade-offs are inevitable. To achieve both goals as far as possible, Lsyncd configuration can be done at different layers. Lower layers add adaptability while the interface becomes a bit more engaging.

Settings
--------
For scripts of all layers, with the global variable ```settings``` daemon-wide configurations can be specified. Every settings has to have a key and value. 

For example, the following code will instruct Lsyncd to log into ```/tmp/lsyncd.log```, periodically update the file ```/tmp/lsyncd.status``` with its status and to not detach as a daemon.

```Lua
settings = {
   logfile    = "/tmp/lsyncd.log",
   statusFile = "/tmp/lsyncd.status",
   nodaemon   = true,
}
```

Valid keys for settings are:

<table>

 <tr><td> logfile
</td><td> =
</td><td> FILENAME
</td><td> logs into this file
</td></tr>

 <tr><td> nodaemon
</td><td> =
</td><td> true
</td><td> does not detach
</td></tr>

 <tr><td> statusFile
</td><td> =
</td><td> FILENAME
</td><td> periodically writes a status report to file
</td></tr>

 <tr><td> statusInterval
</td><td> =
</td><td> NUMBER
</td><td> writes the status file at shortest every Number seconds
</td></tr>

 <tr><td> logfacility
</td><td> =
</td><td> STRING
</td><td> syslog facility, default "user"
</td></tr>

 <tr><td> logident
</td><td> =
</td><td> STRING
</td><td> syslog identification (tag), default "lsyncd"
</td></tr>

 <tr><td> inotifyMode
</td><td> =
</td><td> STRING
</td><td> (Lsyncd >= 2.0.5) Specifies on inotify systems what kind of changes to listen to. Can be "Modify", "CloseWrite" (default) or "CloseWrite or Modify".
</td></tr>

 <tr><td> maxProcesses
</td><td> =
</td><td> NUMBER
</td><td> Lysncd will not spawn more than these number of processes. This ammounts across all sync{}s.
</td></tr>

</table>

Additionally some parameters can be configured, which are inherited by all _Syncs_ (see Layer 3)

<table>
 <tr><td> maxDelays
</td><td> =
</td><td> NUMBER
</td><td> When this amount of delayed events is queued, actions will be spawned, even below the delay timer.
</td></tr>
</table>

<center>
[![Image|align=left|float](Manual20x/prev.png)](Lsyncd 2.0.* ‖ Invoking)
[![Image|align=right|float](Manual20x/next.png)](Lsyncd 2.0.* ‖ Layer 4 Config ‖ Default Behaviour)
</center>