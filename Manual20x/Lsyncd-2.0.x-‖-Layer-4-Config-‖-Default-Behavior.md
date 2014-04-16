&nbsp;
<center>
[![Image|align=left|float](Manual20x/prev.png)](Lsyncd 2.0.x ‖ The Configuration File)
[![Image|align=right|float](Manual20x/next.png)](Lsyncd 2.0.x ‖ Layer 3 Config ‖ Simple onAction)
</center>
You can simply choose from a set of default configurations. There are currently three default configurations to choose from: __rsync__, __rsyncssh__ and __direct__.

To sync a local directory using default rsync behavior, just add this to a config file:

```Lua
sync {
   default.rsync,
   source = "DIRNAME",
   target = "DIRNAME"
}
```

The order of the arguments is of no importance. If target is a local directory, take care that it is an absolute pathname. You can add several syncs that way. The source dirs may be identical or one a subdirectory of another. ```source``` is a universal parameter that must be given for every sync. All other ```sync``` parameters can differ depending on the behavior selected. Universally optional you can override the default or settings values ```maxDelays``` or ```maxProcesses``` per _Sync_. 

One can also skip the initial rsync process by overriding the default ```init``` function with false:

```Lua
sync {
    default.rsync,
    source = "DIRNAME",
    target = "DIRNAME",
    init   = false
}
```

This is an optimization which can be dangerous; so, please use only if you are sure that source and target are synchronized when Lsyncd is started.

In the following, the two default behaviors that you can select from are explained.

default.rsync
-------------
The default rsync configuration will aggregate events up to 20 seconds or 1000 separate uncollapsible events, which ever happens first. Then it will spawn one rsync with a filter of all files that actually changed. The filter list is transfered through a pipe. A call from Lsyncd to rsync will thus look like this:

```shell
/usr/bin/rsync -ltsd --delete --include-from=- --exclude=* SOURCE TARGET
```

You can change the "-lts" part by specifying other ```rsyncOpts```. 'd' or 'r' options are appended to ```rsyncOpts``` by default.rsync as needed.

Example:

```Lua
sync {
    default.rsync,
    source    = "/home/user/src/",
    target    = "foohost.com:~/trg/",
    rsyncOpts = "-ltus"
}
```

Note that the ```rsyncOpts``` value must be written as a list of strings if it would contain spaces otherwise, e.g.

```Lua
sync {
    default.rsync,
    source    = "/home/user/src/",
    target    = "foohost.com:~/trg/",
    rsyncOpts = {"-ltus", "--numeric-ids", "--bwlimit=10000"}
}
```
Note: In version prior to 2.0.5, ```rsyncOpts``` was called ```rsyncOps``` and unknown options are silently ignored.

default.rsyncssh
----------------
This configuration differs from standard rsync in that it uses ssh commands to move files or directory locally at the target instead of transferring them over the wire. This configuration does spawn rsync processes like default.ssh but additionally will spawn ```/usr/bin/ssh HOST mv ORIGIN DESTINATION``` commands. Per default it waits up to 10 seconds and will spawn up to 10 synchronous processes.

Different to default.rsync it does not take an uniform ```target``` parameter, but needs ```host``` and ```targetdir``` separated. Again rsync's options can be changed with ```rsyncOpts```.

Example:

```Lua
sync {
    default.rsyncssh,
    source    = "/home/user/src/",
    host      = "foohost.com",
    targetdir = "~/trg/",
    rsyncOpts = "-ltus"
}
```

default.direct
-------------
(Please document this default configuration.)


Exclusions
----------
Two additional parameters can be specified to sync{}:

<table>

 <tr><td> excludeFrom
</td><td> =
</td><td> FILENAME
</td><td> loads exclusion rules from this file, on rule per line
</td></tr>

 <tr><td> exclude
</td><td> =
</td><td> LIST
</td><td> loads exclusion rules from this list of strings
</td></tr>

</table>

Exclusion rules are modeled after rsync's exclusion patterns. Just a bit simpler. Lsyncd supports this features:

 * Generally if any part of the pathname (see below Layer 3) of an event matches the text, it is excluded. E.g. the file "/bin/foo/bar" matches the rule "foo".
 * If the rule starts with a slash, it will only be matched at the beginning of the pathname
 * If the rule ends with a slash, it will only be matched at the end of a pathname
 * ? matches any character that is not a slash.
 * ```*``` matches zero or more characters that are not a slash
 * ```**``` matches zero or more characters, this can be slashes.


<center>
[![Image|align=left|float](Manual20x/prev.png)](Lsyncd 2.0.x ‖ The Configuration File)
[![Image|align=right|float](Manual20x/next.png)](Lsyncd 2.0.x ‖ Layer 3 Config ‖ Simple onAction)
</center>
