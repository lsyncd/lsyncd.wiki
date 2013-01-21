&nbsp;
<center>
[![Image|align=left|float](Manual20x/prev.png)](Lsyncd 2.1.x ‖ Layer 3 Config ‖ Simple onAction)
[![Image|align=right|float](Manual20x/next.png)](Lsyncd 2.1.x ‖ Layer 1 Config ‖ Inlets)
</center>

While Layer 4 and 3 feel like normal configuration files, Layer 2 and 1 enter the realm of coding. It is thus supposed you have some coding knowledge when using Layer 2 or 1.

Instead of designating actions as strings as in Layer 3 Lua functions can used to do some small scripts right within Lsyncd.

This example will convert any file with the suffix ".ps" created in a directory into a PDF.

```Lua
autopdf = {
    onCreate = function(event)
        log("Normal", "got an onCreate Event")
        if string.ends(event.pathname, ".ps") then
            spawn(event, "/usr/bin/ps2pdf", event.sourcePath)
        end
    end
}
```

The function can take any valid Lua code. 

Lsyncd provides you a set of functions to be used in user scripts.

log(Category, ...)
------------------
Logs a message into file/stdout/syslog. The first parameter is the logging category all others are strings to be logged. A logging category must start with a capital letter. "Normal" and "Error" are standard categories for log messages. All others are categories for debugging.

spawn(Event, Binary, ...)
--------------------------
Spawns a new process associated with the event (or event list, see below) as first parameter. The second parameter specifies a binary to call. All others are arguments for the binary. 

If the third parameter is "<", then along with fourth parameter they will not be passed as arguments to the binary. The fourth parameter is a string that will piped through stdin to the binary.

Do not use Lua's ```os.execute``` as opposed to Lsyncd's ```spawn()``` it will block and thus block the whole Lsyncd daemon until the command is completed. Lsyncd's ```spawn``` on the other hand returns immediately while the child process runs.

spawnShell(Event, Command, ... )
--------------------------------
The same as spawn(), only it will invoke a shell. Any parameters are referred as $1, $2, $3 and so on in the command. 

By the way, this is the simple implementation of spawnShell:

```Lua
function spawnShell(agent, command, ...)
    return spawn(agent, "/bin/sh", "-c", command, "/bin/sh", ...)
end
```

terminate(exitcode)
-------------------
Lets Lsyncd terminate with ```exitcode```.

event
-----
Variables of the actions are given by the _event_ field. It has following fields.

<table>

<tr><td>    event.config
</td><td>   the configuration as called with sync{}. 
</td></tr>

<tr><td>    event.inlet
</td><td>   see [layer 1](Layer 1 Config) about inlets
</td></tr>

<tr><td>    event.etype
</td><td>   the event type. Can be 'ATTRIB', 'CREATE', 'MODIFY', 'DELETE', 'MOVE'
</td></tr>

<tr><td>    event.status
</td><td>   the status of the event. 'wait' when it is ready to be spawned and 'active' if there is a process running associated with this event
</td></tr>

<tr><td>    event.isdir
</td><td>   true if the event relates to a directory
</td></tr>

<tr><td>    event.name
</td><td>   the filename, directories end with a slash
</td></tr>

<tr><td>    event.basename
</td><td>   the filename, directories do not end with a slash
</td></tr>

<tr><td>    event.path
</td><td>   see ^path of layer 2
</td></tr>

<tr><td>    event.pathname
</td><td>   see ^pathname of layer 2
</td></tr>

<tr><td>    event.source
</td><td>   see ^source of layer 2
</td></tr>

<tr><td>    event.sourcePath
</td><td>   see ^sourcePath of layer 2
</td></tr>

<tr><td>    event.sourcePathname
</td><td>   see ^sourcePathname of layer 2
</td></tr>

<tr><td>    event.target
</td><td>   see ^target of layer 2
</td></tr>

<tr><td>    event.targetPath
</td><td>   see ^targetPath of layer 2
</td></tr>

<tr><td>    event.targetPathname
</td><td>   see ^targetPathname of layer 2
</td></tr>

</table>

onMove actions have two events as parameter, the origin and the destination of the move.

This example will tattle about all moves within the observed directory tree.

```Lua
tattleMove = {
    onMove = function(oEvent, dEvent)
        log("Normal", "A moved happened from ",
            oEvent.pathname, " to ",  dEvent.pathname)
    end,
}
```

Action functions have to be short and fast. They are running right within Lsyncd's one and only main thread. If you have to do any more time consuming calculations _spawn{}_ a child process instead. 

There can only be one child process associated to a event.

Layer 3 is nothing else than Lsyncd automatically write Layer 2 functions for you on initialization. Start Lsyncd with ```-log FWrite``` on a Layer 3 configuration to see what functions it dynamically writes and loads for you. Thus Layer 3 and 2 can also be be mixed at will.

<center>
[![Image|align=left|float](Manual20x/prev.png)](Lsyncd 2.1.x ‖ Layer 3 Config ‖ Simple onAction)
[![Image|align=right|float](Manual20x/next.png)](Lsyncd 2.1.x ‖ Layer 1 Config ‖ Inlets)
</center>
