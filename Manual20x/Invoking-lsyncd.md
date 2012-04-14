Invoking Lsyncd
===============

As any Unix tool, Lsyncd will print a synopsis of its command line options when called with --help. 

```shell
lsyncd --help
lsyncd -help
```

By the way, the two hyphens are redundant for Lsyncd. It has no short one letter options and one hyphen will always result into the same as specifying two.

Also like any unix tools --version or -version will let it print its version number.

```
lsyncd -version
```

Lsyncd 2.0 is designed to be predominantly configured through a config file (see below). The config file can thus be the only command line option.

```shell
lsyncd CONFIGFILE
```

Although for standard use or quick testing it can be cursorily facilely configured by command line options. This will keep a local src and dst directory in sync using rsync.

```shell
lsyncd -rsync /home/USER/src /home/USER/dst
```

The target can here be anything that rsync recognizes.

```shell
lsyncd -rsync /home/USER/src remotehost:dst
```

Two (and more) targets are configured by calling -rsync twice (or more).

```shell
lsyncd -rsync /home/USER/src remotehost1:dst -rsync /home/USER/src remotehost2:dst 
```

A disadvantage with rsync synchronization is that normally directory and file moves result in a deletion of the move origin and a retransfer of the move destination of the wire. A main improvement of Lsyncd 2.0 is, it now can use ssh commands to move the directories and files locally on the target. To use this use {{{-rsyncssh}}} followed by the local source directory, the remote host and the target directory there. The REMOTEHOST can include a user like {{{me@remotehost.com}}}.

```shell
lsyncd -rsyncssh /home/USER/src REMOTEHOST TARGETDIR
```

When testing Lsyncd configurations {{{-nodaemon}}} is a pretty handy flag. With this option, Lsyncd will not detach and will not become a daemon. All log messages are additionally to the configured logging facilities printed on the console (_stdout_ and _stderr_). 

```shell
lsyncd -nodaemon CONFIGFILE
```

Note there is a difference in behaviour. When running with -nodaemon, Lsyncd will not change its working directory to {{{/}}}, as it does when becoming a daemon. Thus relative targets like {{{./target}}} will work with {{{-nodaemon}}}, but must be specified to absolute paths to work in daemon mode. The source directories will also be turned into absolute paths by Lsyncd. The reason targets are not resolved to absolute paths while sources are is because Lsyncd itself does not care about the format of the target specifier which can also be remote hosts, rsyncd modules, etc. It is opaquely handed to rsync. It cares about the observed directories tough.

By default Lsyncd is pretty scarce with logging message. All log messages are sorted in categories. You can turn Lsyncd into a motormouth by specifying {{{-log all}}}.

```shell
lsyncd -log all CONFIGFILE
```

This might easily become too much tough. A particularly useful category might be "Exec" which will log the command lines of all processes Lsyncd spawns

```shell
lsyncd -log Exec CONFIGFILE
```

Part of Lsyncd is written in Lua. By default it is directly compiled into the binary, but can be configured at compile time and runtime to be loaded from a file as well. To see where the Lsyncd binary will draw its runner from, just call it with {{-runner}}:

```shell
lsyncd -runner
```

You can override the default Lsyncd runner with adding a file:
```shell
lsyncd -runner RUNNERFILE
```
