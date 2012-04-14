The Configuration File
======================

Lsyncd configurations files are valid [http://www.lua.org/ Lua syntax]. It is designed to be simple yet potent. While rich configuration and simplicity are not opposites by themselves some trade-offs are inevitable. Do achieve both goals as far as possible, Lsyncd configuration can be done at different layers. Lower layers add adaptability while the interface becomes a bit more engaging.

Settings
--------

For scripts of all layers, with the global variable {{{settings}}} daemon-wide configurations can be specified. Every settings has to have a key and value. 

For example following code will instruct Lsyncd to log into {{{/tmp/lsyncd.log}}}, periodically update the file {{{/tmp/lsyncd.status}}} with its status and to not detach as a daemon.

```Lua
settings = {
   logfile    = "/tmp/lsyncd.log",
   statusFile = "/tmp/lsyncd.status",
   nodaemon   = true,
}
```

Valid keys for settings are:
|| logfile         || = || FILENAME || logs into this file                         ||
|| nodaemon        || = || true     || does not detach                             ||
|| statusFile      || = || FILENAME || periodically writes a status report to file ||
|| statusInterval || = || NUMBER   || writes the status file at shortest every Number seconds ||
|| logfacility || = || STRING   || syslog facility, default "user" ||
|| logident || = || STRING   || syslog identification (tag), default "lsyncd" ||
|| inotifyMode || = || STRING || (Lsyncd >= 2.0.5) Specifies on inotify systems what kind of changes to listen to. Can be "Modify", "CloseWrite" (default) or "CloseWrite or Modify". ||

Additionally some parameters can be configured, which are inherited by all _Syncs_ (see Layer 3)
|| maxDelays       || = || NUMBER || When this amount of delayed events is queued, actions will be spawned, even below the delay timer. ||
|| maxProcesses    || = || NUMBER || Lysncd does not spawn more than these number of processes per sync ||
